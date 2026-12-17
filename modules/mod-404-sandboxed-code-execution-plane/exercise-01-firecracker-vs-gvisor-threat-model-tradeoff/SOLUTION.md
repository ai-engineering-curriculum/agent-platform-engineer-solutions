# Exercise 01 — Firecracker vs. gVisor Threat-Model Trade-off (Solution)

> Module: `mod-404-sandboxed-code-execution-plane`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

Agents frequently run model-generated code — code the platform did not write, did not review, and cannot predict. Treating that code as hostile is the only safe default. The sandboxed code-execution plane is the piece of the platform that makes "run this" cheap *and* safe.

Two mature, open-source isolation technologies dominate this problem:

- **Firecracker** — a Rust-based KVM virtual machine monitor from AWS. Each sandbox is a **microVM** with a minimal device model; the guest runs its own kernel. The isolation boundary is a hardware hypervisor (KVM) plus VMM-enforced device emulation.
- **gVisor** — a user-space kernel from Google. Each sandbox is a process whose syscalls are intercepted by `runsc` and re-implemented in a user-space "sentry." The isolation boundary is syscall mediation plus a very narrow surface to the host kernel.

The deliverable for this exercise is a **structured threat-model comparison** that concludes with an explicit platform decision and the conditions under which that decision would flip. The deliverable is not "pick the better one" — it is "pick the one whose trade-offs match this workload's threat model, write down which attacks you are accepting and which you are not, and name the guardrails you still need either way."

Both technologies are strong; the wrong framing is "which is more secure." The right framing is:

> Which boundary type — a hypervisor (fewer, deeper lines to cross) or a syscall-interception monitor (many, shallower lines to cross, but a much smaller TCB than a full kernel) — fits the workload mix, the compatibility needs, and the operational maturity of this team?

---

## 2. Worked analysis and implementation

### 2.1 What the agent sandbox has to defend against

The threat model has to be written before any tool choice. For an agent code-execution plane, the realistic attacker is **the code the agent runs**, acting with the privileges that code has inside the sandbox. From there:

| Threat | What the attacker is trying to do | What makes this worse for agent workloads |
|---|---|---|
| **Sandbox escape to host** | Break out of the isolation boundary and execute on the host kernel | Multi-tenant hosts; one escape = all tenants on that host |
| **Cross-sandbox lateral movement** | From one sandbox, reach another tenant's sandbox | Agents frequently share hosts because cold-start pressure pushes density up |
| **Egress abuse** | Exfiltrate data, call out to attacker-controlled servers, pivot to internal services | Models can be prompted or jailbroken into writing egress code |
| **Resource exhaustion / noisy-neighbor** | Burn CPU, memory, fd, pid, disk I/O, network bw so other tenants starve | Cheap for an attacker; expensive to the platform |
| **Supply-chain / dependency abuse** | Reach a package registry, pull a malicious wheel, run it | Models often `pip install` on the fly |
| **Side channels** | Timing / cache / speculative execution attacks across tenants | Real in bare-metal multi-tenant settings; L1TF / MDS / Downfall class |
| **Metadata / identity theft** | Reach cloud instance metadata (IMDS), steal a node role token | Classic cloud lateral path |
| **Persistence** | Leave artifacts on shared volumes, poisoned caches, scheduled tasks | Breaks the "ephemeral execution" assumption |

Any sandbox decision has to name, per row, whether the technology makes the threat *very hard*, *hard with guardrails*, or *accepted and mitigated elsewhere*.

Threat-model framing should be anchored to the platform's governance program: NIST AI RMF's MAP function expects documented threats and context; MITRE ATLAS provides adversarial tactics specifically for AI systems; the OWASP ML Security Top 10 covers model-adjacent risks (e.g., output handling) that execution sandboxes partially mitigate.

### 2.2 Side-by-side comparison

The authoritative facts below come from each project's official documentation and code; numeric claims that would vary by host, kernel version, or workload are marked as "verify against current project docs" rather than invented.

| Dimension | Firecracker (microVM, KVM) | gVisor (user-space kernel, `runsc`) |
|---|---|---|
| **Isolation boundary** | Hardware hypervisor (KVM) + Rust VMM with a minimal device model (virtio-net, virtio-block, virtio-vsock, serial, keyboard, RTC) | Syscall interception in user space (sentry), with a very narrow host interface mediated by the `gofer` and platform (ptrace, KVM, or systrap depending on configuration) |
| **Guest kernel** | Real Linux kernel inside the guest; attacker gets a full kernel surface — but it's the *guest* kernel, not the host | No guest kernel; the sentry re-implements Linux syscalls |
| **TCB from an attacker's POV** | Guest kernel + VMM + hypervisor + host kernel | Sentry + host kernel (narrow surface only) |
| **Syscall compatibility** | Full Linux (the guest kernel runs whatever) | Subset of Linux syscalls; some are unimplemented or partially implemented, which can break specific workloads — verify current coverage against gVisor's compatibility docs |
| **Transport/device model** | virtio-net / virtio-block / virtio-vsock only; no USB, no sound, no GPU pass-through by default | Networked via a user-space netstack (Netstack) or via host networking; bind mounts via gofer |
| **Boot / cold-start** | Fast enough for serverless (AWS designed it for Lambda-scale start) — snapshot/restore makes this better; exact numbers depend on kernel, rootfs, and host | Fast — no VM boot; a container-like process start | Measure on target hardware rather than quoting third-party numbers |
| **Density / memory overhead** | Each microVM has its own guest kernel in memory; snapshot/restore and jailer tuning reduce this | No guest kernel, so lower per-sandbox memory overhead | Measure per-sandbox RSS on target hardware with representative rootfs |
| **GPU / accelerator support** | Not a first-class use case; GPU pass-through to microVMs is not the common pattern | Not supported in the general case; the sentry does not implement device ioctls GPU userspace needs | Treat accelerator workloads as a separate sandbox class (see mod-406) |
| **Networking model** | virtio-net to a tap device on the host; host-side firewalling, rate limiting, and NAT are the operator's job (jailer helps) | Netstack (user-space, Go) or host networking; default is Netstack, which is itself the egress enforcement point |
| **Observability** | Serial console, metrics via API, host-side tcpdump on the tap device, host tracing (eBPF) | Strace-like per-syscall visibility is native to the sentry; richer at the syscall layer, limited at the device layer |
| **Known vulnerability history** | KVM, Linux guest kernel, and VMM CVEs over time; Firecracker itself has a small Rust codebase but is not CVE-free | Sentry CVEs, mostly around syscall-reimplementation bugs; smaller history but a different shape | Subscribe to each project's security advisory feed; both publish advisories on their official sites |
| **Side-channel exposure** | Shares a host CPU with other tenants; relies on host-kernel mitigations (SMT off for untrusted, KPTI, etc.) | Same — all user-space-kernel designs ultimately sit on the host CPU |
| **Operational maturity for multi-tenant** | Proven at Lambda / Fargate scale by its authors | Proven at App Engine / Cloud Run scale by its authors |
| **Workload fit** | Works for anything a normal Linux VM can run, incl. custom kernels | Works for workloads whose syscall mix is covered; breaks surprising code (tight-syscall-coverage apps, some observability tooling) |
| **Ecosystem** | Direct API; OCI integration via community runtimes (e.g., firecracker-containerd); Kata Containers option | OCI runtime (`runsc`), drop-in with containerd/CRI |

### 2.3 The threat-model matrix

How each technology handles the workload's primary threats, with the guardrail each still requires:

| Threat | Firecracker | gVisor | Guardrails you still need either way |
|---|---|---|---|
| **Sandbox escape to host** | Attacker must cross guest kernel → VMM → hypervisor → host kernel. Deepest defense. | Attacker must find a sentry bug or an un-mediated host syscall. TCB is smaller, but boundary is one-layer. | Keep host kernel patched; seccomp-bpf on the host side; jailer / chroot for Firecracker; `--network=none` default for both until egress is explicit (see exercise 02). |
| **Cross-sandbox lateral movement** | Each microVM is a separate address space + kernel; no shared syscall state | Each sandbox is a separate sentry process; no shared kernel, but syscalls funnel through the host via sentry | For both: forbid shared writable volumes; fresh tmpfs rootfs; per-sandbox network namespace; no shared host paths beyond read-only overlays. |
| **Egress abuse** | Netting is virtio-net → tap → host; enforcement is at the host firewall | Netstack is in-process and can be policy-point without host iptables | Egress goes through an auth-aware proxy (exercise 02); no direct internet; IMDS blackholed; DNS pinned. |
| **Resource exhaustion** | Hypervisor + cgroups on the VMM process | cgroups on the runsc process (sentry + gofer) | Cover CPU, memory, pids, fd, disk I/O, network bw (exercise 03); OOM-kill behavior defined. |
| **Supply-chain abuse** | Guest can `pip install` whatever unless egress is blocked | Same | Egress allowlist includes only a platform-operated package mirror; manifests pinned. |
| **Side channels** | SMT-off and per-tenant pinning are host-level controls that work for both | Same | Dedicate hosts (or NUMA nodes) to a single trust tier when running restricted data. |
| **Metadata / identity theft** | virtio-net routes are the operator's call | Netstack is the operator's call | IMDS DROP rule in egress; no node service-account token in sandbox env. |
| **Persistence** | Rootfs is a per-execution file; discard after run | Rootfs overlay; discard after run | Ephemeral filesystem is mandatory; no bind mounts from stateful host paths. |

### 2.4 Decision framework

The decision rule we use:

1. **Default to gVisor** for *cooperative* workloads — Python / Node / Go snippets, data-plane tools, agent-written glue code — where the syscall mix is well-known and cold-start matters.
2. **Default to Firecracker** for *hostile or opaque* workloads — user-supplied binaries, build jobs, anything where the syscall profile is unknown or where a kernel bug in the guest must not reach the host — and for workloads that need a specific guest kernel or module.
3. **Dedicate hosts (not just sandboxes)** for `T3-untrusted-sandbox` and anything touching `restricted-pii` or `regulated` data (field names from mod-403 registry).
4. Never run untrusted code **anywhere** without the guardrails of exercises 02, 03, and 05 — syscall allowlist on the host side, quotas, egress proxy. Sandbox choice is not a substitute for defense in depth.

### 2.5 Worked choice for a representative platform

Consider a platform running two workload classes:

- **Class A — tool runners.** Short-lived Python functions written by the agent, no FFI, no custom kernels. Call volume is high; cold-start latency is user-visible.
- **Class B — build / research sandbox.** Agents install arbitrary packages and run arbitrary binaries including compilers and native tools. Runs are longer-lived.

**Choice:**

- Class A → **gVisor**. Reasons: syscall mix is well-covered (Python runtime, HTTP clients, JSON), lower memory overhead means higher density on each host, cold-start is already fast and gets further wins from `runsc` process start. We explicitly accept the risk that an un-mediated syscall path in the sentry is a weaker boundary than a hypervisor; we mitigate it with a host-side seccomp allowlist layered on top of gVisor, a dedicated node pool, and aggressive gVisor version tracking.
- Class B → **Firecracker**. Reasons: syscall mix is unbounded (compilers, native tools, custom binaries can hit syscalls gVisor may not cover); a kernel bug the agent code triggers lives in the *guest* kernel and must cross the VMM to reach the host; snapshot/restore (exercise 04) lets us absorb the extra cold-start cost. We accept the higher per-sandbox memory overhead and tune jailer + rate limiters to keep the blast radius bounded.

### 2.6 What this choice *doesn't* do (explicit)

- It does not stop egress. Egress policy is the job of exercise 02 and the authorizing egress proxy (mod-405).
- It does not stop resource abuse. That is cgroup quotas + eviction (exercise 03).
- It does not stop prompt-level social engineering. That is the safety plane (mod-411) and tool-level policy (mod-405).
- It does not prevent side-channel leakage. SMT, host kernel mitigations, and physical tenancy are the levers.

### 2.7 Signals that would flip the decision

Write these down so the team does not re-argue the tool choice every quarter:

- A documented gVisor-sentry CVE affecting a syscall path Class A relies on → consider shifting Class A to Firecracker-on-shared-host for the duration of the advisory.
- Snapshot cold-start for Firecracker drops into the sub-50ms range for Class A's rootfs → Firecracker becomes competitive on latency and density flips.
- A Class A workload starts needing a syscall gVisor does not cover (e.g., some io_uring patterns, certain `clone3` flags, etc.) → migrate that workload class, not just the sandbox config.
- Platform adds a GPU-executing workload class → neither default fits; GPU sandboxing is a separate design (likely bare-metal with host-side seccomp + egress + a shorter trust window).

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Framing | Workload-class → sandbox choice | One sandbox per platform | A single choice optimizes for one workload and loses on the other; two classes = two defaults. |
| Default for cooperative workloads | gVisor | Firecracker | Lower memory overhead and faster process start matter when cold-start is user-visible and syscalls are predictable. |
| Default for hostile / opaque workloads | Firecracker | gVisor | Hypervisor boundary + real guest kernel is the correct shape when the syscall mix is adversarial or unknown. |
| Multi-tenancy posture | Dedicated hosts for highest-risk tier, shared hosts for lower tiers | One shared pool for all tiers | Side-channel mitigations are host-level; mixing trust tiers on one host means the whole host inherits the lowest tier's posture. |
| Defense-in-depth | Both sandboxes layered under host seccomp, cgroup quotas, auth-aware egress | "Sandbox alone is sufficient" | Historical escapes of both technologies exist; monoculture defenses fail together. |
| Version policy | Track upstream closely; pin at stable; auto-roll on CVE | Freeze to reduce churn | Both projects actively patch security issues; freezing is the slowest path. |

---

## 4. Validation steps

A learner's deliverable passes review when:

1. **Threat model is written first.** The learner names the attacker (model-generated code), lists at minimum the eight threats in §2.1, and ties each to a NIST AI RMF function (GOVERN / MAP / MEASURE / MANAGE) and at least one MITRE ATLAS tactic where applicable (e.g., `AML.TA0003 Initial Access`, `AML.TA0010 Exfiltration`).
2. **Both technologies are described in their own terms.** Firecracker is described as a KVM VMM with a minimal device model; gVisor is described as a user-space kernel that intercepts syscalls. Neither is described as "just a container."
3. **TCB diagrams are drawn.** The learner shows the layers an attacker must cross for each — including the guest kernel for Firecracker and the sentry for gVisor — and marks which layers are *not* in the attacker's path.
4. **Comparison matrix covers all dimensions in §2.2.** Any missing dimension or inverted fact (e.g., "gVisor runs its own guest kernel") is a fail.
5. **Explicit decision is written, with an *and-when-it-flips* section.** A learner who writes "gVisor is better" without naming workload class, threat model, and the conditions under which it would flip, has not completed the exercise.
6. **Guardrails are named.** Learner names seccomp (exercise 02), cgroup quotas (exercise 03), egress proxy (mod-405), ephemeral filesystem, IMDS blackhole, SMT-off for restricted tenants.
7. **Unknown numbers are not invented.** Any cold-start, density, or vulnerability-count claim either cites the project's own docs or is marked as "needs verification."
8. **Standards mapping.** The decision is tied to NIST AI RMF MAP/MANAGE functions and uses ATLAS tactics to name the adversary intent; OWASP ML Top 10 relevance is called out at least for the output-handling / supply-chain items (model-written code that pulls packages).

---

## 5. Rubric (grading)

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Threat model written first | Only a tool comparison | Threats listed but not tied to attacker capabilities | Threats + attacker model + standards mapping |
| Tech description | Treats either as "just a container" | Correct but shallow | Correct boundary, TCB, and device model for each |
| TCB diagrams | None | One of the two | Both, with attacker path highlighted |
| Comparison coverage | <6 dimensions | 6–9 dimensions | All 12 dimensions in §2.2 |
| Workload-class framing | Picks one winner outright | Mentions workloads but doesn't split the decision | Explicit per-class defaults with reasons |
| Defense-in-depth | None | Names 1–2 guardrails | Names seccomp + cgroup + egress + ephemeral FS + IMDS |
| Flip conditions | None | Vague "we'd revisit" | Three or more concrete triggers tied to signals |
| Honesty on uncertainty | Invented metrics | Mix of cited and uncited | Cites projects' docs; marks unknowns as such |
| Standards mapping | None | Name-drops NIST or ATLAS | Specific RMF function + specific ATLAS tactic + one OWASP ML item |

Pass = 12/18 with no zero on threat model, workload-class framing, or defense-in-depth.

---

## 6. Common mistakes

- **"gVisor is just a container, Firecracker is a VM, VM is more secure."** This loses the entire design conversation. The interesting comparison is "small TCB, syscall-intercept boundary" vs. "larger TCB, hypervisor boundary" — not "container vs. VM."
- **Treating sandbox choice as the only defense.** Both technologies have had escapes. Egress policy, seccomp on the host, cgroup quotas, and ephemeral filesystems are mandatory regardless of which sandbox is chosen.
- **Ignoring syscall-compatibility for gVisor.** Picking gVisor for a workload that relies on uncommon syscalls (e.g., certain `io_uring` patterns, specific `clone3` flags, rare ioctls) causes production breakage, not just test failures.
- **Picking one sandbox for all workload classes.** The right answer is almost always "both, with per-class defaults."
- **Inventing cold-start numbers.** Numbers vary wildly by rootfs size, kernel, host CPU, and network stack. Use "needs verification" rather than making up a figure.
- **Forgetting side channels.** Both technologies sit on the host CPU. If tenants share a host, SMT-off / core-pinning / NUMA isolation are the levers, not the sandbox choice.
- **IMDS left reachable.** The cloud instance metadata endpoint (e.g., `169.254.169.254`) must be unreachable from inside the sandbox. If it isn't, the sandbox leaks a node-level identity.
- **No flip criteria.** "We chose X" without "we would revisit if Y" means the team will re-argue the decision whenever a new CVE drops.
- **Conflating isolation and policy.** The sandbox stops escape; it does not stop the agent from *being told* to do harmful things. That is tool and permission policy (mod-405) and the safety plane (mod-411).

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- Firecracker project (official site, docs, and design documents) — https://firecracker-microvm.github.io/
- gVisor project (official site, docs, and architecture guide) — https://gvisor.dev/
