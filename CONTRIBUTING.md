# Contributing

## Read first

- [index.md](./index.md): changing anything here; it routes to the methodology and holds the rules every file follows
- [context/verification/index.md](./context/verification/index.md): planning how a change will be verified, or verifying
  it

## Delivery

- **Landing**: pull request, with bypass. Maintainers push to `master` directly, since few people write here; everyone
  else opens a pull request.
- **History**: linear and rebased, so each commit is one complete change. GitHub does not protect `master`, and
  maintainers may rewrite it.
- **Required checks**: none enforced by GitHub. The `Markdown` and `Tests` jobs run on every push and pull request; a
  maintainer runs the same commands before pushing.

## Commit messages

The [commit conventions](./methodology/delivery/commit/conventions.md) this repository ships: Conventional Commits with
a scope, which is the part changed, such as `skills` or `agents`, or `winter-workflow` for a cross-cutting change. The
`commit` skill writes them.

## Checks

A change passes the verification methods in [context/verification/matrix.md](./context/verification/matrix.md) before it
lands. Those methods follow winter-canon's
[verifiability matrix](https://github.com/c5xlabs/winter-canon/blob/master/verifiability-matrix.md) convention, which
governs how a repository declares them.
