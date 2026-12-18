# Exercise 03 — Resource Quota and Eviction Policy Design (Solution)

> Module: `mod-404-sandboxed-code-execution-plane`
> Type: design exercise (worked example + decision rationale + rubric)

---

## 1. Solution overview

Sandbox isolation (exercise 01) keeps one tenant's code from reading another's. Syscall and egress policy (exercise 02) keep one tenant's code from reaching things it shouldn't. Neither of those stops a tenant from **starving** everyone else.

An agent code-execution plane is unusually prone to resource abuse for three reasons:

1. **The caller is an LLM.** A model can write a loop that fills memory or forks until the pid table is full; prompt injection can turn a benign agent into a resource bomb.
2. **The workloads are heterogeneous.** A 5-second lookup sandbox and a 20-minute analysis sandbox share the same pool.
3. **Cold-start pressure pushes density.** The platform has strong incentives to pack many sandboxes per host, which widens the blast radius of any single misbehaving sandbox.

This exercise delivers the **resource quota and eviction design** — what each sandbox is allowed to use, how the platform measures it, what happens when it exceeds, and how the scheduler reclaims resources when the host is under pressure. The design is built on Linux cgroup v2 (the common denominator for both gVisor and Firecracker runtimes) and the Kubernetes scheduling primitives the platform already runs.

The design has five layers:

- **Admission** — a sandbox cannot start unless it has a declared resource profile.
- **Enforcement** — cgroup v2 limits on CPU, memory, pids, I/O, and host network bandwidth; per-sandbox file-descriptor and ephemeral disk quotas.
- **Signals** — telemetry for every pressure signal (CPU throttle, memory PSI, pid cap reached, IOPS saturation, rx/tx cap, OOM kill).
- **Eviction** — prioritized, deterministic, and preemption-aware; tenant fairness is a scheduler input, not an afterthought.
- **Feedback into admission** — chronic abusers get smaller default budgets; tenant-level quotas backstop the per-sandbox budgets.

Standards anchoring: NIST AI RMF MANAGE expects measurable, responsive controls; this exercise is the MEASURE + MANAGE loop for execution-plane resource risk. MITRE ATLAS does not have a dedicated "resource exhaustion" tactic, but denial-of-service is a well-known abuse of agent systems and must be in the threat model (also referenced by OWASP ML Top 10's resource-availability concerns in LLM applications).

---

## 2. Worked design and implementation

### 2.1 What we must quota, and why

| Resource | Unit | Why it matters | Default (T1-reviewed, 2-vCPU host class) |
|---|---|---|---|
| **CPU** | `cpu.max` (period / quota) + weight | Noisy neighbor on compute | 1.0 vCPU (quota 100000 / period 100000), weight 100 |
| **Memory** | `memory.max` + `memory.high` | OOM is the loudest failure mode | 512 MiB max, 448 MiB high (soft) |
| **Memory swap** | `memory.swap.max` | Swap is a side-channel and a resource fairness hole | 0 |
| **PIDs** | `pids.max` | Fork bombs; also the standard syscall-fuzz escape prototype | 256 |
| **File descriptors** | `nofile` rlimit at launch | fd exhaustion as a DoS primitive | 4096 |
| **Ephemeral disk (rootfs overlay)** | writable layer size + inode count | Fill disk; cross-sandbox impact when disk is shared | 1 GiB, 16k inodes |
| **Disk I/O** | `io.max` IOPS + bytes/sec per block device | Saturate the host's disk and starve other tenants | 500 IOPS / 10 MB/s per device |
| **Host network bandwidth** | egress + ingress (via tc + policy at proxy) | Exfiltration + cost + fairness | 25 MB/min egress through proxy; 10 Mbps shaped on the tap/veth |
| **Wall-clock** | Deadline from the runtime | Runaway sandboxes | 15 min default; renewable up to tenant cap |
| **GPU time / VRAM** | Scheduler-level; not in scope here | GPU exhaustion and cost fairness | Not in scope for this exercise; referenced by mod-406 |

Every quota has a **tier default**, a **tenant override** range, and a **per-call override** range. The runtime refuses to start a sandbox requesting outside the tenant's permitted range.

### 2.2 cgroup v2 reference (per sandbox)

```
/sys/fs/cgroup/agent-sandboxes/<tenant>/<sandbox-id>/
  cpu.max                100000 100000      # 1.0 vCPU of a 100ms period
  cpu.weight             100                 # fairness weight (default 100)
  memory.max             536870912           # 512 MiB
  memory.high            469762048           # 448 MiB (soft)
  memory.swap.max        0
  memory.oom.group       1                   # kill the whole sandbox on OOM, not one PID
  pids.max               256
  io.max                 "254:0 riops=500 wiops=500 rbps=10485760 wbps=10485760"
  cpu.pressure           (read-only; produces PSI)
  memory.pressure        (read-only)
  io.pressure            (read-only)
```

Why these specific choices:

- **`cpu.max` quota + `cpu.weight`.** The hard quota prevents starvation; the weight gives fair scheduling when hosts are under pressure. CPU weight alone is insufficient under adversarial load.
- **`memory.high` below `memory.max`.** Workloads that approach `memory.high` are reclaim-throttled, which emits a loud PSI signal *before* the OOM path triggers. That early signal is the thing the eviction policy acts on.
- **`memory.swap.max = 0`.** Swap is a cross-tenant side channel and a fairness hole (one tenant's swap slows everyone's disk). Both the gVisor and Firecracker production-host guides advise disabling swap for untrusted multi-tenant workloads; follow those guides and their current updates.
- **`memory.oom.group = 1`.** Avoids half-dead sandboxes that limp forward with a dead subprocess; the sandbox is unitary.
- **`pids.max = 256`.** Any realistic Python / Node workload is well under this. A sandbox that needs more declares it; the budget review surfaces it.
- **`io.max` per block device.** IOPS and bytes/sec both, because one saturates spindles (or NVMe queue depth), the other saturates host-level bandwidth. Set per-device, not global, because the host's root device must not be hammered by a sandbox writing to its rootfs overlay.
- **PSI metrics scraped at 1 s.** PSI (Pressure Stall Information) is the primary input to eviction; CPU / memory / IO pressure beyond thresholds are what eviction reacts to.

### 2.3 Per-tenant and per-platform caps (the second ring)

Each sandbox has its budget, and each tenant has a parent budget. A tenant's sum of active sandboxes cannot exceed the tenant budget; the scheduler refuses to admit a new sandbox that would.

```
/sys/fs/cgroup/agent-sandboxes/<tenant>/
  cpu.max                800000 100000      # 8 vCPU total for the tenant
  memory.max             17179869184         # 16 GiB total
  pids.max               4096
  io.max                 "254:0 riops=4000 wiops=4000 rbps=52428800 wbps=52428800"
```

- Tenant-level `cpu.max` prevents a tenant with many small sandboxes from dominating a host.
- Tenant-level `memory.max` prevents a slow memory leak across many short-lived sandboxes from acting as a single large hog.
- The platform-level cgroup (the `agent-sandboxes` root) carries the host's reserve budget — the kernel and system daemons live outside it with guaranteed capacity.

### 2.4 Pressure signals and thresholds

Signal thresholds are the input to eviction. We treat each signal as a PSI-style "pressure percent over 10 s" measurement.

| Signal | Threshold (warn) | Threshold (act) | Default action |
|---|---|---|---|
| CPU `some` pressure | >60% for 30 s | >80% for 60 s | Preempt lowest-priority sandboxes on this host |
| Memory `some` pressure | >40% for 30 s | >60% for 30 s | Evict the sandbox with the largest `memory.current` above its `memory.high` |
| IO `some` pressure | >40% for 30 s | >60% for 60 s | Throttle sandbox with highest `io.stat` saturation |
| PIDs `pids.events.max` increases | any | 2× within 60 s | Freeze sandbox; emit page |
| OOM kill in sandbox cgroup | any | any | Kill → sandbox terminates with reason `oom`; audit event |
| Egress bytes/min over proxy limit | 1.5× | 2× within 60 s | Quarantine sandbox in registry; pager-grade for T3 |

"Act" never means "retry forever"; it terminates to a defined state so the agent runtime (mod-402) can decide whether to restart with backoff.

### 2.5 Eviction policy (what happens under pressure)

The eviction policy is **deterministic, tenant-fair, and priority-aware**. In order:

1. **Protect the platform.** System-reserved cgroups (kubelet, logging, metrics, egress proxy) are never evicted.
2. **Terminate sandboxes above their own hard cap first.** A sandbox already past `memory.max` or saturating its `io.max` is a confirmed abuser; it goes first.
3. **Weigh by priority.** Four priority classes:
   - `platform-internal` (non-evictable within the window)
   - `interactive` (user-facing agent turns)
   - `batch` (long-running analysis)
   - `best-effort` (speculative, prewarmed, exploratory)
   Evict in reverse order: best-effort → batch → interactive → platform-internal. Interactive is never evicted ahead of batch of the same tenant.
4. **Tie-break on tenant fairness.** Among candidates of the same priority, evict from the tenant whose share of the host is highest, not the sandbox that is currently loudest (loudness biases against bursty but legitimate tenants).
5. **Tie-break on age.** Among candidates of the same priority and tenant, evict the newest. Older sandboxes have already done the cold-start work; newer ones are cheapest to lose.
6. **Terminate, don't just throttle.** Memory pressure in particular should not be papered over with reclaim — the memory will come back fastest if a sandbox terminates cleanly.
7. **Record an eviction reason.** The sandbox's exit record includes `{reason, evicting_signal, threshold_crossed, tenant_share_pct}` for the runtime to decide whether to retry.

The platform exposes an `eviction_budget` per tenant — "how many evictions per hour before we treat this as a tenant-level incident." Exceeding it triggers a page and auto-reduces the tenant's default quotas by 25% pending review.

### 2.6 Scheduler integration (admission ≠ scheduling)

- **Admission** (the sandbox gateway) runs before scheduling. It validates the request's quota is within the tenant's permitted range and that the tenant has budget remaining. Failing admission returns a clear error (`quota_exceeded`, `tenant_cap`, `tier_disallows`).
- **Scheduling** (the pool) picks a host that has headroom equal to the sandbox's *requests*, where requests are the sandbox's expected steady-state usage and limits are the quotas above. Overcommit ratio is per-tier: T0 = 1.0 (no overcommit), T1 = 1.5, T2 = 2.0, T3 = 2.0.
- **Bin-packing with reserved slots.** The scheduler reserves a small percentage of each host's capacity for `platform-internal` priority and for the eviction headroom (to avoid a case where evicting a sandbox still cannot restart it elsewhere).

### 2.7 Failure semantics (what callers see)

- **OOM kill.** The runtime returns `oom_killed` with the measured peak memory and the sandbox id. The agent runtime (mod-402) does not auto-retry a sandbox that died of OOM on the same inputs.
- **Preempted.** The runtime returns `preempted` with the signal that caused eviction. Interactive sandboxes auto-retry with backoff; batch sandboxes surface an error with the eviction reason.
- **Quota exceeded at admission.** The runtime refuses the request with a message naming the exceeded quota (CPU vs. memory vs. pids) and the tenant's current share.
- **Deadline exceeded.** The runtime returns `deadline_exceeded`; the agent decides whether to request a longer deadline (subject to tenant cap).

### 2.8 Example end-to-end profiles

```yaml
# profiles/sandbox-interactive-python.yaml
tier: T1-reviewed
priority: interactive
resources:
  cpu:        { quota_vcpu: 1.0, weight: 100 }
  memory:     { max: 512Mi, high: 448Mi, swap: 0 }
  pids:       { max: 256 }
  disk:
    ephemeral:{ size: 1Gi, inodes: 16000 }
    io:       { riops: 500, wiops: 500, rbps: 10Mi, wbps: 10Mi }
  network:    { egress_bytes_per_min: 25Mi, shape: 10Mbps }
  wall_clock: 15m
eviction:
  oom_group: true
  on_oom: terminate
```

```yaml
# profiles/sandbox-batch-build.yaml
tier: T2-experimental
priority: batch
resources:
  cpu:        { quota_vcpu: 4.0, weight: 50 }
  memory:     { max: 4Gi, high: 3Gi, swap: 0 }
  pids:       { max: 2048 }
  disk:
    ephemeral:{ size: 8Gi, inodes: 200000 }
    io:       { riops: 1500, wiops: 1500, rbps: 50Mi, wbps: 50Mi }
  network:    { egress_bytes_per_min: 200Mi, shape: 50Mbps }
  wall_clock: 60m
eviction:
  oom_group: true
  on_oom: terminate
```

```yaml
# profiles/sandbox-untrusted-t3.yaml
tier: T3-untrusted-sandbox
priority: best-effort
resources:
  cpu:        { quota_vcpu: 0.5, weight: 25 }
  memory:     { max: 256Mi, high: 224Mi, swap: 0 }
  pids:       { max: 64 }
  disk:
    ephemeral:{ size: 256Mi, inodes: 4000 }
    io:       { riops: 100, wiops: 100, rbps: 2Mi, wbps: 2Mi }
  network:    { egress_bytes_per_min: 0, shape: 0 }   # see exercise 02; T3 has no direct egress
  wall_clock: 3m
eviction:
  oom_group: true
  on_oom: terminate
```

### 2.9 Observability contract

Every sandbox emits, to the mod-408 telemetry pipeline:

- `agent_sandbox_cpu_usage_seconds_total{tenant, sandbox_id, tier}`
- `agent_sandbox_memory_current_bytes`, `_high_bytes`, `_max_bytes`
- `agent_sandbox_psi_cpu_some_percent`, `_memory_some_percent`, `_io_some_percent`
- `agent_sandbox_pids_current`, `_max`
- `agent_sandbox_io_read_bytes_total`, `_write_bytes_total`, `_read_iops_total`, `_write_iops_total`
- `agent_sandbox_egress_bytes_total{destination_group}`
- `agent_sandbox_eviction_total{reason}` (counter by reason)
- `agent_sandbox_oom_total` (counter)
- `agent_sandbox_runtime_class{class="firecracker"|"gvisor"}`

SLOs (SRE, mod-410) land on these. The dashboard surfaces per-tenant top-N sandboxes on each pressure signal, which is what oncall opens first during a "my agent is slow" incident.

### 2.10 Chronic-abuser feedback

If a tenant's `evictions / sandbox_starts` ratio exceeds 2% over a 24 h window:

1. Tenant's default quotas are auto-reduced by 25% (CPU, memory, pids).
2. A notification goes to the tenant's channel with the top-5 evicted sandboxes and their reasons.
3. Tenant cannot raise quotas back above default until an on-call engineer confirms the root cause (common: a bug in the agent's loop condition, a runaway tool call, a missing timeout on an SDK client).

---

## 3. Decision rationale (what we chose and what we rejected)

| Decision | Chose | Rejected | Why |
|---|---|---|---|
| Quota backbone | cgroup v2 across both runtimes | Runtime-specific limits only | A common substrate lets the scheduler and observability reason about both runtimes identically. |
| Memory limits | `memory.max` + `memory.high` | Only `memory.max` | `memory.high` gives a soft reclaim threshold with a PSI signal *before* the OOM path triggers. |
| Swap | Zero | Allow some swap | Swap is a cross-tenant side channel and a fairness sink. Both runtime vendors advise against it for untrusted multi-tenant hosts. |
| CPU limiting | Hard quota + weight | Weight only | Weight is insufficient when the host is saturated; quota caps the worst case. |
| PID cap | 256 default | Unlimited | Fork bombs are the one-line DoS; 256 is well above realistic needs. |
| IO limits | Per block device | Global | The host's root disk must be protected even when the sandbox's ephemeral device is also local. |
| Eviction order | Priority → tenant fairness → age (newest) | LRU | LRU biases against new workloads unfairly; priority-first is explicit. |
| Preempt vs. kill on memory pressure | Terminate | Throttle | Reclaim-throttled sandboxes are a black hole for hosts; kill-and-restart is simpler and converges faster. |
| Tenant backstop | Yes, per-tenant cgroup | Per-sandbox only | Prevents a tenant with many small sandboxes from acting as one large hog. |
| Admission vs. scheduling | Two distinct steps | One combined | A clean "I was rejected at admission" error is a faster user signal than "I was scheduled, then OOM-killed." |
| Chronic-abuser feedback | Auto-reduce quotas, require review to raise | Alert only | Repeated waste must change the budget automatically, or quotas become theater. |

---

## 4. Validation steps

A learner's deliverable passes review when:

1. **Quota set covers every row in §2.1.** CPU, memory, pids, fds, disk size+inodes, disk IO (both IOPS and bytes), egress bytes, wall-clock. Missing any = fail.
2. **cgroup v2 primitives are named correctly.** `cpu.max`, `memory.max`, `memory.high`, `memory.swap.max`, `pids.max`, `io.max`, PSI files. Memory.swap must be zero for untrusted tiers.
3. **OOM behavior is unitary.** `memory.oom.group = 1` is used; the design explains why.
4. **Tenant-level cgroup exists.** The design shows a parent cgroup per tenant with its own caps, and names what it protects against.
5. **Eviction order is stated and deterministic.** Priority → tenant fairness → age; interactive is not evicted ahead of batch of the same tenant.
6. **Pressure signals feed eviction.** PSI thresholds are stated with window sizes, and the action is named for each threshold.
7. **Failure semantics are visible to the agent runtime.** The design states what error code / reason each failure produces and whether auto-retry is allowed.
8. **Per-tier profiles differ.** T3 has smaller quotas, no egress; T2 is dev-only and batch-priority; T1 is the production default.
9. **Admission is separate from scheduling.** The design distinguishes "rejected at admission" from "killed at runtime," and both have clear user-facing errors.
10. **Chronic-abuser loop exists.** Repeated evictions change the tenant's budget automatically.
11. **Observability contract is named.** Specific metric names, per-tenant cardinality, and the top-N dashboard.
12. **Standards mapping.** NIST AI RMF MEASURE + MANAGE (quota as a measurable control; eviction + chronic feedback as the manage loop); OWASP ML Top 10 resource-availability item for LLM applications; ATLAS impact tactic.

---

## 5. Rubric (grading)

| Dimension | 0 — missing | 1 — partial | 2 — complete |
|---|---|---|---|
| Quota coverage | <5 resources | 5–7 resources | All of §2.1 |
| cgroup v2 fidelity | Names wrong files or uses v1 | v2 files but wrong semantics | v2 files, correct semantics, `memory.high` + `memory.oom.group` + `io.max` per-device |
| Swap policy | Unaddressed | "Low swap" | Zero swap for untrusted tiers with justification |
| Tenant backstop | None | Per-tenant alert only | Per-tenant cgroup + admission check |
| Pressure signals | Not referenced | Named without thresholds | PSI with explicit thresholds + windows + actions |
| Eviction order | Random or LRU | Priority only | Priority + tenant fairness + age tie-break; kill-not-throttle for memory |
| Failure semantics | Not explained | OOM only | OOM + preempt + quota + deadline, each with a code and retry guidance |
| Per-tier profiles | Single profile | Two tiers | All four tiers with meaningful differences |
| Admission vs. scheduling | Conflated | Mentioned | Two distinct steps with distinct error semantics |
| Chronic feedback | None | Alert | Automated quota reduction with reset-on-review |
| Observability | Vague | Named metrics without SLO link | Named metrics + top-N dashboard + SLO hand-off to mod-410 |
| Standards mapping | None | Name-drops | Specific RMF function + specific ATLAS tactic + OWASP ML item |

Pass = 16/24 with no zero on quota coverage, cgroup fidelity, eviction order, or admission vs. scheduling.

---

## 6. Common mistakes

- **Only limiting CPU and memory.** PIDs and fd caps are cheaper to blow and just as effective as a DoS. IOPS saturation of the host's root device is invisible on a CPU dashboard.
- **Using cgroup v1.** v1 has split hierarchies that make unified pressure reasoning hard; both runtimes support v2 and the modern kernel defaults are v2-only. Don't design a new platform on v1.
- **Allowing swap.** On a shared host, swap is a cross-tenant side channel and a fairness sink. Zero.
- **`memory.max` without `memory.high`.** The sandbox has no early signal; the first thing anyone sees is an OOM-kill. `memory.high` emits PSI pressure before the OOM path.
- **Non-grouped OOM kill.** Killing one PID in a multi-PID sandbox leaves a half-dead workload; the runtime then reports success for a sandbox with no real output.
- **Throttling instead of killing under memory pressure.** Throttled sandboxes consume reclaim CPU, slow the host, and rarely recover. Terminate and restart.
- **No per-tenant cap.** Per-sandbox caps alone let a tenant with many small sandboxes behave as one huge hog.
- **LRU eviction.** LRU penalizes new workloads; a bursty but legitimate workload gets evicted before a quietly misbehaving one. Priority + tenant fairness is the right order.
- **Vague "high" thresholds.** PSI thresholds without window sizes are not implementable; attackers and legitimate spikes both produce high instantaneous pressure. Thresholds must specify a window.
- **No admission-side errors.** If every quota violation surfaces as a sandbox death mid-run, users cannot distinguish "I asked for too much" from "my code OOMed." Admission must say "you can't have this; here's the cap."
- **No feedback to tenant budgets.** If chronic eviction doesn't shrink the budget, the budget is advisory. The feedback loop is the thing that makes quotas policy, not suggestion.
- **Treating network as "someone else's problem."** Egress is a budgeted resource; it has to be in the quota set alongside CPU and memory, even though enforcement lives at the proxy (exercise 02).

---

## 7. References

- OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — https://atlas.mitre.org/
- NIST AI Risk Management Framework (NIST AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
- Firecracker project (official site and production host guidance) — https://firecracker-microvm.github.io/
- gVisor project (official site and resource-limits docs) — https://gvisor.dev/
