# DSH Multi-Session Parallel Coding Scheduler Plugin — Complete Design Document

- Plugin package name: `dsh-swarm-scheduler-beta` (**v1.7.0**; the loader entry id stays `swarm-scheduler`, see §12.2.9)
- Target runtime: DeepSeek Harness `0.2.0-rc.2` (Cordis ~4.0.4)
- Test suite: **237 automated tests** (`npm test`, single-process, sandbox-safe)
- **Current architecture (v1.7.0)**: a pure core with no DSH-host dependency, plus one thin host adapter.
  The task pool is a **file pool** at `.dsh-tasks/<task_id>.json` guarded by atomic lock files — *not*
  the kernel's `agentTeams` task board. See §1 for the current design; **§1.4–§1.6 are superseded
  early-draft sections kept for history.**

> **Reading order for new contributors.** §1 (current architecture) → §12.2 (why route B, the file
> pool, won over the kernel task board) → §12.11–§12.13 (the v0.9.0 end-to-end stress report, the
> v1.0.0 fix record, and the v1.1.0 quality gate + benchmark) → §12.14 (v1.2.0 anti-blockage) →
> §12.15 (v1.4.0 isolation, budget, upgrade escalation, whisper inbox, anchor recall, and the
> no-hidden-model-downgrade guarantee) → §12.16 (v1.4.1: the two boundary fixes — worktree isolation
> is now a hard claim requirement, and a gate note can no longer be invented for a gate that never
> ran) → §12.17 (v1.5.0: the inline-comment red line, its audit, and the `forbid_inline_comments`
> switch) → §12.18 (v1.5.1: three-case scope overlap and the inbox budget warning) → §12.19
> (v1.6.0: task-result cache, health-based routing, tiered gates and the `pending_review` state) →
> §12.20 (v1.7.0: worker-busy guard, idle watermark, dispatch truncation and low-tier routing).
> Sections §0.1–§0.3 and §2–§11 are
> **historical design notes from before the route-B decision**; they are useful as rationale, not as
> a description of the shipped code.
>
> *Document revision: v2.9 (2026-11-14). Earlier revisions of this file recorded the pre-route-B design.*

### Contents

| Section | Status | What it covers |
|---|---|---|
| §1 | **CURRENT** | Architecture of the shipped system |
| §1.4–§1.6 | ⚠️ superseded | Pre-route-B draft; retained for rationale only |
| §0.1–§0.3 | historical | Hard loader constraints (still true), spike conclusions |
| §2–§11 | historical | Early design drafts: task decomposition, visualization, marker system, skeleton |
| §12.1 | historical | Three architectural defects that forced a redesign |
| §12.2 | **CURRENT** | The route-B decision: file pool as the source of truth |
| §12.3–§12.10 | **CURRENT** | Version-by-version implementation record (v0.3.0 → v0.9.0) |
| §12.11 | **CURRENT** | v0.9.0 end-to-end stress report (the E2E evidence) |
| §12.12 | **CURRENT** | v1.0.0 fix record: P1 / P3 / P5 shipped, P6 not reproduced, P2 / P4 out of scope |
| §12.13 | **CURRENT** | v1.1.0: quality gate design, benchmark results, cross-process lock evidence |
| §12.14 | **CURRENT** | v1.2.0: anti-blockage protocol (self-assessment escalation + forced re-splitting) |
| §12.15 | **CURRENT** | v1.4.0: worktree isolation, budget circuit breaker, `needs_upgrade`, whisper inbox, anchor recall, and the no-hidden-model-downgrade guarantee |
| §12.16 | **CURRENT** | v1.4.1: boundary fixes — `isolation_unavailable` (isolation failure refuses the claim) and `gate_failed` (no gate note without a real gate failure) |
| §12.17 | **CURRENT** | v1.5.0: the inline-comment red line — diff-based audit, hard block on two added comment lines, and the `forbid_inline_comments` switch |
| §12.18 | **CURRENT** | v1.5.1: three-case write-scope overlap (dir↔file admitted) and the inbox-time budget warning |
| §12.19 | **CURRENT** | v1.6.0: advisory task-result cache, health-based claim preference, docs/test gate skipping, `pending_review` + reviewed finalisation |
| §12.20 | **CURRENT** | v1.7.0: one-running-task guard (`worker_busy`), idle-pool watermark, context-stripping `swarm_dispatch`, low-tier routing |

---

## 0.1 Hard Loader Constraints (measured; all three fail silently)

These three were hit one by one while mounting a `file:///` carrier in a real runtime — they are **not theoretical risks**: each one manifests as "no error, no log, looks normal".

| # | Fact | Failure symptom | Correct practice |
|---|---|---|---|
| 1 | **The loader does not await `apply()`** | An async `apply` (`export async function apply`) **never executes its body**, yet the entry still reports `fiberPhase: active` | `apply` must be **synchronous**. Hook all async work onto callbacks (`queueMicrotask` / events / `ctx.interval`); never await during activation |
| 2 | **Reading a service not declared in `inject` throws** | `cannot get property "agents" without inject`, thrown inside `apply` → plugin FAILED or silent with no output | `ctx` is an accessor object, so **every service you use must be listed in `inject`**. Declare `ctx.agents` too — do not assume it comes with the framework |
| 3 | **Module evaluation and `apply` are two independent failure domains** | When import resolution fails, `apply` never runs; if logging lives only inside `apply`, you get **total silence** (zero output, zero errors) | **Log one line at module scope too** — the only way to distinguish "never imported" from "imported but apply threw" |

**Constraint 1 is the most dangerous**: a dead plugin that never executes is indistinguishable in status bits from a healthy one — no signal at all. Treat this as non-negotiable when implementing.

**Debugging methodology**: first validate the mounting mechanism itself with a minimal plugin having **zero `@deepseek-ai/*` dependencies** (is `file:///` + `.ts` accepted?), then add real imports back step by step. The first mount takes effect in about 2 seconds.

**Platform limitation (not a design problem)**: an entry in `cordis.patch.yml` is **materialized only once, the first time the loader sees it**. Afterwards, changing `name`, changing `id`, or restarting the app never re-materializes it (4 measured attempts all failed while the host stayed healthy throughout). So **probes that need repeated iteration must not use patch mounting** — get them right in one shot.

---

## 0.2 spike conclusions

### spike-2 (does `agent/status` cover a teammate's idle transitions) — **could not be verified on a live system**

- The carrier was still not loaded after an app restart (`fiberPhase: null`), blocked by the §0.1 platform limitation.
- It also **cannot be self-verified by this agent**: `spawn_teammate` is unavailable in this tool classification, and §13 explicitly forbids using `ctx.subagents` to create workers — the party that triggers a teammate idle transition must be provided by the user or an independent runtime.
- Offline reconnaissance evidence: among the 10 session logs under `~/.dsh/sessions` there is **not a single `team/*` line**; the team feature has never been used, so there is no historical signal to read.

**Disposition: implement on the assumption that it is covered, but never depend on it.** The evidence is indirect but points one way:

1. The kernel agent-team itself subscribes to `agent/status` for team scheduling; if that event covered only the Lead, this library's own scheduler would not work.
2. The event catalog entry for `agent/status` does **not** carry the `@dshScopeScan unsupported` annotation, whereas `subagent/start` / `subagent/end` both do — the absence of that annotation implies distribution by agent scope is supported, i.e. a root ctx listener can see all agents.

**Zero-cost insurance** (which is why the unknown does not block implementation):

- `autoDispatchFallbackMs` fallback polling covers a missing event;
- every `pump()` round re-resolves the Lead (§6.3) without caching the reference;
- functionality is complete under either answer; only the latency changes from "immediate" to "≤ fallback interval".

### §8.3 Pitfall One — **confirmation must be filtered by yourself**

`session/event` carries no scope filtering, so a listener must filter by team session id on its own. **Defensive filtering must be written regardless**, independent of which way the signal points.

---

## 0.3 Correction to the v2.1 §14 tool surface

v2.1 §14 listed 6 tools, of which `team_panel_open` **cannot be implemented as a "tool"**: the panel lives in the browser while tools run on the host side, so **the agent cannot open the user's browser panel**. Implemented as a tool it could only return "please click the header button" — a fake capability.

**Correction**: leave the act of opening the panel entirely to the client half (the slot button in §9.1); the host side provides only a **read-only data route** (§5.3 option A). `team_panel_open` is removed from the tool surface.

Final tool surface (5 tools, all host-side, none colliding with the kernel's 9 tools):

| Tool | Role | Corresponding implementation |
|---|---|---|
| `swarm_plan` | Lead | Batch pool creation; `depends_on` references earlier entries by local key |
| `team_task_ready` | Both | Lists only blocks with `ready === true` (pure view; the kernel has no such tool) |
| `team_member_list` | Both | Roster + in-hand blocks + dispatchability decision (pure view) |
| `swarm_dispatch` | Lead | assign + wake in one step, supports spawning via `worker="new"` |
| `swarm_task_complete` | Worker | Report + write handoff + CAS complete |
| `team_dispatch_pump` | Both | Runs one scheduling round manually and gives pairing suggestions (reports only, dispatches nothing) |

> 6 items (including pump): one fewer than v2.1's 6 — `team_panel_open` removed, `swarm_plan` added (v2.1 was missing the pool-creation tool).


---

## 0. Differences from the v1.0 Draft (read this section first)

The architectural intent of the v1.0 draft holds up completely, but several points conflict with the real runtime contract or reinvent the wheel. Every item below has source-level evidence.

| Claim in the v1.0 draft | Real runtime | How it is handled |
|---|---|---|
| Reuse `dsh-agent-teams`' shared scheduler and atomic claim | That capability **is already a DSH kernel service**, `ctx.agentTeams` (`@deepseek-ai/dsh-experimental-agent-team`), and ships built into the distribution | Bind the kernel service directly; do not reimplement |
| "Atomic claim guarantees two sub-sessions never take the same block" | The kernel `claim` uses **revision CAS**: a `revision` mismatch throws `TEAM_TASK_STALE_REVISION`; already held by someone else throws `TEAM_TASK_ALREADY_CLAIMED`; unmet dependencies throw `TEAM_TASK_BLOCKED` | Use it directly; the plugin owns re-read-and-retry on CAS conflict |
| Team state saved under `workspace/.agent-teams/`, with the Web panel reading the on-disk truth | The kernel `ctx.agentTeams` state is **persisted in the Lead's session log** (`team/task` events), projected by session projection, and replayable after a restart. The `.agent-teams/` directory is the file-persistence approach of the **third-party plugin `@nanmicoder/dsh-agent-teams`** and is **not** a kernel runtime path | Source of truth = session log (stronger than a file: same origin as the session and replayable); the plugin only mirrors "conclusions/outputs" to files |
| The three markers `big_task_id` / `small_task_id` / `assignment` | The kernel natively has only: `TeamTaskId` (e.g. `task-1`), `ownerName`, `subject` (≤200 chars), `description` (≤16384 chars), `writeScopes`, `blockedBy` | `small_task_id` = `TeamTaskId`; `assignment` = `ownerName`; `big_task_id` **has no native slot**, so it is carried by the `subject` prefix `[T1]` and validated by a plugin Config switch |
| "A sub-session automatically returns to idle after finishing its task, waiting to take the next block" | `list_agents`' `inactive` explicitly means "means no turn is executing, not a task is done"; `wait_agent` **never wakes inactive members** | The ready pool must be driven actively by the Lead or a plugin timer (see §3.5) |
| "The scheduler claims atomically based on true running/idle state" | `TeamMemberView.status` has 4 states: `running` / `inactive` / `provisioning` / `failed`. There is no `idle` | `inactive` + "no `in_progress` task in hand" jointly determine "dispatchable" |
| "An idle Agent always has a ready task block to take" | The Lead **cannot claim tasks itself** (by design intent), and a worker needs to be woken to claim one | The plugin's `swarm_dispatch` uses `reassign` (Lead-only) to dispatch and wake actively, see §3.6 |
| Memory-system branch isolation (§7 idea) | The DSH Cordis service catalog **has no memory service**; memory is outside this plugin's contract | §7 gives a workable approach: file handoff first, with memory marked as an optional soft option |
| "Refer to the branch operations and `send_message_by_branch` in dsh-session-fork" | No such API exists at runtime. Cross-session messaging has only `ctx.agentTeams.sendMessage(caller,{target})` (by **name**) and `ctx.subagents.sendMessage(sender,targetId,...)` (by **session id**) | Use `ctx.agentTeams.sendMessage`, taking the target from the roster name |
| "A/B/C are created as sub-sessions, initially idle" | Roster members must be created by `spawnTeammate`; **provider-owned subagent sub-sessions are explicitly excluded from the team** (`TeamRoster.tryMembership` returns `undefined` for sub-sessions carrying a subagent descriptor) | Workers must be created with `spawn_teammate`, **not** with `ctx.subagents.startContinuable` |

---

## 1. Core Architecture (v1.0.0)

The shipped system is split along one line: **the core knows nothing about DSH, and exactly one file
knows about everything else.**

### 1.1 The three layers

| Layer | File(s) | Responsibility | Dependency rule |
|---|---|---|---|
| **Pure core** | `src/core/` | Seven-state machine, task records and the derived views, readiness computation, the atomic claim lock, scope arithmetic, routing/gate refusals, retry and reaping rules | **Node built-ins only.** No `@deepseek-ai/*` import anywhere. This is what makes the scheduler testable in a plain `node --test` process with no host, no temp service, and no Cordis context |
| **Host adapter** | `src/tools-file.ts`, `src/index.ts` | Exposes the core as **14 `swarm_*` tools**, wires `ctx.fs` for storage, and registers the dispatch protocol as a `ctx.systemPrompt` section (order 590) | The only modules that know Cordis exists |
| **Storage** | `.dsh-tasks/<task_id>.json` + `<task_id>.log` + `.lock-<task_id>` + `inbox/<worker_id>.json` + `<tasksRoot>/workspaces/<task_id>` | Durable task pool, per-task audit trail, per-claim lock, per-worker whisper inbox, and optional isolated worktrees | Plain files (and plain git checkouts). No database, no daemon, no in-memory state that can diverge from disk |

The core takes a filesystem slice as a *parameter* rather than reaching for a Cordis context. That
single decision is why the whole scheduling rule set — including the full concurrency suite and the
real-git worktree suite — can be exercised without standing up a DSH runtime.

### 1.2 The 14 tools

`swarm_plan` · `swarm_ready` · `swarm_claim` · `swarm_start` · `swarm_heartbeat` · `swarm_complete` ·
`swarm_release` · `swarm_reap` · `swarm_escalate` · `swarm_set_deps` · `swarm_status` ·
`swarm_whisper` · `swarm_inbox` · `swarm_recall`

There is **no** `swarm_task_claim`, no `reassign`, no `team_task_*` wrapper, and no guard registered on
kernel tools. The Lead is kept out of claiming **by protocol**, not by a tool-layer guard — see §12.2
for why the guard approach was dropped along with route A.

### 1.3 Scheduling mechanics: the file pool

Truth lives on disk, not in a service:

- **Readiness** is re-derived from disk on every `swarm_ready` call — a task is ready when its status is
  `pending` and every `blocked_by` entry is `completed`. No bookkeeping can drift, because there is no
  second copy of the truth to drift *from*.
- **Claiming** is an atomic lock: `swarm_claim` creates `.lock-<task_id>` with an exclusive open, writes
  the task record, and removes the lock. Two workers racing for one task cannot both win.
- **Conflict isolation** is `write_scopes` compared at claim time (equal paths, or ancestor/descendant).
  An overlap with an already-held task is refused as `scope_conflict`.
- **Content pinning** is `required_hashes`: a prerequisite's sha256 digest, checked after existence, so a
  stale input is refused as `hash_mismatch` rather than silently consumed.
- **Self-healing** is the lease: `swarm_heartbeat` renews it, and `swarm_reap` — run manually **or**
  automatically on the `agent/status` → `idle` event — reclaims work whose lease expired.

> **Superseded.** The following three subsections (§1.4–§1.6) describe the **pre-route-B draft**
> architecture, which bound the kernel's `ctx.agentTeams` task board and enforced Lead discipline with a
> tool-layer guard. **None of it shipped.** It is retained only because the reasoning records *why* the
> file pool replaced it, which is the most important architectural decision in this document.

### 1.4 ~~Role definitions (superseded draft — do not implement)~~

| Role | Runtime identity | Can do | Cannot do |
|---|---|---|---|
| Lead Agent | The live `Agent` of the current session (`exec.agent`), `membership.role === 'lead'` | Decompose, `team_task_create`, `team_task_list`, `wait_agent`, `spawn_teammate`, `send_message`, **`reassign`** | **Must not `claim` / `complete`** |
| Worker A/B/C | Continuable direct sub-sessions created by `spawnTeammate`, `role === 'teammate'`, name `^[a-z0-9]+(-[a-z0-9]+)*$` | `list` the ready pool, `claim`, `complete`, `send_message` to lead | Does not care about other workers; does not touch others' tasks |

### 1.5 ~~Tool-layer guard keeping the Lead out of claiming (superseded draft — do not implement)~~

If the rule "the Lead claims no task block" lived only in the prompt, a model could violate it. The
draft enforced it in two layers:

1. **Tool layer**: the plugin tool `swarm_task_claim` returns a rejection directly when `caller === lead`.
2. **Guard layer**: `ctx.tools.guard(...)` or `tools/pre-execute` intercepts the kernel's own tool
   `team_task_update` and denies when `exec.agent` is the lead.

**Why this died:** it requires the kernel team board to be the source of truth. Route B (§12.2) moved the
source of truth to files, at which point there was no kernel tool left to guard and no `caller` argument
to inspect. The Lead-out-of-claiming rule is now a **documented protocol**, not a technical guard.

### 1.6 ~~Relationship to `dsh-session-fork` (superseded draft)~~

Keep its **semantics**, replace its **mechanism**: the main session acts as secretary; sub-sessions hold
independent context; only compressed results are reported back. The runtime has **no**
`send_message_by_branch` / `branch` API.

*Status: the "keep the semantics" half still holds and describes how the shipped plugin behaves. The
mechanism half (task board, branch scheduling) is obsolete.*

---

## 2. Two-Level Task Decomposition

### 2.1 Level one: big task blocks (big task / swimlane)

The Lead first splits the requirement into several "swimlanes". A swimlane is not a kernel object but a plugin-layer logical grouping, encoded into the `subject` prefix:

```
[T1] Data layer: schema and migrations
[T2] Service layer: REST endpoints
[T3] Frontend: list page
[T4] Integration: wire T1/T2/T3 together and pass end-to-end
```

Swimlane table (the plan the Lead gives in conversation, and also the `groups` input field of `swarm_plan`):

| Field | Constraint |
|---|---|
| `big_task_id` | `^[A-Za-z][A-Za-z0-9_-]{0,15}$`, validated by the plugin; rendered as the `[T1]` prefix |
| `title` | ≤ 60 chars (leaving room within the 200-char total for `subject`) |
| `goal` | The definition of done for that swimlane |
| `file_scope` | The directory prefix the swimlane is expected to touch, used for cross-swimlane conflict self-check |

### 2.2 Level two: small task blocks (the scheduling unit)

A small task block = one kernel `TeamTask` record. **The kernel assigns `task-N` as the unique identifier on creation** (`state.nextTaskNumber` monotonically increasing, `TeamTaskId`), which is naturally the `small_task_id` — no plugin-invented id space needed.

`swarm_plan` maps one small task block onto `createTask` arguments:

| Plugin field | Kernel field | Validation / limit |
|---|---|---|
| `small_task_id` (returned by the kernel) | `TeamTaskView.id` | Read-only, written back to the caller |
| `big_task_id` + `title` | `subject` = `[${big}] ${title}` | `requiredText(subject,200)`: non-empty after trimming and ≤200 |
| `brief` + `acceptance` + `inputs` + `outputs` | `description` | `requiredText(description,16384)` |
| `depends_on` | `blockedBy: TeamTaskId[]` | References must already exist and not be deleted, otherwise `TEAM_TASK_NOT_FOUND`; self-reference/cycle `TEAM_TASK_DEPENDENCY_CYCLE` |
| `write_scopes` | `writeScopes: string[]` | Each value is normalized by `writeScope()`: convert to `/`, strip the `./` prefix, strip a trailing `/`; **forbidden**: absolute paths, `C:` drive letters, empty segments, `.`, `..`, otherwise `TEAM_INVALID_WRITE_SCOPE` |

### 2.3 Hard constraints (the v1.0 four, turned into runtime semantics)

1. **Never forcibly split a logically indivisible block** — if it cannot be split into independent units, give the whole block to one worker. The kernel does not validate this; the §2.4 self-check list does.
2. **Minimum granularity**: one function / one file / one independent config entry / one independently verifiable behavior.
3. **Self-check before entering the pool**:
   - `A fresh teammate could do this from the description alone?` (does the description carry its own inputs/outputs/acceptance?)
   - `Would this block need another block's intermediate artifact?` (yes → add `blockedBy`, and do **not** put them in the same wave)
   - `Does any other ready block share a write scope?` (yes → serialize: add `blockedBy`, or merge into one block)
4. **Non-interference is not judged by "never conflicts" but by "conflicts are explicitly declared + conflicts are observable at runtime"**:
   - The kernel computes `writeScopeWarnings` in `projectTaskView`: when two tasks are **simultaneously `in_progress`** with overlapping scopes (`scopesOverlap`: equal, or one is a path prefix of the other), each side gains an extra `write scopes overlap with task-N`.
   - The semantics are explicit: **advisory, not a lock** (the JSDoc of `writeScope()` says: "without treating it as a lock"). So this plugin treats it as an **alert channel**, not a mutex. Real mutual exclusion comes from `blockedBy` serialization in §2.4.
   - If `swarm_dispatch` finds a non-empty `writeScopeWarnings` on the target block before dispatching, it must surface the warning in its result so the Lead can decide whether to serialize or merge.

### 2.4 Decomposition discipline (prompt clauses for the Lead)

- Within a single wave (simultaneously `in_progress`), **no file-level overlap**. Shared files (`package.json`, lockfiles, `index.ts` export barrels, route registries, global config) **do not participate in parallelism**; they must be owned exclusively by a dedicated "integration" small task block, with `blockedBy` on every block that produces them.
- Expected workload per block: a fresh sub-session can finish it within **one context window**. If it takes more, split another level down (`[T2.1]` sub-prefix) rather than letting one worker squat on a slot for a long time (this is exactly the root of the v1.0 §9 problem "A is still working on a big block").
- Prefer dependency-chain depth over width: `blockedBy` should express only **real** dependencies; do not serialize everything "to be safe" — that drives parallelism down to 1.
- Kernel limits (defaults, overridable by deployment config): `maxTasks = 256` (non-deleted task count), `maxMembers = 16`. Exceeding them throws `TEAM_TASK_LIMIT` / `TEAM_MEMBER_LIMIT`. So decomposition must be budgeted: ≤ 60 small blocks and ≤ 8 workers are recommended.

---

## 3. Scheduling Mechanism: Ready Pool + Atomic Claim

### 3.1 The precise definition of the ready pool

Kernel `TeamTaskView.ready` = `task.status === 'pending' && task.blockedBy.every(id => that task.status === 'completed')`.

So the **"ready pool"** = the set within `listTasks()` where `status === 'pending' && ready === true`. It automatically satisfies the two conditions of v1.0 §3.1:
- All prerequisite dependencies are completed (the definition of `ready`)
- It has not been claimed by any Agent (`pending` means `ownerId === undefined`)

> Note that `ready` already implies `status === 'pending'`; a block that is `in_progress` has `ready === false`. The plugin must not recompute this itself.

### 3.2 Atomic claim (guaranteed by the kernel; the plugin does not rebuild it)

`updateTask(caller, { taskId, expectedRevision, action: 'claim' })` performs CAS inside a single `journal.transact` transaction:

```
if (current.revision !== request.expectedRevision) throw TEAM_TASK_STALE_REVISION
if (current.ownerId !== undefined && current.ownerId !== caller.id) throw TEAM_TASK_ALREADY_CLAIMED
if (current.status !== 'pending' || !taskReady(state, current)) throw TEAM_TASK_BLOCKED
next = { ...current, status: 'in_progress', ownerId: caller.id }
```

Those three error codes are the proof that "two sub-sessions never take the same block": A commits first → revision +1 → B's `expectedRevision` goes stale → B gets `TEAM_TASK_STALE_REVISION`.

**The plugin's only responsibility** is one thing: an **honest retry protocol for CAS conflicts**.

```
claim(task_id):
  1. get(task_id) → { revision, ready, ownerName, status }
  2. if ready !== true            → return blocked (with blockedBy detail); do not retry
  3. if ownerName exists and ≠ self → return already_claimed
  4. update(task_id, revision, 'claim')
  5. catch TEAM_TASK_STALE_REVISION → re-read once, go back to 1; retry only once
  6. still failing → return conflict (the caller must re-decide; never spin forever)
```

### 3.3 The complete dynamic flow

```
Lead receives a coding requirement
  └─ swarm_plan(groups, small_tasks)            # one call creates the whole pool (partial failures can be resumed)
       └─ kernel: TaskBoard.create × N → task-1..task-N (blockedBy builds the DAG)

Scheduling round (triggered by the Lead or by the AutoDispatch timer)
  ├─ swarm_pool_status()                        # ready blocks + in-flight blocks + roster
  ├─ no ready block and no in_progress → pool empty: move to summary/acceptance
  ├─ ready blocks exist and a worker is free → swarm_dispatch(task_id, worker)
  │     ├─ update(action:'reassign', owner: workerName)   # Lead-only, pending→in_progress
  │     └─ sendMessage(target: workerName, work order)     # wake (inactive→running)
  ├─ ready blocks exist but no free worker and members < maxWorkers → spawn_teammate(work order)
  └─ ready blocks exist but no free worker and members at the limit → wait (wait_agent / next round)

Worker execution
  ├─ swarm_task_claim(task_id)                  # self-claim path; on CAS failure re-read and pick again
  ├─ write files (real output lands in the workspace)
  ├─ write the handoff note .dsh-swarm/reports/<small_task_id>.md (full evidence, see §4.3)
  └─ swarm_task_complete(task_id, expected_revision, summary, evidence, verify, confidence)
        ├─ sendMessage(target:'lead', compressed report)  # report first, so info is not lost if complete fails
        └─ update(action:'complete')

Lead summary
  └─ all ready=false and no in_progress → aggregate compressed reports by big_task_id per §4.2 → deliver + archive (§5.4)
```

### 3.4 Differences from Agent Teams (keeping the v1.0 intent)

The authorization model of the kernel's `team_task_update` is `lead || owner`: **the Lead may modify any task, a worker only its own**. The v1.0 requirement "the Lead claims no task" is **permitted** by that model (the Lead is not required to claim), so this plugin only needs to **prohibit it actively** rather than fight the kernel. The prohibition point is in §1.2.

### 3.5 Why active driving is mandatory (a major gap in the v1.0 draft)

The kernel states two things clearly:

1. `list_agents`: `inactive` **"means no turn is executing, not a task is done"** — a status bit cannot serve as a completion signal.
2. `wait_agent`: **"This never wakes inactive members"**, and its timeout range is hard-coded to `10000 ≤ timeoutMs ≤ 3600000` (default 30000). Out of range gives `TEAM_INVALID_ARGUMENT`.

Conclusion: **the pool does not flow by itself**; someone must run scheduling rounds. And in this runtime, a scheduling round **needs no polling** — three ready-made events can drive it.

#### 3.5.1 Event-driven dispatch (the core mechanism of this design)

| Event | Mode | Signature highlights | How this plugin uses it |
|---|---|---|---|
| `agent/status` | emit, agent scope | `{ agent: Agent; status: 'idle' \| 'running' }`, described as "`idle` ⇄ `running`… `idle` means no driver remains scheduled or active" | **Primary trigger**: any worker entering `idle` → run one dispatch round immediately (find a ready block + find an idle worker → hand out work) |
| `agent/error` | emit, agent scope | `{ agent, turn, step, error }` | Worker error → mark that task as "suspected failure"; the panel shows the abnormal state (the running/done/abnormal triad of v1.0 §5.1) |
| `agent/disposed` | emit, agent scope | `{ agent }` | A member disappears → reclaim the `in_progress` tasks under its name (`release` them back to the pool, or report `STALE_ASSIGNMENT`) |
| `tools/result` | emit, filtered by `exec.agent` scope | `exec` + `result` | Observe whether a worker's `swarm_task_complete` succeeded, for the panel and for auditing |
| `workspace/session-activity` | waterfall | Asks "what is still running in this session" before archiving | Safety check before batch archiving (§5.2 ④) |

**Key correction**: the kernel agent-team **emits no `team/*` events at all** (the event catalog contains no `team/task`, `team/change` or anything of the sort). The return value of `ctx.agentTeams.waitForChange()` is only `{ timedOut: boolean }` — **it does not tell you what changed** — and its minimum interval is 10 seconds. Therefore:

- **Do not** use `waitForChange` as the dispatch clock (10s granularity + no information).
- **Do** use `agent/status` for immediate triggering, and `listTasks()` to read the real state (reads are cheap, unprivileged synchronous calls).
- Add one more **low-frequency fallback timer** (`autoDispatchFallbackMs`, default 60s) to cover lost events, restarts, and "pool changes not caused by an agent".

```
worker finishes the current block → goes idle → fires agent/status(idle)
   → dispatch round:
       list    = team_task_list()                    # ready + in flight + done
       pool    = list.filter(t => t.ready)
       members = listMembers(lead)
       idle    = members.filter(role==='teammate' && status==='inactive' && nothing in_progress under its name)
       while (pool.length && idle.length) dispatch(pool.shift(), idle.shift())
       if (pool.length && memberCount < maxWorkers) spawn_teammate(next block)
   the fallback timer runs the same round every 60s (idempotent)
```

**Comparison of driving modes**

| Mode | Trigger | Latency | Cost |
|---|---|---|---|
| **A. Lead-driven** (available by default) | Lead calls `swarm_pool_status` and then decides | depends on the Lead's turn | zero resident cost; the Lead must stay active |
| **B. Event-driven AutoDispatch** (recommended) | `agent/status(idle)` | near-instant | requires holding the Lead's live `Agent` as caller (see below) |
| ~~C. Polling timer~~ | `setInterval` | ≤ interval | wasteful; fallback only |

**Implementation constraints for B (stated honestly)**: the plugin is a host-side Cordis plugin and can reach `ctx.agentTeams`, but the first argument of `listTasks/getTask/updateTask` is `caller: Agent`, which requires **a live Agent as the authorization credential** — the plugin itself is not an Agent. The feasible path:

- When `swarm_plan` / `swarm_pool_status` is called by the Lead, record that Lead's live `exec.agent` in plugin state (`Map<SessionId, Agent>`), and use it as the caller from event callbacks and timers;
- Each round, re-verify identity with `ctx.agents.get(id) === agent` (the kernel's `tryMembership` uses exactly this identity check);
- In the `agent/disposed` event, if the agent is that Lead, immediately unregister its dispatcher (which also stops the fallback timer along the way).

This path uses only documented APIs, but it is **the only part of this design that needs to be validated first**, and is listed as the first implementation step, spike-1 (§11). Even if validation fails, fallback A is fully functional (it is simply not automatic).


### 3.6 Why handing out work uses `reassign` instead of letting workers grab it themselves

- Letting 3 workers `list` at the same time and then `claim` on their own makes them collide on CAS (correct but wasteful, and every round has losers).
- `swarm_dispatch` performs a single-point `reassign` from the Lead side to a named member, which is **deterministic assignment**: one transaction moves `pending→in_progress` and hard-codes `ownerName`, with no contention.
- **Failure mode and repair**: `reassign` succeeds but the wake-up `sendMessage` fails → you get "assigned but the worker never ran". Repair: `swarm_pool_status` prints the `ownerName` of every `in_progress` task plus that member's `status`; if the member matching `ownerName` is `inactive` and has no running turn for longer than `staleAssignmentSec` (Config, default 180s), mark it `STALE_ASSIGNMENT`, and `swarm_dispatch` performs one re-send wake-up for that task (idempotent).
- The worker self-claim path is still kept (`swarm_task_claim`): it is for when the Lead only builds the pool without assigning each block, or for self-rescue after an assignment failure.

---

## 4. Context isolation and result reporting

### 4.1 Isolation model (assembled from runtime primitives)

| Isolation dimension | Mechanism | Basis |
|---|---|---|
| Context snapshot | `spawn_teammate context: 'fresh'` (default): a new member does **not inherit** the Lead's completed turns; only `'fork'` inherits | kernel tool description |
| Tool-surface narrowing | `spawn_teammate`'s `persona` / member tool set: a worker needs only `swarm_*` + file/command tools | `SubagentStartRequest.toolFilter` |
| Prompt narrowing | only the "worker protocol" is injected into the worker branch; only the Lead receives the "dispatch protocol" | the scoping scheme of §6.3 |
| Reporting narrowing | a worker returns only a compressed result; the full process stays in **its own session log** | inherent to the kernel: each member is a separate session |
| Source of truth | pool state lives in the Lead's session log (`team/task` events) and does not disappear with a worker | §6.4 |

**Note**: `SubagentRun`/`toolFilter` belong to the provider path of `ctx.subagents`; a worker must go through `ctx.agentTeams.spawnTeammate` (last row of the §0 table). So tool-surface narrowing must be implemented by **narrowing after the member is created** (registering `ctx.tools.restrict` on the worker's `agent.ctx` scope). This is listed as §11 spike-2.

### 4.2 Compressed reporting contract (the executable version of v1.0 §4.2)

`swarm_task_complete` requires the following fields and imposes hard caps on text length (Config `maxSummaryChars`, default 1500):

```jsonc
{
  "task_id": "task-7",              // required, = small_task_id
  "expected_revision": 3,           // required, CAS precondition
  "status": "done",                 // done | partial | blocked | failed
  "summary": "output summary of ≤1500 characters",
  "files": ["src/api/routes.ts"],   // paths of produced/modified files
  "evidence": "verification evidence: command + key output excerpt (the exact command must be given)",
  "verify_command": "pnpm vitest run src/api",   // reproducible acceptance command
  "confidence": "high",             // high | medium | low
  "report_path": ".dsh-swarm/reports/task-7.md"  // full handoff report
}
```

Semantic routing when `status !== 'done'`:

| status | Effect on the task board | Effect on the Lead |
|---|---|---|
| `done` | `update(action:'complete')` | enters the summary normally |
| `partial` | `complete` + the summary flags the unfinished part | the Lead creates a "continuation" small block and sets `blockedBy` on the original block |
| `blocked` | **does not complete**; `sendMessage(lead)` explains what is missing | the Lead decides to change dependencies / change the description / swap the worker (`reassign`) |
| `failed` | `reopen` (if already completed) or `release` (if in_progress) | the Lead changes the decomposition or falls back to manual work |

> Kernel action mapping: `claim` / `release` / `edit` / `set_dependencies` / `complete` / `reopen` / `reassign` / `delete`. Authorization: `edit`/`complete`/`release` and the like by the owner or the Lead; **`reassign` is Lead-only**; `delete` reports `TEAM_TASK_HAS_DEPENDENTS` while the task still blocks others, so it must be `reopen`ed / have its dependencies changed first.

### 4.3 File handoff report (the realization of v1.0 §7.4, and a key reinforcement of this design)

A compressed report loses detail, and detail must not live only in session logs. **A file must be written after every small task block completes**:

```
<workspace>/.dsh-swarm/reports/<small_task_id>.md
```

The front-matter states the markers, and the body carries the full evidence:

```markdown
---
small_task_id: task-7
big_task_id: T2
assignment: worker-api-1
status: done
verify_command: pnpm vitest run src/api
---
## Changes
- src/api/routes.ts: added the GET /items route
## Decisions
- pagination takes cursor rather than offset (reason…)
## Acceptance evidence
$ pnpm vitest run src/api → 12 passed
## Open items
- error-code mapping pending alignment with the T3 frontend
```

This design solves three things at once: cross-wave context transfer (the next block's worker reads the file directly instead of relying on the Lead to relay it), a backstop for memory leakage (the information lives in the file, not in memory), and later human review (the panel can locate it directly).

**Write path and sandbox discipline** (otherwise this design fails silently under restricted deployments):

- Writes must go through `ctx.fs` (`writeText` / `editText`), not `node:fs` directly — the compositional filesystem hangs the sandbox policy, the observation policy and the "read before write" policy on this layer; bypassing it bypasses every policy.
- The target directory is a **workspace-relative path** (default `.dsh-swarm/reports`), resolved against the Lead session's `cwd` (`SessionHeader.cwd`).
- The current deployment's file policy is `workspace-write` (only the session workspace can be written), so **nothing outside the workspace is ever written**; if the deployment changes to a read-only policy, writing to disk will fail — in that case `swarm_task_complete` must **degrade to "report as usual without persisting the file"** and leave `report_path` empty; never drop the task conclusion just because the handoff report cannot be written.
- `.dsh-swarm/` should be added to the workspace `.gitignore` (it is a one-off handoff record, not source code).

---

## 5. Visualization: active-session management area

> ### ⚠️ REMOVED (v0.2.0) — read this before implementing anything in §5
>
> **The panel has been removed. The client half now registers no UI slot at all.**
>
> **Reason**: the panel's data source was `GET /api/swarm/board`, registered on the host half by `src/host-route.ts`. That file was deleted during the file-driven rewrite, so nothing registers the route any more — and re-registering it requires `ctx.webServer`, which is **not reliably resolvable from this plugin's fiber**. Measured across several boots: one `ROUTE REGISTERED`, the rest `ROUTE SKIPPED webServer not mounted`. The route cannot be restored on the current foundation.
>
> **Symptom that forced the decision**: the header button was still present (its slot registration lived in the client half, which the host-side cleanup did not touch), but it opened a panel showing *"board unavailable"* — a button advertising a capability the plugin could not honour. The button was worse than no button.
>
> **What was removed**:
>   - `src/client/index.ts`: the `conversation.session.header.actions` registration (`id: 'swarm-scheduler'`, order -25), the `SwarmPanel` component, the `BoardPayload` shape, the `/api/swarm/board` polling, the `phaseOf` mapping, and the `inject = ['slots']` declaration. The file is now an inert stub (≈6 lines of code) that exports `name` and an empty `apply`, so the client entry point stays valid without contributing anything.
>   - The client bundle shrank from **14,863 → 1,241 bytes**.
>   - `tsconfig.json` now includes the client file, so it is type checked like the rest. (It previously could not be: the old version imported `ClientContext` from `@deepseek-ai/dsh-client-runtime/client`, no published version of which matches this runtime, so `tsc` failed with `TS2307` — which is why the file had been excluded from the include and went unchecked.)
>
> **Status**: the panel is an **optional visualisation layer** (§5 is not part of the scheduling contract; the six `swarm_*` tools work without it). It should be re-added **only after the data-source problem is solved** — a resolvable `webServer` route, or preferably a **tool-driven read path**, since the file pool is already the single source of truth and its tools are reachable from both halves' callers.
>
> Everything below (§5.1–§5.4) is retained as the **design record for that future restore**, not as a description of the current build.

### 5.1 Mount point (verified to exist)

Session page-header action slot: **`conversation.session.header.actions`**

- kind: `list`, scope: `session`, `replaceRisk: none`
- Registration entry: `{ name, id (required, your own unique id), order?, label? }`
- Existing occupants: `subagent-catalog` (order −30, registrant `mf`), `agent-preset` (−10), `job-list` (20)
- This plugin takes `id: 'swarm-scheduler'`, `order: -25` (right next to subagent-catalog; both are "look at sub-sessions" entries)
- Components can use the standard props: `useSession`, `useSessions`, `useSessionStatus`, `sessionId`, `useProjection`, etc.

> Key discipline: **you must use your own id**. The slot contract reads: "a fresh id is added beside the shipped entries, while reusing a shipped id puts you in THAT cell and replaces it". Using `subagent-catalog` would **replace the built-in button**.

### 5.2 Panel information architecture (the realization of v1.0 §5.1)

```
┌ header: ⑤ Active sessions (badge = number of assignable blocks in the ready pool)
└ click → side overlay (shell.overlay or a self-rendered panel)
   ├ search box      filter by small_task_id / subject / big_task_id / ownerName
   ├ pool summary bar  ready N · in_progress M · completed K · workers idle/total
   ├ ① swimlane view    grouped by big_task_id, rows sorted by small_task_id within a group;
   │                 each row: status dot · [task-7] title · ownerName · revision · warning icon
   ├ ② active sessions (pinned, collapsible)
   │                 roster members: name · status(running/inactive/provisioning/failed)
   │                 · current small_task_id in hand · open-session button
   ├ ③ unclaimed ready pool   rows with ready=true, marked "assignable immediately"
   └ ④ conclusions/handoff reports  read the front-matter list of .dsh-swarm/reports/*.md + open the full text
```

- **Active pinned on top + collapsible groups**: ② is expanded and pinned by default; ③ appears only when non-empty.
- **Status display**: running/done/abnormal mapped onto `TeamMemberView.status` + task `status`, with a live activity indicator (polling).
- **Batch archiving (v1.0 §5.1)**: use the ready-made client capability `ctx.uiWorkspace.archiveSession(sessionId, { stopActivity })`. **Archive only, never delete DSH sessions**, consistent with the design requirement.

### 5.3 Panel data channel (the part that must be built new)

Problem: the truth about the ready pool lives on the **host** side (`ctx.agentTeams`, which needs live Agent credentials), while the panel lives on the **browser** side. There has to be a read channel.

**Option A (recommended, simple and controllable)**: the host half registers a **trust-check-protected** read-only HTTP route.

```ts
ctx.webServer.register({
  kind: 'exact',                       // 'exact' | 'prefix'
  path: '/api/swarm/board',            // must carry the plugin prefix: a duplicate (kind,path) throws
  handler: async (req, res) => {
    // Key: a custom web route does not go through Connection's trust check by default, so you must run it yourself
    const admitted = ctx.connection.admit({ headers: req.headers })
    if ('rejection' in admitted) {
      res.writeHead(admitted.rejection).end()
      return
    }
    res.writeHead(200, { 'content-type': 'application/json' }).end(JSON.stringify(view))
  },
})
```

Security points (otherwise this is an **unauthenticated information-disclosure surface**):

- The JSDoc of `ctx.webServer.register` only covers route occupancy, **not authorization** — it will not run Host/Origin checks or browser login validation for you.
- The correct approach is to call **`ctx.connection.admit({ headers })`**: its description is "Admit one request: it passes `requestRejection` and speaks for the operator, or it is refused with that status", returning `{ peer }` or `{ rejection: 401 | 403 }`. The description of `requestRejection` is exactly "Apply Connection's Host/Origin checks and browser authentication **to another Web route**" — it exists for this very scenario.
- A precedent of the same kind: `dsh-session-fork` explicitly declares **authority `loopback`** when building its own RPC channel. This plugin follows that discipline: **read-only, only this session's data, and it must pass admit**.
- If the deployment is reachable at a LAN-accessible address, a route that skips admit exposes the task board, file paths and member names to anyone on the same network segment — this goes into the implementation checklist and is not optional.

Remaining details:

- The signature of `WebRoute.handler` is **Node-native**: `(req: IncomingMessage, res: ServerResponse) => void | Promise<void>` (note that the `ServerResponse` name in the type table is taken by Cordis's RPC types; the actual implementation treats it as a Node res: `writeHead` / `end`).
- Registering the same `(kind, path)` twice **throws** ("route patterns are a composition-level contract"), so the path must carry the plugin prefix, and the path itself is configurable (`boardRoutePath`).
- The client reads it with a plain `fetch('/api/swarm/board?sessionId=…')` (same origin; the browser's session token is attached by the Connection layer) and refreshes by polling every 2s; no typert/@Remote generated schema is needed, avoiding out-of-tree build pitfalls.

**Option B (optional, if isomorphism with the kernel panel is wanted)**: copy the shape of `@deepseek-ai/dsh-experimental-client-ui-agent-team` — the host half registers a service decorated with `@Remote`, and the client half declares package names such as `@deepseek-ai/dsh-api-session-controller` in `dsh.client.inject` to obtain it. Cost: it needs typert-generated schema records, and a self-contained out-of-tree build is considerably more complex.

**Explicitly not done**: do not try to have the panel read `.dsh-swarm/` files directly without going through the host — the browser has no workspace filesystem; `workspaceFiles` is a host Remote service.

### 5.4 Differences from `dsh-subagent-workspace-ui` (per v1.0 §5.2)

> Name correction: the `dsh-subagent-ui` written in the v1.0 draft **does not exist on npm**; the corresponding repository `miuzel/dsh-subagent-ui` actually publishes under the name **`dsh-subagent-workspace-ui`** (1.10.0).

- Same: collapsing active groups, search filtering, batch archiving.
- New: ① swimlane view + ③ unclaimed ready pool + pool summary bar — **the panel is linked to the ready pool**, which is what v1.0 requires: "the panel directly shows how many ready tasks remain in the pool and which Agents are currently idle".
- Mount-point difference: `dsh-subagent-workspace-ui` **shadows the built-in page-header slot** (it injects `-ui-subagent`); this plugin requires **sitting side by side under its own id**, neither shadowing nor replacing built-in buttons (the slot discipline of §5.1).
- Data-source difference: it keeps archive/classification state only in browser `localStorage` and **does not write session logs**; this plugin's pool truth lives on the host side and the panel is only a view (§5.3).

---

## 6. Marker system

### 6.1 Where the three marker layers live

| Marker | Carrier | Searchability |
|---|---|---|
| `big_task_id` | `subject` prefix `[T1] ` | after a full `team_task_list`, the plugin groups by regex; the panel groups by prefix |
| `small_task_id` | kernel `TeamTaskId` (`task-N`) | native primary key, naturally unique, monotonic and CAS-able |
| `assignment` | kernel `ownerName` (`lead` or a member name) | native field, persisted with `team/task` events |

**Why `big_task_id` goes in `subject` rather than `description`**: panel search, human scanning, and `team_task_list`'s `subject` filtering are all more direct; the 200-character `subject` limit is also enough (the prefix is ≤ 18 characters).

**Optional strengthening**: with Config `strictGroupPrefix: true`, `swarm_plan` rejects any `subject` whose prefix does not match `^\[[A-Za-z][A-Za-z0-9_-]{0,15}\] `, turning a soft convention into a hard check.

### 6.2 Later inspection (the three questions of v1.0 §6.2)

| Need | Implementation |
|---|---|
| Completion status of all small blocks under one big task block | `team_task_list` → the plugin groups by `subject` prefix → `{ [T2]: { total, done, in_progress, pending, ownerNames[] } }` |
| Which sub-session completed a given small block | `TeamTaskView.ownerName` (+ the `assignment` in the `.dsh-swarm/reports/<id>.md` front-matter) |
| Which blocks in the pool are still unclaimed | `listTasks().filter(t => t.ready)` |

### 6.3 Prompt injection (the only global injection point; scoping must be handled)

`ctx.systemPrompt.section({ name, order, text, interpolate? })`:

- Registering on the **global ctx** → it enters **every** agent's system prompt, **including workers**. If you simply write "you are the dispatcher, maintain the ready pool", workers will try to act as team lead (recursive dispatch).
- Therefore: register **one** section, with `text` in **function** form, deciding the role from `context.scope` and returning the matching protocol:

```ts
export const SCHEDULER_ORDERS = { lead: 450, worker: 460 }   // exact values tuned per deployment

ctx.systemPrompt.section({
  name: 'swarm-scheduler-protocol',
  order: 450,
  text: (context) => {
    const agent = context.scope ? ctx.agents.get(context.scope as never) : undefined
    return agent && isLead(agent) ? LEAD_PROTOCOL : WORKER_PROTOCOL
  },
  // interpolate defaults; this section references no variables and stays plain text to reduce the assembly-failure surface
})
```

This must be verified: whether `AssembleContext.scope` can reliably resolve the current agent (the scope of `assemble({ scope })` is `ScopeKey = object`, so spike-3 must confirm its correspondence with `agent.ctx`). **Before that verification, the fallback** is to inject only LEAD_PROTOCOL and deliver WORKER_PROTOCOL verbatim through `spawn_teammate`'s initial prompt (each worker's assignment carries its own discipline clauses) — this fallback has zero risk, and **v1 is advised to take the fallback first**.

### 6.4 Persistence (correcting the path assumption of v1.0 §6.2)

- **Source of truth**: team tasks and members are events such as `team/task` in the Lead's session log, projected by the session projection, and are **already persistent + replayable**. After DSH restarts, `team_task_list` can still read the pool.
- **The `workspace/.agent-teams/` directory mentioned in v1.0 is not part of the kernel runtime** (that is file persistence built by the third-party plugin `@nanmicoder/dsh-agent-teams`). If a human-greppable mirror really is needed, this plugin may **additionally** write a `.dsh-swarm/board.json` snapshot, but it must be labelled "derived view, not the source of truth" and must never serve as the basis for dispatch decisions.
- The `workspaceChanges` service can provide a workspace-change summary/diff for each session — the panel's "output" column can use it directly instead of computing its own diff.

---

## 7. Memory isolation problem (an actionable plan)

### 7.1 Fact check

- The Cordis **service catalog of DSH contains no memory service** (no memory-type service exists in the full `Service.listService` catalog). Memory is not part of this plugin's contract surface.
- Therefore, the "attach `branchId` metadata to memory entries" of v1.0 §7.3 **cannot be implemented directly inside this plugin**: the plugin has no memory write channel, so it cannot inject metadata.

### 7.2 Primary plan: replace memory passing with the filesystem (v1.0 §7.4)

This is the plan this design adopts, already defined in §4.3:

1. Each small block produces one `.dsh-swarm/reports/<small_task_id>.md` (front-matter carries `big_task_id` / `assignment`).
2. The assignment **explicitly lists** the upstream handoff-report paths that the small block must read; the worker reads them itself, without the Lead relaying.
3. The worker's initial prompt hard-codes one sentence: **"Work only from the assignment and the handoff reports; do not rely on any cross-session memory."**
4. `context: 'fresh'` guarantees that the Lead's history is not inherited.

Benefit: even if memory gets crossed, the key information is still in the files (the exact wording of v1.0 §7.4), and it **does not depend on any unverified memory API**.

### 7.3 Optional strengthening (if a memory service exists later)

- **Branch-marker injection**: after `spawnTeammate`, write `big_task_id`/`small_task_id` into that worker's session metadata; if the memory service supports filtering by session, isolating by session is more thorough than tagging.
- **Self-check cross-validation**: before starting, the worker checks "does the information I cite come from this block's handoff report?"; the `evidence` field of `swarm_task_complete` requires file paths — if the evidence points only at "memory", the plugin emits an `UNSOURCED_EVIDENCE` hint at render time. This is a soft correction, in line with the positioning of v1.0 §7.3.
- **Hard correction** (rewriting memory-ownership markers) is not done: it exceeds authority and is irreversible.

---

## 8. Composition with existing plugins (verified against the actual npm listing)

> **Package-name corrections (important: the names used in the v1.0 draft cannot be found on npm)**:
> - The **actual published name of `dsh-agent-teams` is `@nanmicoder/dsh-agent-teams`** (latest 0.1.23).
> - `dsh-subagent-ui` **does not exist on npm (404)**; the repository `miuzel/dsh-subagent-ui` actually publishes as **`dsh-subagent-workspace-ui`** (latest 1.10.0).
> - **None of these four plugins depends on the kernel's `@deepseek-ai/dsh-experimental-agent-team`** (checking the `dependencies` + `peerDependencies` of 0.1.23 / 0.3.0 / 1.10.0 / 0.1.0 one by one, none has that edge). So "reuse the shared scheduler of dsh-agent-teams" is, factually, conflating a **kernel service** with a **third-party plugin**.

| Original design reference | What that plugin actually does (verified) | What this plugin reuses | What this plugin adds |
|---|---|---|---|
| `dsh-session-fork` 0.3.0 | Builds its own git-like branches: `storageDomain` domain `dsh_session_fork` / table `branches` (**not** a workspace dot-directory); 8 tools (`branch_create`/`branch_adopt`/`squash_into`/`rebased_into`/`send_message_by_branch` etc.); a `conversation.view` slot + the `/dsh-session-fork` RPC channel | the **semantic positioning** of "main branch as secretary, sub-branches independent, compressed reporting"; and the pattern of "using `ctx.storageDomain` for plugin-owned persistence" (this plugin follows it when it needs to store swimlane metadata) | two-layer decomposition + ready pool; the dispatch unit changes from "branch" to "**shared task block**" |
| `@nanmicoder/dsh-agent-teams` 0.1.23 | Lead + continuable members, dependency-aware task DAG, **13 `agent_teams_*` tools**, an `/agent-teams` command, a Web panel; state lands in `<workspace>/.agent-teams/<teamId>/team.json` + `inbox/*.jsonl`; uses `ctx.subagents.startContinuable()` / `followup()` / the **`agent/status` event** | **Paradigm confirmation**: it proves that "DAG task board + member inbox + event-driven dispatch" is a viable route, and that `agent/status` is the dispatch trigger of that era (this design adopts the same mechanism in §3.5.1). Its `.agent-teams/` directory is exactly the source of the v1.0 draft's §6.2 memory | **Shared dispatch is delegated to the kernel service** (no self-written DAG/inbox/scheduler); adds "enforcement that the main Agent never claims work", "swimlane grouping" and "stale-assignment repair" |
| `dsh-subagent-workspace-ui` 1.10.0 | A pure Web client plugin: a 🧩 Subagents header button + a searchable manager (search/sort/group/classify/batch archive/pause-resume/live stream); **shadows the built-in page-header slot**; state is stored only in browser `localStorage`, **never in session logs**; no tools | the **interaction paradigms** of collapsing active groups, search filtering and batch archiving; the subscription-release discipline of `sessions.retain(target,{source})` + `reference.binding.eventSource` + `release()` | sits side by side under its **own id** instead of shadowing the built-in button; panel data comes from the host (pool truth), not merely from a local cache |
| `dsh-codex-ultra-mode` 0.1.0 | `/ultra` dynamic multi-agent: only after activation does it inject 3 scoped tools (`spawn_agent` / `followup_task` / `wait_agent`), reusing the native `send_message`/`interrupt_agent`/`list_agents`; `subagent/start`/`end` events; **pure host, no UI, no on-disk state**; config includes `maxConcurrentSubagents=3` / `maxDepth=3` / `maxTotalSubagents=12` / `childDenyTools` / `singleWriter` | the config semantics of "**fixed concurrency cap + subagent tool denylist + single writer**" (§10.5 Config already aligned); and the practice of "injecting the tool surface on demand" | a **fixed pool of small task blocks** (build the pool first, then assign), rather than just-in-time decomposition; and it must persist handoff reports (it does not, which this design adds in §4.3) |

**Key conclusion**: `@nanmicoder/dsh-agent-teams` and this plugin are **two implementation routes for the same problem**:

- It: implements its own DAG + inbox + scheduler + `.agent-teams/` file persistence.
- This design: **reuses the kernel `ctx.agentTeams`** (the DAG lives in session logs, atomic claim is CAS, the roster is the source of truth for members), turning only "pure dispatch discipline + swimlanes + panel linkage" into a plugin.

Why the latter instead of the former: the kernel service's task-board state is **replayable from the same source as the session log**, so there is no two-way state-synchronisation problem of "file truth vs session truth"; and a worker must be created by `spawnTeammate` to enter the roster and to be assigned via `reassign` (last row of the §0 table).

---

## 9. Biggest advantage (conclusion retained)

It turns people looking for work into **work looking for people**.

- `dsh-session-fork` solves "a clean main branch and independent sub-branches".
- This design solves "maximum sub-branch utilisation": while the big block in A's hands is unfinished, B and C do not sit idle — the pool always holds ready, complete **small** blocks with declared dependencies and write scopes.
- The kernel provides atomic claiming (no duplicated work) + `blockedBy` (no idle waiting); this plugin adds **active assignment** (workers do not have to find work themselves) + **stale-assignment repair** (an assignment that never ran can still be detected).

---

## 10. Plugin skeleton (ready to implement)

### 10.1 Package and file layout

```
dsh-swarm-scheduler/
├─ package.json                 # both host + client faces; dsh.client + dsh.bundle.patch are both required
├─ cordis.patch.yml             # one inserted line (referenced by package name)
├─ tsconfig.json
├─ tsdown.config.ts             # client half: cjs + __ModuleLoader__ banner/footer
└─ src/
   ├─ index.ts                  # host half: apply(ctx, config)
   ├─ config.ts                 # Schemastery Config
   ├─ board.ts                  # adapter layer over ctx.agentTeams (pure functions + CAS retry)
   ├─ protocol.ts               # LEAD_PROTOCOL / WORKER_PROTOCOL text
   ├─ tools/
   │  ├─ plan.ts  status.ts  dispatch.ts  claim.ts  complete.ts  report.ts  stop.ts
   │  └─ guards.ts             # forbids lead claim
   ├─ autodispatch.ts           # optional timed dispatch round
   ├─ handoff.ts                # reads/writes .dsh-swarm/reports/*.md
   └─ client/index.ts           # client half: header button + panel + fetch polling
```

### 10.2 Key `package.json` fields

```jsonc
{
  "name": "dsh-swarm-scheduler",
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".":            { "types": "./lib/index.d.ts",    "default": "./lib/index.js" },
    "./client":     { "types": "./lib/client.d.ts",   "default": "./lib/client.js" },
    "./package.json": "./package.json"            // omitting this entry makes the client bundle scan skip silently
  },
  "dsh": {
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-primitives",
        "@deepseek-ai/dsh-client-ui-workspace"
      ],
      "platform": "web"
    },
    "bundle": { "patch": "./cordis.patch.yml" }
  }
}
```

### 10.3 The host half's `inject`

```ts
export const inject = ['tools', 'agentTeams']   // if the latter two are missing the plugin stays PENDING (a legal state)
// optional dependencies use ctx.get(): subagents, systemPrompt, webServer, agents, fs, workspaceChanges
```

### 10.4 Tool inventory (7 tools, all host-side)

| Tool | Role | Kernel calls | Notes |
|---|---|---|---|
| `swarm_plan` | Lead | `createTask` × N | batch pool creation; `groups` + `small_tasks`; returns the `big→[small]` mapping; **partial failures can be resumed** (catch per entry, returning succeeded/failed details) |
| `swarm_pool_status` | both | `listTasks` + `listMembers` | ready pool, in-flight work, aggregation by swimlane, members and tasks in hand, `STALE_ASSIGNMENT` detection |
| `swarm_dispatch` | Lead | `reassign` + `sendMessage` | assign + wake; if assigned but not running, re-send the wake-up (idempotent) |
| `swarm_task_claim` | Worker | `get`+`update('claim')` | one CAS retry; **a call from the Lead is rejected** |
| `swarm_task_complete` | Worker | `sendMessage` + `update('complete')` | enforces the compressed-report fields; writes the handoff report file; routes `partial/blocked/failed` |
| `swarm_report` | both | `sendMessage` | a pure message with no task change (asking for missing input, Lead broadcasts) |
| `swarm_stop` | Lead | `interrupt` + optional `delete` | stops all/specified workers; `delete` is blocked by `TEAM_TASK_HAS_DEPENDENTS`, so dependencies must be resolved first |

### 10.5 Key code skeleton

**Tools (note that `exec.agent` is the authorization credential, and `exec.signal` must be honoured)**

```ts
import { defineTool } from '@deepseek-ai/dsh-tools'

ctx.tools.register(defineTool({
  name: 'swarm_task_complete',
  description:
    'Report and complete ONE claimed small task block. Call this exactly once per block, ' +
    'after the files are written and the verify_command has been run. ' +
    'Returns the committed task revision so the Lead can reconcile.',
  parameters: {
    task_id: { type: 'string', required: true, description: 'small_task_id, e.g. task-7' },
    expected_revision: { type: 'integer', required: true, description: 'Latest revision from swarm_task_claim' },
    status: { type: 'string', required: true, enum: ['done', 'partial', 'blocked', 'failed'] },
    summary: { type: 'string', required: true, description: 'Compressed outcome, <= 1500 chars' },
    files: { type: 'array', items: { type: 'string' }, description: 'Paths written or changed' },
    evidence: { type: 'string', required: true, description: 'Command output excerpt proving it works' },
    verify_command: { type: 'string', required: true, description: 'Exact reproducible verification command' },
    confidence: { type: 'string', enum: ['high', 'medium', 'low'] },
  },
  output: {
    schema: {
      type: 'object',
      additionalProperties: false,
      properties: {
        ok: { type: 'boolean' },
        task_id: { type: 'string' },
        revision: { type: 'integer' },
        code: { type: 'string', enum: ['completed', 'not_owner', 'stale_revision', 'invalid_state', 'summary_too_long'] },
        message: { type: 'string' },
        report_path: { type: 'string' },
      },
    },
    render: (_args, value) => [{ type: 'text', text: `${value.ok ? 'OK' : 'REJECTED'} ${value.task_id}: ${value.code} — ${value.message}` }],
  },
  async execute(args, exec) {
    const agent = exec.agent                       // authorization credential
    const team = ctx.agentTeams
    // 1) write the handoff report (persist first, so no information is lost)
    const reportPath = await writeHandoff(ctx, args, exec.signal)
    // 2) report first, then complete (so a failed complete still does not lose the conclusion)
    await team.sendMessage(agent, {
      target: 'lead',
      content: [{ type: 'text', text: renderReport(args, reportPath) }],
      signal: exec.signal,
    })
    // 3) CAS complete; on conflict, re-read once
    return completeWithRetry(team, agent, args, exec.signal)
  },
}))
```

**Forbidding the Lead from claiming work (two layers)**

```ts
// Layer one: the plugin tool rejects directly (returning a canonical value, not throwing)
if (isLeadAgent(ctx, exec.agent)) {
  return { ok: false, code: 'lead_must_not_claim',
           message: 'The scheduling Lead never claims task blocks. Use swarm_dispatch to assign this block.' }
}

// Layer two: intercept the kernel's own tool so the model cannot bypass the plugin
ctx.tools.guard((exec) => {
  if (exec.name !== 'team_task_update') return undefined
  const args = exec.arguments as { action?: string } | undefined
  if (!leadSessionIds.has(exec.agent.id)) return undefined
  if (args?.action === 'claim') return 'swarm-scheduler: the Lead must not claim task blocks; use swarm_dispatch'
  return undefined
})
```

> `ToolGuard` denies by returning a string ("a returned string denies the execution"). `exec.name` / `exec.arguments` / `exec.agent` all live on `ToolExecution`.

**Config (every value that may differ per deployment must be configurable)**

```ts
import Schema from '@deepseek-ai/schemastery'

export const Config: Schema<Config> = Schema.object({
  maxWorkers:              Schema.number().default(3),      // recommended ≤ maxMembers(16)
  maxTasksPerPlan:         Schema.number().default(60),     // recommended ≤ maxTasks(256)
  autoDispatch:            Schema.boolean().default(true),  // event-driven dispatch round
  autoDispatchFallbackMs:  Schema.number().default(60000),  // fallback timer (lost events / restarts)
  staleAssignmentSec:      Schema.number().default(180),
  maxSummaryChars:         Schema.number().default(1500),
  strictGroupPrefix:       Schema.boolean().default(true),
  handoffDir:              Schema.string().default('.dsh-swarm/reports'),
  boardRoutePath:          Schema.string().default('/api/swarm/board'),
  pollIntervalMs:          Schema.number().default(2000),   // panel polling (browser side)
  childDenyTools:          Schema.array(Schema.string()).default([]),  // narrows the worker tool surface
})
```

> The discipline for config values follows comparable plugins: `dsh-codex-ultra-mode` exposes `maxConcurrentSubagents` / `maxDepth` / `maxTotalSubagents` / `maxWaitMs` / `childDenyTools` / `singleWriter` / `barrierDrainMs` and so on, which shows that "concurrency cap + subagent tool denylist + writer uniqueness" is the recognised tunable surface for this scenario, and this design's Config aligns with it.

**The client half (header button + panel)**

```ts
export const inject = ['slots']

export function apply(ctx: ClientContext): void {
  ctx.slots.inject('conversation.session.header.actions', () => ctx.slots.register({
    name: 'conversation.session.header.actions',
    id: 'swarm-scheduler',     // must be its own id; do not reuse subagent-catalog
    order: -25,
    label: 'Swarm',
  }, SwarmPanelButton))
}
// inside the component, take sessionId from the standard props → poll fetch('/api/swarm/board?sessionId=...')
// archiving uses ctx.uiWorkspace.archiveSession(sessionId, { stopActivity: true })
```

**Three disciplines for the client half** (from the contract's prohibition list + `plugin_validate` observed warnings):

1. **Polling must live inside `useEffect` and return a cleanup function**; never write a bare `setInterval` — a client plugin's render failure "only lands in the browser console, invisible to both the model and the user" (`docs/client.md` §7.6), and such bugs are extremely hard to find.
2. The `exports` of `package.json` **must** include `"./package.json": "./package.json"`, otherwise the client bundle scan **skips silently** (no error, no UI).
3. `dsh.client` only decides "there is a browser bundle available for scanning"; it does **not** put the package into the composition; the insert line of `dsh.bundle.patch` must also be present.

> The three items above plus the slot-id discipline have already been exercised with `plugin_validate(kind='client')`: result `OK`, with only 2 warnings (`client-slots` reminding about the side-effect discipline, `client-authority` noting that the bundle scan is the final authority). The host half was exercised the same way: `plugin_validate(kind='tool')` gives `OK`, with 1 guard reminder.

---

## 11. The 4 spikes that must be verified before implementation

| # | Question | Why it must be verified | Fallback |
|---|---|---|---|
| 1 | Can an event callback / timer hold the Lead's live `Agent` as `caller` long-term (identity re-check with `ctx.agents.get(id) === agent`)? | Determines whether `autoDispatch` is viable | Turn `autoDispatch` off and degrade to pure Lead-driven operation (fully functional, just not automatic) |
| 2 | Does `agent/status` cover **teammates** (and not only ordinary agents)? The event is filtered by `Scoped<Agent>` scope, so we must confirm that a root-ctx listener receives the idle of a direct sub-session | Determines whether dispatch latency is "immediate" or "≤60s" | Use the `autoDispatchFallbackMs` fallback timer; the Lead side can still use `wait_agent` (≥10s) |
| 3 | Can `ctx.tools.restrict` narrow the tool surface on a worker's `agent.ctx`? | Determines whether the worker context is clean | Do not narrow; rely on the assignment's textual constraints + `childDenyTools` declared at `spawn` time |
| 4 | Can the text function of `ctx.systemPrompt.section` branch by role (the correspondence between `AssembleContext.scope` and the agent)? | Determines whether prompts are injected per role | Inject only the LEAD protocol; write the WORKER discipline into each assignment (the **recommended v1 path**) |

> Suggested spike order: 1 → 2 → 4 → 3. Spikes 1/2 determine the architecture; spikes 3/4 only affect the degree of optimisation.


## 12. Acceptance criteria

1. Pool creation: after `swarm_plan`, `swarm_pool_status` can list every small block, with correct `ready` and `blockedBy` semantics.
2. Atomicity: two workers concurrently `swarm_task_claim` the same `task_id` — **exactly one** succeeds and the other gets `stale_revision` or `already_claimed`.
3. Discipline: a Lead call to `swarm_task_claim` is rejected; a Lead call straight to the kernel's `team_task_update{action:'claim'}` is denied by the guard.
4. Utilisation: `swarm_pool_status` reports at any moment both "the number of ready assignable blocks" and "the number of idle workers available to take work"; when ready blocks exist while workers are idle, `swarm_dispatch` completes assignment + wake-up within a single call.
5. Stale assignment: artificially create the state "`in_progress` but the worker has no turn"; `swarm_pool_status` must report `STALE_ASSIGNMENT`, and re-sending the wake-up via `swarm_dispatch` restores it.
6. Reporting: an over-long summary in `swarm_task_complete` is rejected; the `blocked` status does **not** mark the task complete; the handoff report file is persisted with complete front-matter.
7. Panel: an independent button appears in the header (the built-in `subagent-catalog` is not replaced); the panel shows the pool summary, swimlane grouping and members' tasks in hand; search filters by `task-N` / `[T1]` / member name; archiving archives without deleting sessions.
8. Restart: after DSH restarts, `team_task_list` can still read the pool and owners (session-log persistence).

## 12.1 Three architectural defects found by measurement (recorded after the v0.1.5 concurrency verification)

This section records three architectural defects confirmed during the **2026-10-16 multi-worker concurrency test** (3 teammates × 6 tasks × dual-pool mirroring). None of them is an implementation bug; each is a **conflict between interface semantics and orchestration assumptions**: the code executes as designed and the guards reject correctly, but the coordination layer lacks an explicit rule.

Evidence sources: the cross-pool split of `small-3-1` / `task-2`, the `not ready to claim` rejection of `task-2`, and the missing mirror for `small-4-3`.

---

### Defect one: `reassign` and `claim` are mutually exclusive

**Symptom**

After the Lead pre-assigned a task with `team_task_update{action:'reassign', owner:'worker-a'}`, requiring that worker to run `team_task_update{action:'claim'}` was rejected:

```
Error: team task "task-2" is not ready to claim
```

In the same test batch, changing the approach to "skip claim and go straight to complete" succeeded on the first try (revision 2 → 3).

**Root cause**

`reassign` **already completes the claim** semantically: it atomically sets the task to `status: 'in_progress'` with `ownerName` = the named member, so `ready` evaluates to `false`. But the precondition of `claim` is exactly `ready === true`. The two actions **contend for the same status bit** on the shared board, so they are inherently mutually exclusive — it is not a question of ordering.

Note the distinction between two kinds of rejection:

| Rejection text | Meaning | Is it a conflict? |
|---|---|---|
| `not ready to claim` | state-class rejection: the task is already owned (via reassign or someone else's claim) | no, an idempotent outcome |
| `stale team task ... revision N; current is M` | CAS-class rejection: the revision held by the caller has expired | yes |

**Impact**

- If an orchestration script writes both "assign via reassign" and "worker claims on its own", **the second step is bound to fail**;
- The failure is **deterministic** and does not depend on concurrency, so a single-task scenario hits it too (this run was a single-task pre-assignment);
- Because the error text does not point at the true cause, it is easily misread as a concurrency race, leading to wrongly added retry logic (retries are useless, because the state never rolls back).

**Recommendation (choose one, do not mix)**

- **A. Assign via `reassign`** (Lead-driven): after the Lead assigns, the worker `complete`s **directly**, skipping `claim`. Suits static allocation where "the Lead knows exactly who should do what".
- **B. Self-claim via `swarm_claim`** (worker-driven): the Lead only creates tasks without assigning, and workers grab from the ready pool themselves. Suits the dynamic load balancing of "work looking for people".

Mixing the two is the direct cause of the pitfall hit in this run. If a hybrid "pre-assign + self-claim" mode really is needed, then **use A for the shared board and B for the file pool** (since the two pools are independent — see defect two), and the orchestration script must explicitly state which pool takes which path.

---

### Defect two: no cross-pool mutual exclusion

**Symptom**

Two records of the same logical task were **half-taken by different workers**:

```
File pool small-3-1 : completed by worker-c     ← won by free pulling
Shared board task-2 : completed by worker-a     ← pre-assigned via reassign
```

`worker-c` clearly observed this split while pulling and voluntarily backed off ("the same piece of work was half-taken by different workers in the two stores; there is no cross-store mutual exclusion").

**Root cause**

The file pool and the shared board are **two completely independent stores and indexes**, differing in granularity and mechanism:

| | File pool | Shared board |
|---|---|---|
| Storage | `.dsh-tasks/<task_id>.json` | in-memory state of the `agentTeams` service |
| Mutual-exclusion primitive | `<task_id>.lock` (exclusive creation via `openSync('wx')`) | `revision` CAS |
| id space | custom (`small-3-1`) | kernel-generated (`task-2`) |
| Dependency expression | `blocked_by` (a file field) | `blockedBy` (a kernel field) |

`swarm_claim` locks a **file**, while `team_task_update` locks **shared-board state**; neither knows about the other, so **no cross-pool mutual exclusion or transaction exists**.

**Impact**

- The same task may be half-processed by two workers, **duplicating consumption** (in this run it caused no damage because the task was read-only and had no side effects);
- **Split attribution**: the two pools record different executors, so an audit cannot answer "who did it";
- **Dependencies cannot cross pools**: the file pool's `blocked_by` cannot constrain dispatch on the shared board;
- **Current mitigation**: the `invalid_state` guards of `swarm_claim` / `swarm_complete` (`is already completed`) catch **result overwrites** — in this run `worker-a`'s claim/complete on the already-completed `small-3-1` were both rejected, so **no second write occurred**. But the guard only prevents duplicate writes; it does **not** prevent duplicate execution.

**Recommendation: pick a single source of truth**

- **Shared board as authority**: the Lead mirrors, and workers use **only `team_task_*`**; the file pool serves merely as a Lead-side persistence snapshot (the `swarm_*` tools are not exposed to workers).
- **File pool as authority**: workers use **only `swarm_*`**; the shared board is used only for "work looking for people" dispatch and wake-up, and no trace on the shared board is required after completion.
- If dual writing really is needed, the Lead side must implement **single dispatch authority**: only the Lead writes the shared board, workers write only the file pool, and the Lead moves state between them — elevating cross-pool consistency from a "convention" to a "responsibility held exclusively by the orchestrator".

The lesson from this run: **with dual-pool mirroring and no mutual-exclusion mechanism, consistency depends on worker self-restraint**, and self-restraint does not hold when workers act independently.

---

### Defect three: blocked tasks cannot have a mirror pre-created

**Symptom**

`small-4-3` (`blocked_by: [small-4-2]`) was **skipped** during the Lead's mirror-creation phase; the shared board only ever held `task-1…task-6`, with **no mirror for it**:

```
worker-a's independent observation: "the shared board only has task-1…task-6, with no mirror task for small-4-3 (it should be task-7, but it does not exist)"
```

**Root cause**

The two readiness judgements are **two independent implementations**:

- File pool (this plugin): `ready ⇔ status === 'pending' && every entry in blocked_by is completed`
- Shared board (kernel): `ready ⇔ status === 'pending' && all blockedBy are complete`

The Lead's mirroring step takes the **file pool's `swarm_ready` output** as its input (mirroring only tasks that are "currently ready"), so **blocked tasks can never enter the mirroring flow** — until they become ready themselves, and by then the Lead is usually no longer inside a dispatch loop (in this run the Lead did not re-mirror between the two dispatch rounds).

**Impact**

- **Blocked tasks effectively fall outside the mirroring system**: `small-4-3` was eventually completed by `worker-b` in the file pool, with no corresponding record on the shared board, so **the cross-pool ledger stops balancing**;
- Combined with defect two the consequences amplify: when one side lacks a record, the other side's attribution cannot be cross-validated;
- The acceptance criterion "the two pools are eventually consistent" is **structurally unreachable** whenever dependency tasks exist.

**Recommendation (choose one of the two)**

- **A. Let the shared board carry dependencies too**: have `team_task_create` accept `blocked_by` and create the full mirror at creation time (including blocked tasks), with claimability governed by the kernel's `ready` judgement. Mirroring then becomes one-off and independent of blocking state. **First confirm the kernel's level of support** (whether it accepts cross-pool ids and whether mirror tasks must already exist).
- **B. Accept the delay of "mirror only when ready"**, but add a **remedial rule**: before every dispatch round the Lead re-runs `swarm_ready` and fills in ready tasks that are not yet mirrored; and **at wrap-up, treat the file pool as authoritative** when checking the shared board for omissions.

No remedy was applied in this run, so the gap persisted until wrap-up — hence this defect **remains an open item in the document**, not a fixed one.

---

### 12.1.1 The shared lesson of the three defects

All three point at the same structural fact: **this system has two independent state machines (file pool / shared board), and the coordinator (the Lead) has no single dispatch authority**.

- Defect one: two **actions** contend for the same status bit on the same state machine;
- Defect two: there is no mutual exclusion or transaction between the two **stores**;
- Defect three: two **readiness judgements** leave a blind spot in the mirroring flow itself.

Therefore, until a "single source of truth" is chosen, any dual-pool orchestration can rely only on the orchestrator's discipline, and discipline cannot be enforced by the system. **The next architectural decision point is exactly this: choose one, rather than patching further.**

## 12.2 Architectural decision: route B (file pool as authority)

**Decision date**: 2026-10-16 · **Applies to**: plugin ≥ v0.1.6 · **Basis**: the three measured defects in §12.1

### 12.2.1 Decision and rationale

**Chosen: route B — the file pool is the single source of truth for dispatch. The shared board degrades to an optional kanban view and takes no part in dispatch.**

There is only one reason, but it determines everything else: **the core goal is "work looking for people".** The file pool's trio forms exactly that chain:

| Stage | Tool | Semantics |
|---|---|---|
| Readiness judgement | `swarm_ready` | who may work |
| Atomic self-claim | `swarm_claim` | work actively lands in a worker's hands |
| Reporting | `swarm_complete` | the result returns to the pool |

The shared board's `reassign`, by contrast, is **the Lead assigning work**, the opposite direction — that is "people looking for work". The two are not two implementation paths for one goal, but **two different goals**. If the goal is "work looking for people", the assignment stage must not be triggered by the Lead.

**Rejected route A (shared board as authority)**: its dispatch is driven by the Lead's `reassign`, with workers accepting passively. That route could make the shared board the source of truth, but it turns "work looking for people" back into "people looking for work", conflicting with the project goal.

**Why this decision dissolves the defects rather than bypassing them**:

- **Defect one (reassign and claim contending for a slot) disappears**: under route B the Lead **no longer calls `reassign`**, so two actions never contend for the same status bit. Claiming simply does not happen on the shared board.
- **Defect two (no cross-pool mutual exclusion) disappears**: mutual exclusion can only arise for a resource **dispatched from two places at once**. Under route B the shared board **takes no part in dispatch** (it accepts no claim and performs no assignment), so the same task cannot be half-taken by two pools.
- **Defect three (blocked tasks cannot have a mirror pre-created) disappears**: dependency judgement is handled entirely by the file pool's `blocked_by`, and **mirroring no longer carries readiness semantics**. Whether a mirror includes blocked tasks becomes a purely display question (see §12.2.4).

**Key precondition (it must hold, or this decision is void)**: the five `swarm_*` tools are **visible and writable** to workers. This was confirmed by measurement on 2026-10-16: the teammate tool surface includes `swarm_plan` / `swarm_ready` / `swarm_claim` / `swarm_complete` / `swarm_status`, and all six tasks `small-3-1`, `small-3-2`, `small-3-3`, `small-4-1`, `small-4-2`, `small-4-3` were successfully claimed + completed by workers themselves.

### 12.2.2 The Lead's responsibilities (only three things)

1. **Create the pool**: `swarm_plan` writes into the file pool — this is the authoritative task definition (including `blocked_by`, `write_scopes` and acceptance criteria).
2. **Wake workers**: send one `send_message` to each `inactive` worker (the message need only point at "go to `swarm_ready` and find work"). **This is the Lead's only driving mechanism.**
3. **(Optional) create kanban mirrors**: when a panel/visualisation is needed, use `team_task_create` to create shared-board entries for tasks that are **currently ready**.

**The Lead explicitly does not**:

- ❌ call `team_task_update{action:'reassign'}` to assign work (that is route A's action)
- ❌ call `swarm_claim` / `swarm_complete` (those are the worker's job; doing them on the worker's behalf would mask whether "work looking for people" really holds)
- ❌ tell a worker "you go do task-X" (the wake-up message gives the method only, never a specific task — who gets which task is the outcome of `swarm_claim`'s atomic race)

### 12.2.3 The worker's responsibilities (a four-step loop)

1. `swarm_ready` — check the currently ready tasks
2. `swarm_claim` — atomic self-claim (`<task_id>.lock` exclusive creation; if you lose the race, move on to the next one — `already_claimed` is a normal outcome, not an error)
3. Execute the task
4. `swarm_complete` — report the result summary

**Wake-up flow**: Lead `send_message` → worker wakes → runs `swarm_ready` itself → `swarm_claim` → executes → `swarm_complete`. Workers do **not** need to coordinate with each other or look at the shared board; all collaboration happens through the file pool's atomic operations.

### 12.2.4 Handling defect three: the mirroring policy

Under route B the shared board **carries no readiness semantics**, so the mirroring policy is a pure display question; take the simplest rule:

**Mirror only tasks that are "currently ready"; blocked tasks are not mirrored.**

- Basis: the panel exists to show "work in progress / work available to claim", while a blocked task is neither claimable nor progressing at that moment, so mirroring it has no informational value;
- Consequence: blocked tasks **cannot be seen** on the panel. This is a **known and accepted** display incompleteness, not a defect — because it no longer affects any dispatch decision.
- If a complete kanban is needed later, the correct approach is to let `team_task_create` support `blocked_by` and create the full mirror in one call, **but that is not a current requirement**.

### 12.2.5 Corresponding plugin-side changes (v0.1.6)

Route B requires the plugin to **not depend on the team board**, so `inject` narrows from `['tools','agentTeams','agents','fs']` to **`['tools','fs']`**:

- `agentTeams` / `agents` are **used zero times** in the code (verified across the whole file: they appear only in comments). Declaring a service that no code reads is exactly the residue of assumptions such as "workers will use `reassign`" — the dependency exists only in the declaration.
- The implementation logic of the five tools is **unchanged** (the core behaviour of `swarm_plan` / `swarm_ready` / `swarm_claim` / `swarm_complete` / `swarm_status` is identical to v0.1.5).
- The shared-board mirroring feature is **retained** (for panel display), but the plugin no longer owns it and it no longer takes part in dispatch.

### 12.2.6 Risks this decision does not cover

1. **Single-process degradation**: when `ctx.fs` is refused by the sandbox, task writes fall back to `node:fs` (every return is marked `degraded`). Cross-process mutual exclusion is still guaranteed by `.lock` files, but **the fallback path bypasses `ctx.fs`'s version observation**. The file pool is now the single source of truth, which amplifies this risk — if a multi-process deployment happens later, it must be re-evaluated.
2. **Observability without panel-driven events**: the Lead can watch progress only through `swarm_status`; there is no event push. With a large number of tasks, the Lead must poll actively.
3. **Unverified**: the worker's `swarm_plan` permission. Measurement confirms that workers have the tool, but whether workers *should* be forbidden from creating pools has **not been tested**. The current convention is "only the Lead creates pools", enforced by discipline rather than by a guard.
4. **Read-only snapshots go stale**: the file pool records the **task definition**, and if a task's `description` hard-codes an "expected value" (e.g. "this file should be 31033 bytes"), that expected value expires as artifacts are rebuilt — the task record itself never updates, so **the record no longer matches reality**.
   - **Measured this time**: the description of `small-3-1` required checking the byte count of `lib/index.js`; that artifact was rebuilt during the worker's check (31033 B / 4-key `inject` → 31009 B / `inject = ["tools","fs"]`), and the file-pool record promptly went stale.
   - **Recommendation**: make later task `description`s say "**report the measured value**" instead of "**verify that it equals some value**". The former is always true; the latter depends on a mutable external fact. When an assertion is needed, the source of the measured value should be written into the description as well (for example, "as of git commit or version X").
5. **`Get-Content` line counts are untrustworthy (an engineering caveat; see appendix A for details)**: if `Get-Content` is used to count the "lines" of a UTF-8 file during acceptance, the result is **systematically too small** — in this measurement the same file reported 786 against a true value of 1045. Any check involving line or character counts must use `-Encoding UTF8` or the LF byte count, otherwise the acceptance conclusion rests on a wrong number.

> The first two came from the concurrency verification (the measurements in §12.1); the latter two came from the route-B closed-loop verification. All four belong to **"the gap between the record and reality"** — different manifestations of one class of risk.

6. **Members cannot be removed once created**: among the 11 methods of `ctx.agentTeams` there is **no member-deletion path at all** — no `remove` / `dismiss` / `release` / `deleteMember` / `evict`. Once a member is created by `spawnTeammate` it enters the roster, and `interrupt` can only abort its current turn (its exact description: `Interrupt one live teammate turn without clearing its pending inbox`); the member itself remains. `TeamMemberView` has only 9 read-only fields (`id` / `name` / `role` / `status` / `description` / `provider` / `context` / `model` / `diagnostics`), of which `status` is a four-state observed value rather than a settable property, and **there is no `createdAt` or `parentSessionId`**.
   - **Impact**: the roster **only grows**. In this measurement the six members `worker-a` through `worker-f` stayed on the roster across several restarts, all `inactive` yet impossible to clear. The only cleanup path the service description offers is session-level: `agentTeams` is *"backed by the exact live Lead Session log"*, so members vanish wholesale when the **Lead session ends** (error code `TEAM_DISPOSED`).
   - **Countermeasure**: change protocol item 2 to **prefer reuse** — first `list_agents` to find `inactive` members and wake them with `send_message`, and only `spawn_teammate` when no member is idle. This controls the roster's growth rate but **cannot reclaim** already-created members.

7. **No reclamation after a task is claimed**: the five tools have no release / reopen / timeout reclamation. A task's `claimed` state **has no expiry mechanism**, so when the lock-holding worker disappears before finishing (interrupted, closed, crashed) the task is **stuck in `claimed` forever**, and **every downstream task whose `blocked_by` names it becomes permanently unreachable**.
   - **Measured this time**: after `small-6-1` was claimed by `worker-d`, that worker was closed before finishing; `small-6-1`'s `claimed_at` stayed at `2026-10-16T16:14:05Z` with an empty `result`, and **the whole pool's `small-6-3` could therefore never become ready**. The lock also **persists across sessions** (still there the next day) and does not disappear with any automatic cleanup.
   - **Impact**: this is a **single-point permanent block** — one vanished worker can freeze an entire dependency chain, and no tool can unlock it (file-pool tasks are hand-written JSON, and `team_task_update`'s `delete` only affects the shared board).
   - **Countermeasure**: **add a sixth tool, `swarm_release`** (v0.1.9). Behaviour: change `claimed` back to `pending` and clear `claimed_by` / `claimed_at`; a non-`claimed` state returns `invalid_state`, and a missing task returns `not_found`. **Only `claimed` may be released** — a completed task can never be "washed back" to todo by it.
   - **Follow-up: lightweight failure reclamation** (v0.2.5). `swarm_release` only helps if the Lead knows to call it, and nothing told the Lead that a claim had been held too long. `swarm_status` now **marks a claim as `STALE`** when it is older than `config.staleAssignmentSec` (default **600 seconds**), printing the age alongside it (`[STALE, claimed 15m ago]`) and adding a count to the summary line (`claimed 2 (1 stale)`). The response also carries `stale` and `stale_after_sec`.
     - **This makes a timeout visible; it does not act on one.** Nothing is released automatically — the Lead reads the mark and decides. The distinction is deliberate: **the plugin cannot tell "stuck" from "slow"**, so an automatic reaper would eventually steal work from a worker that was merely thinking hard, and the result would be two workers on one file. Marking is information; reclaiming is a judgement, and the judgement needs a context the pool does not have.
     - **The threshold is a reporting knob, not a reaper setting.** Set `staleAssignmentSec: 0` (or a non-finite value) and staleness is simply never judged — the plugin clamps it to "do not judge" rather than treating a bad value as "everything is stale". A claim whose `claimed_at` cannot be parsed is also never called stale: the age is unknown, and guessing it would produce a false alarm.
     - **Automatic reclamation would need a Watchdog** — something that can observe worker liveness directly (the kernel's `agent/status` exists for this) rather than inferring it from a timestamp. **Not implemented**, and not claimed to be.
     - **`staleAssignmentSec` is a field that came back.** It was one of the twelve dead configuration fields removed in v0.2.4, and it returns in v0.2.5 for a real purpose: it is read by the same change that declares it, which is the rule §12.2.7 wrote down after the dead-config feedback.
   - **Follow-up: admission control and lock cleanup** (v0.2.6). Two gaps remained after `swarm_release` and staleness marking, both found by walking the claim path rather than by a fresh failure:
     - **`write_scopes` was still advisory, so it did not prevent the thing it warned about.** `swarm_claim` now reads every claimed task and **refuses a claim whose scopes overlap one of theirs**, returning `scope_conflict` with the conflicting task id and the overlapping scope pair. A correction is recorded alongside it, because the earlier phrasing invited the wrong reading: **this pool never emitted an overlap warning of its own.** The soft, early view is `swarm_ready`'s `scope:` listing — the declared scopes, so a planner can see a collision coming — and the hard view is the refusal at the moment of admission. `writeScopeWarnings` is the *kernel*'s rule for the team board (Appendix B), not a function of these seven tools; "advisory" described the posture, never a message this plugin printed.
       - **Granularity is directory-level, deliberately.** `src` and `src/api` overlap, so two tasks that would edit *different* files under `src` are still refused. The trade is explicit: a false refusal costs one serialisation step, a false admission costs a silently overwritten file. Narrower scopes are the escape hatch.
       - Normalization mirrors the kernel's own `writeScope()` (forward slashes, no `./`, no trailing slash) because these values are compared with each other, and `src/api` versus `./src/api/` is one scope written two ways.
     - **A claim has two halves, and only one was being reclaimed.** `swarm_release` changed the status but left the `.lock` behind, so a worker that died *inside* its lock window left a task that read `pending` yet answered `already_claimed` to every future claimer — no holder to blame, no way out. Now `swarm_release` deletes the lock too (`lock_removed` says whether one was there), and `swarm_claim` clears a **residual lock** found while the task reads `pending` (`stale_lock_cleared` says so). The rule that fell out: **state and lock are two halves of one claim; every path that ends a claim must close both.**
     - **A third defect surfaced only because the new tests ran.** `completeTask` accepted a `pending` task, so work nobody had claimed could be marked `completed` — reading as "someone did this" when nobody did. It now requires `claimed`, which is what keeps `claimed_by` meaningful. This is the strongest argument for the v0.2.6 test suite: the gap had been recorded as missing *coverage*, and it turned out to be a missing *guard*.

> Items 6 and 7 come from a dedicated review of "member and task lifecycle". They differ from the first five: the first five are about "the gap between record and reality", while these two are about **"a creation path exists but a reclamation path does not"** — a roster that only grows, and a task pool you can only claim from, never return to.

8. **The file pool could not edit dependencies, so same-file serialization could not be enforced** — *fixed in v0.2.1*: the pool exposed six tools (`swarm_plan` / `swarm_ready` / `swarm_claim` / `swarm_complete` / `swarm_status` / `swarm_release`) and **none of them could change `blocked_by` after creation**. A task's dependency set was fixed at `swarm_plan` time.
   - **Why this mattered**: the only way to keep two workers off the same file is a `blocked_by` chain, so that decision was locked in at planning time and **could not be repaired mid-flight**. Attempting the repair through the team board failed, because the two stores are independent (item 2): `team_task_update{action:'set_dependencies'}` against a file-pool task returns `team task "small-7-2" not found`.
   - **Measured consequence**: when `DESIGN.md` was split into three line ranges (`small-7-1` / `7-2` / `7-3`) **in parallel**, two workers each hit `FS_STALE_VERSION` (`file changed since it was read`), and one boundary overlapped — a worker translated line 259, which belonged to the neighbouring task. Both workers recovered correctly (re-read → rebase → retry, never overwriting the other's work), but **the collision was structural, not incidental**.
   - **Countermeasure — done (v0.2.1)**: **`swarm_set_deps` has been added**, the seventh tool. It replaces one task's `blocked_by` list and validates two things a dependency graph needs: every referenced id must exist (`invalid_dependency` — a dangling blocker would otherwise make the task permanently unready, since a missing task never counts as completed), and the new edges must not close a cycle (`cycle_detected`, detected by walking the graph downward from the proposed blockers and refusing if the walk reaches the task itself; a self-reference is just the shortest cycle and needs no special case).
   - **Still true**: split by **file**, not by line range, whenever more than one worker must run at once. `swarm_set_deps` makes a repair possible, not the original mistake advisable.
   - **`swarm_set_deps` is LEAD-ONLY, deliberately centralised**: a worker that hits a dependency conflict reports it to the Lead via `send_message`, and the **Lead** decides and edits. Workers must not call it themselves. The reason is not authority for its own sake: `blocked_by` is a shared graph, so concurrent edits by several workers would race each other and could interleave into exactly the cycle the validation exists to prevent. Serialising the decision on one writer is what makes the cycle check meaningful rather than merely best-effort. The tool description states this ("LEAD ONLY — do not call this as a worker"), and the protocol carries the same instruction as step 6.

9. **Read-only verification is not independent when the verifier is the author**: `small-7-4` (the DESIGN.md verification task) was claimed by the same worker that had already translated `small-7-2` and `small-7-3`. Its mechanical checks (CJK scan, fence count, line-count unit, identifier presence) remain valid, but its **semantic spot-check of its own translation proves nothing**.
   - **Why it happened**: the pool assigns work by atomic claim, and `swarm_ready` returned the verification task as ordinary ready work — nothing in the task model distinguishes "anyone may do this" from "someone other than the author must do this".
   - **Mitigation used here**: the Lead ran an independent third-party pass (byte-level CJK scan, structural comparison against a pre-translation excerpt, identifier-preservation check, code-block inspection) and reported it separately. A structural fix would be a task field naming an excluded owner, or a convention that verification tasks are assigned by the Lead only after the author has finished.

> Items 8 and 9 come from the DESIGN.md translation run itself. They complete the pattern: after "record vs reality" (1–5) and "creation without reclamation" (6–7), these two are about **"coordination gaps the task model cannot express"** — a planned dependency that cannot be amended, and a verification that cannot be made independent by the pool alone.

### 12.2.7 Post-release feedback (v0.2.4)

Seven issues were reported by users after the first public release. All seven were **documentation, configuration-surface or test-coverage defects — none affected runtime behaviour** — but each one could mislead a new user, so each is recorded with what was wrong and what changed.

1. **The source comment named the wrong bundle** (fixed). A comment in `src/index.ts` said `agentTeams` comes from `@deepseek-ai/dsh-experimental-agent-team`; the mountable bundle is **`@deepseek-ai/dsh-experimental-agent-team-profile`** — the difference matters because the non-`-profile` package has no `dsh.bundle.patch` at all and mounts nothing. The name was also split across a line break, which made the error invisible to a plain text search. **Impact**: a user following the comment would mount a package that registers nothing, and `agentTeams` would stay missing — precisely the failure §12.1 documents.
   - Note: the report said "4 occurrences"; measurement found **one** real mis-naming plus one prose mention of "the agent-team profile layer", which was already accurate. Recorded as a reminder that a reported count is a claim to verify, not a fact to act on.

2. **The bundle's rollback path was not documented** (fixed). README said removing the bundle line restores the native subagent tools, but did not say that **removing only the plugin leaves the swap in place** — the bundle is independent of the plugin. **Impact**: a user disabling the plugin would still be missing `subagent` / `list_agents` (native) and have no idea why.

3. **`write_scopes` was described as advisory but never as *unenforced*** (fixed). It produces a warning on overlap and nothing else: two tasks writing one file are **not** blocked from running in parallel and can still overwrite each other. **Impact**: a user could reasonably read "advisory" as "soft lock" and skip the serialisation that actually protects them. *(One precision, added with the v0.2.6 fix: "produces a warning" describes the kernel's `writeScopeWarnings` on the team board, not this pool — these seven tools printed no overlap warning at all. The impact was therefore the larger one: nothing warned and nothing refused. See §12.2.6 item 7.)*

4. **`tasksRoot` was documented only as a pitfall, not as required setup** (fixed). Its default is empty, and empty falls back to `process.cwd()` — the **profile directory** on DSH Desktop, not the session workspace. The README mentioned this under "pitfalls found the hard way" but the installation section never told anyone to set it. **Impact**: the pool would be created somewhere other than the workspace, which is the exact mistake this project made during development. The installation section now carries a mandatory `tasksRoot` step with a YAML example. **Second half fixed in v0.2.7**: documenting a requirement does not enforce it — the code still accepted the empty default and fell back quietly. `resolveTasksRoot` now throws at activation instead, so the requirement is a rule rather than advice. See §12.2.8.

5. **`config.ts` carried dead configuration** (fixed). Of 14 declared fields, only **two** were read anywhere in `src/`: `tasksRoot` and `debugLogPath`. The other **twelve** were vestigial from the pre-route-B design — `maxWorkers` / `maxSummaryChars` / `handoffDir` and friends belonged to `pump.ts`, `handoff.ts` and `board.ts`, all deleted during the file-driven rewrite. Anyone setting them changed nothing and got no error to explain why.
   - **Fixed in two steps**: `autoDispatch`, `workerProvider`, `boardRoutePath` (plus `pollIntervalMs`) went first, then the remaining eight (`maxWorkers`, `maxTasksPerPlan`, `autoDispatchFallbackMs`, `staleAssignmentSec`, `maxSummaryChars`, `strictGroupPrefix`, `handoffDir`, `maxHandoffBytes`).
   - **`Config` now declares exactly two fields.** `config.ts` shrank from 78 to ~40 lines. The interface carries a comment stating the rule that follows: **if a setting is added back, it must be read by code in the same change.**
   - A configuration surface that accepts values it ignores is the same class of defect as documentation that describes behaviour the code does not have. Both were present in this release.

6. **The dependency on an experimental package was understated** (fixed). The README said the bundle must be mounted, but did not spell out the consequences: the package is `experimental` by its own label, **not in any DSH default bundle**, may **change with a DSH update**, and this plugin does not guarantee long-term compatibility. If DSH promotes or removes it, the installation steps change. **Impact**: a user could mount it once, treat the setup as settled, and be broken by an unrelated DSH update. Now recorded as its own known limitation with all three consequences.

7. **No automated test suite** (recorded honestly, **partially fixed in v0.2.6**). Concurrency correctness was established by **manual measurement**, not by tests that re-run on every change: the single-task closed loop, a 3-worker concurrent run with atomic claiming, the route-B closed loop, all four `swarm_set_deps` return paths, and `swarm_release`. **Impact**: the behaviour was verified on the days it was tested, and **nothing re-verifies it after a change**. Recording this is deliberate — an absent test suite is a fact a user should be able to learn from the README rather than by discovering a regression.
   - **Fixed for the core logic**: `test/task-store.test.ts` runs on Node's built-in runner (`npm test`, **no new dependency**, Node 22.18+ or 22.6+ with `--experimental-strip-types`, since the suite runs the `.ts` sources directly) and covers 25 cases over `claim` / `release` / `complete` / `setDependencies`, the `write_scopes` admission check, residual-lock cleanup, readiness and staleness. The suite boots no host: it passes a minimal `Context` stub whose `get('fs')` returns `undefined`, which drives the store down its documented `node:fs` fallback — the same path a sandboxed deployment ends up on. Each test gets a fresh `os.tmpdir()` pool and removes it afterwards.
   - **Still manual**: *concurrent* behaviour. A single process cannot honestly unit-test cross-process lock contention, so the atomic-claim claim continues to rest on the 3-worker measurement described in §12.1. The tests protect the logic; they do not re-verify the concurrency.
   - **The suite needed a second script, because the first one did not run where it was written.** `node --test` spawns one child process per test file with piped stdio, and a sandboxed shell refuses that with `spawn EPERM` — measured here, and a property of the environment rather than of the assertions. `npm test` stays the conventional entry point; `npm run test:sandbox` adds `--test-isolation=none` and runs the same cases inside one process, which costs nothing for a single-file suite. Recorded rather than worked around silently: a test command that only runs outside the tool that wrote it is a defect in the command, not in the reader.
   - **The suite earned its place on its first run**: it failed, and the failure was a real defect — `completeTask` accepted a `pending` task, letting work nobody had claimed be marked `completed`. See the v0.2.6 follow-up in item 7 of §12.2.6.

> **The pattern across all seven**: the plugin's *behaviour* was verified extensively (§12.2.1–§12.2.6), but its *description* was not. Six of the seven defects are places where the documentation or the configuration surface asserted something the code did not do; the seventh is a capability that was simply never claimed. Release verification should therefore treat "does the documentation match the code, and does the configuration match what is read" as a first-class check — not a follow-up.
>
> Two of these were reported as counts that measurement disagreed with: "4 occurrences" of the bundle name was **one**, and "3 dead config fields" was **twelve**. A reported count is a claim to verify, not a fact to act on.
>
> A third pattern arrived with v0.2.6: **writing the tests found a defect the manual runs had missed.** The absence of tests was recorded here as a coverage gap; it turned out to be a correctness gap as well. That is the argument for the suite in one line.

### 12.2.8 Follow-up: `tasksRoot` fail-fast (v0.2.7)

Item 4 of §12.2.7 was fixed in v0.2.5 by **documenting** the setting. Documentation enforces nothing: the code still accepted the empty default and quietly resolved it against `process.cwd()`, which on DSH Desktop is the **profile directory** — so a deployment that skipped the step looked healthy while writing every task somewhere its user never opens. Same class as the rest of this section, one level deeper: the docs had been corrected, the **default** had not.

- **The change**: `resolveTasksRoot` in `src/config.ts` refuses an empty (or whitespace-only) value and throws a message that names the setting, the consequence, the path the fallback would have used, and the YAML line to add. `apply` calls it **before** constructing the store, so the throw lands in the existing `catch`, which records the reason and rethrows — the fiber reports `failed` rather than `active` with an unusable pool.
- **Why activation is the right place to refuse**: `registerFileTools` runs after the store is built, so a refused start registers **nothing**. A half-configured plugin that answers `not_found` to every call is worse than one that refuses to start, because the first failure mode is indistinguishable from "the pool is empty" — the user debugs the symptom, not the cause.
- **Trade-off, stated plainly**: a deployment with an empty `tasksRoot` now fails to load where it previously "worked". That is the intent, not a regression — its previous output was a pool in a directory nobody looks at. The remedy is one config line, and the error prints it.
- **Verified**: `test/config.test.ts` (5 cases) pins the refusal for `''` and whitespace, asserts the message actually explains the fallback and shows the line to add (a refusal with a useless message is just an obstacle), and pins that a configured absolute path is returned unchanged with surrounding whitespace trimmed. Handing the resolver the value from a real profile (`tasksRoot: 'C:/Users/…/default-workspace'`) returns it unchanged, so the change refuses omissions, not correct configurations.
- **Deliberately still open**: a **relative** `tasksRoot` is accepted and still resolves against `process.cwd()` — the same trap in a different disguise. Rejecting it was out of scope: it would break deployments that mount the plugin from the very workspace they schedule, and the reported defect was the empty default. Recorded here rather than fixed quietly.

### 12.2.9 Renamed to `dsh-swarm-scheduler-beta` (v0.2.7, code unchanged)

The package name, the loader row in `cordis.patch.yml`, the `PLUGIN_ID` that keys the client module registry, and the exported `name` of both halves now read `dsh-swarm-scheduler-beta`. The whole chain moved together, and not from tidiness:

- **`tsup.config.ts` states the constraint**: the web loader keys its module registry on the id, and that id must equal `package.json` `name`. It is injected as a `define`, so a mismatch is not a type error — the client half would simply register under a key nobody looks up.
- **The cordis patch resolves the inserted row by package name.** A stale value there is a boot failure, not a warning, which is the same silent-or-fatal asymmetry this page has recorded for every other loader constraint.
- **The profile side is part of the change**: dependency key, `file:` specifier, the `bundles` entry and the `node_modules` directory all carry the new name, because Node resolves a `file:` dependency by directory name. Renaming only the package would leave the old directory resolvable and the new name missing.

What deliberately did **not** change:

- **The loader entry id** stays `swarm-scheduler`, so an existing profile `cordis.patch.yml` override — including `tasksRoot` — keeps applying to the renamed package. Renaming the id would have orphaned every deployment's configuration.
- **The local repository directory** keeps its old name; nothing resolves it, and moving it would invalidate the `file:` paths in already-configured profiles.

Consequence for the repository itself: the GitHub repository was renamed to `dsh-swarm-scheduler-beta` to match, so `repository.url` in `package.json` points at the new name. GitHub redirects the old URL, which is why clones made before the rename keep working.

## 12.3 v0.3.0: six-state lifecycle, concurrency ceiling, watchdog, and the core/adapter split

Three changes landed together because they depend on each other: a task that can *fail* needs a retry path, a retry path needs a heartbeat to tell "stuck" from "slow", and both need to be testable without booting DSH.

### 12.3.1 Why the state machine grew from three states to six

The old model was `pending → claimed → completed`, and its weakness showed up the moment a worker's turn ended in an error: the only honest option was to report success anyway, or to release the task and hope. Neither distinguishes *"the work is wrong"* from *"the worker vanished"*.

```
pending ──claim──▶ claimed ──start──▶ running ──complete(success)──▶ completed
   ▲                  │                   │
   │                  │                   └──complete(!success)──▶ failed ──retry▶ (start again)
   │                  │                                             │
   └──release─────────┴─────────────────────────────────────────────┘
                                                                    └─retry_count >= max_retries──▶ blocked
```

- **`running` is a real transition, not a bookkeeping detail.** `claimed` means "a worker owns the block"; `running` means "the worker says it began". Only the second can carry a **heartbeat**, and only a heartbeat lets a reaper distinguish an abandoned claim from a slow one.
- **`failed` is retryable; `blocked` is a verdict.** `retry_count` increments on every failed attempt; at `max_retries` (default 3) the task becomes `blocked`, which is deliberately *not* auto-retried: three failures point at the decomposition or the environment, not at the worker.
- **`release` accepts `claimed`, `running` and `failed`.** A Lead who watched a task fail may want the same block back in the pool; refusing that would force `failed → start` even when the right answer is "someone else, fresh context".
- **`claimTask` refuses `failed`/`blocked`** with `invalid_state` naming the two recovery paths, so a retry can never be laundered through a new claim (which would reset `claimed_by` without recording an attempt).

The retry budget lives **per task** (`max_retries`), not in Config, because the right budget is a property of the block: a mechanical rename tolerates one retry, a flaky integration test may need four.

### 12.3.2 Concurrency ceiling (`max_workers`, default 3)

`swarm_ready` used to answer "here is what is ready", full stop. With N workers polling, that turns into a stampede: every idle worker sees the same list and races for it, and the losers pay a claim round-trip to learn nothing.

`max_workers` counts **claimed + running** and returns `ready: 0` at the ceiling. Two deliberate choices:

- **`limited` is reported, not silent.** `computeReady` returns `{ total: 0, tasks: [], limited: true }`, and the tool surfaces the ceiling in `degraded`. An empty pool and a full pool are different diagnoses; a caller that cannot tell them apart will mis-read the run as "done".
- **The ceiling lives in the pure core**, not in the tool handler, so it is tested without a DSH host (`computeReady` has four cases). A limit that only exists inside an adapter is a limit nobody tests.

### 12.3.3 Watchdog (`swarm_reap`): heartbeat timeout, still manual

A claim has no expiry, and v0.2.x's answer was "the Lead may release it by hand". That is a policy, not a mechanism: the Lead has to *notice*. `swarm_reap` scans and acts:

| Observed | Action | Why |
|---|---|---|
| `claimed` past `staleAssignmentSec` | revert to `pending`, delete the `.lock` | nobody ever started it; the block is untouched, so returning it costs nothing |
| `running` past `staleAssignmentSec` | `failed`, reason `heartbeat timeout`, `retry_count + 1` | work *may* have happened; silently re-running could duplicate edits, so it consumes the retry budget instead of reappearing as `pending` |
| `running` and retries exhausted | `blocked` | three timeouts is not a slow worker |

The watchdog is **manual on purpose**. A background timer would need a lifecycle owner, and the plugin's one attempt at a timer-driven design (the auto-dispatch loop, §3.5) died because the fiber could not hold the services it needed. A tool the Lead calls on a schedule it already has (`swarm_status` rounds) is honest about where the clock comes from. The trade-off is stated: **nothing reaps while nobody calls it.**

### 12.3.4 Per-task logs

Every transition appends one line to `.dsh-tasks/<task_id>.log`:

```
2026-10-30T05:12:03.114Z claim by worker-a
2026-10-30T05:12:04.882Z start by worker-a
2026-10-30T05:19:41.007Z reap:failed by reaper
```

`swarm_status{include_log:true}` prints the last five lines per task. The log is a **side channel**: it is never read to decide state (the JSON file is the only authority), so a lost or unreadable log degrades reporting, never scheduling. Append failures are swallowed for the same reason — a diagnostic must not be able to fail the operation it describes.

### 12.3.5 Core / adapter split (`src/core/`)

```
src/core/state-machine.ts   types, blankTask, coerceTask, viewOf, viewsOf, computeReady
src/core/scope.ts           normalizeScope, scopesOverlap, findScopeConflict
src/core/task-store.ts      TaskStore + claim/start/complete/release/reap/setDependencies
src/index.ts                Cordis activation, config resolution
src/tools-file.ts           DSH tool definitions ↔ core calls ↔ DSH output shapes
src/config.ts               Schemastery Config
```

The rule is mechanical: **no `@deepseek-ai/*` import under `src/core/`** (verified by grep in CI-less form: the only occurrences are in comments explaining the rule). Two consequences, both intended:

- **`TaskStore` takes the filesystem slice, not a `Context`.** The host adapter passes `ctx.get('fs')`; the core passes `undefined` in tests and takes the labelled `node:fs` path. That is the same path the real deployment falls back to when the sandbox refuses `ctx.fs`, so the tests exercise production behaviour rather than a mock.
- **The tests under `test/core/` import nothing from DSH** (55 cases). The one host-coupled test file that remains (`test/config.test.ts`) imports Schemastery, which is exactly the adapter boundary it belongs to.

Cost, stated plainly: a `.js`-extension import graph inside `src/` had to become `.ts` inside `src/core/` so Node's native type stripping can resolve it from source. `tsconfig` sets `allowImportingTsExtensions`, and because `tsc` runs with `--noEmit` (tsup does the emitting), no `.ts` specifier ever reaches `lib/` — the bundled output stays a normal ESM/CJS pair.

The tests under `test/core/` import nothing from DSH (102 cases as of v0.9.0). The one host-coupled test file that remains (`test/config.test.ts`) imports Schemastery, which is exactly the adapter boundary it belongs to.

## 12.4 v0.3.2: claim priority and the context-integrity pre-check

Two additions to the scheduling surface. Neither changes the six-state machine, the `max_workers` ceiling or the watchdog: they decide *which* ready task is offered first, and *whether* an offered task may actually be claimed.

### 12.4.1 `priority`: deterministic claim order

**Intent.** A decomposed pool is rarely uniform: a migration everything else depends on, or a fix the user is waiting for, should not queue behind ten cosmetic blocks that happened to be written first. Without an ordering rule, `swarm_ready` leaked the OS directory order — stable enough to look deliberate, arbitrary enough to starve a block indefinitely.

**Order** (`compareReadyOrder`, applied inside `computeReady` so no caller can forget it):

1. `priority` **descending** (default `0`, larger wins);
2. within one priority, `created_at` **ascending** — oldest waits longest, the FIFO fairness rule;
3. if the two are still indistinguishable (`created_at` absent, unparsable, or identical to the millisecond), `task_id` **lexicographic**. This third key is not cosmetic: without it two tasks written in the same millisecond could swap places between calls, and a worker re-reading `swarm_ready` each round could keep losing to a different permutation.

`created_at` is stamped in `TaskStore.createExclusive`, not in the tool handler, so every creation path (tests, future callers, hand-seeded records) gets the same clock. Older task files without the field coerce to `''` and therefore sort by `task_id` — no migration, no crash.

**Boundaries.** Priority is a *tie-break for ready tasks*, not a scheduler: it does not preempt a claimed/running task, does not reorder blocked tasks, and lives only in the task file. The ceiling is checked first — at `max_workers`, `computeReady` returns zero regardless of priority, because the limit is about capacity, not desirability.

### 12.4.2 `required_files`: existence-only pre-check

**Intent.** The ready predicate is graph-shaped: `pending` + all `blocked_by` completed. That says nothing about whether the *inputs* a block needs actually exist. The failure mode this addresses: a worker claims a block that expects a generated schema or config file, discovers mid-run that the file was never produced, and burns a retry budget on a task that could never have started. The claim is the last cheap moment to say no.

**Mechanism.** `claimTask` probes every entry in `required_files` (relative paths resolve against the pool root — the workspace being scheduled; absolute paths are accepted) at two points: once before taking the lock, for a cheap refusal, and once again **under** the lock, because a prerequisite could be deleted between the probe and the claim. A miss returns `missing_dependencies` naming **every** absent path (not just the first), and the task keeps its `pending` state, `claimed_by` and retry counters untouched.

**`swarm_status`** applies the same helper (`missingRequiredFiles`) to `pending` tasks and appends `[blocked: missing X, Y]` to the line. The result is deliberately two facts at once: the task can still be `ready` by DAG (and is counted in `ready`), while the marker and the refusal explain why it cannot be taken. Silently flipping it to `blocked` would conflate "waiting for a dependency task" with "waiting for a missing file", which are repaired differently.

**Boundaries, stated plainly.**

- **Existence only.** Not content, not size, not mtime, not version, not a hash, and no directory-vs-file distinction beyond what `existsSync` observes. A file that exists but is stale or empty passes. This is a pre-flight probe, not input validation.
- **No globs, no templates.** Every entry is one literal path; `src/*.ts` is a path that will not exist and will therefore refuse the claim. Callers that need a set of files must list them.
- **Never a guarantee.** A file can disappear after the claim; the check narrows the window, it does not close it. Retry/blocked handling (§12.3.1) remains the backstop.
- **Cheap by construction.** One `existsSync` per declared file per claim and per status render; a task with no `required_files` pays nothing, which is why the field defaults to empty rather than to a workspace scan.

### 12.4.3 Tests

Nine new cases (the five required scenarios plus four ordering/edge assertions), 65 total in the DSH-free core suite:

| Case | Pinned behaviour |
|---|---|
| priorities 0 / 10 / 5 | order is 10, 5, 0 |
| same priority, two `created_at` | older first |
| `created_at` missing | `task_id` order |
| `compareReadyOrder` with priority vs age | priority wins over FIFO |
| `createExclusive` | stamps a parseable `created_at` |
| `required_files: ['nonexistent.txt']` | `missing_dependencies`, message names the path, task stays `pending` |
| `required_files: ['package.json']` present | claim succeeds |
| `missingRequiredFiles` | lists only the absent paths, in declaration order |
| mixed: `priority: 7` + missing file | DAG-ready but claim refused; both facts asserted in one case |

## 12.5 v0.4.0: lease renewal and content-version pinning

Two gaps left by v0.3.x, both at the same boundary: the pool could not tell a *slow* worker from a *dead* one, and it could not tell a *present* prerequisite from the *expected* one.

### 12.5.1 `swarm_heartbeat`: the lease can be renewed

**Intent.** `swarm_reap` introduced in v0.3.0 judged staleness by the claim timestamp. That is correct for a crashed worker and wrong for a long one: any task legitimately running past `staleAssignmentSec` looked abandoned, and a watchdog round would fail it — destroying live work to recover dead work. The fix is not a longer timeout (that just moves the threshold); it is a signal the holder can send.

**Mechanics.**

- `swarm_heartbeat(task_id, agent_id)` sets `heartbeat_at = now` and appends `heartbeat by <agent>` to the task log.
- Only `claimed` / `running` may renew; anything else is `invalid_state`.
- `agent_id` must equal `claimed_by`; otherwise `not_owner`. The owner check is the point: without it any worker could keep someone else's claim looking alive, a cheaper way to squat a block than claiming it.
- `swarm_reap`'s reference time changed accordingly:
  - **claimed**: `max(claimed_at, heartbeat_at)` — the lease is alive if *either* half is recent. A worker may heartbeat before `swarm_start` (the tool accepts claimed), so the later timestamp is the honest one.
  - **running**: `heartbeat_at` alone; `swarm_start` writes the first one, so a running task always has a lease to measure.
- **`swarm_status` mirrors the same reference (v0.4.1).** `viewOf` derives `stale` from the lease (and the `(N stale)` count filters the same field), so a fresh heartbeat clears `[STALE]` in the report exactly when it stops `swarm_reap` from reclaiming. v0.4.0 shipped the reap half only, and the two disagreed in the field: `reap: nothing to reap` next to `[STALE, …]` on the same task.

**Boundaries, stated plainly.**

- **Liveness, not progress.** A heartbeat says "I am still here", not "I am making progress". A stuck agent that keeps heartbeating keeps its lease; only a human (or the Lead via `swarm_status`) can decide the work itself is going nowhere.
- **Nothing renews automatically.** The cadence is the worker's responsibility; the protocol tells it to renew when the expected duration exceeds half of `staleAssignmentSec`. The plugin runs no timer.
- **A heartbeat is not a resurrection.** It cannot move a task out of `failed`/`blocked`/`pending`; the state guards do that.
- **Crash after a heartbeat is still possible.** The worker can die one millisecond after renewing; the watchdog then waits up to a full threshold from that heartbeat, the same worst case as before, not worse.

### 12.5.2 `required_hashes`: content version, not mere existence

**Intent.** `required_files` (v0.3.2) answers "is the file there?" — sufficient when a task consumes a static input, insufficient when it consumes *another task's output*. In the failure this addresses, block A pinned block B's generated schema; B re-ran and changed the file, A's pre-flight still saw "present" and started against a contract that no longer matched.

**Mechanics.** Optional `required_hashes: { path: sha256-hex }` on the task record, checked inside `claimTask` after the existence check:

1. a file named in `required_hashes` that does not exist is folded into `missing_dependencies` — existence failures are always reported as existence, never as a hash mismatch;
2. an existing file whose digest differs returns `hash_mismatch`, with the message naming the file and both the declared and the actual digest;
3. both checks run twice, like the existence check: once pre-lock for a cheap refusal, once under the lock, because a file can be rewritten between probe and claim;
4. `swarm_status` appends `[blocked: hash mismatch on X]` to `pending` tasks, alongside the existing missing-file marker.

**Boundaries, stated plainly.**

- **Content sha256, not identity.** Not a git object id, not a commit, not a semantic version, not mtime. Two byte-identical files match regardless of history; a one-byte change does not.
- **Only the declared files.** Files the task reads but does not declare are outside the contract; this is not a project-wide integrity check.
- **Not a guarantee after the claim.** A prerequisite can still change mid-run; the check narrows the window at admission, the same honest limit as `required_files`.
- **Unreadable is a mismatch.** A file that exists but cannot be read reports `actual: '(unreadable)'` rather than passing, because admitting an unverifiable content contract defeats the check.
- **Cost.** One read + digest per declared file per check; tasks without `required_hashes` pay nothing.

### 12.5.3 Tests

Seven new cases in v0.4.0, plus one existing reap test updated for the new reference time; v0.4.1 adds three lease-display cases (running old-claim/fresh-heartbeat, running old-heartbeat, claimed old-claim/fresh-heartbeat) — 75 total at that point (80 as of v0.5.0):

| Case | Pinned behaviour |
|---|---|
| claimed task, stale claim + fresh heartbeat | reap leaves it `claimed` |
| running task, stale claim/heartbeat + fresh heartbeat | reap does not fail it |
| heartbeat on `pending` | `invalid_state` |
| heartbeat from a non-owner | `not_owner`, message names the holder, `claimed_by` unchanged |
| `required_hashes` match | claim succeeds |
| `required_hashes` mismatch | `hash_mismatch`, message names file, declared and actual |
| `required_hashes` for a missing file | `missing_dependencies` (existence wins) |
| existing reap test (updated) | a running task is stale only when `heartbeat_at` is stale too |

## 12.6 v0.5.0: heterogeneous routing and the stress harness

### 12.6.1 Why tiers, not model names

A task can carry `complexity: low | medium | high` and `required_worker_tier: any | standard | premium`. Neither value names a model, a provider, or a price point. That is the design, not an omission.

- **The scheduler must not know the model catalogue.** Providers, model ids and their relative strength change per deployment and per release. Embedding `"high" → "claude-x"` would make every task file deployment-specific and would rot the moment the Lead picks a different provider.
- **The deployment owns the mapping.** `worker_tiers` maps *agent id* → tier. The Lead decides which teammate is spawned on which model (that is a spawning concern), then declares the resulting capability once in config. The pool only asks "is this agent premium?".
- **`any` keeps routing opt-in.** Most tasks are ordinary; forcing every decomposition to reason about capability would add ceremony to the common case. Default `medium` / `any` means routing activates only where declared.
- **Refusal is cheap and legible.** The check runs before the lock: `worker_too_weak` names the task, the requirement and the worker's tier. A weak worker does not burn a lock window to learn it cannot take the job.

Boundaries: a tier is a **declaration**, not a measurement. The plugin cannot verify that a worker is actually premium; it trusts the operator's `worker_tiers` map. There is no automatic escalation (a premium worker does not "help" with a standard task), and no load-balancing by tier — routing is a gate, not a score.

### 12.6.2 What the stress harness covers

`test/core/stress.test.ts`, no DSH runtime:

| Case | Assertion |
|---|---|
| 50 tasks over 10 scopes, 10 workers, each claim completed immediately | exactly 50 successful claims; all 50 completed; **no two tasks with overlapping scopes had overlapping `[claimed_at, completed_at]` intervals** |
| 5 workers claim and vanish, one `reapTask(0)` round | all five reverted to `pending`, holders cleared, no `.lock` survives |

The interval check is done once at the end from the persisted timestamps rather than after every claim: re-reading the whole pool per claim would make the test measure the disk, not the scheduler. The 3-second budget is a Linux/CI budget; on this Windows host a 50-file scan is ~40ms, so the wall-clock bound widens on `win32` while every functional assertion stays identical.

### 12.6.3 Two real defects the harness found (and v0.5.0 fixed)

压测发现的两个并发缺陷，详见 §12.6.4。

### 12.6.4 压测发现的两个并发缺陷

**压测场景**：`test/core/stress.test.ts` 生成 50 个任务、随机落在 10 个 scope 上，10 个 Worker 用
`Promise.all` 同时循环 claim，并在领取后立即 complete 以释放 scope。断言两件事：

1. 50 个任务**每个恰好被成功领取一次**（总成功领取数 = 50）；
2. 任意两个 scope 重叠的任务，其 `[claimed_at, completed_at]` 区间**从不重叠**（同 scope 同一时刻最多一个）。

这套压测抓出了两个单任务测试永远看不到的缺陷。

**缺陷一：同一任务被多次成功 claim（最危险）**

- **现象**：50 个任务出现 60 次成功 claim，随后 `swarm_complete` 报 `already completed`。同一任务被两个
  Worker 同时持有，锁形同虚设。
- **根因**：进程内 claim 守卫用的是 `Set<taskId>`，且**失败的 claim 退出时无条件 `delete(taskId)`**。
  并发下，失败者删掉的是**胜者**的标记；第三个 claim 于是认为「没有并发 claim 在进行」，把胜者仍在
  持有的 `.lock` 当作残留锁清掉，两个 claim 都通过了锁内重读并各自写入 `claimed`。
- **修复**：改为**引用计数** `Map<string, number>`——只有计数为 0 时才允许清残留锁，且由最后一个退出者
  删除 key。失败者只递减计数，不再拥有删除权。
- **为什么最危险**：这是一个**随并发度放大**的 bug。并发越高、失败者越多，胜者标记被误删的概率越大；
  而单 Worker 或低频测试下它完全不出现，所以此前的并发用例一直是绿的。它同时也是「锁」这个抽象在
  进程内层被悄悄削弱的过程——文件锁仍然正确，是进程内的辅助判定先失效了。

**缺陷二：claim 每次全量扫描池子两遍（性能）**

- **现象**：50 任务池下实测 **238ms/claim**，任何并发预算都撑不住（3 秒跑完 50 次领取不可能）。
- **根因**：`readOne` 实现为 `readAll().find(...)`（整池读一遍），加上 claim 的锁外 advisory scope
  扫描（再读一遍），单次 claim 固定成本 O(池大小)。
- **修复**：`readOne` 改为**单文件读取**；去掉锁外那次 advisory scope 扫描，锁内检查仍是权威判定。
  实测降到 **约 45ms/claim**，语义不变（scope 冲突仍在取锁后拦截）。

两个缺陷合起来说明了压测存在的意义：一个考正确性（并发层），一个考成本（固定开销）。前者只在
「多 Worker × 多 scope」下暴露，后者只在「池子够大」时暴露，二者都不会在单任务测试里出现。

## 12.7 v0.6.0: multidimensional worker profiles

A tier answers the question "is this worker strong enough"; it cannot answer "can this worker do this kind of work" or "does this worker's window fit the input". v0.6.0 adds a capability picture without giving up the tier abstraction.

### 12.7.1 The profile

`worker_profiles` maps agent id → `{ tier?, capabilities, max_context_tokens, cost_per_1k_tokens }`. Defaults for an unlisted worker are `{ tier: 'standard', capabilities: [], max_context_tokens: 32000, cost_per_1k_tokens: 0.01 }`. The legacy `worker_tiers` map still works, and **a profile wins when both name the same agent** — one id must never have two contradictory strength declarations.

Tasks gain `required_capabilities` (all must be declared by the worker) and `estimated_tokens` (`0` = not estimated, gate disabled).

### 12.7.2 Routing order, and why cost is absent from it

`claimTask` checks, before taking the lock:

1. **tier** — the v0.5.0 rule, unchanged: `worker_too_weak`;
2. **capabilities** — every required tag must be declared: `worker_lacks_capability`, message naming the missing tags and what the worker does declare;
3. **context** — `estimated_tokens > max_context_tokens`: `worker_context_too_small`, message naming both numbers.

**Cost was deliberately not a refusal condition in v0.6.0** — it was a preference the Lead applied when choosing which idle teammate to wake. v0.7.0 changes this **only when the task itself sets a budget** (`max_cost_tokens > 0`); see §12.8 for the rule and its boundary. A task without a ceiling still never sees a cost refusal.

### 12.7.3 Boundaries

- **Capabilities are declarations, not measurements.** The plugin cannot verify that a worker can write SQL; it trusts the operator's map. The same honesty applies to `max_context_tokens`.
- **All-of matching, no weights or synonyms.** `['code','test']` requires both exact tags; `'tests'` is not `'test'`. Prefixes and scoring were left out on purpose: a fuzzy matcher that silently accepts the wrong worker is worse than a refusal that names the missing tag.
- **`estimated_tokens` is an estimate, and `0` disables the context and cost gates.** Overestimating costs availability; underestimating is caught only at runtime. The field is a pre-flight guard — it cannot force actual usage to match it.
- **No auto-rerouting.** A refused claim leaves the task `pending`; the Lead decides whether to wait for a capable worker, lower the requirement, or re-plan. The pool never rewrites a task's contract to make it claimable.

### 12.7.4 Tests

Six new cases (the five required ones plus profile-over-legacy precedence), 86 total at v0.6.0 (90 as of v0.7.0):

| Case | Pinned behaviour |
|---|---|
| worker declares `['code']`, task requires `['code']` | claim succeeds |
| worker declares `['docs']`, task requires `['code','test']` | `worker_lacks_capability`, message names both missing tags |
| task 50 000 tokens, worker cap 32 000 | `worker_context_too_small`, both numbers in the message |
| task 50 000 tokens, worker cap 128 000 | claim succeeds |
| no requirements, no estimate | any worker claims |
| profile says standard, legacy map says premium | profile wins, premium task refused |

## 12.8 v0.7.0: cost budget as a gate, and reliability telemetry

### 12.8.1 The cost gate, and why it is opt-in

v0.6.0 stated that cost is a preference, not an eligibility rule. That was right for the default case and wrong for a task with an explicit budget: if a caller says "this block must not cost more than X", silently assigning an expensive worker is a budget violation, not a scheduling choice.

The rule is therefore narrow:

- **only** when the task sets `max_cost_tokens > 0`;
- estimated cost = `worker.cost_per_1k_tokens × estimated_tokens / 1000` — the same two numbers the caller already declared, so the gate is explainable;
- over budget → `worker_too_expensive`, message carrying the estimate, the rate and the ceiling;
- no ceiling → no cost check at all, and `estimated_tokens = 0` means cost 0, so an unestimated task can never be refused on budget.

The gate lives with the other profile checks (after tier, capabilities and context), before the lock.

### 12.8.2 Reliability telemetry: collection (v0.7.0), gating (v0.8.0)

`swarm_complete` appends the attempt outcome to `.dsh-tasks/worker_stats.json`: success increments `success_count`, failure increments `failed_count`, keyed by the completing agent id. `swarm_status` renders those counters at the end of the report.

v0.7.0 collected without gating, on two grounds: one or two failures say nothing, and the plugin cannot verify that a failure belongs to the worker rather than the task. v0.8.0 keeps both concerns and answers them with a deliberately narrow rule — the counters gate **only** `complexity: high` work, only past `failed_count > 3` **and** a failure rate above 50%, and never low/medium. The rationale and its limits are §12.9.2.

The file is deliberately outside the task-file namespace contract: `readAll` skips it by name, because a stray `*.json` in the pool directory would otherwise be parsed as a phantom pending task (this regression was caught by the stress harness during v0.7.0 development: 64 successful claims for 50 tasks).

### 12.8.3 Boundaries

- **Cost is a budget, not an optimisation.** The plugin never picks the cheapest capable worker for you; it refuses a worker that would exceed a ceiling you declared. Choosing cheap when cheap is fine remains the Lead's job.
- **`estimated_tokens` is load-bearing.** A cost gate on an unestimated task evaluates to zero and never fires; the ceiling is only as honest as the estimate.
- **Counters are per agent id, not per session.** A reused worker id accumulates across runs; a fresh id starts at zero.
- **Telemetry writes never fail a completion.** A read/write error in the stats file is swallowed — losing a counter must not lose a result.

### 12.8.4 Tests

Four new cases, 90 total at v0.7.0 (98 as of v0.8.0):

| Case | Pinned behaviour |
|---|---|
| 50k tokens, ceiling 0.1, rate 0.01/1k (cost 0.5) | `worker_too_expensive`, message shows 0.5 and 0.1 |
| 50k tokens, ceiling 1.0 | claim succeeds |
| ceiling set but `estimated_tokens = 0` | no cost refusal (cost evaluates to 0) |
| one success + one failure via `swarm_complete` | `worker_stats.json` records 1/0 and 0/1, persisted |

## 12.9 v0.8.0: dynamic reliability, performance feedback, escalation

### 12.9.1 The reliability rule is deliberately narrow

A worker is refused a **high-complexity** task when its recorded record shows `failed_count > 3` **and** `failed_count / (success_count + failed_count) > 0.5`; the return code is `worker_unreliable` and the message states the rate and the counts. Low and medium tasks are never refused for reliability.

That narrowness is the design, not a first cut:

- **A struggling worker needs work to recover.** If a bad run also locked it out of ordinary tasks, one bad week would become a permanently dead worker with no path back. The pool is allowed to distrust a worker on the work where its record matters most and nowhere else.
- **Volume comes first.** `failed_count > 3` means at least four failures, so a single bad task cannot trip the gate. There is no decay window yet; counters are lifetime-per-id, and the README says so.
- **Attribution is still unsolved.** A failure can belong to the task (bad decomposition, missing context) rather than the worker. Restricting the gate to `high` limits the damage of a wrong attribution to the blocks where a wrong worker is most expensive.
- **It is a gate, not a scheduler.** The pool never ranks workers by reliability, never reassigns automatically, and never lowers a task's requirements to make it claimable.

### 12.9.2 Performance feedback

`swarm_complete` accepts optional `actual_tokens` and `duration_ms`; on success they accumulate into `total_tokens_consumed` and `total_task_time_ms`. `swarm_status` shows the per-worker average:

```text
worker-a: 5 success, 1 failed | avg 1.2k tokens, 45s/task
```

Failed attempts deliberately do not accumulate either total: the cost and time of a failed attempt describe the blocker, not the worker's normal throughput, and folding them in would make the average meaningless exactly for the workers under scrutiny. Averages appear only when `success_count > 0`.

The data exists so a future version can reason about cost and throughput per block type. Nothing reads it for scheduling yet.

### 12.9.3 Escalation: blocked, not failed

`swarm_escalate(task_id, agent_id, reason)` turns a claimed/running task into `blocked`, clears `claimed_by`, writes `reason` to `failure_reason`, appends `escalated by <agent>: <reason>` to the task log, and clears the lock.

Why `blocked` rather than `failed`:

- `failed` consumes a retry and reads as "the worker tried and broke it"; a retrying worker would silently pick the same task up again with the same blocker.
- `blocked` is the state whose meaning is "a human/Lead decision is required", which is exactly what the escalation is asking for. `swarm_reap` does not reclaim it, and retry accounting does not touch it.

Ownership mirrors heartbeat: only the holder may escalate (`not_owner` otherwise), and `force: true` is the Lead override. As with `swarm_set_deps`, the "Lead only" half is a convention, not a permission check — the pool has no role service to consult.

The protocol tells workers not to fabricate work when stuck: a false completion is worse than a blocked task, because it hides the blocker behind a green status.

### 12.9.4 Tests

Eight new cases, 98 total:

| Case | Pinned behaviour |
|---|---|
| 1 success / 4 failures, high task | `worker_unreliable`, rate in the message, task stays pending |
| same record, medium task | claim succeeds |
| same record, low task | claim succeeds |
| completion with tokens 1200 / 45000 ms | totals accumulate; success_count 1 |
| holder escalates | status blocked, claimed_by cleared, reason stored, log line present |
| non-owner escalates | `not_owner`, task untouched |
| Lead force-escalates | blocked |
| escalate a completed task | `invalid_state` |

## 12.10 v0.9.0: event-driven automatic deadlock recovery

### 12.10.1 Why events, not a timer

v0.8.0 could only reclaim a dead worker's claim when a human called `swarm_reap`. A plugin-side `setInterval` was rejected earlier for a good reason: it runs regardless of whether anything is happening, it keeps a timer alive for the whole session, and it cannot know whether the pool is even in use.

DSH already reports the fact that matters: `agent/status` is an emit-mode event with payload `{ agent, status }`, `status: 'idle' | 'running'`. The plugin listens at its root context (scope-filtered dispatch: agent-scoped listeners see only that agent; a root listener sees the transitions), and **only `idle` schedules work**. `running` is the common transition; reaping on it would compete with the very agent that just started working.

No service injection is required for event listening — `inject` stays `['tools', 'fs', 'systemPrompt']`. The event is dispatched even when no agent is running (the harness emits the idle transition itself), which is exactly when a dead claim needs cleaning.

### 12.10.2 Debounce, and why two seconds

Several agents going idle in quick succession would otherwise trigger several scans of the same pool. The listener keeps one timer and resets it on each idle event; only when two seconds pass without another idle does `autoReap` run. The number is a judgement call: long enough to collapse a burst and to let a just-idled agent's own completion land in the pool, short enough that a dead claim is not visibly stuck.

The listener returns immediately — the reap runs as a floating promise with its own `catch`. Throwing inside an event listener would push the failure into the harness's emit path, which is not the pool's to break.

### 12.10.3 One lease rule, two triggers

`src/core/auto-reap.ts` does not re-implement staleness: it calls `reapTask`, the same function `swarm_reap` uses. That is deliberate. Two implementations of "is this lease dead" would drift, and the v0.4.1 defect in this repository was exactly a status/reap disagreement. The automatic path adds only:

- the audit lines (`Auto-reaped task <id> due to lease timeout.`, plus `Pool has new ready tasks (N).` when the round actually free-worked the pool), written to `.dsh-tasks/auto-reap.log`;
- a ready-count computed after the round, so the reason for logging is visible without a second status call.

`staleAssignmentSec <= 0` means "do not judge" — the same reading the manual tool has — so a zero threshold never turns the background watchdog into a task shredder. `auto_reap: false` skips registering the listener entirely: no event work, no timer, no scans.

### 12.10.4 Boundaries

- **Idle-gated.** If every agent stays busy forever, no idle event fires and nothing is auto-reaped; the manual tool covers that. This is a feature: reaping while all workers are active is the case where a wrong threshold does the most damage.
- **No notification delivery.** When a task is returned to `pending`, the pool cannot wake a worker — that is the Lead's job with `send_message`. The log line `Pool has new ready tasks (N).` is the honest substitute, as the task brief anticipated.
- **Audit, not status.** The auto-reap log is append-only telemetry; `swarm_status` still reports the pool, and the two are allowed to be read at different times.
- **Config, not code.** Turning the feature off is a config edit, because deployments differ in whether an idle moment is a good time to spend a pool scan.

### 12.10.5 Tests

Four new cases (pure logic, no event bus), 102 total:

| Case | Pinned behaviour |
|---|---|
| overdue `claimed` | released to `pending`, audit line written to `auto-reap.log` |
| overdue `running` | marked `failed` (heartbeat timeout path) |
| fresh claim, 600 s threshold | untouched, no log file created |
| threshold `0` | nothing judged |

---

## 12.11 v0.9.0 全链路压测（E2E）报告与 v1.0.0 防御补丁清单

一次真实的多 Worker 调度压测，在受控工作区内跑完了 6 条业务任务 + 多组探针，目的是**证伪**而不是背书。
本节只记录**实测到的事实**与由此得出的补丁，凡未取得证据的一律标注「未验证」，不当作已通过。

**环境**：`dsh-swarm-scheduler-beta` v0.9.0 · DSH `0.2.0-rc.2` · 4 个 Worker 实例
（`worker-alpha` caps=`[]` / `worker-beta` caps=`[code,test]` / `worker-gamma` caps=`[code,docs]` / `worker-docs` caps=`[docs]`）
· 任务池 `.dsh-tasks/` · 2026-10-31。

## 12.11.1 压测矩阵

| # | 验证项 | 结论 | 证据强度 |
|---|---|---|---|
| ① | 两层拆解与 `blocked_by` 依赖 | ✅ 通过 | A 完成后 B/C 自动解锁，无需人工干预 |
| ② | `write_scopes` 冲突拦截 | ✅ 通过（**需重建探针**） | 见 §12.11.2 与 `docs/e2e-v0.9.0-evidence.md` |
| ③ | 能力路由 `required_capabilities` | ✅ 通过（硬门） | 3 条拒绝原文，见 §12.11.3 |
| ④ | 呼救协议 `swarm_escalate` | ✅ 通过 | `blocked` 且 `retry 0/3`，不消耗重试预算 |
| ⑤ | 看门狗自动回收 | ✅ 通过 | 2 次真实 `auto-reap.log` 记录 |
| ⑥ | 性能统计反馈 | ⚠️ 数据不全 | `worker-docs` 记为 0 tokens / 0s，见 §12.11.5 |
| ⑦ | 锁原子性（`ctx.fs` 降级路径） | ⚠️ v0.9.0 未验证 → v1.0.0 **压测未复现** | 并发度不足，见 §12.11.6；v1.0.0 补 400 次抢占证据，见 §12.12.4 |

## 12.11.2 ② 的陷阱：串行任务永远测不到锁

最初的设计让任务 A 与任务 D 共享 `src/utils/`，期待 D 的 claim 被 A 的锁拦截。**这个设计从机制上无法产生样本**：

`findScopeConflict`（`src/core/scope.ts:51`）只扫描 `status === 'claimed' || 'running'` 的任务。
A 完成后锁即释放，D 才被领取，二者**从不同时在场**，因此 D 一路放行。

两个独立来源确认了同一结论：`worker-docs`（D 的执行者）在 result 中写道
「Claim succeeded without scope_conflict because e2e-A-core was already completed」；
`worker-gamma` 收工时独立给出同样判断。

**教训**：验证锁，必须让锁被两个 claimant **同时争抢**。凡带 `blocked_by` 的任务对，天然测不到冲突。
重建探针后取得三例闭环证据（同文件拒绝 / 祖先目录拒绝 / 非重叠反例放行），
并顺带钉死了判定粒度：`scopesOverlap` 是 **等值或祖先/后代**（两侧带 `/` 边界），
**不是**裸前缀匹配 —— `src/utils/` 与 `src/index.ts` 不冲突。

## 12.11.3 ③ 的致命操作坑：画像按 agent id 查表

能力门是**硬拒绝**（非软警告），实测原文：

```
REJECTED worker_lacks_capability: e2e-C-exports requires capabilities [docs];
worker-beta is missing [docs] (declared: [code, test])
```

但压测立刻撞上一个更严重的问题：**`worker_profiles` 是按 agent id 查表的**。
注册表里只有预设的假想 id（`worker-cheap` / `worker-strong` / `worker-docs` / `worker-code`），
而真实 spawn 出来的 teammate 叫 `worker-alpha` / `worker-beta` / `worker-gamma`，**不在表内**，
于是 `resolveWorkerProfile` 回落到默认画像 `capabilities: []`。

后果：**任何带 `required_capabilities` 的任务，对任何真实 Worker 都永远不可领**，
而报错只说「缺能力」，完全不会提示「你的 id 根本没被登记」。

### P1（致命）：未登记 id 必须显式警告

`resolveWorkerProfile` 在回落到默认画像时，应返回 `isDefault: true`（v1.0.0 实际采用的字段名；本节初稿曾写作
`unregistered: true`，从未进入代码，已于 §12.12 统一为 `isDefault`），
并让 `swarm_claim` 的拒绝消息带上 `(worker_profiles 未登记该 id，使用默认画像 caps=[])`。
**理由**：这是本次压测第一个让整条链路完全停摆的问题，且症状与「真的缺能力」不可区分。

### P2（高）：配置热重载对已启动 Worker 不生效

`worker-gamma` 在画像修正并热重载后仍然拿到 `declared: []`，3 次尝试全部同因失败。
真实原因是 **Worker 会话持有启动时的快照**，只有重新进入调度器才重读配置；
但表面证据（`swarm_status` 已显示新画像、`swarm_claim(claimed_by=worker-gamma)` 用实时查表却已放行）
极易被误判为「热重载机制坏了」。

**补丁**：`swarm_status` 应标注剖面快照的代次（如 `profilegen=3`），
`swarm_claim` 的拒绝消息附上「本会话快照可能过期，建议重新进入调度器」。

## 12.11.4 ⑤ 看门狗的阈值陷阱：会误杀正常任务

`auto_reap` 工作正常，取得两次真实记录：

```
2026-10-31T04:02:52.283Z Auto-reaped task e2e-F-watchdog due to lease timeout.
2026-10-31T04:05:14.059Z Auto-reaped task e2e-C-exports due to lease timeout.
```

第二条是**误杀**：`worker-docs` 实际已经把 `src/index.ts` 与 `README.md §6.9` 都写完了，
只是读大文件期间没发心跳，就被 `staleAssignmentSec` 判成 `failed`（retry 1/3）。

### P3（高）：区分「从未心跳」与「心跳过期」

- `claimed` 状态从未 `start`/心跳 → 按租约超时**释放回 pending**（现状正确）。
- `running` 状态心跳过期 → 应**先标记 `STALE` 并告警**，给一个宽限窗口，而不是直接判 `failed` 消耗重试预算。

**理由**：一次大文件读取就能触发误杀，而误杀会**浪费 Worker 的可靠性统计额度**，
进而把好 Worker 推过 `worker_unreliable` 门槛（失败 > 3 且 > 50% 的复杂度 high 任务被拒）。

### P4（中）：`staleAssignmentSec` 缺乏下限保护

压测中为验证看门狗把它设到 15 秒，立刻导致上述误杀。
建议对 `staleAssignmentSec` 设下限（如 60 秒）并在低于下限时告警，防止运维把它当成「越快越好」的旋钮。

## 12.11.5 ⑥ 性能统计：缺省值伪装成真实值

`swarm_status` 的 worker 汇总：

```
worker-beta: 2 success, 0 failed | avg 8k tokens, 1m/task
worker-docs: 2 success, 0 failed | avg 0 tokens, 0s/task
```

`worker-docs` 的 `0 tokens / 0s` 不是「很高效」，而是 `swarm_complete` **没有附带**
`actual_tokens` / `duration_ms` 时按 0 计入的平均值。

### P5（中）：缺省值必须显示为「—」而非 0

`actual_tokens` / `duration_ms` 为可选字段，缺失时应显示 `n/a` 并从均值中排除，
否则会污染 `worker_stats.json` 的长期可靠性画像。

## 12.11.6 ⑦ 未验证：`ctx.fs` 与 `node:fs` 混用的锁原子性

本轮**每一次**调度调用都附带：

```
degraded: ctx.fs refused the claim lock under the sandbox; using node:fs
```

即 claim 锁与任务状态写盘全部走了 `node:fs` 回退路径（沙箱下 `ctx.fs` 一律被拒）。
理论上存在「一侧能看到锁文件、另一侧看不到」的可见性分裂，进而破坏 claim 的互斥性。

**本轮未观察到任何 `already_claimed` 误判或双领**，但并发度最高只有 2，**样本量不足以证伪**。
`task-store.ts:898-923` 的「lock 文件存在但状态未落盘」并发分支也从未被触发。
因此本节结论为 **未验证**，不得据此认为锁是安全的。

### P6（高）：消解 `ctx.fs` 降级路径

不应让 `ctx.fs` 失败后静默回落 `node:fs` —— 两条路径混用正是原子性风险的来源。
建议：启动时探测 `ctx.fs` 是否可写，不可写则**在激活阶段明确报错或降级为单 Worker 模式**，
而不是在每次 claim 时逐条打 degraded 日志。

## 12.11.7 ⑥ 附加发现：`node --test` 在沙箱下必然失败

裸跑 `node --test` 在 DSH 沙箱下因为默认每文件起子进程而触发 `spawn EPERM`（errno -4048）。
项目自带的 `test:sandbox`（`--test-isolation=none`）才可通过。

**影响**：任何 Worker 若按直觉用 `node --test` 验收，都会把**绿灯误判成红灯**，
进而触发错误的 escalate 或虚假失败统计。
本仓库的验收命令必须写死 `--test-isolation=none`，本报告与 README 保持一致。

## 12.11.8 补丁优先级汇总

| ID | 级别 | 问题 | 一处修改点 |
|---|---|---|---|
| **P1** | 致命 | 未登记 id 静默回落 `caps=[]`，能力任务全员不可领 | `task-store.ts` `resolveWorkerProfile` |
| **P6** | 高 | `ctx.fs` → `node:fs` 静默降级，原子性存疑 | 激活期探测 + claim 路径 |
| **P3** | 高 | 心跳过期被直接判 `failed`，误杀正常任务并污染可靠性统计 | `auto-reap.ts` 加 STALE 宽限 |
| **P2** | 高 | 画像热重载对已启动 Worker 不生效，且不可从症状区分 | `swarm_status` 暴露 `profilegen` |
| **P5** | 中 | 缺失的性能字段按 0 计入均值 | `swarm_status` 汇总 |
| **P4** | 中 | `staleAssignmentSec` 无下限保护 | `config.ts` |

**不在补丁范围但必须写进验收规范**：`node --test` 一律带 `--test-isolation=none`。

## 12.12 v1.0.0 补丁执行记录

本节逐条记录 §12.11.8 补丁清单在 v1.0.0 中的**实际落地结果**，与 §12.11 的「压测发现」一一对应。
**凡未取得证据的一律标注「未修复／不在本次范围」，不因已排期就当已解决**；每条都写清改了哪个文件、验收命令与回执。

**范围**：P1 / P3 / P5 / P6 已处理；**P2 / P4 不在本次范围**（见 §12.12.5）。
**环境**：`dsh-swarm-scheduler-beta` v0.9.0 → v1.0.0 · DSH `0.2.0-rc.2` · 任务池 `.dsh-tasks/` · 2026-10-31。

## 12.12.1 P1（致命）：未登记 id 不再静默回落 `caps=[]`

**落地**：`WorkerProfile` 增加可选字段 `isDefault?: boolean`（注释写明「声明为空」与「从未声明」的区别）；
`resolveWorkerProfile` 在 `worker_tiers`/`worker_profiles` 皆未命中时返回 `{ ...DEFAULT_WORKER_PROFILE, isDefault: true }`，
其余命中路径 `isDefault: false`；`profileRefusal` 在 `required_capabilities.length > 0`、缺能力、且 `profile.isDefault === true` 时，
返回 `code = worker_lacks_capability`，message 带上指定中文句：

```
Worker ${agentId} 不在 worker_profiles 中，且无默认 capabilities，无法领取能力任务。
```

并附 `required_capabilities` 列表。`context` / `cost` / `unreliable` 三条后续分支未动。

> **命名勘误**：§12.11.3 的设计建议写作 `unregistered: true`，**该字段从未进入代码**；v1.0.0 实际采用的字段名是 `isDefault`，本节起统一。

**证据**：`npx tsc -p tsconfig.json --noEmit` → exit 0；`node --test --test-isolation=none test/core/task-store.test.ts` → 69/69 pass。

## 12.12.2 P3（高）：看门狗两阶段 STALE 宽限，不再误杀

**落地**（`src/core/task-store.ts` + `src/core/auto-reap.ts` + `src/tools-file.ts` + `test/core/auto-reap.test.ts`）：

- 新增导出 `STALE_WARNING_REASON = 'heartbeat stale (grace period)'`、`ReapAction = 'released' | 'failed' | 'blocked' | 'stale'`、`ReapedTask`。
- `reapTask` **在循环外**算一次 `hardReapAfterSec = staleAfterSec + staleAfterSec / 2`（1.5×），使同一轮的每个任务都被同一把尺衡量：

  | 阶段 | 条件 | 结果 |
  |---|---|---|
  | 新鲜 | `ageSec <= staleAfterSec` | 不动 |
  | 宽限（只告警） | `staleAfterSec < ageSec <= 1.5 ×` | `action='stale'`，写 `failure_reason`，**status 仍 `running`**，`retry_count` / `completed_at` 原样拷贝 |
  | 硬回收 | `ageSec > 1.5 ×` | 原逻辑：`failed`（`retry_count + 1`），耗尽则 `blocked` |

- **秒数实例化**：压测现场配置的 `staleAssignmentSec = 600`，于是 1.5× 恰为 900，即 **≤600s 新鲜 → 600–900s 只告警 STALE → >900s 才 failed**。
- `claimed` 分支**不加宽限**：从未 start 的租约没有半途工作可损失，过期即回 `pending` 并删锁。
- **`TaskStatus` 未新增任何值**：`'stale'` 不进六态枚举，只作为 `action` 与 `failure_reason` 表达。§12.11.4 担心的「第七种状态」没有发生。
- 已带该 `reason` 的任务**跳过重写**，审计日志只记一次告警，不随每轮扫描刷屏。
- **`heartbeatTask` 收到心跳时清空 `STALE` 标记**：否则告警在任务运行期内永远无法解除（运行期内没有别的路径会清 `failure_reason`）。
- `auto-reap.ts` 把告警**单独记成** `Auto-reap warned: task X is STALE — …`，**不冒充** `Auto-reaped`；
  且只有真正被回收（released/failed/blocked）的条目才计入「Pool has new ready tasks」。`autoReap` 增加可选 `clock` 参数，仅在传入时转发，宿主调用点不变。
- `swarm_reap` 的输出 schema 的 `action` 枚举同步加入 `'stale'`，工具描述补两阶段文案。

**证据**：`tsc --noEmit` → exit 0；`node --test --test-isolation=none test/core/auto-reap.test.ts` → **12/12 pass**
（phase 0 新鲜不告警；phase 1 宽限内仅置 `failure_reason`、日志为 `warned` 而非 `Auto-reaped`、重复扫描不重复告警、心跳清除标记；
phase 2 超宽限判 `failed` 且 `retry_count + 1`；边界 150s = 1.5× 仍只告警、151s 立刻 `failed`；retry 耗尽转 `blocked`；`claimed` 无宽限）。
全量 `node --test --test-isolation=none "test/**/*.test.ts"` → 125/125 pass。

## 12.12.3 P5（中）：缺省性能指标不再冒充真实值

**落地**（`src/core/task-store.ts` + `src/tools-file.ts` + `test/core/task-store.test.ts`）：

- `WorkerStats` 增加可选 `tokens_sample_count` / `time_sample_count`（缺失读作 0，兼容旧 `worker_stats.json`，不 crash）。
- `recordWorkerOutcome` **仅**在 `typeof === 'number' && isFinite && >= 0` 时同时累加 `total_*` 与对应 `sample_count`；
  不传或非法值**完全不累加**（不再 `+= 0`）。
- 汇总改用 samples 作分母，`tokens` 与 `time` **各自独立**判断：某侧样本为 0 时显示 `n/a tokens` / `n/a/任务`，两侧皆 0 时不显示 avg 段。

**证据**：`tsc --noEmit` → exit 0；`node --test --test-isolation=none test/core/task-store.test.ts` → 74/74 pass
（含：无指标成功不留样本；先无指标、后有指标时均值只按后者算；两指标独立计数；非法值 `-5` / `NaN` 被忽略而非钳成 0）。

## 12.12.4 P6（高）：锁原子性压测结论 —— 未复现，暂不修改

§12.11.6 原结论为「**未验证**」（并发度最高只有 2，样本不足）。本轮补了压力证据：

- 新增 `test/core/stress-lock.test.ts`：10 个 Worker 用 `Promise.all` **同帧**并发 claim，每用例 20 轮，两个用例共 **400 次抢占**。
  - 用例 A：10 个 Worker 抢**同一个 task_id**。
  - 用例 B：10 个 Worker 抢 **10 个不同 task_id、但 `write_scopes` 完全相同**的任务。
  - 断言：恰好 1 个 `ok` 且 `code='claimed'`，其余 9 个必须 ∈ `{already_claimed, scope_conflict}`，出现 `io_error` 等任何其他码即失败；并回读磁盘确认只记一个 holder、且与返回 `ok` 的 Worker 一致。
  - 每轮使用**独立临时目录**，防止上一轮的 lock / 记录文件泄漏到下一轮而掩盖真实的竞争窗口。
- **结果：40 轮全绿，零双领**。`node --test --test-isolation=none test/core/stress-lock.test.ts` → 2/2 pass（A 约 5.5s，B 约 36s）。

> **与任务描述不符之处（如实记录）**：本条原本要求把用例**加进**已有的 `test/core/stress.test.ts`；实际产物是**新建独立文件** `test/core/stress-lock.test.ts`。
> 替代理由：编写期间另一个 Worker 正在并行修改其它 `test/core/*` 文件，独立文件可避免两个会话写同一文件。内容覆盖与断言强度不受影响。

**结论**：在 `ctx.fs → node:fs` 降级路径下，**压测未复现双领**，`task-store.ts` 中「lock 文件存在但状态未落盘」的并发分支也始终未被触发。
因此 **P6 暂不修改**，待更高并发或真实故障样本再评估 —— 本节据此把 §12.11.1 矩阵 ⑦ 行从「未验证」更新为「压测未复现」。

## 12.12.5 P2 / P4：不在本次范围

| ID | 级别 | 问题 | 状态 |
|---|---|---|---|
| **P2** | 高 | 配置热重载对已启动 Worker 不生效，且不可从症状区分 | **已决定不修**，见下 |
| **P4** | 中 | `staleAssignmentSec` 无下限保护 | **未修复**，不在本次范围 |

**P2 的最终处置（v1.2.0 封版决定）：不修代码，改为文档约束。**

P2 的根因在 DSH 宿主——配置快照在会话/纤维创建时固定，插件在 `apply()` 里拿到的是一个已经定型的
config 对象，没有任何接口能让它请求重读。在插件层绕过（例如自行监听 `cordis.patch.yml` 并热替换）
需要重新实现宿主的配置生命周期，风险远大于收益，因此**明确不做**。

改为在 README §4「Restart DSH」里把这条写成硬约束，并用封版前实测到的证据支撑：
删除 `quality_gate_command` 后，重载纤维、卸载 entry、重新安装包三条路径**全部报告成功**，
而那个已被删除的命令仍在执行——只有在 DSH 重启后才真正消失。
这比「没有热重载」一句更具体：**任何未伴随重启的配置修改，都应视为未生效。**

P4 停在原状：宽限窗口降低了它的杀伤力，但下限保护仍未实现。

P3 的宽限窗口已显著降低 P4 所述「把阈值当越快越好的旋钮」的杀伤力（误杀被推迟到 1.5× 且先告警），**但不等于 P4 已修**：
下限保护与低阈值告警仍未实现。

## 12.12.6 验收规范：`--test-isolation=none` 必须写死

§12.11.7 的结论在 v1.0.0 中升格为**验收规范**：本仓库所有测试命令一律带 `--test-isolation=none`。
裸跑 `node --test` 在 DSH 沙箱下因 `spawn EPERM`（errno -4048）必然失败，会把**绿灯误判成红灯**。

## 12.12.7 v1.0.0 补丁状态总表

| ID | 级别 | 状态 | 落地文件 | 关键证据 |
|---|---|---|---|---|
| **P1** | 致命 | ✅ 已修复 | `task-store.ts` | task-store.test.ts 69/69 |
| **P3** | 高 | ✅ 已修复 | `task-store.ts` / `auto-reap.ts` / `tools-file.ts` | auto-reap.test.ts 12/12 |
| **P5** | 中 | ✅ 已修复 | `task-store.ts` / `tools-file.ts` | task-store.test.ts 74/74 |
| **P6** | 高 | ⚠️ 压测未复现，暂不修改 | `stress-lock.test.ts`（新增证据） | 400 次抢占零双领 |
| **P2** | 高 | ❌ 不在本次范围 | — | — |
| **P4** | 中 | ❌ 不在本次范围 | — | — |

> 与本表不同步的一处历史表述：§12.11.1 矩阵 ⑦ 行已随 §12.12.4 更新为「压测未复现」，其余 ①-⑥ 行保持 v0.9.0 当时的原始结论未改。


## Appendix A. Engineering caveat: the line-count unit for UTF-8 files

**Problem**: in this repository `DESIGN.md`, the plugin source and the task JSON are all **UTF-8 without BOM**, while Windows PowerShell's `Get-Content` **decodes with the system ANSI code page by default (GBK / CP936 on this machine)**. UTF-8 Chinese characters are multi-byte sequences; decoding them as GBK double bytes produces mojibake and, during decoding, **swallows part of the LF bytes**. Therefore:

```powershell
(Get-Content $f).Count              # ❌ 786   —— too small, and unstable
(Get-Content $f -Encoding UTF8).Count  # ✅ 1045
```

**Measured this time** (`DESIGN.md`, 74,921 bytes):

| Unit | Result | Verdict |
|---|---|---|
| `Get-Content` (default, GBK) | **786 lines** | ❌ wrong — DBCS decoding swallowed 259 LFs |
| `Get-Content -Encoding UTF8` | **1045 lines** | ✅ |
| LF byte count (`ReadAllBytes`, counting `0x0A`) | **1045** | ✅ baseline |
| `read` tool `total` | **1045** | ✅ |

**Consequence**: during this development, the line counts in several interim reports ("839 lines", "742 lines", etc.) were **inaccurate** because of this unit. The numbers themselves do not affect functionality, but they mislead acceptance judgement — for example, a check such as "was the file written completely?" can reach a wrong conclusion.

**Rule (to be followed from now on)**:

1. To count lines/characters of UTF-8 text you **must** add `-Encoding UTF8`, or switch to a byte-level method:

   ```powershell
   $lf = 0; foreach($b in [System.IO.File]::ReadAllBytes($f)){ if($b -eq 10){ $lf++ } }
   ```

2. Prefer the `read` / `grep` tools to read files — they handle UTF-8 and naturally avoid this problem.
3. When writing acceptance scripts, do **not** use bare `Get-Content` for any counting or string comparison; if content comparison is required, decode explicitly first.
4. The same applies to `Select-String` (same default encoding) and `Out-File` (which writes UTF-16LE by default; use `-Encoding utf8` explicitly).

> This caveat has nothing to do with dispatch, but it is a **hard constraint of the acceptance stage**: a wrong unit makes a correct implementation look like a failure, and vice versa.

## 12.13 v1.1.0：质量门禁与基准测试

本节记录 v1.1.0 的两块新内容：**质量门禁**（把"Worker 说完成了"与"池子承认完成了"分开）和
**基准测试**（用真实运行的数字回答"能力路由到底值不值"），外加跨进程锁的验证结论。

> **证据纪律**：本节引用的每个数字都能在仓库里找到出处 —— 门禁来自 `src/core/task-store.ts` 与
> 对应测试，基准来自 `benchmark/RESULT.md`，跨进程锁来自 `test/core/concurrency.test.ts`。
> 凡未接通、未实测的部分，一律标「**未接通**」或「**未验证**」，不当作已完成。

### 12.13.1 问题：`success: true` 只是一个声明

`swarm_complete` 的 `success` 参数是 **Worker 自报**的。它只能说"这个 Worker 觉得自己做完了"，
无法回答三个更要紧的问题：工作区还能编译吗？类型还过吗？测试还是绿的吗？

压测里真实发生过这种失真：执行者写下自认为正确的 description 与 result，而被描述的机制
从头到尾没有发生过（§12.11.2 的 `e2e-D-docs` 即一例）。一个自信的 Worker 可以交回一个
**自信地错**的任务，而池子没有任何机制能察觉。

### 12.13.2 机制：成功完成之后、落盘之前跑一次门禁

配置项 `quality_gate_command`（`src/config.ts`）：**空串为默认 = 不开启门禁**，即既有行为完全不变；
非空时，每一次 `success: true` 的完成都会执行该命令，**非 0 退出即判失败**。

`completeTask` 在写任何状态之前先跑门禁（`src/core/task-store.ts`），因此：

| 场景 | 结果 |
|---|---|
| 命令为空 / 纯空白 | 视为未配置，走原 `completed` 逻辑 |
| 门禁通过 | `completed`，message 追加 `(quality gate passed)` |
| 门禁非 0 退出 | **强制 `failed`**（retry 耗尽则 `blocked`），`retry_count + 1` |
| `success: false` | **不跑门禁**，走原失败路径 |

**失败语义的三处细节**：

- `failure_reason` 写成 `Quality gate failed: ` + 输出，输出**截前 500 字符**后加省略号
  （`QUALITY_GATE_OUTPUT_LIMIT = 500`）—— 完整日志可能上万行，塞进任务记录会让状态文件本身不可读。
- 门禁失败走的是**与 `success=false` 完全相同**的 retry 记账路径，不是第二条分支。一个码路记一次账，
  才不会出现"门禁失败"和"Worker 失败"两套计数互相打架。
- 门禁失败**计入 `failed_count` 而非 `success_count`**，所以它同样会喂给 P5 修好的性能样本统计，
  不会让一个反复被门禁打回的 Worker 在画像里显得很可靠。

### 12.13.3 为什么门禁的 runner 是**可注入**的

`completeTask` 在参数列表**末尾**追加可选的 `CompleteTaskOptions`，原有 6 个可选参数全部保持兼容；
其中 `qualityGate.runner` 类型为 `(command, cwd) => { ok, output }`，默认是实现 `qualityGateRunner`
（`execSync`，`stdio: ['ignore','pipe','pipe']`，编码 utf8，超时 300 秒，stdout+stderr 合并；
**抛异常也视为失败**，回退到 `error.message`）。

这样做有三个理由：

1. **core 保持可脱离宿主测试**。`src/core/` 的契约是"不依赖 DSH 宿主"，门禁若硬编码
   `execSync`，每个门禁用例就都得真起一个 shell 进程 —— 慢、平台相关、还可能被沙箱拒绝。
   注入 fake runner 后，10 个门禁用例断言的是**决策逻辑**，一个进程都不起。
2. **测试可以断言"有没有被调用"**，而不只是看结果。例如 `success: false` 时 runner 调用计数必须为 `0`，
   这比"看起来没跑"强得多。
3. **接缝留在正确的层级**：生产路径不传则用默认实现，测试路径传 fake —— 同一份判断逻辑，两种执行器。

**为什么 `success=false` 不跑门禁**：Worker 已经自己承认失败了，此时再跑一遍构建只是浪费一次
5 分钟的 `npm test`，且无法改变结论 —— 门禁只能**降级**结果，永远不能**救回**一个失败。

**cwd 的坑（实测踩到并修正）**：门禁最初默认在 `store.dirPath` 下执行，而 `dirPath` 是
`<workspace>/.dsh-tasks` —— 那是只有任务文件的记账目录，没有源码，`npm test` 在那里必然失败。
现已改为 `store.workspacePath`（池的父目录）。也不用 `process.cwd()`：本部署里它是 profile 目录，
同样不是被调度的工作区。

### 12.13.4 接通状态：**已端到端接通（adapter 已合入）**

三个环节现在全部就位：

- `src/config.ts` 声明 `quality_gate_command`（默认 `''`）；
- `src/core/task-store.ts` 的 `completeTask` 实现门禁逻辑且 runner 完全可注入；
- `src/tools-file.ts` 的 `swarm_complete` **已按第 8 个参数**传入
  `{ qualityGate: { command }, cwd: store.workspacePath }`，`src/index.ts` 把
  `config.quality_gate_command ?? ''` 一路接到 `registerFileTools`。空/空白命令**不传** `options`，
  让"未配置"与"配置为空"在类型层面就是两回事。

> **历史记录（值得保留）**：v11-gate-core 与 v11-config-gate 合入时，`swarm_complete` 仍以 6 参旧签名调用，
> 于是 `quality_gate_command` 配了也**不会触发门禁** —— 配置项存在，功能却不存在。这个缺口是在
> v11-design-doc 的核查阶段被发现的，随后由 v11-gate-adapter 补上。**教训：配置文件里出现一个字段，
> 不等于那条链路被接通；验收要盯调用点，不是盯 schema。**

**验证记录（真实 `execSync`，非假 runner）**：

| 场景 | 结果 |
|---|---|
| 门禁命令 exit 0 | `code=completed`，message 含 `quality gate passed` |
| 门禁命令 exit 3（stderr 输出 `BOOM`） | `code=failed`、`status=failed`、`retry_count=1`、`failure_reason` 以 `Quality gate failed: BOOM` 开头 |
| cwd 解析 | 落在**工作区**（池根 `.dsh-tasks` 的父目录），不是 `.dsh-tasks` 也不是 profile 目录 |

> ⚠️ **沙箱约束：子进程派生授权按会话生效。** 同一工作区内，**Lead 会话**可以起 shell
> （`execSync` 的 `echo` / `node --version` / `npm --version` 均成功），而**teammate 会话**会被拒绝
> （`spawnSync C:\WINDOWS\system32\cmd.exe EPERM`；已受控复现 6 种场景，含工作区根目录、含
> `qualityGateRunner` 使用的 `stdio: ['ignore','pipe','pipe']`、含系统临时目录，全部 EPERM）。
> 因此**门禁的真实执行必须在宿主会话侧完成验证**；在 teammate 会话里看到 EPERM 属于会话级限制，
> 不代表门禁接线有缺陷。此现象与 `node --test` 需要 `--test-isolation=none` 同源（子进程/管道 stdio 被拒）。

### 12.13.5 基准测试结论（数字全部来自 `benchmark/RESULT.md` 的真实运行）

`benchmark/run.ts` 用固定种子 `20261031` 生成 **20 个任务**（15 个要求 `code`、5 个要求 `docs`）与
**5 个 Worker**（3 个声明 `code`、2 个声明 `docs`），同一份种群跑两种模式：

| 指标 | Baseline（轮询） | With routing |
|---|---:|---:|
| 分配数 | 20 | 20 |
| 成功 | 11 | 20 |
| 失败 / 不可分配 | 9 | 0 |
| 浪费的分配 | 9 | 0 |
| 成功率 | **55.0%** | **100.0%** |
| 浪费率 | **45.0%** | **0%** |

**关键实现约束**：routing 模式的每一次接受/拒绝，都来自**直接调用生产代码的 `profileRefusal`**，
基准里没有重新实现一套简化能力判定 —— 它只决定"按什么顺序问"。Worker 画像也走
`resolveWorkerProfile`，所以拒绝读作真实能力缺口，而不会落进 `isDefault` 的"未登记 id"分支。

**可复现性（实测，非声称）**：连续运行 3 次，stdout 逐字节相同、`RESULT.md` 的 SHA256 完全一致。
进一步用 `BENCH_SEED` 扫 6 个种子（1 / 2 / 7 / 42 / 20261031 / 999999）：

- **routing 恒为 100%**（1 个 distinct 值）；
- **baseline 在 35% ~ 65% 之间波动**（4 个 distinct 值）。

这个不对称正是要证明的东西：**routing 收敛，轮询靠运气**。种子只改变"哪个 Worker 撞上错配"，
不改变 `profileRefusal` 的判定，所以 routing 对种子不敏感。

**结论的边界（不粉饰）**：routing 的 100% 来自这份配比**本身可满足** —— 3 个 code Worker 覆盖 15 个
code 任务，2 个 docs Worker 覆盖 5 个 docs 任务。它**不是**"路由永远万能"的证据。若某个能力维度没有
任何 Worker 声明，任务会走 `unassignable` 分支被如实报出，而不是被算进成功。

**这份基准测不到的第二个能力：负载均衡。** 门禁 `profileRefusal` 只回答一个问题 ——
*这个 Worker 能不能接这个任务*。它不知道 Worker 当前背了多少活，所以交接循环里总是取"第一个接受者"，
结果在 routing 模式下：

| 模式 | `worker-code-0` | `worker-code-1` | `worker-code-2` | `worker-docs-0` | `worker-docs-1` |
|---|---:|---:|---:|---:|---:|
| Baseline | 4 | 4 | 4 | 4 | 4 |
| With routing | **15** | 0 | 0 | **5** | 0 |

「正确性」与「均衡性」是两项不同的能力，本基准只证明了前者：

| 能力 | 本基准是否证明 | 来源 |
|---|---|---|
| **正确性** —— 没有任务落到接不住的 Worker 上 | ✅ 100% vs 55% | `profileRefusal` 能力门 |
| **均衡性** —— 工作均匀摊到空闲 Worker 上 | ❌ 15/0/0 与 5/0 | 未实现 |

实际运行中影响小于表面：Worker 是**拉取**而非被推送，谁先干完谁领下一个，池子会自然趋于均衡。
但「均匀摊分」**不是**路由门提供的保证，不应把 100% 读成它同时解决了负载问题。

### 12.13.6 跨进程锁验证：P6 的疑虑结掉了吗

**结论：结掉「进程内假并发」这一半，但没结掉「`ctx.fs` 与 `node:fs` 可见性分裂」那一半。**

`test/core/concurrency.test.ts` 新增的用例让**两个真实 OS 进程**同时 `openSync(path, 'wx')`
抢同一把锁，共 5 轮，断言恰好一个 `won`、恰好一个 `EEXIST`、且两个 racer 的 pid 不同；
另加一轮"锁已存在时第三个进程必须 `EEXIST`"，证明锁真的落在磁盘上。结果：**7/7 pass**。

**这个测试不是摆设，我验证过它有牙**：把 racer 换成不使用 `O_EXCL` 的普通 `writeFileSync`，
同样 5 轮 → **5/5 轮都出现 2 个 winner**。也就是说"恰好一个胜者"这条断言确实能抓住非原子锁；
不这样做一遍，没人知道它是不是永远为绿。

**仍然没有结掉的**：§12.11.6 / §12.12.4 的 P6 讲的是 `ctx.fs` 失败后**静默回落 `node:fs`**
导致两条路径混用。本用例验证的是"`node:fs` 这一条路径上 `O_EXCL` 确实是原子的"，
它**没有**验证两个进程分别经由 `ctx.fs` 与 `node:fs` 时能否互相看见对方的锁。
后者在沙箱下 `ctx.fs` 一律被拒，构造不出来，因此仍然**未验证**。
P6 的处置维持 §12.12.4 的结论：**压测未复现，暂不修改**。

**附带发现（沙箱约束，值得单列）**：本环境下 `child_process.fork()` 直接 `spawn EPERM`（errno -4048），
与 stdio 是否 piped 无关；`spawn` 只要捕获管道 stdio 也 EPERM。**子进程唯一可行的姿势是
`spawn(..., { stdio: 'ignore' })` + 结果写文件回传。** 这条限制同样解释了 `node --test` 为何必须
带 `--test-isolation=none`（§12.11.7 / §12.12.6）。

## 12.14 v1.2.0：防长任务阻塞（自我评估呼救 + Lead 强制拆分）

### 12.14.1 要解决的问题：阻塞，而不是失败

调度器的效率损失有两种，形式完全不同：

| 失败形态 | 现象 | 代价 |
|---|---|---|
| **显式失败** | 任务 `failed`，走重试/blocked | 一次重试，可控 |
| **静默阻塞** | 一个任务 running 很久，占着 slot，所有 `blocked_by` 它的人都饿着 | **整条依赖链停摆**，且没有任何信号 |

第二种才是真正的痛点。P3 的两阶段宽限（§12.12.2）解决的是「Worker 死了没人管」，但**一个活得好好的 Worker 在错误的题目上死磕**，心跳正常、lease 健康，任何看门狗都判不出来。
解耦办法不是加一个更强的看门狗，而是**让 Worker 自己认输，让 Lead 被迫重拆**。

### 12.14.2 Worker 侧：自我评估呼救

写进 `PROTOCOL_TEXT` 的强制约束（与派发消息一起下发）。`swarm_start` 之后，出现下面任意一条即**严禁死磕**：

- 需要修改的文件超过 **3** 个；
- 预计代码逻辑超过 **200** 行；
- 连续修复编译/测试错误达到 **2** 次仍不过。

此时必须 `swarm_escalate`，`reason` 写 `Task too large, needs decomposition` 并附当前报错原文，然后停止工作、保持静默。

**为什么是这三条阈值**：它们都是 Worker **在开工后很快就能自评**的事实，不需要预测。文件数与行数是规模信号，连续失败是「方向错了」信号——而重复同一个修复两次仍然失败，通常意味着问题不在那个修复上。

**为什么靠协议而非强制**：调度器看不到 Worker 的内部状态（改了哪些文件、试了几次）。真要强制，得让 Worker 每步上报，那本身就是巨大的开销。协议 + 工具返回文案引导是性价比最高的做法；硬拦截（`ctx.tools.guard`）被评估为不必需。

呼救成功后，`swarm_escalate` 的返回值追加：

```
Escalated successfully. The Lead has been notified. Stop working and remain silent.
```

这句话是必要的：一个刚刚放弃任务的 Worker，若没有明确的「停下」指令，很容易继续「再试最后一次」。

### 12.14.3 Lead 侧：禁止原样重派

**触发条件**：`swarm_status` 中出现 `blocked` 且 `failure_reason` 含 `Task too large` 的任务。

**强制动作**：**禁止原样重派**（重新 `swarm_start`，或 `swarm_release` 让它被同样方式领走，都算违规）。必须：

1. 用 `swarm_plan` 拆成 **2–4 个更小的任务**，每个都能独立验收；
2. 用 `blocked_by` 接好拆出来的任务与原任务的前置依赖；
3. 原任务标记为不再使用（或作为汇总节点）；
4. 再唤醒空闲 Worker 去领新任务。

**为什么必须禁止原样重派**：原任务之所以被退回，是因为它「太大」——这个属性不会因为换个人做而改变。重派的结果是同一个任务在池子里转一圈，换一个 Worker 再认输一次，白白消耗两轮上下文。**不做拆分的重试不是重试，是浪费。**

**拆分时的硬约束**：新任务各自的 `write_scopes` 必须互不重叠，否则它们之间会立刻 `scope_conflict`（§12.11.2 已记录过的陷阱）。

> **v1.5.1 追加**：Lead 侧还有一条与「拆分」并列的强制约束——建池后与出现新 ready 任务时必须 `list_agents` 唤醒 inactive Worker，并把任务分给下一个空闲 Worker，严禁连续塞给同一个 Worker。见 §12.18.4《负载均衡与强制唤醒铁律》。

### 12.14.4 配套：`max_duration_ms` 超时高亮

`TaskRecord` 新增可选字段 `max_duration_ms: number`（默认 0 = 不限），`swarm_plan` 接受传入。

`viewOf` 派生 `overdue: boolean`，判定为：任务 `running`、有可解析的 `started_at`、`max_duration_ms > 0`，且 `now - started_at > max_duration_ms`。

`swarm_status` 对被判定 overdue 的行追加：

```
[OVERDUE, running 12m ago, budget 5m — consider extending, splitting, or interrupting]
```

并在汇总行加 `⏱ N running task(s) past their own max_duration_ms` 提示。

**OVERDUE 与 STALE 是两条正交的信号，这个区分是本设计的要点：**

| 标记 | 回答的问题 | 判据 | 意味着 |
|---|---|---|---|
| `STALE` | 这个人还在吗？ | lease（heartbeat）超时 | 可能死了，该回收 |
| `OVERDUE` | 是不是比预期久太多了？ | 实际耗时 vs 任务自己的预算 | 估计错了，或 Worker 卡在错的题目上 |

一个心跳完全正常、lease 健康的任务**可以同时是 OVERDUE 的**——这正是看门狗看不见、而 Lead 必须看见的那一类。

**为什么只高亮、不击杀**：杀掉一个 running 任务会丢弃它已经完成的工作，而这个决定应该由 Lead 结合上下文来做（也许只是预算设得太紧，延长即可；也许是真卡住了，该拆）。渲染层只负责把事实摆出来。

**实现细节**：`overdue` 必须依赖**可解析的 `started_at`**。没有启动时间的任务（pending，或异常记录）一律判 `false`——用 `claimed_at` 去凑会是猜测，而猜测在这里意味着一次错误的打断。

### 12.14.5 测试

`test/core/state-machine.test.ts` 新增 7 个用例，覆盖：预算 0 不告警、预算内不告警、超预算告警、**overdue 与 stale 相互独立**（心跳正常的超时任务 stale=false 但 overdue=true）、非 running 状态永不 overdue、`max_duration_ms` 经 JSON 往返不丢失、负值被 `coerceTask` 归零。

全量由 135 → **142**，全部通过。

## 12.15 v1.4.0：隔离、预算、升维、Whisper 与 Anchor 召回

v1.2.0 解决的是「任务卡住」；v1.4.0 解决的是**并行之下另外五个会静默出错的地方**：

| 缺陷 | 后果 | v1.4.0 的答案 |
|---|---|---|
| 多个 Worker 同时改同一个工作区 | 半成品互相覆盖，主分支被污染 | `high` 复杂度任务在**独立 git worktree** 中执行，回流走 `--no-ff` 合并；冲突打回 `blocked` |
| 一个任务无限烧 token | 预算失控，且失败后无法归因 | `max_budget_tokens` + `tokens_used` **熔断**，越界记录为 `blocked` |
| 模型太弱，反复失败却没人知道 | 同一个任务换人重试，问题原样复现 | 连续失败 2 次置 `needs_upgrade`，由 Lead **显式**换更强模型/Worker |
| Lead 想追加指示只能 `send_message` | 打断 Worker 当前轮次，或叫醒不该叫醒的会话 | `swarm_whisper` / `swarm_inbox`：落盘、不打断、读即确认 |
| 同一个问题被反复重新解决 | 上下文无法复用，历史结论埋在 result 里 | `anchors` + `swarm_recall`：按持久定位符召回 |

### 12.15.1 `TaskRecord` 新增字段

全部为**向后兼容的可选字段**：旧池子里的 JSON 没有它们时，`coerceTask` 补齐默认值，六状态机语义不变。

| 字段 | 类型 / 默认 | 含义 |
|---|---|---|
| `model` | `string` / `''` | 本任务被**记录**为使用的模型名；`''` = 继承（渲染为 `inherit`）。只用于展示与审计 |
| `needs_upgrade` | `boolean` / `false` | 连续失败达到阈值后的**建议换模型**标记；纯建议，不改变任何状态迁移 |
| `consecutive_failures` | `number` / `0` | 上一次成功之后的连续失败次数；成功时归零 |
| `anchors` | `string[]` / `[]` | 2–3 个持久定位符（`文件:行`、符号名），供 `swarm_recall` 搜索 |
| `max_budget_tokens` | `number` / `0` | 整任务（跨多次尝试）的 token 预算上限；0 = 不限 |
| `tokens_used` | `number` / `0` | 已累计消耗的 token；只由**成功**的尝试累加 |
| `workspace` | `string` / `''` | 隔离 worktree 的绝对路径；`''` = 在主工作区执行（1.4.0 之前的行为） |

读取路径全部经过 `coerceTask` 白名单：`needs_upgrade` 只有字面 `true` 才为真，数字字段被 `Math.max(0, …)` 归零，`anchors` 只保留字符串。**不信任池子文件**是既有原则，新字段不例外。

### 12.15.2 Worktree 隔离与「合并冲突 = 打回」

**触发条件**：`swarm_claim` 成功后，仅当 `complexity === 'high'` 时创建隔离工作区。

**创建**（`src/core/workspace.ts`）：`git worktree add --detach <tasksRoot>/.dsh-tasks/workspaces/<task_id> HEAD`。路径记录进 `workspace` 字段，`swarm_claim` 的返回值把它打印出来，Worker 必须在**那里**编辑——在主 checkout 里改，合并时看不见。

**回流**（`swarm_complete`，成功且未触发预算熔断时）：

1. 在 worktree 里 `git add -A`，无改动则直接返回 `ok: true`（空工作区不是错误）；
2. 建临时分支 `swarm-merge-<taskid>-<pid>-<ts>-<rand>` 并提交（身份用 `-c user.name/user.email/commit.gpgsign=false` 注入，不依赖宿主配置，也不会触发签名提示）；
3. 在**主 worktree** 里 `git merge --no-ff <branch>`；
4. 失败时用 `git rev-parse -q --verify MERGE_HEAD` 判断是否真的停在冲突上：是则 `git merge --abort`，主 HEAD 原样不动，返回 `{ ok: false, conflict: true }`。

**冲突的语义是 `blocked`，不是 `failed`。** 冲突意味着「两块工作真的撞了」，换个人重跑并不会让它消失；重试只会再撞一次。因此 `completeTask` 把它写成 `status: 'blocked'`、`failure_reason: 'Merge conflict'`（其他合并失败写 `Merge failed: <git 输出>`），并**不**把记录写成 `completed`——合并没进主树，`completed` 就是谎言。

**清理是幂等的**：`release` / `escalate` / `reap`（release 或 heartbeat timeout）/ `complete` 的任何结局都会 `removeWorkspace`；claim 写盘失败也会立刻删除刚创建的 checkout，避免留下孤儿 worktree。`git worktree remove --force` 从主 worktree 执行，不存在的目录视为成功。

**失败尝试的产出被丢弃**（不合并、只删除）。这是刻意的：失败分支上的半成品没有经过验收，合并它等于把已知有问题的代码塞进主树。

**降级是显式的**：不在 git 仓库里、或 `git worktree add` 失败时，claim 仍然成功，`workspace` 保持 `''`，行为等价于 1.4.0 之前。隔离是**安全增益**，不是硬保证——这与 v1.0 的 `ctx.fs` 降级原则一致：能降级，但必须可见。

### 12.15.3 预算熔断：`max_budget_tokens`

`completeTask` 在落盘前做一次记账：

```text
reportedTokens = actual_tokens（仅当是有限非负数，否则 0）
tokensUsed     = 记录里的 tokens_used + (effectiveSuccess ? reportedTokens : 0)
budgetExceeded = effectiveSuccess && max_budget_tokens > 0 && tokensUsed > max_budget_tokens
```

四条刻意的设计决定：

1. **只累加成功尝试的 token。** 失败的尝试走自己的重试账本（`retry_count`），把它的消耗混进预算会让「失败」与「超支」两个事实互相污染；而一次通过质量门禁的尝试，钱是真花了，所以即使随后因预算被拦，`tokens_used` 也要落下。
2. **严格大于才熔断。** 恰好等于上限是允许的——预算写的是「不能超过」。
3. **只在「本来会成功」的路径上熔断。** 一个已经失败的尝试若被改写成「预算超支」，真实失败原因就被吞掉了。失败有失败的账。
4. **熔断的结果是 `blocked` 而不是 `failed`。** 任务没有做错，是这个块太贵；该由人决定追加预算、拆小，还是换更省的 Worker。同时 `removeLock` 掉认领锁——认领者已经交付，不该继续占着 slot。事件记 `blocked:budget`。

**代价要说清楚**：熔断发生在完成时，无法中途叫停。一次尝试可以超支后才被记账；且超支时**不合并** worktree（与失败尝试同一处理），已完成的产出被丢弃。它是检查点，不是 kill switch。

### 12.15.4 `needs_upgrade`：失败升维

```text
hasModel = model !== ''
streak   = hasModel ? consecutive_failures + 1 : consecutive_failures
needsUpgrade = hasModel && streak >= 2 ? true : needs_upgrade
```

- **必须有 `model` 才计数。** 没有记录模型的任务，失败只走普通重试账本；给一个「不知道是谁跑的」任务贴「该换模型」是凭空发明事实。
- **阈值 2。** 一次失败可能只是题目难；同一任务连续两次失败，最可能的解释是执行它的模型/Worker 不胜任——这正是需要 Lead 干预的信号，而不是再来一次。
- **成功清零 streak，但不清 `needs_upgrade`。** 一次侥幸通过不能证明弱者变强了；标记记录的是「已经发生过需要替换的证据」。
- **纯建议。** 状态机、路由拒绝码都不看它；它只是 `swarm_status` 行尾的 `⚠ needs_upgrade`。

### 12.15.5 Whisper 信箱：`swarm_whisper` / `swarm_inbox`

**为什么不是 `send_message`**：`send_message` 会**开始一个 turn**。这对「马上回来」是对的，对「你下次开工时从 max-4 开始」是错的——它会打断 Worker 正在做的事，或者叫醒一个本该静默的会话（§6 的静默执行原则）。whisper 是落盘的：Worker 忙、闲、甚至还没被创建，话都在；直到它主动来取，成本为零。

**存储**：`<tasksRoot>/.dsh-tasks/inbox/<worker_id>.json`，一个 Worker 一个文件，内容为 `InboxEntry[]`（`ts` 由写入侧本地时钟生成，`from` 默认 `lead`，`text` 已 trim）。

**投递语义**：

- **append 不做「读-改-写」的竞态窗口**：重新读文件、追加、写临时文件、`rename` 就位——读者永远看不到半截数组；
- `readInbox` 是 **ack**：先 `rename` 走（`<file>.<pid>.ack`），再读、再删。先清后读正是并发 append 安全的关键——append 看到原文件不存在，就写一个新文件，而不是被清理步骤删掉；
- 第二次读只会拿到**新写入的那批**，重复读不是确认；空信箱是 `ok: true`，不是错误；
- 损坏的文件当作空信箱消费掉（并允许下一次 append 覆盖它）：一个 JSON 语法错误不该让 Worker 永远取不到指令；
- `worker_id` 直接进路径，因此用 `^[A-Za-z0-9][A-Za-z0-9._-]*$` + 拒绝 `..` 做**包含性校验**，`../lead` 写不出 inbox 目录；
- 单条 **≤ 1000 字符**：它是指令，不是第二份任务书/交接文档；长内容属于任务描述或仓库文件。

所有函数返回结果对象而非抛异常：信箱故障**不允许**让触发它的 claim/plan 失败。

**使用节奏**：派发协议要求 Worker **每 3 步、以及每个任务开始前后** 调一次 `swarm_inbox`。需要立刻唤醒、改派或中断，仍然用 `send_message`。

### 12.15.6 Anchor 与 `swarm_recall`

**anchor 是什么**：一条**能被再次命中的持久定位符**——`src/core/task-store.ts:claimTask`、`TaskStore.writeExisting`、某个决策 id。它回答「去哪找」，而不是「做了什么」；「已完成」「测试全绿」这类描述不是 anchor，因为搜它没有意义。

**写入**：`swarm_plan` 可带 `anchors`（trim、去空）；`swarm_complete` 也可带，且在**状态迁移之前**写进记录——`completeTask` 会 `spread` 它读到的记录，完成后再补写就是与第一次写竞争的第二写。补写只对 `claimed`/`running` 的任务生效，且**best-effort**：记不下 anchor 不能把一件已完成的工作变成失败任务。

**检索**（`src/core/recall.ts`）：四个字段 `anchor` → `title` → `description` → `result`，大小写不敏感**子串**匹配，无分词器、无模糊距离。

- 排序按「最早命中的字段」的质量，anchor 高于 title，高于 description/result；同质量按 `task_id` 排序，因此同一查询两次返回同一份 shortlist（目录遍历顺序不稳定，排序不能也不该依赖它）。
- 命中结果报告 `matchedIn`，让调用者分得清「这个任务就是在讲它」和「它的某一步顺带提过」。
- `limit` 默认 20，`0` 表示不设上限；空查询不匹配任何东西（否则每次调用都返回全池）。
- **不猜**：近似匹配是猜测，而 Worker 按错误 anchor 行动会浪费一整轮——这是本设计刻意拒绝的功能。
- 池子读不出来时，`swarm_recall` 报告 `ok: false` 并带 `degraded`，而不是把「读失败」伪装成「无命中」——后者是静默错误，代码库在别处同样拒绝。

### 12.15.7 明确保证：没有暗中模型降级，模型控制权归开发者

这一条是**用「不存在」实现的**，不是配置项：

- 调度器不认识 provider，没有模型客户端，没有任何「失败→换便宜模型→重试」的分支；
- `model` 只是被记录。`swarm_status` 行尾的 `[ROUTING] Task <id> on <model|inherit>` 是**展示**，不是决策；
- `needs_upgrade` 只是建议。把它变成动作的，只有 Lead/开发者；
- 任务连续失败，`swarm_release` 让它回到池子，下一个**声明了能力**的 Worker 原子竞争——换的是 Worker，而且这是既有路由规则的结果，不是模型降级；
- 质量门禁失败、预算超支、合并冲突都不会触发任何模型替换，只产生 `failed`/`blocked` 记录。

用一句话写进 README 与协议文本：

> **There is no hidden model downgrade: model control belongs to the developer.**
> 调度器不做、也不会做任何自动换模型；`model` 是记录，`needs_upgrade` 是信号，换模型是人的显式动作。

**为什么要写成声明**：并行调度里最危险的不是调度器做错决定，而是它**替人做了一个没人同意的决定**——悄悄把任务交给更弱的模型，短期看「有产出」，长期看质量下降且无人归因。能力路由（§12.6）选择的是**声明过能力**的 Worker，而不是偷偷降级；两者边界必须写清楚。

### 12.15.8 测试

v1.4.0 新增 **39** 个用例，全量 **193** 个全部通过（单进程、沙箱安全）：

| 测试文件 | 用例数 | 覆盖 |
|---|---:|---|
| `test/core/workspace.test.ts` | 6 | 真实 `git`：detached worktree 创建、已存在路径拒绝、`--no-ff` 回流、空工作区 no-op、冲突且主 HEAD 不变、`removeWorkspace` 幂等 |
| `test/core/inbox.test.ts` | 10 | append 保序、读即 ack、二次读为空、损坏文件消费为空、单条坏记录被跳过、路径逃逸 id 被拒、空 whisper 被拒、并发 append 在 drain 中幸存 |
| `test/core/recall.test.ts` | 10 | 大小写不敏感、四字段命中、anchor 高于 title、同质量按 id 稳定、limit、空查询不匹配、真实池子端到端 |
| `test/core/state-machine.test.ts` | +5 | 新字段默认值、显式值保留、JSON 往返、类型白名单、缺失字段回落 |
| `test/core/task-store.test.ts` | +8 | 预算熔断/累加/恰好等于上限、连续失败置 `needs_upgrade`、无 model 不计数、高复杂度完成回流、冲突打回、release 清理 worktree |

**一处需要记录的数字修正**：`README.md` 与本文档此前分别写着 135 / 142 个测试，而用 `git show HEAD:test/...` 静态统计 v1.2.0 基线实际是 **154** 个。v1.4.0 是 154 + 39 = **193**，这是 `npm test` 的实际输出，文档现在以它为准。

### 12.15.9 边界

- **worktree 隔离仅覆盖 `high`**；`medium`/`low` 仍在主工作区顺序执行（它们本来就假定不会与别人撞车，且建 worktree 有真实成本）。
- **隔离依赖 `git` 二进制与一个 git 仓库**；失败时 claim 被拒为 `isolation_unavailable`，任务保持 `pending`（v1.4.0 曾静默降级为 `workspace: ''`，v1.4.1 修正，见 §12.16.1）。
- **冲突不会被自动解决**：`blocked` + `Merge conflict` 等人（或拆小任务）处理；隔离分支的改动被丢弃，不会强行覆盖主树。
- **预算不能中途刹车**，只能在完成记账时熔断；超支的产出不合并。
- **whisper 不是交接通道**：≤1000 字符、按 Worker 的节奏取；关键指令仍应 `send_message`。
- **recall 是子串匹配**：没有分词、同义、模糊；anchor 写得含糊就搜不到，这是刻意的「宁可没有，也不猜」。

## 12.16 v1.4.1：两个边界修复（隔离失败即拒绝、空门禁不误报）

v1.4.0 上线后暴露出两个只在**边界**出现的静默缺陷：一个是「该拒绝时放行」，一个是「没发生的事被写进消息」。两者都不改变正常路径，却会让调用方收到与事实不符的结论。

### 12.16.1 `isolation_unavailable`：隔离无法建立时不再降级 claim

- **缺陷**：`claimTask` 对 `complexity === 'high'` 的任务调用 `createWorkspace`，失败时把 `workspace` 留空并**照常写 claimed 状态**。后果是「高复杂度任务」在非 git 的 `tasksRoot` 里被派发到主工作区执行——隔离承诺被静默撤销，而调用方从 `workspace: ''` 无法分辨「该任务不需要隔离」与「隔离失败」。
- **修复**：`createWorkspace` 返回 `!ok` 时不写任务，直接返回 `{ok:false, code:'isolation_unavailable', message:'Cannot claim high-complexity task. tasksRoot is not a git repository, Worktree isolation is unavailable.'}`。返回发生在锁内 `try` 中，`finally` 照常释放锁；任务保持 `pending`，`claimed_by` / `claimed_at` / `workspace` 均未被写入。
- **为什么是拒绝而不是降级**：`high` 的隔离是任务契约的一部分（§12.15.2）；一份「要么隔离、要么失败」的契约一旦允许静默降级，就变成「可能隔离」。宁可让 Lead 看到明确原因（`tasksRoot` 不是 git 仓库），再决定换目录或改复杂度，也不要在主工作区里假装隔离成功。
- `swarm_claim` 的输出枚举同步加入 `isolation_unavailable`，工具面不会把它当成未知 code。

### 12.16.2 空门禁误报：`gate_failed` 取代「非 completed 即门禁失败」

- **缺陷**：`src/tools-file.ts` 的 `gateDowngraded = (args.success ?? true) && outcome.code !== 'completed'` 把所有非 completed 的结果都当成门禁失败。v1.4.0 新增预算熔断与合并冲突两条 `blocked` 路径后，**未配置门禁**的部署也会在消息里追加：`Your success claim was not accepted: the deployment's quality gate command (``) did not pass.` 门禁命令是空的，却被报告为「不通过」；Worker 会因此去修一个不存在的门禁。
- **修复**：`completeTask` 新增可选返回字段 `gate_failed?: boolean`，**仅当门禁真的运行且失败**（`gateFailure !== undefined`）时为 `true`；`tools-file` 用 `outcome.gate_failed === true` 判断是否追加门禁 note，不再从 `code` 反推。`gate_failed` 只描述门禁事实，不改变六态：预算超支仍是 `blocked` + `failure_reason='Budget exceeded'`，合并冲突仍是 `blocked` + `failure_reason='Merge conflict'`。
- **保留的静默规则**：仅当 `outcome.ok && !gateDowngraded` 时附「不要通知 Lead」提示；预算/合并 `blocked` 属于 `ok: true`，仍保留静默提示，但消息里不再出现 `quality gate` 子串。

### 12.16.3 测试与发布

v1.4.1 新增 **3** 个用例，全量 **196** 个全部通过；同时把「premium 领取 high 任务」的既有用例改为在真实临时 git 仓库中运行（它现在会建 worktree）：

| 新增用例 | 断言 |
|---|---|
| `v1.4.1: a high-complexity claim in a non-git pool root is refused as isolation_unavailable` | `code === 'isolation_unavailable'`、固定 message、任务仍 `pending`、锁已释放 |
| `v1.4.1: a budget block with no quality gate carries no gate note` | `code === 'blocked'`、message 含 `Budget exceeded`、不含 `quality gate`、`gate_failed` 为 `undefined` |
| `v1.4.1: a failing quality gate reports gate_failed instead of a generic downgrade` | `gate_failed === true`、message 含 `quality gate`、`failure_reason` 以 `Quality gate failed: ` 开头 |

| 验证项 | 结果 |
|---|---|
| `npx tsc -p tsconfig.json --noEmit` | exit 0 |
| `npm test` | 196 / 196 通过 |
| `npx tsup` | 构建成功（`lib/`） |
| `npm pack` | `dsh-swarm-scheduler-beta-1.4.1.tgz` |

## 12.17 v1.5.0：无注释红线（注释不是文档，而是未被验证的断言）

> **无法被执行的注释，就是未被验证的谎言。**

v1.4.x 让"完成"变成可验证的事实（门禁、隔离回合并、预算）。v1.5.0 把同一条标准推向**代码里的散文**：注释不能被运行，因此没有任何测试能发现它过期；而并行 Worker 写的 `// 暂时这样`、`// TODO`、`// 这里可能有问题`，恰恰是"设计意图只存在于作者脑子里"的证据。设计意图必须进入 `anchors`（`swarm_recall` 可检索、随任务记录持久化），而不是散落在源码中等待腐烂。

### 12.17.1 审计口径：只统计 Worker 新增的行

新模块 `src/core/comment-audit.ts`（仅 Node 内置）提供：

```ts
export interface CommentAuditResult { ok: boolean; count: number; files: string[] }
export function auditInlineComments(input: { repoRoot: string; workspace?: string; scopes: string[]; threshold?: number }): CommentAuditResult
```

- **只看 diff**：在 `workspace`（隔离 worktree，为空则 `repoRoot`）内对 `scopes` 命中的文件执行 `git diff --unified=0 HEAD`，只统计新增行（`+` 开头且非 `+++`）。仓库里既有的注释不是 Worker 写的，永远不算在它头上。
- **行内注释判定**：`trim` 后以 `//` 开头，或包含 ` // `（排除 `://` scheme——URL 是字符串内容，不是解释）。`/^\s*(\/\*\*|\*|\*\/)/` 命中的 JSDoc/块注释行不计入。
- **未跟踪文件全文统计**：新文件没有历史可减，因此整篇按新增行计算。
- **目录 scope 递归**：只扫 `.ts/.tsx/.js/.mjs`，跳过 `node_modules` 与 `.git`。
- **阈值**：默认 `2`（`count >= 2` 即失败）；显式 `threshold` 可移动这条线。

### 12.17.2 执行位置：门禁之后、预算之前

`completeTask` 新增 `options.commentAudit?: { repoRoot, workspace, scopes }`，顺序是**质量门禁 → 注释审计 → 预算熔断 → 隔离合并**。位置是设计的一部分：

- 在合并之前：此时隔离区还保存着 Worker 的改动；合并后审的就是主树，`removeWorkspace` 后更是无物可审。
- 在预算之前：注释红线是一次"能否算完成"的判定，不是资源记账；一旦命中，后续的合并与预算都不需要发生。
- 只有 `success: true` 且门禁通过时才审；`success: false` 走普通失败/重试路径，审计不掩盖失败原因。

命中时不写 `completed`，而写 `blocked`，`failure_reason` 固定为：

```
Too many inline comments. Code must be self-explanatory. Move your design intent to anchors, or escalate if the task is too complex.
```

并清空 `claimed_by`/`claimed_at`、删除 claim 锁、移除隔离 worktree（若存在）。`blocked` 而不是 `failed`：这是"需要重新组织任务"而不是"Worker 尝试后失败"，与 v0.9.0 的 escalation 语义一致。

### 12.17.3 配置开关与协议文本

- `config.forbid_inline_comments: boolean`（`Schema.boolean().default(true)`），由 `index.ts` 传给 `registerFileTools`；`swarm_complete` 在成功路径上以 `cwd = store.workspacePath`、`workspace = task.workspace`、`scopes = task.write_scopes` 构造 `commentAudit`。设为 `false` 可对"确实需要代码内散文"的仓库显式退回。
- `PROTOCOL_TEXT` 新增第 16 条 **【代码洁净与无注释红线】**，四部分：① 严禁解释性/辩解性行内注释（`// TODO`、`// 暂时这样`、`// 这里可能有问题`）；② 代码自解释，设计意图写进 `swarm_complete` 的 `anchors`，不得写进代码文件；③ 只允许函数级标准 JSDoc 签名；④ 需要长注释才能看懂时立即 `swarm_escalate`，说明任务过大/拆解不彻底。
- `README.md` 同时给出 `forbid_inline_comments` 的 YAML 示例与开关说明，并引用同一句话作为设计理由。

### 12.17.4 测试与发布

v1.5.0 新增 **7** 个用例（6 个审计单测 + 1 个 `completeTask` 集成），全量 **203** 个全部通过：

| 新增用例 | 断言 |
|---|---|
| `one added inline comment is below the default threshold` | 新增 1 行行内注释 `ok === true`，URL 中的 `://` 不计入 |
| `two added inline comments fail the audit` | 新增 2 行 → `count === 2`、`ok === false`、`files` 命中 |
| `JSDoc and block-comment lines are exempt` | `/**`、`* ...`、`*/` 均不计入，`count === 0` |
| `an untracked file is counted in full` | 未跟踪文件整篇统计，2 行注释 → 失败 |
| `a directory scope recurses over source files only` | 目录 scope 递归，`.md` 不扫描，`.ts` 命中 |
| `an explicit threshold moves the line` | `threshold: 1` 时 1 行即失败，默认 2 时通过 |
| `v1.5.0: two added inline comments block the completion` | `code === 'blocked'`、固定 `failure_reason`、清 claim + 删锁、未 `completed` |

| 验证项 | 结果 |
|---|---|
| `npx tsc -p tsconfig.json --noEmit` | exit 0 |
| `npm test` | 203 / 203 通过 |
| `npx tsup` | 构建成功（`lib/`） |
| `npm pack` | `dsh-swarm-scheduler-beta-1.5.0.tgz` |

## 12.18 v1.5.1：两个边界优化（三态 scope、信箱预算熔断）

v1.5.0 已经能挡住「不该完成的完成」。v1.5.1 修的是两个方向相反的边界：一个**放得太宽**（目录 scope 吞掉所有文件 scope），一个**提醒得太晚**（预算只在完成记账时才熔断）。

### 12.18.1 三态 scope 冲突：目录不再吞掉文件

旧规则把所有 scope 都当目录前缀比较：`src/` 与 `src/api.ts` 冲突。这保证了不误放，但代价是只要有一个目录级 scope，目录下所有文件级任务都被串行化——实际上两者并不共享同一个文件。

v1.5.1 按「scope 本身是什么」判定三态：

| 组合 | 判定 |
|---|---|
| 文件 ↔ 文件 | 仅规范化后路径相同才冲突；不同文件（哪怕名字接近）放行 |
| 目录 ↔ 目录 | 相同或一个是另一个的祖先目录时冲突；段级比较，`src/` 不会匹配 `src2/` |
| 目录 ↔ 文件（双向） | **放行** |

目录判定使用两个标记：结尾分隔符（`src/`、`src\`）或该路径当前确实是目录（`statSync`）。规范化仍把 `src\api` 与 `./src/api/` 视为同一个 scope。

**残留风险（写进 README）**：目录任务仍可能改动文件任务正持有的那个文件。claim 时放行意味着粒度是一种「Worker 自觉遵守的承诺」，不是强制锁；两个任务真可能撞车时，必须声明到具体文件。

### 12.18.2 信箱准实时预算熔断：swarm_inbox 成为预算检查点

旧规则的缺陷在 §12.15/§12.17 之外的 Known Limitation 7：`max_budget_tokens` 只在 `swarm_complete` 落盘时判定，长任务可以一路超支。v1.5.1 让 **`swarm_inbox` 读取时**顺便做一次预算检查：

1. 先按 ack 语义正常 drain 原有 whisper；
2. 扫描池内任务（`<task>.json`），找 `claimed_by === worker_id` 且 `status ∈ {claimed, running}`、`max_budget_tokens > 0` 且 `tokens_used >= max_budget_tokens` 的任务；
3. 命中则**先 append 再 read**：向该 worker 信箱追加一条 `from: 'system'` 的消息，内容固定为
   `[SYSTEM] Budget limit exceeded. Stop working immediately and call swarm_complete with success: false.`
4. 该消息随本次读取返回；由于 append 后读取用非破坏性读取，消息同时留在信箱里，任务仍超额时后续每次读取都会再次返回它（幂等可接受）。

实现放在 `src/core/inbox.ts`（`readInbox` + `overBudgetHeldTaskIds`），因此不经工具层、直接调用 `readInbox` 的测试也能验证；`src/tools-file.ts` 同步更新 `swarm_inbox` 的描述，说明它同时是预算检查点。

**残留风险（写进 README）**：`tokens_used` 只在完成时累加，所以这条警告依据的是**上一次尝试**的记账，看不到当前尝试正在消耗的 token；它不是 kill switch，中途不会杀进程，完成时的 `Budget exceeded` 熔断仍是执行点。它是**跨尝试的提醒**，不是实时计量。

### 12.18.3 测试与发布

v1.5.1 新增 **8** 个用例（6 个 scope 单测 + 2 个 inbox 预算用例），并更新 `task-store.test.ts` 中依赖旧前缀语义的用例（目录 scope 改为带 `/`），全量 **211** 个全部通过：

| 新增用例 | 断言 |
|---|---|
| `directory scopes conflict on the same or an ancestor directory, segment-aware` | `src/`～`src/utils/` 冲突；`src/` vs `src2/` 放行 |
| `file scopes conflict only on the identical normalized path` | 同文件冲突；不同文件、`.bak` 变体放行；反斜杠归一化等价 |
| `a directory scope and a file scope are allowed together` | 双向放行 |
| `a path that exists as a directory is classified as one` | 已存在目录按目录处理；其下文件不冲突 |
| `normalization keeps slash and dot variants of one scope equal` | `./src/api/` 与 `src/api` 归一 |
| `findScopeConflict admits a file held inside another task directory scope` | 目录任务与文件任务不冲突；目录与目录仍冲突 |
| `an over-budget held task appends a system warning the same drain returns` | 返回固定 `[SYSTEM]` 文案、`from === 'system'`，信箱文件含该文本 |
| `no budget warning for under-budget, pending, or another worker task` | 未超额/未持有/他人任务不产生警告 |

| 验证项 | 结果 |
|---|---|
| `npx tsc -p tsconfig.json --noEmit` | exit 0 |
| `npm test` | 211 / 211 通过 |
| `npx tsup` | 构建成功（`lib/`） |
| `npm pack` | `dsh-swarm-scheduler-beta-1.5.1.tgz` |

### 12.18.4 协议补充（v1.5.1）：负载均衡与强制唤醒铁律

§12.14 解决了「一个任务卡死拖垮依赖链」；但调度还有另一个更隐蔽的单点：**Lead 把所有任务都塞给同一个 Worker**。此时 Worker 池看起来存在，实际却退化成单线程；其余 Worker 全程 `inactive`，并行度归零，而 `swarm_status` 只会显示「有一个很忙的 Worker」，不会报错。

因此在 PROTOCOL_TEXT 的《动态拆分与防阻塞协议》之后新增《负载均衡与强制唤醒铁律》，向 Lead 发出五条硬约束：

1. 通过 `swarm_plan` 建池后，或池中出现新的 `ready` 任务时，严禁放任不管；
2. 必须调用 `list_agents` 检查所有 Worker 状态；
3. 只要有 `inactive` Worker 且池中有 `ready` 任务，必须立刻 `send_message` 唤醒它去 `swarm_ready` 领任务；
4. 严禁把多个任务连续派给同一个 Worker：某个 Worker `running` 时，下一个 `ready` 任务必须交给下一个 `inactive` Worker；
5. 唤醒后若 Worker 因能力不匹配被拒，立刻检查 `worker_profiles` 配置或任务的 `required_capabilities`，不要重复重试同一指派。

**为什么写成「铁律」而不是「建议」**：协议的其余条款约束的是「任务粒度」与「失败处理」，却没有任何一条约束「负载分布」。缺了这条，Lead 的最短路径就是「找一个已经醒着的 Worker 继续派」，因为它不需要唤醒成本——从单次派发看是最优，从整池看是灾难。把唤醒写成强制动作，等于把「并行」从一句口号变成每次派发都要执行的前置检查。

**与静默原则的关系**：唤醒 Worker 的 `send_message` 是 Lead 主动发起的派发，不受「完成后不要通知 Lead」的静默规则限制；后者约束的是 Worker → Lead 的方向。两条规则方向相反，互不冲突。

**验证**：协议文本是纯提示词，无运行时行为，因此没有新增单测；`npm test` 保持 211 全绿，`tsup`/`npm pack` 重新产出 `dsh-swarm-scheduler-beta-1.5.1.tgz`。协议在激活时写入 prompt section，**必须重启 DSH 才会生效**（本插件无热重载，见 README 安装第 4 步）。

## 12.19 v1.6.0：极速提效（缓存、健康路由、分级门禁）

> **安全是为了保障交付，效率是调度器的生命线。** 通过缓存复用与分级门禁，实现安全前提下的极速吞吐。

v1.5.x 把「完成」做成可验证的事实；代价是每次完成都重新思考、重新写代码、重新跑整套门禁。v1.6.0 不削减任何安全机制，而是从三个方向把重复成本拿掉：**能复用的不再重做（缓存）、该谁做就让谁做（健康路由）、能合并的门禁合并（分级门禁）**。

### 12.19.1 任务结果缓存（`src/core/similarity.ts`）

`findCachedSolution(completedTasks, candidate, threshold = 0.9)` 在 `swarm_plan` 创建任务时做**建议性**比对：

```
text  = Jaccard(tokenize(title + description))
caps  = Jaccard(required_capabilities)
score = 0.6 * text + 0.4 * caps
```

- 只复用 `status === 'completed'` 且 `result !== ''` 的任务；pending/failed 没有可复用的结论。
- 达到 `0.9` 才给出 `cache_hint: { task_id, cached_task_id, similarity, result, anchors }`，`swarm_plan` 的 render 增加一行 `[cache] <task> ~ <cached> (98%): reuse or plan the delta`。
- **永远只是提示**：插件不会用缓存结果代替任务记录，Lead 决定「直接复用」还是「只派增量」。
- 中文按字切 token（`tokenize` 对 CJK run 逐字展开），否则无空格的中文句子会变成单个 token，相似度失真。

### 12.19.2 Worker 健康度路由（`workerHealth` / `workerPreferenceRefusal`）

`workerHealth(stats, id)` 返回 `{attempts, rate, avgMs}`：

- `attempts = success_count + failed_count`
- `rate = success_count / attempts`（无样本时 0）
- `avgMs = total_task_time_ms / time_sample_count`（无计时样本时 `undefined`，不伪造成 0ms）

`claimTask` 对 `complexity === 'high'` 增加**偏好门禁**：

- 本 worker `attempts >= 3` 且 `rate < 0.5`；
- 且 stats 中存在另一个 worker `attempts >= 2` 且 `rate > 0.7`；
- 两者同时成立 → 拒绝 `worker_not_preferred`，message 点名更健康的候选。

设计边界：这是拉取模型，插件无法「把任务推给」某个 Worker，所以绝不硬性改派；无足够样本不做猜测；`low`/`medium` 不做硬拒（Worker 需要练手才能恢复记录）。`swarm_status` 的 workers 行渲染 `[health: <rate>% · <avg>]`，avg 无样本时显示 `n/a`。

### 12.19.3 分级门禁与 `pending_review`

1. **增量门禁**：`gateNeededFor(scopes)` 在全部 scope 都是 `.md`/`.mdx` 文件，或位于 `test/`、`tests/`、`docs/` 下时返回 `false`，`completeTask` 跳过 quality gate（空 scopes 视为「无法证明轻量」，仍跑门禁）。
2. **最终门禁替代**：`swarm_complete(skip_local_gate: true)` 不跑本地门禁，成功结果写成第七状态 **`pending_review`**：
   - 不属于 ready/claim：`claimTask` 对 `pending_review` 返回 `invalid_state`；
   - 不满足依赖：`blocked_by` 只认 `completed`，下游任务保持等待；
   - `swarm_status` 单独计数并标注 "awaiting final gate"。
3. **Lead 收口**：全部任务完成后，Lead 在主工作区跑一次最严格的全局门禁；通过后对每个 `pending_review` 任务调用 `swarm_complete(..., reviewed: true)` → `completed`。`reviewed` 之外的状态调用会被拒绝（`invalid_state`）。

`completeTask` 的执行顺序不变：质量门禁（或跳过）→ 注释红线（v1.5.0，仍生效）→ 预算熔断 → 隔离合并 → 状态落盘；`skip_local_gate` 只影响「成功」最终落在 `completed` 还是 `pending_review`。

### 12.19.4 心跳与 Context（核对结论）

`swarm_heartbeat` 与 `auto-reap` 的返回值都是**定长的小对象/日志行**：心跳只回 `{ok, code, message, heartbeat_at, degraded}`，auto-reap 只写池内日志，二者都不调用 `send_message`、不携带对话历史。v1.6.0 对此没有代码改动，仅以本节与 §12.19.5 的测试固定契约，防止未来把「心跳」做成上下文事件。

### 12.19.5 测试与发布

v1.6.0 新增 **16** 个用例（6 个 `similarity.test.ts` + 10 个 `task-store.test.ts`），全量 **227** 个全部通过：

| 新增用例 | 断言 |
|---|---|
| `identical tasks score 1 and produce a cache hint with result and anchors` | 完全一致 → similarity 1，携带 result/anchors |
| `the same wording with a different capability contract is not a hit` | 文本相同但能力不同 → 0.6，不命中 |
| `unrelated work never produces a hint` | 无关任务无 hint |
| `only completed tasks with a result are reusable` | pending / 空 result 不复用 |
| `the best of several completed matches wins` | 多命中取最高分 |
| `tokenization splits CJK runs and Jaccard stays symmetric` | 中文逐字 token、Jaccard 对称 |
| `workerHealth derives attempts, success rate and mean duration from samples` | attempts/rate/avgMs 推导与缺省 |
| `a proven-weak worker is refused high-complexity work when a healthier worker exists` | `worker_not_preferred`，点名候选，任务仍 pending |
| `the same weak worker may still claim low-complexity work` | low 不硬拒 |
| `without a healthier candidate the weak worker is not refused` | 无更优候选放行 |
| `gateNeededFor skips documentation and test-tree scopes only` | .md/docs/test 跳过，src/ 不跳，空 scopes 跑 |
| `a docs-only completion skips the configured quality gate` | runner 未被调用且消息含 skipped |
| `skip_local_gate parks a success in pending_review and reviewed finalises it` | pending_review → 不可 claim → reviewed → completed |
| `pending_review is not completed without reviewed: true` | 缺 reviewed 拒绝 |
| `pending_review does not satisfy a dependency` | 下游仍不可 ready |
| `a plain success still completes (skip_local_gate defaults to false)` | 默认行为不变 |

| 验证项 | 结果 |
|---|---|
| `npx tsc -p tsconfig.json --noEmit` | exit 0 |
| `npm test` | 227 / 227 通过 |
| `npx tsup` | 构建成功（`lib/`） |
| `npm pack` | `dsh-swarm-scheduler-beta-1.6.0.tgz` |

## 12.20 v1.7.0：调度守卫、上下文物理隔离与协议

v1.6.0 用缓存与分级门禁省掉了重复计算；v1.7.0 处理的是**调度行为本身的三类浪费**：一个 Worker 同时背多个任务（注意力被切碎）、池子有活却没人被唤醒（空转）、以及把整份需求塞进派发消息（同一份上下文在 Lead 会话、派发消息、Worker 上下文里各存一遍）。

### 12.20.1 `worker_busy`：一个 Worker 同时只能有一个 running 任务

`claimTask` 在锁内读取全池（这次读取本来就要为 scope 冲突做），若存在 `status === 'running'` 且 `claimed_by === claimedBy` 的任务，直接返回：

```json
{ "ok": false, "code": "worker_busy", "message": "<worker> already has a running task; finish or escalate it before claiming another" }
```

- `claimed` 只是预占，**不**算 busy；`running` 才是执行。
- 拒绝发生在写 claimed 之前，任务保持 `pending`，锁在 `finally` 正常释放。
- 返回码加入 claim union 与 `swarm_claim` 输出 enum；协议要求并行走**唤醒更多 Worker**，而不是把任务堆给一个 Worker。

### 12.20.2 闲置预警：插件看不到 teammate，只能近似

`swarm_status` 无法读取 DSH 的 teammate 实时状态，因此用池子的签名做近似：

```
ready > 0 且 claimed + running === 0 且 worker_profiles 非空
  → 末尾追加 [WARNING] Idle workers available. Please send_message to wake them up.
```

实现为纯函数 `idlePoolWarning(ready, active, configuredWorkers)`，便于单测；schema 增加 `warning?: string`。**局限**（同时写进 README Known Limitations）：在调度器之外繁忙的 Worker 与「没人被唤醒」在池子上不可区分，这条 WARNING 是「去 list_agents 看看」的提示，不是事实断言。

### 12.20.3 `swarm_dispatch`：上下文剥离红线

插件不拥有 `send_message`，因此新增工具 `swarm_dispatch(worker_id, message, task_id?)`：

1. `buildDispatchText(message, taskId?)`（`src/core/inbox.ts`）：
   - `message` 超过 **500** 字符 → 截断到 500，并追加 exact 行 `[SYSTEM] Message truncated to save tokens. Instruct the worker to read the task pool for full context.`；
   - 提供 `task_id` 时前置标准指令 `去任务池领取任务 <id>，自己读 description。`。
2. 最终文本通过 `appendInbox` 写入该 Worker 信箱（复用 inbox），返回 `final_text`、`truncated`、`chars`。
3. 需求本体只存在于 `swarm_plan` 的 `description`；派发消息只负责「做什么 + 去哪里读」，同一份上下文不再复制三份。

### 12.20.4 low 分级路由

`claimTask` 增加 low 侧规则：任务 `complexity === 'low'`、claim 者 `tier === 'premium'`，且配置中存在一个 standard Worker（`worker_profiles` 里 tier 非 premium，或 legacy `worker_tiers` 值非 premium）其 stats `attempts >= 1` 且 `rate >= 0.5` → 拒绝 `worker_not_preferred`，消息点名该 standard Worker。没有合格候选时 premium 照常领取，避免把 low 任务晾在池子里。

v1.6.0 的 `cache_hints`、`gateNeededFor`、`skip_local_gate → pending_review`、`reviewed` 收口**保持不变**，本次只补协议与测试（见 §12.19）。

### 12.20.5 协议新增（PROTOCOL_TEXT）

- 第 18 条《负载均衡铁律》：一个 Worker 同时只跑一个；有 ready 且有可用 Worker 必须唤醒；low 优先 standard。
- 第 19 条《上下文剥离红线》：严禁把需求长文塞给 Worker；需求写进 `swarm_plan` 的 description；派发只用 `swarm_dispatch`，>500 字自动截断。

### 12.20.6 测试与发布

v1.7.0 新增 **10** 个用例（4 个 inbox dispatch + 6 个 task-store），全量 **237** 个全部通过：

| 新增用例 | 断言 |
|---|---|
| `a short dispatch instruction passes through unchanged` | 短消息原样透传，`truncated` false |
| `a dispatch longer than 500 characters is clipped with the exact notice` | 恰好截到 500 + exact `[SYSTEM]` 提示，尾部不泄漏 |
| `a task_id adds the standard pull instruction and still truncates` | 含 task_id 的标准指令 + 截断 |
| `the built dispatch text lands in the worker inbox intact` | 写入信箱后 readInbox 原样取回 |
| `a worker with a running task cannot claim another one` | `worker_busy`，任务仍 pending，另一 Worker 可领 |
| `a merely claimed task does not make its worker busy` | claimed 不触发 busy |
| `low work prefers a standard worker that has a usable record` | `worker_not_preferred` 且点名 standard |
| `a premium worker keeps low work when no standard worker has a record` | 无记录 → 放行 |
| `a standard worker without recorded attempts does not take low work from premium` | attempts=0 → 放行 |
| `the idle warning fires only for ready work with no active workers and configured workers` | 三条件缺一不触发 |

| 验证项 | 结果 |
|---|---|
| `npx tsc -p tsconfig.json --noEmit` | exit 0 |
| `npm test` | 237 / 237 通过 |
| `npx tsup` | 构建成功（`lib/`） |
| `npm pack` | `dsh-swarm-scheduler-beta-1.7.0.tgz` |

## 13. References and evidence sources
| Conclusion | Source |
|---|---|
| All `ctx.agentTeams` method signatures and types such as `TeamTaskView` | `cordis_inspect_query(host, Service, {service:'agentTeams'})` |
| The three CAS branches of `claim`, `reassign` being Lead-only, and `delete` being restricted by dependents | `@deepseek-ai/dsh-experimental-agent-team/lib/types/task-board.js` |
| The exact semantics of `ready` / `writeScopeWarnings` / `scopesOverlap` | same package, `lib/types/task-view.js` |
| `subject ≤200`, `description ≤16384`, and the `writeScope` normalisation rules | same package, `lib/types/validation.js` |
| The member-name regex, and provider-owned sub-sessions being excluded from the team | same package, `lib/types/roster.js` |
| `maxMembers=16`, `maxTasks=256`, `wait` 10000–3600000ms, "never wakes inactive", "not a task is done" | same package `lib/index.js` and the tool descriptions in `@deepseek-ai/dsh-experimental-tool-agent-team/lib/index.js` |
| The kind/scope/registration fields/existing occupants of `conversation.session.header.actions` | `cordis_inspect_query(client, Slots, {root})` |
| The `uiWorkspace.archiveSession` / `sessions` / `slots` / `timer` client services | `cordis_inspect_query(client, Service)` |
| The shape of `WebRoute` and "duplicate path throws" | `cordis_inspect_query(host, Service, {service:'webServer'})` |
| `ctx.connection.admit` / `requestRejection` as the correct authorization entry point for a custom Web route | `cordis_inspect_query(host, Service, {service:'connection'})` |
| `ctx.subagents`' `startContinuable` / `sendMessage` / `interrupt` | as above (`service:'subagents'`) |
| The shape of `PromptSection` (`name`/`order`/`text`/`interpolate`/`complete`) | `cordis_inspect_query(host, Service, {service:'systemPrompt'})` |
| `exec.agent` / `exec.signal` / `ToolGuard` denying by returning a string | `dsh-plugin-factory/docs/tools.md`, `docs/ref/tools.md` |
| The complex-schema prohibition list (`additionalProperties` must be explicit, `oneOf` ≥2 branches, etc.) | `dsh-plugin-factory/docs/tools.md` §3 |
| The client half being able to `require()` cross-package value dependencies, and the `__ModuleLoader__` banner shape | measured against `@deepseek-ai/dsh-experimental-client-ui-agent-team/lib/client.js` |
| `"exports"` must export `"./package.json"` | `dsh-plugin-factory/docs/client.md` §7.3a |
| The existence and signatures of `agent/status` / `agent/error` / `agent/disposed` / `workspace/session-activity`; **no `team/*` event exists at all** | the full event catalog from `cordis_inspect_query(host, Event)` |
| The package names, tool names, storage paths and slot usage of the four reference plugins | npm registry metadata (`dsh-session-fork` 0.3.0, `@nanmicoder/dsh-agent-teams` 0.1.23, `dsh-subagent-workspace-ui` 1.10.0, `dsh-codex-ultra-mode` 0.1.0) + each repository's README/source |

### 13.1 Claims that could not be substantiated and therefore **must not** be used as implementation grounds

- The "14 tools" of `@nanmicoder/dsh-agent-teams` — only **13** named tools can be counted in the whole text.
- "These four plugins are built on `@deepseek-ai/dsh-experimental-agent-team`" — **none** of the four manifests contains that dependency edge.
- The star/fork/contributor statistics and the "High risk static scan" conclusion on the dshbase page — no primary evidence, and the version/host version that page claims contradict the npm metadata.
- The web versions of the npmjs.com pages (all four packages return Cloudflare 403) and `raw.githubusercontent.com` (DNS unreachable) — no content obtained.
- The host-version compatibility assertions and the "21 `--dsw-*` tokens" in the `dsh-subagent-workspace-ui` README — author claims, not reproduced.

