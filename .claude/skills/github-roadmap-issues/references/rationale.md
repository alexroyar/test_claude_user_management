# Rationale

Why this skill represents dependencies the way it does. Read this if you are tempted
to "just use GitHub's native issue dependencies" instead of the body `yaml` block.

## The consumer is an agent using the issues API

The whole point of this structure is that an **autonomous agent** can read the plan
and decide what to work on next. That agent reads issues through the same API/MCP
surface available here. So the representation must be readable through that surface.

## What the issues API can and cannot read

| Signal | Readable via API/MCP? | Use it for |
|--------|----------------------|-----------|
| Issue **body** text | Yes | **Dependencies** — put the `yaml` block here |
| **Labels** | Yes (search/list) | Area/routing, roadmap entry point |
| Native **sub-issues** (parent/child) | Yes (`get_sub_issues`, `get_parent`) | Decomposition hierarchy |
| Issue **open/closed** state | Yes | Task status (source of truth) |
| Native **"blocked by / blocks"** dependencies | **No** — no read endpoint exposed | ❌ unusable by the agent |

Native issue dependencies render nicely in the GitHub UI for humans, but an agent
cannot query them. That is the decisive reason dependencies live in the body as
structured text: it is the only machine-readable channel for them.

## Mechanism–responsibility split

Keep each concern in the mechanism that reads well and does not drift:

| Concern | Mechanism | Why |
|---------|-----------|-----|
| Categories (area, type, entry point) | **Labels** | Static, filterable by search |
| Dependencies / ordering | **Body `yaml`** | Machine-readable, explicit, versioned in the body |
| Decomposition hierarchy | **Native sub-issues** | Readable via API, native progress bar |
| Status | **open/closed** | Single source of truth; never duplicate into labels |
| Bootstrap protocol | **AGENTS.md** (optional) | Bridges repo ↔ issues on clone |

## Consequences to respect

- Never duplicate status into labels — it desyncs from open/closed.
- Keep the `yaml` schema byte-for-byte consistent across issues, or parsing breaks.
- If GitHub later exposes a read API for native dependencies, this skill can add them
  as a redundant, human-facing mirror — but the body `yaml` stays the source an agent
  consumes.
