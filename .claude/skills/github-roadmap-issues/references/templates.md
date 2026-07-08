# Body templates

Use these verbatim (adapt the content, keep the structure). All output in English.
Replace `<...>` placeholders. Issue numbers must be the real numbers assigned by
GitHub (resolve them via your `id → number` map before writing).

---

## Task issue body

```markdown
<One-paragraph description of the task.>

**Includes:**
- <deliverable 1>
- <deliverable 2>

Part of project: <project name>. Epic: #<epic_number>.

## Dependencies (machine-readable)

```yaml
issue: <this_issue_number>
task: T<n>
status: todo            # hint only; source of truth is the issue open/closed state
blocked_by: [<numbers>] # must all be CLOSED before this can start; [] = ready now
blocks: [<numbers>]     # issues that cannot start until this one is closed
parallel_with: [<numbers>]  # issues workable at the same time as this one
area: <area>            # e.g. backend — matches the area:<area> label
```
```

## Sub-issue body

```markdown
<One-paragraph description of the endpoint/piece.>

Sub-task of #<parent_number>. Epic: #<epic_number>.

## Dependencies (machine-readable)

```yaml
issue: <this_issue_number>
task: T<n>.<m>
parent: <parent_number>
status: todo
blocked_by: [<numbers>]
blocks: [<numbers>]
parallel_with: [<sibling numbers>]
area: <area>
shared_files: [<paths>]  # if siblings edit these too, serialize the parallel work
```
```

## Epic (roadmap) body

```markdown
<One-paragraph project summary and the top-level constraints.>

## Tasks

- [ ] #<n1> · T1 <title>
- [ ] #<n2> · T2 <title> — depends on #<n1>
- [ ] #<n3> · T3 <title> — depends on #<n2>
- [ ] #<n4> · T4 <title> — depends on #<n2>, #<n3>
  - [ ] #<n7> · T4.1 <title>
  - [ ] #<n8> · T4.2 <title>
- [ ] #<n5> · T5 <title> — depends on #<n4>

---

## Dependency graph (for autonomous development)

Every task/sub-issue body carries a ```yaml``` block with `blocked_by` / `blocks` /
`parallel_with` (by issue number). **Rule for the agent:** a task is *ready* when all
issues in its `blocked_by` are `closed`. Among ready tasks, those sharing
`parallel_with` (and no `shared_files`) can run simultaneously.

```yaml
# full graph (issue: blocked_by)
dependencies:
  <n1>: []
  <n2>: [<n1>]
  <n3>: [<n2>]
  <n4>: [<n2>, <n3>]
  # ...
```

### Execution plan (waves)

```yaml
wave_0: [<ready-now issue numbers>]
wave_1: [<...>]
wave_2: [<...>]
# nodes in the same wave with disjoint files are parallelizable
```

### Where the agent can parallelize
- <explicit notes: which issues are concurrent, which share files and must serialize>

### Critical path

`#<n1> → #<n2> → ... → #<nk>` — length <k>. Minimum number of sequential steps.

---

## Decisions

- <key architectural/scope decision 1>
- <key architectural/scope decision 2>
```

---

## Label taxonomy

| Label | Applied to | Purpose |
|-------|-----------|---------|
| `roadmap` | the epic ONLY | Entry point — agent finds it via `label:roadmap is:open` |
| `epic` | the epic | Marks the container |
| `area:<x>` | epic + every task/sub-issue | Routes work to the specialized agent for that area |

Do not create status labels (`ready`/`blocked`/`in-progress`). Status is derived from
issue open/closed state; duplicating it into labels causes desync.

---

## AGENTS.md protocol file (optional add-on)

Repo-root file so an agent bootstraps the contract on clone:

```markdown
# Autonomous development protocol

1. Find the roadmap: search issues for label `roadmap`, state open. It holds the
   dependency graph and the wave-based execution plan.
2. A task is READY when every issue in its `blocked_by` (the yaml block in the issue
   body) is closed.
3. Route each task by its `area:*` label to the matching specialized agent.
4. Run `parallel_with` tasks concurrently, unless they share `shared_files` — then
   serialize.
5. Implement → close the issue → recompute readiness → repeat until the epic's
   checklist is complete.
```
