# Orchestrated execution — blizzard fleet node-steps

How to use this extension when an **orchestrator** — not you — drives the feature process. In a blizzard fleet, the work
graph owns the spine the build skills normally drive (plan → plan-review → build → verify → review → pre-release →
deliver); you execute **one node-step** of it. You are in this mode when your session opens as a fleet worker
(`# Blizzard fleet worker`), your prompt names a chunk's node-step, and the `blizzard runner` CLI is on your path.

Two rules follow:

- **The node prompt is the charter.** It defines your step's scope, the assets it `produces:`, and how you end. This
  extension supplies the *method* inside that charter — never a competing process spine. Do not run a whole-feature
  build process (`glacier`, `flurry`, `iceberg`) to execute a node-step: the graph already is that process. A build
  process is only in play when the node's own requirements align with one's shape (see [`build`](#build) below).
- **Methodology output feeds node assets.** Where a process below produces a report or findings, submit that content as
  the node's declared asset (`blizzard runner artifact create`), in the shape the node prompt asks for.

## Node-step → methodology map

Generic node names map to this extension's processes and canonical roles. Match on the node's *name and requirements*,
not on graph identity — a custom graph reusing these names gets the same mapping. The highest-leverage node-steps are
`verify` and `review`: those must run through this extension's machinery, not improvised inline checks.

### `plan`

Execute the [planning process](./planning/process.md): target the application's **verifiability matrix** and
**architecture guidance**, conform to [plan-shape](./planning/plan-shape.md), and spawn an isolated `arctic-explorer`
for codebase research rather than reading it all into your own context.

On a re-entry after a failed gate, execute its revision step — deletion first, growth only with a per-addition
justification naming the finding that required it. The graph owns the loop.

### `plan-review`

Run the **plan-review gate**: execute the shared [review process](./review/process.md) with `axis: plan`, the chunk's
plan as the paths scope, and the chunk's work-target path(s) as `work_target`.

The [`plan` axis](./review/axes/plan.md) owns what the gate checks and returns a `verdict:` — its verdict table defines
what `pass`, `revise-material`, and `revise-minor` each assert about the findings; the graph owns the loop that acts on
one.

A chunk's plan lives in a graph asset, not a framework's work-item layout, so name the
[planning process](./planning/process.md) as the plan's owning framework in the scaffold — its
[plan-shape](./planning/plan-shape.md) conventions are the conformance gate's governing spec.

### `build`

[Philosophy](./philosophy.md) and [completion](./completion.md) govern how you build — doc-first,
tested-and-docs-updated.

If the node's requirements align with a build process's shape — e.g. a small localized fix matching `snowball` — choose
it from [the build index](./build/index.md); otherwise build directly, spawning isolated `ice-carver` slices for
independent parallel work.

### `verify`

Close through **verification**: spawn the canonical `verification-engineer` role to verify through a method the
application's verifiability matrix declares, building and recording a missing method rather than improvising an LLM
pass. Spawn `frontend-verifier` / `backend-verifier` for runtime checks. A green build or type-check is not
verification. Where the node forbids changes, the verifier holds the verification-only seat
[completion](./completion.md#tested) defines: it reports the missing test or method rather than building it.

### `review`

Run the [faceted review](./review/faceted/process.md). A review worker is cold by construction, so evaluate its
lead-placement rule from that seat — when the rule's remaining conditions hold, **you are the lead**, fanning out per
facet from your own context, by fork where your seat supports it.

Name facets from the [axes registry](./review/axes/index.md) to cover the node's required axes and any registered axis
whose concern the change-set touches; [reporting](./review/reporting.md) severities structure the findings asset.

### `pre-release`

[Commit conventions](./delivery/commit/conventions.md) govern the rebased commits; where the node asks for review
judgment on the integrated result, the [multi-axis delivery review](./delivery/review/process.md) is the reusable core.

### `pre-push`

The earlier name for [`pre-release`](#pre-release); a node with this name maps identically.

### `resolve`

Mechanical repair under the node prompt — commit conventions apply; no process spine.

### `retrospective`

Orchestrator-owned; no winter-workflow process maps.

### `deliver`

The `deliver` node runs on the hub with no agent session, so nothing maps.
