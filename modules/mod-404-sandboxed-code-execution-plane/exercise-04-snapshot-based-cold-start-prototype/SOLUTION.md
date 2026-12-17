# Exercise 04 — Snapshot-Based Cold-Start Prototype (Solution)

> Module: `mod-404-sandboxed-code-execution-plane`
> Type: implementation exercise (runnable prototype + validation steps + rubric)

---

## 1. Solution overview

Cold-start latency is the single most visible operational property of the execution plane. Every second spent booting a sandbox is a second the model is waiting (visible as "the agent is slow"), the user is waiting, and the host's density is lower than it could be. The two mature techniques for attacking cold-start are:

1. **Pre-warmed pools** — keep N idle sandboxes per profile; hand one out on request.
2. **Snapshot / restore** — boot the sandbox once, pause it in a known state, and start all future executions from that snapshot.

Pre-warmed pools are cheap and simple; snapshots compound their benefit — a pool of *already-booted-to-a-known-state* microVMs starts faster than any amount of parallel kernel boots can.

This exercise delivers a **runnable prototype** that:

- Boots a Firecracker microVM running a minimal Python guest.
- Reaches a defined "ready" point — Python interpreter loaded, heartbeat socket listening — and takes a snapshot.
- Discards the original microVM.
- Restores from the snapshot into a fresh VMM process and measures time-to-first-user-code-executed.
- Validates isolation: no residual guest state across restores (PRNG seed, filesystem overlay, network identity).
- Produces a report with the measured timings.

The prototype is **Firecracker-first** because its snapshot / restore flow is a documented first-class feature of the project, which is the point of the exercise: show that snapshots meaningfully reduce cold-start and understand the operational caveats the official docs call out (notably PRNG re-seeding).

Snapshots are a defense-in-depth concern as well as a performance concern. Reusing a snapshot across tenants without re-seeding the PRNG or resetting identity is an information-leakage path. The design here explicitly covers those hazards — because a prototype that ignores them is misleading about what "production-ready snapshots" look like.

Standards anchoring: NIST AI RMF MEASURE (demonstrate measurable latency control) + MAP (name the per-tenant isolation hazards of snapshots); ATLAS impact tactic as the worst-case outcome of a sloppy restore (cross-tenant state leakage).

---

## 2. Worked implementation

### 2.1 What "cold-start" means here (honest definitions)

Three latencies, measured separately:

- **t_boot** — seconds to boot a fresh kernel + rootfs to the ready marker.
- **t_restore** — seconds from "I need a sandbox" to "guest responds to a heartbeat" via snapshot restore.
- **t_first_exec** — t_restore + the time to deliver and start executing the first user payload.

A prototype that reports only `t_restore` is cheating; the user-visible quantity is `t_first_exec`. The project's own docs define these phases; the prototype follows that terminology.

### 2.2 Reference architecture

```
+-------------------+        +---------------------+        +-------------------+
|  controller (py)  | -----> |  firecracker VMM    | -----> |  guest init (c)   |
|  - boot VM        |        |  via unix socket    |        |  - mount tmpfs    |
|  - send Setup{}   |        |  (/run/fc-<id>.sock)|        |  - exec heartbeat |
|  - take snapshot  |        |                     |        |  - exec payload   |
|  - stash on disk  |        |                     |        |                   |
+-------------------+        +---------------------+        +-------------------+
                                        |
                                        v
                                 snapshots/<profile>/{memory.bin, state.yaml, rootfs.ro}
```

All interaction with the VMM is over its REST API on a unix-domain socket. The controller is deliberately a thin driver; the interesting work is in the sequencing.

### 2.3 Repo layout

```
exercise-04/
  controller/
    pyproject.toml
    requirements.txt
    cold_start_prototype.py        # the runnable harness
    firecracker_client.py          # thin wrapper over the VMM API
    snapshot_manager.py            # take / restore / version snapshots
    isolation_tests.py             # proves no state leaks across restores
  guest/
    init.sh                        # PID 1; mounts tmpfs, runs entropy_receiver, starts heartbeat
    heartbeat.py                   # listens on vsock port 1234, acks "ready"
    exec_server.py                 # receives payload, runs it, returns result
    entropy_receiver.py            # listens on vsock port 1235 for host-provided entropy,
                                   #   writes it to /dev/urandom, then exits (blocks init.sh
                                   #   until the re-seed has actually happened)
  artifacts/
    vmlinux                        # minimal, uncompressed kernel (built elsewhere)
    rootfs.ro.ext4                 # read-only rootfs
  snapshots/
    .gitkeep                       # populated at runtime
  reports/
    .gitkeep                       # populated at runtime
  README.md
```

The kernel and rootfs are produced by a separate, non-runtime build (outside this prototype's scope — the exercise assumes the learner is handed a prebuilt pair, or builds them via the Firecracker project's rootfs-and-kernel setup guide on its official documentation site).

### 2.4 Guest ready-marker protocol (vsock)

The guest uses AF_VSOCK to signal readiness; vsock is Firecracker's recommended out-of-band channel because it is independent of the guest's network stack and survives snapshot restore cleanly.

```python
# guest/heartbeat.py (inside the microVM)
import socket, struct, os

VSOCK_CID_HOST = 2
PORT = 1234

s = socket.socket(socket.AF_VSOCK, socket.SOCK_STREAM)
s.bind((socket.VMADDR_CID_ANY, PORT))
s.listen(1)

while True:
    conn, _ = s.accept()
    req = conn.recv(16)
    if req == b"ping":
        conn.sendall(b"pong " + os.urandom(8))   # proves PRNG re-seeded
    elif req == b"ready?":
        conn.sendall(b"ready")
    conn.close()
```

When the host sees a `ready` reply, it timestamps `t_boot_ready` or `t_restore_ready`.

### 2.5 PRNG re-seed on restore (the hazard the docs are explicit about)

A naive snapshot approach copies kernel randomness pools into the snapshot. Every restore then has the same entropy; different sandboxes end up with the same `/dev/urandom` sequence; TLS nonces collide; UUIDs collide; cross-tenant leakage becomes a question of when, not if. Firecracker's docs call this out as a required operational step.

The prototype handles it explicitly: on restore, the host pokes fresh entropy into the guest via vsock, and a small guest-side receiver writes it to `/dev/urandom` **before** any user code runs.

There is no magic `/dev/vsock-entropy` device in Linux, so the guest implements the receiver directly in `entropy_receiver.py`: listen on AF_VSOCK port 1235, read the 32 entropy bytes the host sends on resume, write them to `/dev/urandom`, and exit. `init.sh` runs this synchronously — the heartbeat server is not started, and no user payload may execute, until this process exits cleanly.

```python
# guest/entropy_receiver.py
import socket, sys

VSOCK_PORT = 1235
NBYTES = 32

s = socket.socket(socket.AF_VSOCK, socket.SOCK_STREAM)
s.bind((socket.VMADDR_CID_ANY, VSOCK_PORT))
s.listen(1)

conn, _ = s.accept()
buf = b""
while len(buf) < NBYTES:
    chunk = conn.recv(NBYTES - len(buf))
    if not chunk:
        break
    buf += chunk
conn.close()

if len(buf) != NBYTES:
    # Refuse to boot further — a short read means the host did not re-seed us
    # and the snapshot's cached entropy would leak into this restore.
    sys.exit(1)

# Writing to /dev/urandom adds the bytes to the kernel entropy pool and
# updates the PRNG state before the next consumer reads from it.
with open("/dev/urandom", "wb", buffering=0) as f:
    f.write(buf)
```

```bash
# guest/init.sh (relevant fragment)
set -eu
mount -t tmpfs tmpfs /tmp
# Block here until the host has streamed fresh entropy in; refuse to continue
# if the receiver exits non-zero (snapshot's pool would otherwise be reused).
python3 /guest/entropy_receiver.py
exec python3 /guest/heartbeat.py
```

The host side sends 32 bytes read from `/dev/urandom` of the host per restore, keyed to the new sandbox id.

### 2.6 Snapshot + restore sequencing

```python
# controller/cold_start_prototype.py (abridged; full file in repo)
import time, os, json, pathlib
from firecracker_client import Firecracker
from snapshot_manager import take_snapshot, restore_snapshot

PROFILE = "py-base"
ARTIFACTS = pathlib.Path("artifacts")
SNAPSHOT_DIR = pathlib.Path("snapshots") / PROFILE

def boot_cold() -> tuple[Firecracker, float, float]:
    """Boot a fresh microVM. Return (handle, t_boot, t_boot_ready)."""
    t0 = time.perf_counter()
    fc = Firecracker.start_new_vmm()
    fc.set_boot_source(kernel=ARTIFACTS / "vmlinux",
                       boot_args="console=none reboot=k panic=1 pci=off")
    fc.set_rootfs(path=ARTIFACTS / "rootfs.ro.ext4", read_only=True)
    fc.set_vsock(guest_cid=3, path=fc.sock_dir / "vsock")
    fc.set_machine_config(vcpu=1, mem_mib=128, smt=False)
    fc.instance_start()
    t_boot = time.perf_counter() - t0
    # Wait for the guest to say "ready"
    fc.vsock_wait_for_ready(timeout_s=3)
    t_boot_ready = time.perf_counter() - t0
    return fc, t_boot, t_boot_ready

def make_snapshot():
    fc, t_boot, t_boot_ready = boot_cold()
    fc.pause()
    SNAPSHOT_DIR.mkdir(parents=True, exist_ok=True)
    take_snapshot(
        fc,
        memory_path=SNAPSHOT_DIR / "memory.bin",
        state_path=SNAPSHOT_DIR / "state.yaml",
        snapshot_type="Full",
    )
    fc.shutdown()
    return {"t_boot": t_boot, "t_boot_ready": t_boot_ready}

def one_restore(seed_entropy: bytes) -> dict:
    t0 = time.perf_counter()
    fc = Firecracker.start_new_vmm()
    restore_snapshot(
        fc,
        memory_path=SNAPSHOT_DIR / "memory.bin",
        state_path=SNAPSHOT_DIR / "state.yaml",
        mem_backend="File",
    )
    fc.resume()
    # Re-seed PRNG BEFORE anything else happens
    fc.vsock_send_entropy(port=1235, data=seed_entropy)
    fc.vsock_wait_for_ready(timeout_s=1)
    t_restore_ready = time.perf_counter() - t0
    # First exec: deliver a trivial payload and wait for completion
    t_e0 = time.perf_counter()
    result = fc.exec_payload(b"print('hi')\n", timeout_s=2)
    t_first_exec = time.perf_counter() - t_e0 + t_restore_ready
    fc.shutdown()
    return {
        "t_restore_ready": t_restore_ready,
        "t_first_exec":    t_first_exec,
        "result_ok":       result == b"hi\n",
    }

def bench(n: int = 20):
    boot = make_snapshot()
    rows = []
    for i in range(n):
        rows.append(one_restore(seed_entropy=os.urandom(32)))
    report = {
        "profile": PROFILE,
        "n_restores": n,
        "t_boot_ready_s": boot["t_boot_ready"],
        "t_restore_ready_s_p50": pctile([r["t_restore_ready"] for r in rows], 50),
        "t_restore_ready_s_p95": pctile([r["t_restore_ready"] for r in rows], 95),
        "t_first_exec_s_p50":    pctile([r["t_first_exec"]    for r in rows], 50),
        "t_first_exec_s_p95":    pctile([r["t_first_exec"]    for r in rows], 95),
    }
    pathlib.Path("reports/report.json").write_text(json.dumps(report, indent=2))
    return report

def pctile(xs, p):
    xs = sorted(xs); k = max(0, min(len(xs)-1, int(round((p/100)*(len(xs)-1)))))
    return xs[k]

if __name__ == "__main__":
    print(json.dumps(bench(), indent=2))
```

### 2.7 Snapshot content and format (what's actually on disk)

For a Firecracker Full snapshot the on-disk artifacts are:

- `memory.bin` — a dense dump of the guest's memory at pause time.
- `state.yaml` (or JSON, depending on version) — the VMM state: vCPU registers, device state, vsock state, clock, etc.
- `rootfs.ro.ext4` — the read-only rootfs the snapshot references. The restore must point at the *same* rootfs that was booted (hash-checked).

Operationally:

- Snapshots are content-addressed (`sha256:...`) so a given profile has a stable id.
- Snapshots are stored on the host's local SSD tier for latency; a signed manifest with the pair's hashes is stored centrally so hosts can verify integrity before loading.
- The scheduler keeps a **pool** of restored-but-idle microVMs (configurable per profile); when it drops below the floor, a background restorer refills it.

### 2.8 Isolation tests (the part that keeps snapshots honest)

```python
# controller/isolation_tests.py
def test_prng_differs_across_restores():
    """Two restores must produce different /dev/urandom byte streams."""
    r1 = one_restore(seed_entropy=b"seed-1" + os.urandom(26))
    r2 = one_restore(seed_entropy=b"seed-2" + os.urandom(26))
    u1 = r1["ping_urandom"]; u2 = r2["ping_urandom"]
    assert u1 != u2, "PRNG state leaked across restores"

def test_filesystem_overlay_is_fresh():
    """A file written in restore A must not be visible in restore B."""
    fc_a = restore_fresh(); fc_a.exec("echo HELLO > /tmp/x")
    fc_a.shutdown()
    fc_b = restore_fresh()
    assert fc_b.exec("test -f /tmp/x && echo LEAK || echo OK") == b"OK\n"

def test_network_identity_is_fresh():
    """MAC and IP assigned by the host side must differ across restores."""
    ids_a = restore_fresh().get_net_identity()
    ids_b = restore_fresh().get_net_identity()
    assert ids_a.mac != ids_b.mac and ids_a.ip != ids_b.ip
```

These three tests are the non-negotiable isolation floor. A prototype that passes performance targets but fails any of them is worse than no prototype at all because it hides the hazard.

### 2.9 What the report looks like

```json
{
  "profile": "py-base",
  "n_restores": 20,
  "runtime": "firecracker",
  "host": "<redacted>",
  "kernel": "vmlinux-<redacted>",
  "rootfs_digest": "sha256:<redacted>",
  "t_boot_ready_s": "<measured>",
  "t_restore_ready_s_p50": "<measured>",
  "t_restore_ready_s_p95": "<measured>",
  "t_first_exec_s_p50": "<measured>",
  "t_first_exec_s_p95": "<measured>",
  "isolation_tests": {
    "prng_differs": "pass",
    "filesystem_fresh": "pass",
    "net_identity_fresh": "pass"
  }
}
```

The report intentionally does not hard-code expected latencies. The exercise is about producing *measured* numbers on the learner's host and describing their shape — not about hitting a canned target. Learners should still comment on whether `t_restore_ready` is meaningfully smaller than `t_boot_ready` (the whole point); a prototype where they are the same is broken.

### 2.10 Production notes the prototype calls out

The prototype is a prototype; the README explicitly lists what a production system must add on top:

- **Snapshot signing and content-addressed distribution.** Hosts verify the (memory, state, rootfs) triple's signature before load; refuse unsigned or mismatched.
- **Snapshot age policy.** Pin a max age (e.g., 24 h); after that, a new cold boot is required so any time-sensitive guest state (CRLs, expired tokens the guest might cache if it's not stateless, etc.) is refreshed.
- **Snapshot vs. image update race.** If the base image changes, snapshots become stale; the orchestrator must invalidate snapshots when the base image hash changes.
- **Memory backend choice.** `File` backend is simplest but reads from disk on restore; `Uffd` (userfaultfd) allows post-restore lazy loading, which trades a smaller `t_restore_ready` for ongoing minor overhead. Pick per-profile, and consult Firecracker's current snapshot-restore documentation for the latest memory-backend guidance before standardizing a choice.
- **Ties with exercise 02 and 03.** Restore must apply the signed seccomp bundle and the cgroup limits before `exec_payload` runs; the sandbox is not "ready" until policy is applied.
- **Tie with the registry.** The snapshot's base image carries a `trust_tier` from the registry; a tenant's sandbox can only restore from snapshots at or below that tenant's permitted tier.

### 2.11 How this changes if we were doing gVisor instead

gVisor does not have a VM snapshot in the Firecracker sense; it has **checkpoint/restore** (CRIU-like) functionality that saves and restores the sentry process state. The analogous prototype on gVisor would:

- Reach a ready state in a `runsc`-launched container.
- `runsc checkpoint` to a directory.
- `runsc restore` into a new container with a fresh network namespace.
- Apply the same isolation tests (PRNG, FS overlay, network).

The latency numbers and the operational caveats differ. The exercise focuses on Firecracker because its snapshot/restore flow is a documented first-class feature; gVisor's checkpoint/restore is a reasonable follow-up once the Firecracker-side prototype is working — consult the current gVisor documentation for its production-readiness status and the recommended operational pattern before adopting.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Runtime | Firecracker | gVisor | Snapshot/restore is a documented first-class feature; the exercise is a cleaner demo on Firecracker. |
| Ready-marker channel | vsock | TCP / serial | Vsock is independent of the guest network stack, survives restore cleanly, and is the project's recommended channel for host↔guest control. |
| Snapshot type | Full | Diff | Simpler to reason about; the prototype's point is the restore path, not storage savings. |
| PRNG strategy | Host re-seeds via vsock, before any user code | "Guest will re-seed itself eventually" | The hazard is cross-tenant entropy collisions; relying on best-effort guest behavior leaves the leak. |
| Measurement | `t_first_exec` is the SLO target | `t_restore_ready` | Only `t_first_exec` is user-visible; the others are diagnostics. |
| Snapshot storage | Content-addressed, signed | "Latest" blobs | Supply-chain path demands integrity verification on every load. |
| Pool management | Scheduler refills a floor | On-demand only | On-demand loses the compound benefit of snapshots + pools; a floor gives a predictable p95. |
| Isolation tests | PRNG + FS + network as required | Performance tests only | Performance without isolation is a security regression dressed as a latency win. |

---

## 4. Validation steps

A learner's deliverable passes review when:

1. **Prototype runs end to end.** `python cold_start_prototype.py` boots a microVM, takes a snapshot, restores N times, and writes a report. No manual steps inside the sequence.
2. **Terminology is correct.** `t_boot_ready`, `t_restore_ready`, `t_first_exec` are all measured and distinguished; the report never conflates them.
3. **Snapshot is faster than cold boot.** `t_restore_ready_s_p50 < t_boot_ready_s` on the learner's host by a meaningful margin (the exact factor is host-dependent; the report should name what was measured). A prototype where they are equal is broken.
4. **PRNG re-seed is proven.** `test_prng_differs_across_restores` passes with two different seeds; replacing the host-side re-seed with a no-op flips the test to fail (the learner demonstrates this intentionally).
5. **Filesystem is fresh.** A file written in restore A does not appear in restore B.
6. **Network identity is fresh.** MAC and IP differ across restores.
7. **Snapshot artifacts are content-addressed.** Report includes a sha256 of the memory + state pair; rebuilding the snapshot reproduces the same tuple only if the inputs are identical.
8. **Production gaps are listed.** README's "not-yet-production" section names at least snapshot signing, age policy, memory backend trade-offs, and policy-apply-before-exec.
9. **Prototype never leaves a running VMM on failure.** Every path cleans up VMM sockets and PIDs; a crashed harness run does not leave zombie `firecracker` processes.
10. **Standards mapping.** README names NIST AI RMF MEASURE (cold-start latency as a measurable platform property) and MAP (snapshot hazards — entropy and FS reuse — as named risks).

### 4.1 Minimal acceptance script

```bash
# make sure KVM and vsock are available on this host
ls /dev/kvm /dev/vhost-vsock
python -V                       # 3.11+
python cold_start_prototype.py  # runs bench(), writes reports/report.json
python isolation_tests.py       # exits non-zero on any failure
jq '.isolation_tests, .t_boot_ready_s, .t_restore_ready_s_p50, .t_first_exec_s_p95' reports/report.json
```

---

## 5. Rubric (grading)

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Runs end-to-end | Doesn't run | Runs with manual steps | One-command runs; report lands automatically |
| Phase terminology | One number | Two phases | Three distinct phases, each measured |
| Snapshot vs. boot comparison | Not reported | Reported without justification | Reported with a clear statement of the measured factor and why it is meaningful |
| PRNG re-seed | Not addressed | Re-seeded but not proven | Re-seeded, proven by a test, and the failure mode (no re-seed → cross-restore collisions) is demonstrated |
| FS isolation | Not tested | Tested informally | Automated test, clear pass/fail in report |
| Network isolation | Not tested | MAC-only | MAC + IP + show that host-side firewall rules re-apply |
| Snapshot integrity | Local files only | Sha256 recorded | Signed manifest; harness refuses to load on mismatch |
| Pool integration | Not mentioned | Mentioned | Harness demonstrates a pool floor with a background refiller |
| Production gaps | Not named | Partial | All of signing, age, memory backend, policy-apply, tenant-tier binding named in README |
| Cleanup on failure | Zombies on crash | Mostly clean | Trap/finally everywhere; a kill-9 of the harness leaves nothing running |
| Standards mapping | None | Name-drops | RMF MEASURE + MAP cited to specific hazards and controls |

Pass = 14/22 with no zero on PRNG re-seed, FS isolation, or runs end-to-end.

---

## 6. Common mistakes

- **Reporting only `t_restore_ready`.** It's the shiny number but not the user-visible one. `t_first_exec` is the SLO target.
- **No PRNG re-seed.** The single most dangerous snapshot mistake. Every restore shares the entropy pool of the snapshot moment; TLS nonces, UUIDs, cryptographic keys generated inside the guest after restore can collide. The Firecracker docs call this out explicitly.
- **Leaving the rootfs read/write.** A writable rootfs lets one restore leak files into the next. Rootfs is read-only; writable state is tmpfs that is fresh per restore.
- **Shared MAC / IP across restores.** The host-side tap device must get a fresh MAC and the host firewall must re-apply policy on the new tap. If not, two restored sandboxes accidentally sharing network identity is observable from the host firewall logs as "two flows with the same 5-tuple from different tenants."
- **No signature on the snapshot.** A snapshot is an executable artifact; shipping it unsigned is handing an attacker a privileged on-host payload. Signed content-addressed storage is the floor.
- **Not timestamping before the user-level exec starts.** If `t_first_exec` is measured from "guest ready" rather than "I asked for a sandbox," the number is useful internally but not comparable to user-facing SLOs.
- **Letting snapshot age drift.** Stale snapshots carry stale CRLs, stale ACL caches, and stale keys (if any are in the guest). Pin a max age and recycle.
- **Measuring on a cold host.** First-run numbers reflect page-cache misses on the memory file; the prototype should discard the first K runs or document them separately.
- **Treating gVisor and Firecracker snapshots as equivalent.** They are not; gVisor's is a sentry-process checkpoint, Firecracker's is a microVM memory dump. Different hazards, different operational patterns.
- **Skipping the admission-time policy apply.** The sandbox is not "ready" until seccomp (exercise 02) and cgroups (exercise 03) are applied. A fast `t_restore_ready` that skips these is a security regression, not a performance win.
- **Pretending the prototype is production.** The README must name what's missing. Readers who see a single-script bench will cargo-cult it into production otherwise.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- Firecracker project (official site, snapshot/restore and vsock documentation) — https://firecracker-microvm.github.io/
- gVisor project (official site, checkpoint/restore documentation) — https://gvisor.dev/
