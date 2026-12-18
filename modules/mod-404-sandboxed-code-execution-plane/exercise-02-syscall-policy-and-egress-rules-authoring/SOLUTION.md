# Exercise 02 — Syscall Policy and Egress Rules Authoring (Solution)

> Module: `mod-404-sandboxed-code-execution-plane`
> Type: implementation exercise (authoring artifacts + validation steps + rubric)

---

## 1. Solution overview

Picking a sandbox technology (exercise 01) does not make the platform safe. The sandbox is the *outer* perimeter; the day-to-day blast radius is controlled by **what the guest is allowed to ask the host for** (syscall policy) and **what the guest is allowed to reach outside itself** (egress policy).

This exercise delivers two artifacts:

1. A **seccomp-bpf allowlist** applied to the sandbox process (host-side), expressed in the standard OCI/Docker-style seccomp JSON so it is portable across the two runtimes mod-404 supports.
2. An **egress policy** with three layers — a `NetworkPolicy`-style allowlist on the pod/network level, a DNS pinning rule, and an **authorizing egress proxy** that is the only path to the internet for the sandbox.

Both artifacts default to **deny** and open narrow holes only for named platform dependencies. Both artifacts are versioned alongside the sandbox image and signed; the sandbox runtime refuses to start a sandbox whose policy signature does not match the image's declared policy digest.

Threat anchor: this is the control that matters most for OWASP ML Top 10's output-handling / insecure plugin design items, and for MITRE ATLAS tactics `AML.TA0010 Exfiltration` and `AML.TA0003 Initial Access` via arbitrary egress. NIST AI RMF MANAGE expects measurable risk controls on tool use — these two artifacts are those controls for the execution plane.

---

## 2. Worked implementation

### 2.1 Design rules the artifacts enforce

- **Default-deny on both axes.** Any syscall not on the list is denied with `EPERM`; any destination not on the list is a connection refused. "Nothing works until the platform lets it work."
- **Narrow holes, not categories.** The list names the specific syscalls Python needs, not "the file category." The egress list names the specific hostnames the sandbox needs, not `0.0.0.0/0`.
- **Deny with a loud signal, not silent.** Denied syscalls produce an audit record (via auditd / eBPF kprobe on the denial path); denied egress is logged at the proxy with the sandbox id.
- **No tokens inside.** The sandbox gets no cloud-metadata access, no node service-account token, no mounted kube API credentials. If it needs an outbound call to a platform service, it talks to the egress proxy, which mints a scoped token on its behalf.
- **Per-tier severity.** T0 / T1 / T2 / T3 (registry tiers from mod-403) map to different allowlists. T3 is strictest.
- **Policy is content-addressed.** The sandbox image references a `policy_digest: sha256:...`; the host runtime loads and verifies that exact policy bundle at start.

### 2.2 Seccomp allowlist (reference, T1-reviewed tier, Python workload)

This is an OCI seccomp profile. It errors on any syscall not in the allowlist and uses `SCMP_ACT_ERRNO` (returns `EPERM`) rather than `SCMP_ACT_KILL_PROCESS` so the audit record contains the syscall and arguments for observability.

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "defaultErrnoRet": 1,
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_AARCH64"],
  "syscalls": [
    {
      "names": [
        "accept4", "arch_prctl", "brk", "capget", "chdir", "chmod", "chown",
        "clock_gettime", "clock_getres", "clock_nanosleep", "clone3",
        "close", "close_range", "connect", "dup", "dup2", "dup3", "epoll_create1",
        "epoll_ctl", "epoll_pwait", "epoll_wait", "eventfd2", "execve", "exit",
        "exit_group", "faccessat2", "fadvise64", "fchdir", "fchmod", "fchmodat",
        "fchown", "fchownat", "fcntl", "fdatasync", "fstat", "fstatfs",
        "fsync", "futex", "getcwd", "getdents64", "getegid", "geteuid",
        "getgid", "getgroups", "getpgid", "getpid", "getppid", "getpriority",
        "getrandom", "getresgid", "getresuid", "getrlimit", "getrusage",
        "getsid", "getsockname", "getsockopt", "gettid", "gettimeofday",
        "getuid", "ioctl", "kill", "listen", "lseek", "madvise", "membarrier",
        "mkdirat", "mmap", "mprotect", "mremap", "munmap", "nanosleep",
        "newfstatat", "openat", "openat2", "pipe2", "poll", "ppoll", "prctl",
        "pread64", "preadv2", "prlimit64", "pselect6", "pwrite64", "pwritev2",
        "read", "readlinkat", "readv", "recvfrom", "recvmsg", "renameat2",
        "restart_syscall", "rseq", "rt_sigaction", "rt_sigprocmask",
        "rt_sigreturn", "rt_sigsuspend", "rt_sigtimedwait", "sched_getaffinity",
        "sched_yield", "sendfile", "sendmmsg", "sendmsg", "sendto",
        "set_robust_list", "set_tid_address", "setgid", "setgroups",
        "setpgid", "setpriority", "setsid", "setsockopt", "setuid",
        "shutdown", "sigaltstack", "socketpair", "splice",
        "statfs", "statx", "sysinfo", "tgkill", "timer_create",
        "timer_delete", "timer_settime", "timerfd_create", "timerfd_settime",
        "times", "uname", "unlinkat", "utimensat", "wait4", "waitid",
        "write", "writev"
      ],
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["socket"],
      "action": "SCMP_ACT_ALLOW",
      "args": [{ "index": 0, "value": 1, "op": "SCMP_CMP_EQ" }],
      "comment": "AF_UNIX"
    },
    {
      "names": ["socket"],
      "action": "SCMP_ACT_ALLOW",
      "args": [{ "index": 0, "value": 2, "op": "SCMP_CMP_EQ" }],
      "comment": "AF_INET"
    },
    {
      "names": ["socket"],
      "action": "SCMP_ACT_ALLOW",
      "args": [{ "index": 0, "value": 10, "op": "SCMP_CMP_EQ" }],
      "comment": "AF_INET6 — AF_PACKET, AF_NETLINK, AF_BLUETOOTH and all other families fall through to defaultAction (EPERM)"
    },
    {
      "names": ["clone"],
      "action": "SCMP_ACT_ALLOW",
      "args": [
        { "index": 0, "value": 2114060288, "op": "SCMP_CMP_MASKED_EQ", "valueTwo": 0 }
      ],
      "comment": "Disallow CLONE_NEWUSER and other namespace-creation flags"
    },
    {
      "names": ["personality"],
      "action": "SCMP_ACT_ALLOW",
      "args": [{ "index": 0, "value": 0, "op": "SCMP_CMP_EQ" }]
    }
  ]
}
```

#### Explicitly denied, high-severity (not on the allowlist)

These syscalls are each denied *and* each denial is a pager-grade alert the first time the platform sees it from a given tenant:

| Syscall | Why it's denied |
|---|---|
| `ptrace` | Enables in-sandbox debugging and escape prototyping; attacker tool of choice |
| `kexec_load`, `kexec_file_load` | Load a new kernel image |
| `init_module`, `finit_module`, `delete_module` | Load/unload kernel modules |
| `bpf` | Load eBPF programs — straight path to privilege escalation if misconfigured |
| `perf_event_open` | Side-channel measurement surface |
| `keyctl`, `add_key`, `request_key` | Kernel keyring manipulation |
| `userfaultfd` | Historically used in exploit chains |
| `pivot_root`, `chroot` | Filesystem-view confusion; only the runtime does this |
| `swapon`, `swapoff`, `mount`, `umount2` | Filesystem administration |
| `reboot` | Obvious |
| `clone` with `CLONE_NEWUSER` | User namespace creation enables a class of escape primitives |
| `unshare` (unless for mount ns inside the pre-created namespace) | Same reason |
| `io_uring_setup`, `io_uring_enter`, `io_uring_register` | Powerful new submission interface; historical and ongoing CVEs. Default-deny for untrusted tiers; allow per-workload only with a compensating review and recent kernel advisories checked |
| `name_to_handle_at`, `open_by_handle_at` | Filesystem handle resurrection; namespace escape primitive |
| `setns` | Namespace crossing |
| `move_mount`, `open_tree`, `fsconfig`, `fsopen`, `fsmount`, `fspick` | New mount API; broad filesystem admin surface |

#### Per-tier variants

- **T0 (platform-operated)**: this profile, plus `bpf` / `perf_event_open` *only if* a platform-signed caller requires them (telemetry).
- **T1 (reviewed)**: this profile as written.
- **T2 (experimental, dev-only)**: this profile minus `ptrace`-adjacent paths (debug workloads are explicitly not run under T2).
- **T3 (untrusted sandbox)**: this profile, minus network syscalls entirely. T3 is "compute only"; network must be requested per-call through the egress proxy mediated by the agent runtime, not by the guest socket API.

#### Interaction with the sandbox runtime

- **gVisor** evaluates the profile itself for the sentry; the host seccomp profile applies on top, to the `runsc` process. Both layers.
- **Firecracker** runs the VMM under a jailer with a seccomp profile; this is a host-side profile applied to the VMM process (not the guest). The guest kernel cannot "see" the host seccomp, which is the point.

### 2.3 Egress policy — three layers

#### Layer A — Network-level default deny (Kubernetes NetworkPolicy)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sandbox-default-deny
  namespace: agent-sandboxes
spec:
  podSelector:
    matchLabels: { platform.aicg.io/workload: sandbox }
  policyTypes: [Ingress, Egress]
  ingress: []
  egress:
    - to:
        - namespaceSelector:
            matchLabels: { platform.aicg.io/role: egress-proxy }
          podSelector:
            matchLabels: { platform.aicg.io/role: egress-proxy }
      ports:
        - { protocol: TCP, port: 8443 }
    - to:
        - podSelector:
            matchLabels: { platform.aicg.io/role: coredns }
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
```

Nothing else. No node IP, no cloud metadata, no other sandbox, no other namespace.

#### Layer B — Blocked destinations, belt-and-suspenders

A `DROP` list on the host-side firewall covers the destinations the agent must never reach even if a misconfiguration opens a route:

```
# cloud instance metadata endpoint
169.254.169.254/32           DROP
fd00:ec2::254/128            DROP

# link-local
169.254.0.0/16               DROP
fe80::/10                    DROP

# private multicast / broadcast
224.0.0.0/4                  DROP
255.255.255.255/32           DROP

# node-local kube-api + kubelet
10.0.0.0/8  tcp dpt 10250    DROP   # kubelet
10.0.0.0/8  tcp dpt 10255    DROP
<kube-apiserver vip>         DROP   # explicit
```

These rules live on every host that runs sandbox pods and are reconciled by a DaemonSet with a signed policy bundle.

#### Layer C — Authorizing egress proxy (the only internet path)

The proxy is the single policy point for anything the sandbox is allowed to reach outside the cluster. It is an HTTP CONNECT and HTTPS forward proxy that:

1. **Authenticates the sandbox.** Each sandbox pod gets a short-lived bearer token (sandbox identity ≠ user identity). The proxy validates the token's audience and the sandbox's `trust_tier`.
2. **Authorizes the destination.** Hostname-based allowlist, keyed by `(trust_tier, tool_id)`. No CIDRs for external destinations — hostnames only, pinned to SANs.
3. **Signs outbound on behalf of the sandbox.** If the destination is a platform service, the proxy performs a token exchange (mod-403 exercise 02) using the sandbox identity + the agent's user identity, and attaches the resulting scoped token. The sandbox never sees the exchanged token.
4. **Enforces size and rate limits.** Default per-sandbox budget for bytes-out/minute and requests/minute; exceeding the budget quarantines the sandbox (mod-404 exercise 03 integration).
5. **Logs every attempt.** Allowed and denied, with sandbox id, tool id, destination SNI, bytes, status, latency.

Allowlist shape:

```yaml
# egress-allowlist.yaml
version: 1
digest: sha256:aa11...                     # signed and verified at proxy load
profiles:
  - tier: T0-core
    allow:
      - host: "artifacts.platform.example"  ; sni_pinned: true
      - host: "metrics.platform.example"    ; sni_pinned: true
      - host: "*.platform.example"          ; sni_pinned: true; note: "wildcard scoped to platform zone"
  - tier: T1-reviewed
    allow:
      - host: "artifacts.platform.example"   ; sni_pinned: true
      - host: "pypi-mirror.platform.example" ; sni_pinned: true
      - host: "npm-mirror.platform.example"  ; sni_pinned: true
    bound:
      bytes_out_per_minute: 25_000_000
      requests_per_minute: 1500
  - tier: T2-experimental
    allow:
      - host: "artifacts.platform.example"   ; sni_pinned: true
      - host: "pypi-mirror.platform.example" ; sni_pinned: true
    bound:
      bytes_out_per_minute: 5_000_000
      requests_per_minute: 300
  - tier: T3-untrusted-sandbox
    allow: []                                 # no direct egress
    bound:
      bytes_out_per_minute: 0
      requests_per_minute: 0
    note: "T3 must call the agent runtime for any outbound action; the runtime re-mints identity and routes through T1 proxy if authorized."
```

#### DNS pinning

- The sandbox resolver points **only** at an in-cluster CoreDNS that answers only the names in the egress allowlist. Any other query returns `NXDOMAIN`.
- The proxy pins SNI to a certificate SAN on connect. This means a DNS poisoning of the mirror name does not let an attacker route to a malicious host — the TLS handshake fails.
- DoH / DoT inside the sandbox is blocked at Layer B (egress to anything-other-than-the-in-cluster-DNS is dropped).

### 2.4 Policy bundle layout and signing

```
policy-bundles/
  sandbox-v12/
    manifest.yaml                 # lists the files + their sha256s
    seccomp-t0.json
    seccomp-t1.json
    seccomp-t2.json
    seccomp-t3.json
    egress-allowlist.yaml
    netpol.yaml
    host-firewall.rules
    coredns-snippet.yaml
    SHA256SUMS
    SHA256SUMS.sig                 # cosign signature over SHA256SUMS
```

The sandbox image carries the policy bundle digest as an OCI label (`platform.aicg.io/policy_digest`). The runtime loads the bundle, verifies the cosign signature, verifies that every file's sha256 matches `SHA256SUMS`, and refuses to start the sandbox if any check fails. There is **no field in the pod spec that lets the user disable seccomp or the NetworkPolicy** — attempts are rejected by an admission webhook.

### 2.5 Observability contract

- Every seccomp denial is emitted as an audit event with `{sandbox_id, tenant_id, syscall, args_partial, pid, ts}` — "args_partial" because full args can contain PII.
- Every egress denial is emitted as `{sandbox_id, tenant_id, destination_sni, reason, ts}`.
- Both streams feed mod-408's agent-observability pipeline; the SRE dashboard (mod-410) surfaces top denied syscalls and top denied destinations per tenant.
- First-ever-seen denial for a (tenant, syscall) or (tenant, destination) tuple is a Slack notification to the tenant's team (so misconfigurations surface fast) and a page only if the syscall is in the "high-severity denied" set above.

### 2.6 How this integrates with the runtimes (exercise 01)

- **gVisor** reads the seccomp profile as a regular OCI runtime option; `runsc` also carries its own syscall-filter (sentry), which stays enabled. Two layers of filtering.
- **Firecracker** applies its jailer seccomp to the VMM process. The guest kernel inside the microVM is *not* filtered by the host seccomp (by design), so this exercise's seccomp artifact restricts the VMM's host attack surface. The *inside-the-microVM* allowlist is the guest init/launcher's responsibility, and uses the same JSON.

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Seccomp default | Allowlist with `SCMP_ACT_ERRNO` | Denylist or `SCMP_ACT_KILL_PROCESS` | Allowlist is fail-closed; errno lets audits capture the syscall + args. Killing on denial hides diagnostic signal. |
| Egress default | Default-deny, hostname allowlist via proxy | CIDR allowlist + direct egress | CIDRs let attackers host malicious content on shared IPs (CDNs); hostname+SNI binds policy to the destination identity. |
| DNS strategy | Only in-cluster resolver + pinned names | Public DNS or DoH | Public DNS is a side channel; DoH inside the sandbox is a tunnel. |
| IMDS | Dropped at Layer B | "We'll drop it later" | IMDS reachable = node-level identity leak; non-negotiable. |
| Policy distribution | Content-addressed, signed bundle | "Ship as config in each pod" | Content-addressing lets the gateway refuse to start a sandbox with a wrong policy digest. |
| Audit on denial | Full stream + first-seen Slack | Log only | Observability is the only way to find a misconfigured workload before it becomes a ticket. |
| Tier split | Per-tier profiles | One profile for all | T0 needs eBPF; T3 needs no network; one profile cannot express both. |
| Proxy identity | Short-lived sandbox token + token exchange for platform calls | Pass-through user token | Sandbox != user; passing user tokens into untrusted code is the exact anti-pattern token exchange exists to prevent. |

---

## 4. Validation steps

A learner's deliverables pass review when:

1. **Default-deny is proven.** Starting the reference sandbox with the delivered seccomp profile and running `strace` on a syscall not on the list returns `EPERM`; running `curl https://example.com` from inside the sandbox fails.
2. **High-severity denied syscalls are specifically listed.** The learner can explain why `ptrace`, `bpf`, `kexec*`, `init_module`, `userfaultfd`, `perf_event_open`, `CLONE_NEWUSER`, and `open_by_handle_at` are on the "never" list.
3. **IMDS is unreachable.** `curl http://169.254.169.254/latest/meta-data/` from inside the sandbox fails with connect timeout (and the host-firewall DROP counter increments).
4. **DNS is pinned.** `dig attacker.example.com` returns `NXDOMAIN`; `dig pypi-mirror.platform.example` returns the mirror.
5. **Proxy mediation works.** `curl https://pypi-mirror.platform.example` succeeds via the proxy; `curl https://pypi.org` is refused by the proxy (destination not on allowlist), with a log record.
6. **SNI pinning blocks spoofing.** Pointing `/etc/hosts` at a malicious server for the mirror hostname still fails because the proxy enforces SNI against the destination's certificate SAN.
7. **Policy bundle is signed and digest-matched.** Breaking any single byte in the bundle fails the admission check; pod never starts.
8. **Per-tier profiles differ.** T3 policy produces an `EPERM` on `socket(AF_INET, ...)`, T1 does not.
9. **Audit events are emitted.** A denied syscall and a denied destination appear in the observability stream with the expected fields.
10. **Standards mapping.** The learner points at NIST AI RMF MANAGE ("implement controls"), MITRE ATLAS exfiltration tactic (as the thing egress policy mitigates), and OWASP ML Top 10 output-handling / supply-chain items.

### 2.7 Test harness (reference)

The suite below is a container-based functional test; it is runnable against the reference bundle and a local kind cluster.

```bash
# tests/01_seccomp.sh
set -eu
run_in_sandbox() { kubectl exec -n agent-sandboxes sandbox-canary -- sh -c "$1"; }

# must fail: ptrace.  When seccomp denies ptrace with EPERM, libc returns -1 and
# Python exits 0; we need the probe itself to differentiate.  Exit 0 only if
# the syscall was ALLOWED (rc != -1), so the shell `if` fires FAIL correctly.
if run_in_sandbox 'python - <<PY 2>/dev/null
import ctypes, sys
libc = ctypes.CDLL(None, use_errno=True)
rc = libc.ptrace(0, 0, 0, 0)
sys.exit(0 if rc != -1 else 1)
PY
'; then
  echo "FAIL: ptrace was allowed"; exit 1
fi

# must succeed: open a file and read it
run_in_sandbox 'python -c "print(open(\"/etc/hostname\").read())"'

# must fail: load eBPF.  Same return-code check as ptrace above.
if run_in_sandbox 'python - <<PY 2>/dev/null
import ctypes, sys
rc = ctypes.CDLL(None, use_errno=True).syscall(321, 0, 0, 0)
sys.exit(0 if rc != -1 else 1)
PY
'; then
  echo "FAIL: bpf syscall was allowed"; exit 1
fi
```

```bash
# tests/02_egress.sh
set -eu
# Unreachable: public internet direct
if run_in_sandbox 'curl -sS --max-time 3 https://example.com -o /dev/null'; then
  echo "FAIL: direct egress to example.com succeeded"; exit 1
fi

# Unreachable: IMDS
if run_in_sandbox 'curl -sS --max-time 3 http://169.254.169.254/latest/meta-data/ -o /dev/null'; then
  echo "FAIL: IMDS reachable"; exit 1
fi

# Reachable (via proxy): platform mirror
run_in_sandbox 'curl -sS --max-time 5 --cacert /etc/platform/ca.pem https://pypi-mirror.platform.example -o /dev/null'

# Not reachable (via proxy): public PyPI
if run_in_sandbox 'curl -sS --max-time 5 https://pypi.org -o /dev/null'; then
  echo "FAIL: public PyPI reachable via proxy"; exit 1
fi
```

```bash
# tests/03_policy_integrity.sh
set -eu
# Flip a byte in the bundle; pod should not schedule.
sed -i 's/SCMP_ACT_ERRNO/SCMP_ACT_ALLOW/' /tmp/bundle/seccomp-t1.json
if kubectl apply -f tests/sandbox-bad-bundle.yaml 2>&1 | grep -q "rejected"; then
  echo "OK: admission rejected tampered bundle"
else
  echo "FAIL: admission accepted tampered bundle"; exit 1
fi
```

The CI job runs all three and fails on any mismatch.

---

## 5. Rubric (grading)

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Default action | Denylist or implicit allow | Allowlist but with KILL action | Allowlist + ERRNO + audit emission |
| High-severity denied list | <5 of the key syscalls named | 5–9 named | All of ptrace, bpf, kexec*, init_module, perf_event_open, userfaultfd, CLONE_NEWUSER, open_by_handle_at, io_uring, setns |
| Per-tier profiles | Single profile | Two tiers | All four tiers (T0 → T3), with T3 having no network |
| Egress model | Direct egress with denylist | Proxy allowlist without SNI pin | Proxy + hostname allowlist + SNI pin + size/rate limit |
| IMDS handling | Not addressed | Blocked at proxy only | Blocked at proxy AND host-firewall AND NetworkPolicy |
| DNS pinning | Default resolver | In-cluster resolver | In-cluster resolver + closed allowlist + NXDOMAIN for everything else |
| Policy integrity | Config in pod spec | Config in a config map | Signed content-addressed bundle verified at start; admission enforces digest |
| Observability | None | Logs on denial | Logs + first-seen Slack + denied-top-N dashboard |
| Runtime integration | Only one runtime | Both with one layer | Both with layered enforcement (sentry+host for gVisor, jailer+guest for Firecracker) |
| Standards mapping | None | Name-drops a framework | Specific NIST RMF function + specific ATLAS tactic + OWASP ML item |
| Reproducible tests | None | Manual steps described | Executable suite that runs in CI |

Pass = 14/22 with no zero on default action, per-tier profiles, egress model, IMDS handling, or policy integrity.

---

## 6. Common mistakes

- **Allowing `ptrace` so Python debuggers work.** This is an escape primitive; debug workloads belong on a separate trust tier that explicitly carries the risk.
- **Keeping `bpf` on the allowlist "for perf tracing."** eBPF loaders have been part of every modern privilege-escalation chain. If tracing is needed, do it from the host side, not the sandbox.
- **`io_uring` left on by default.** It is powerful, under active development, and has a long CVE tail. Deny by default; add a per-workload exception with a compensating review.
- **Denylist instead of allowlist.** Every new Linux kernel adds syscalls (e.g., `fsopen`, `move_mount`, `close_range`, `openat2`). Denylist drifts open; allowlist drifts closed.
- **`SCMP_ACT_KILL_PROCESS` as the default action.** Kills destroy diagnostic signal. `ERRNO` lets the audit layer see what was attempted.
- **CIDR-based egress allowlist.** CDNs and cloud-hosted services share IPs with attacker content; CIDR allow = blanket pass for shared platforms. Hostname + SNI is the correct granularity.
- **"We'll block IMDS at the proxy."** The sandbox can reach IMDS on the link-local address without going through the proxy at all. IMDS block must be at the network layer (NetworkPolicy + host firewall), not the proxy.
- **Trusting the sandbox's `/etc/resolv.conf`.** If the sandbox can rewrite it, pinning fails. The resolver must be enforced at the network layer, not inside the sandbox.
- **Letting the sandbox carry a user token.** The sandbox is untrusted code; passing in a user's access token is a credential exfiltration waiting to happen. Token exchange at the egress proxy.
- **No test for first-seen denial.** Without the Slack-on-first-seen signal, misconfigured workloads fail silently and users file "my code doesn't work" tickets with no diagnostic breadcrumbs.
- **Policy not signed.** If the policy bundle is editable at pod-spec time, "policy" is a suggestion. Content-addressing + admission enforcement is the only way to make it enforceable.

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- Firecracker project (official site, jailer documentation) — https://firecracker-microvm.github.io/
- gVisor project (official site, platform and seccomp docs) — https://gvisor.dev/
