# Definition of done for feature work

For an explicitly active [rapid-iteration mode](./build/rapid-iteration/process.md#mode-boundary), use that process's
preview-ready boundary and deferred-hardening ledger instead of this completion bar. It does not establish delivery
readiness.

Feature work is not done when the code is written — it is done when the change is **tested** and its **documentation
surfaces are updated**. Self-enforce this bar on conversational, top-level work: when you implement a change directly in
a session without a build skill, meet it before reporting the work complete, rather than leaving the user to ask, turn
after turn, whether it was tested and whether the docs were updated.

## Tested

Exercise the change using a verification method declared in the application's **verifiability matrix**: the catalog its
own harness maintains of how that application's changes are asserted correct, each entry a runnable command or a named
conceptual interaction. A green build or typecheck is not a test; run the real probe that distinguishes done from
not-done.

The change carries its own tests: each behavior it adds or changes is pinned at the lowest level the application's
testing conventions assign that can observe it. Read what existing tests already pin first — a behavior is pinned once,
not again at a second level. A targeted run is evidence only when it includes a test that exercises the change; a green
run of tests that never reach it proves nothing about it.

A missing test is not a missing method: it joins the suite of the declared method that covers its level, with no new
matrix row. When no declared method can observe the change at all: build one — add or extend a durable verification
method and add its row to the matrix — rather than running an ad-hoc LLM verification pass.

When building is outside your role — a verification-only or review-only seat that may not change the target — do not
build it and do not substitute an ad-hoc pass. Report the change as unverified, name the test or method that is missing,
and route the recommendation to build it through the channel your caller declares for such findings, so whoever can
build it does and the change can then be verified.

When the application has no matrix yet: fall back to its documented test strategy (`context/testing/`,
`methodology/testing/`, or equivalent) and treat the absence as a prompt to bootstrap the matrix.

## Docs updated

Reflect the change in each documentation surface it affects:

- **Agent-facing methodology/context docs** — the conventions and references agents read (a repo's `context/` or
  `methodology/` tree, an extension `index.md`, `CLAUDE.md`).
- **External-facing public docs** — the project's user- and adopter-facing documentation, where it has any (a rendered
  docs site, adopter guides, the user-facing README).

A change owes only the surfaces it actually touches; a surface that doesn't apply is a noted N/A, not a silent skip.
