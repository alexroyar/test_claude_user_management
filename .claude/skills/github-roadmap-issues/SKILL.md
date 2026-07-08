---
name: github-roadmap-issues
description: >-
  Turn a finalized project design/documentation into a structured set of GitHub
  issues — an epic that acts as the roadmap entry point, tasks, and sub-issues —
  with machine-readable dependency metadata, area labels for autonomous-agent
  routing, and a wave-based execution plan. Use AFTER a project has been designed,
  when the user wants to convert the plan into trackable, dependency-aware GitHub
  issues that an autonomous agent (or a team) can pick up and develop in the right
  order. Trigger phrases: "create the issues", "generate the roadmap", "turn the
  docs into GitHub issues", "plasmar las tareas en GitHub".
---

# GitHub Roadmap Issues

Convert a finished project design into a GitHub issue graph that a human team — or
an autonomous coding agent — can execute in dependency order and parallelize
safely. Everything you generate (issue titles, bodies, labels, comments) MUST be
in **English**, regardless of the language of the conversation or the source docs.

## When to use

Use this skill **after** the project has already been designed and the design is
approved. This skill does NOT design the project; it serializes an existing design
into issues. If the design is not settled yet, stop and design first.

## What it produces

- **1 Epic issue** — the roadmap. Carries the labels `roadmap` + `epic`, a task
  checklist, the full dependency graph, a wave-based execution plan, the critical
  path, and the key design decisions.
- **N Task issues** (`T1`, `T2`, …) — one per unit of work.
- **Sub-issues** (`T4.1`, `T4.2`, …) — native GitHub children of a task when a task
  decomposes into independent pieces.
- A **label taxonomy** for area/routing.
- A **machine-readable dependency block** inside every task/sub-issue body.

## Why this shape (design rationale)

An autonomous agent reads issues through the same API/MCP surface you do. That
surface can read issue bodies, labels, and native parent/child sub-issues, but it
**cannot** read GitHub's native "blocked by / blocks" issue dependencies. Therefore
dependencies MUST live as structured text (a `yaml` block) inside the issue body —
that is the only representation an agent can reliably consume. See
`references/rationale.md` for the full reasoning and the mechanism-responsibility
split.

## Prerequisites

- A GitHub issue-writing capability is available (e.g. the GitHub MCP tools
  `issue_write`, `sub_issue_write`, `search_issues`, or the `gh` CLI). Detect what
  is available before starting; adapt the calls accordingly. This skill is written
  against the GitHub MCP tool names but the flow is tool-agnostic.
- The target `owner/repo` is known and in scope. If not, ask the user.
- The project design/documentation is available (a file, an issue, a message, or a
  link). If you cannot locate it, ask the user to point you to it.

---

## Workflow

Follow these steps in order. Default interaction mode is **checkpoint + dry-run**:
present the plan and a full markdown preview, then wait for approval before writing
anything to GitHub. Only skip the checkpoint if the user explicitly asks to run
autonomously.

### Step 1 — Read and understand the design

Read the provided documentation end to end. Extract:
- The concrete units of work (these become tasks).
- Which units decompose into independent pieces (these become sub-issues).
- The **areas** involved (backend, frontend, infra, …) for agent routing.
- The ordering constraints (what must exist before what → dependencies).
- Which units can run in parallel, and whether they touch shared files.
- The project-wide decisions/constraints worth recording on the epic.

### Step 2 — Derive the task graph

Build the DAG in memory before creating anything:
- Assign task ids `T1..Tn` and sub-issue ids `T<parent>.<k>`.
- For each node record: `blocked_by`, `blocks`, `parallel_with`, `area`, and (for
  sub-issues) `parent` and `shared_files`.
- Compute the **critical path** (longest chain of `blocked_by`).
- Compute the **waves**: wave 0 = nodes with empty `blocked_by`; wave k = nodes
  whose blockers are all satisfied by waves < k. Nodes in the same wave that don't
  share files are safely parallelizable.
- Sanity-check the graph: no cycles, every non-root node has ≥1 blocker, every
  edge points to a node that exists.

Determine the area label set (Step-2 areas). Default vocabulary: `area:backend`,
`area:frontend`, `area:infra`. Add project-specific areas as needed (e.g.
`area:mobile`, `area:ml`, `area:docs`). Do **not** invent status labels — status is
derived from issue open/closed state, never duplicated into a label.

### Step 3 — Checkpoint (dry-run preview)

Present to the user, in one message:
- The task tree (epic → tasks → sub-issues) with one-line summaries.
- The dependency graph and the wave/parallelization plan.
- The label taxonomy you will create.
- Optionally, a full markdown draft of every issue body.

Wait for explicit approval (or edits) before Step 4. If the user requested
autonomous mode, skip the wait but still print the plan.

### Step 4 — Create the issues (two-pass, to get cross-reference numbers right)

Issue numbers are assigned by GitHub at creation time, and bodies must
cross-reference other issues by number. Use two passes:

**Pass A — create shells and capture numbers.** Create every task and sub-issue
with its title and a minimal body. Record the returned issue number against its
task id, building an `id → number` map. Recommended title format:
- Task: `T<n> · <Title>`
- Sub-issue: `T<n>.<m> · <Title>`
- Epic: `[Epic] <Project name>`

**Pass B — fill in dependency metadata.** Now that all numbers are known, update
each task/sub-issue body with the full machine-readable block (see
`references/templates.md`), translating task ids to issue numbers.

Then:
- **Link sub-issues to their parent** using the native sub-issue relationship
  (`sub_issue_write` with method `add`). Note this call takes the sub-issue's
  **node id**, not its issue number — capture the id when you create it.
- **Create the epic** last (or create early and update last) with the roadmap body
  from `references/templates.md`, filling the graph, waves, and critical path.

Body templates for tasks, sub-issues, and the epic are in
`references/templates.md`. Follow them exactly so the output is consistent across
projects (consistency is what makes the blocks machine-parseable).

### Step 5 — Apply labels

- Epic: `roadmap`, `epic`, and its `area:*`.
- Every task/sub-issue: its `area:*` label(s).
- When setting labels via `issue_write`, pass the **complete** desired label set —
  the update replaces the existing set, it does not merge.
- Missing labels are auto-created (with a default gray color). Tell the user they
  can recolor labels manually if they want; there is usually no API for color here.

### Step 6 — Verify

- Run `search_issues` with `label:roadmap is:open` scoped to the repo and confirm it
  returns exactly the one epic. This is the entry point an autonomous agent will use.
- Spot-check one task and confirm its `yaml` block and labels rendered correctly.
- Report a summary: the id→issue-number map, links, the wave plan, and the critical
  path.

---

## The contract an autonomous agent follows

Document this in your final summary (and, if the AGENTS.md add-on is enabled, in the
repo). The downstream agent:
1. Finds the roadmap: `search_issues label:roadmap is:open`.
2. Reads the epic's graph + wave plan.
3. A task is **ready** when every issue in its `blocked_by` is `closed`.
4. Routes each ready task by its `area:*` label to the matching specialized agent.
5. Runs `parallel_with` tasks concurrently — UNLESS they list overlapping
   `shared_files`, in which case serialize to avoid merge conflicts.
6. Implements → closes the issue → recomputes readiness → repeats until the epic's
   checklist is complete.

## Optional add-ons

Offer these only if the user asks; they are not part of the core flow.
- **Milestone** — create one milestone for the project and attach every issue to it
  (`issue_write` `milestone` field) for a grouped progress view.
- **GitHub Project (board)** — richer status/area fields and dependency views. API/MCP
  support is limited; expect some manual setup and tell the user so.
- **AGENTS.md / protocol file** — a repo-root file that teaches an agent the contract
  above so it bootstraps on clone. Template in `references/templates.md`. This is a
  repo commit, not an issue edit.

## Pitfalls (learned)

- Native "blocked by / blocks" dependencies are **not readable** via the issue API/MCP
  — always encode dependencies in the body `yaml`. Native sub-issues (parent/child)
  **are** readable, so use them for decomposition.
- `sub_issue_write` needs the child's **node id**, not its issue number.
- `issue_write` label updates **replace** the full set — always send the complete list.
- Create issues before cross-referencing them, or use the two-pass approach above.
- Keep the `yaml` schema identical across every issue; drift breaks parseability.
