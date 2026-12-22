# Winter-workflow artifact storage

Winter-workflow produces generated artifacts that are not deliverables of the target repository. This file owns only the
extension's artifact kinds, file naming, and producer/consumer policy.

The Winter CLI owns the artifact-directory command, its output, and its configuration, described at
`winter:/workspace/inspect/path`. Consumers follow that topic rather than copying its facts here.

## Artifact kinds and naming

| Kind             | What lands here                              | Naming                               |
| ---------------- | -------------------------------------------- | ------------------------------------ |
| `scores`         | `harness-score` HTML report and JSON sidecar | `<YYYY-MM-DD>-<project>.{html,json}` |
| `workflows`      | per-session workflow documentation           | `<YYYY-MM-DD>-<name>/` directory     |
| `retrospectives` | session retrospective                        | `<YYYY-MM-DD>-<name>.md`             |

When a same-day run must coexist with an existing artifact, insert `<HHMM>` after the date:
`<YYYY-MM-DD>-<HHMM>-<project-or-slug>` or `<YYYY-MM-DD>-<HHMM>-<name>`.

## Consumer policy

- Resolve the kind's directory with the Winter CLI command that `winter:/workspace/inspect/path` documents, and stop if
  it fails or returns an empty value. Never substitute a relative, root, target-worktree, or other fallback path.
- Ensure the resolved destination exists before writing. Artifact producers do not modify repository ignore rules or
  treat generated artifacts as target deliverables. The extension instead declares its kinds in `winter-ext.toml`
  `[excludes] space_kinds`, so `winter ws init` excludes them from the workspace repository; a kind added to the table
  above is added to that declaration too.
- Pass the resolved directory to downstream steps as a semantic path such as `<scores-dir>`; do not make those steps
  resolve it again.
