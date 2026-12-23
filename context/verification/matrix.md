# Verifying winter-workflow

The verification methods for a change to this extension's skills, agents, and methodology.

## Commands

Run from the repository root.

| Method                           | Command                                                                                                                                                      | Covers                                                                                                                                               |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `winter-workflow:lint`           | `python3 scripts/lint-agents.py "$PWD"` and `python3 scripts/lint-methodology.py "$PWD"`                                                                     | Agent frontmatter, and the methodology staying free of harness syntax. Each prints one line per finding and always exits 0, so a pass prints nothing |
| `winter-workflow:lint-tests`     | `python3 tests/test_lint_agents.py && python3 tests/test_lint_methodology.py && python3 tests/test_context_usage.py && python3 tests/test_artifact_kinds.py` | The two lints, the `optimize-context` measurement script, and the artifact-kind exclude declaration against its table, with stdlib-only fixtures     |
| `winter-workflow:markdown-style` | `npx --yes dprint@0.55.2 check` and `uvx rumdl@0.2.54 check .`                                                                                               | Format and lint of every Markdown file. `npx --yes dprint@0.55.2 fmt` and `uvx rumdl@0.2.54 check . --fix` write the fixes                           |

[CI](../../.github/workflows/ci.yml) runs the last two on every push and pull request. The methodology lint skips fenced
code and any block carrying `<!-- winter-lint:example -->`. `winter-ext.toml` declares both lints, so
`winter workspace lint --changed` runs them too, from inside a workspace's clone of this repository.

## Manual testing

### Cold eval (`winter-workflow:manual`)

The cold-spawn behavioral eval owed by winter-canon's
[cold-eval rule](https://github.com/c5xlabs/winter-canon/blob/master/evaluating-harness-changes.md) for any change that
adds or reshapes context an agent is expected to act on: a new or changed rule, a routing change, a skill or agent
description, a broadened trigger. Declare each behavioral expectation as a scenario, spawn a fresh subagent with only
the cue, and record `reached` and `behaved` per scenario. A pass has both for every scenario. Only a session that can
spawn cold subagents may run it; a non-spawning agent hands it up.

### MCP grant probe (`winter-workflow:mcp-grant-probe`)

Owed after changing an agent's MCP grants. It confirms a projected agent reaches an MCP server under each supported
install. A spawning session renders the agent with the winter CLI's Claude projection from the worktree's canonical file
— never a hand-edited copy, and never the workspace's separately installed winter-workflow clone, which sits on
`master`. It spawns the agent headless and in the foreground from a scratch directory under the session tmpdir, once
with the server declared in a project `--mcp-config` as `chrome-devtools` and once with the plugin via `--plugin-dir`.
Its prompt names no tools: it asks the agent to open a page that logs a console error, snapshot it, and read the
console. Pass: both installs report the page content and the console error, and the agent reports no Edit or Write tool.

## Tools

`tool:eval-fixture` — a scratch directory of freshly written fixture prose exhibiting the anti-pattern under test, for
enforcement-flavored cold-eval scenarios; create it under the session scratchpad, never by copying the convention's own
examples.
