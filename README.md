# ❄️ winter-workflow

winter-workflow adds ready-made ways of building software with agents to a [Winter](https://github.com/c5xlabs/winter)
workspace. Each is a skill you start by name: one for a quick fix, one for a planned feature, one for a program of many
epics, and others to review the result and keep the workspace in shape. The skills hand the work to agents that each do
one job, such as exploring, implementing, verifying, or reviewing.

📚 **Documentation:** <https://paul-gross.github.io/winter-docs/ecosystem/winter-workflow/>

## ✨ Features

### Command

- **Summon the lich** (`/wf-summon-lich`): one session you always talk to. Bring it builds, questions, and stray ideas;
  it hands each to agents in the background, remembers what is open across sessions and workspaces, and comes back to
  you only with decisions and results

### Build

- **Snowball** (`/wf-snowball`): a small, focused change to existing code, investigated, made, and verified
- **Glacier** (`/wf-glacier`): one feature built to a plan you approve, in ordered phases, each verified before the next
- **Flurry** (`/wf-flurry`): a batch of small features, built in parallel across feature environments
- **Iceberg** (`/wf-iceberg`): an ongoing conversation that hands your instructions to agents across several
  environments and repositories at once
- **Ice age** (`/wf-ice-age`): a program of many epics, taken from a rough backlog to an integrated result, over as many
  sessions as it takes
- **Rapid iteration** (`/wf-rapid-iteration`): fast back and forth on something you are watching change, with tests and
  review left until later

### Review

By default a reviewer starts with a fresh context, so it judges the change and not the story behind it. In a feature
environment, a change that spans several repositories is reviewed as one. Cold, context, documentation, and faceted
reviews also take a pull or merge request, and a cold review posts its findings there as comments.

- **Cold review** (`/wf-cold-review`): code, for correctness and design
- **Context review** (`/wf-context-review`): the instructions your agents read
- **Documentation review** (`/wf-documentation-review`): public docs, against the code they describe
- **Plan review** (`/wf-plan-review`): an implementation plan, before anything is built
- **Faceted review** (`/wf-faceted-review`): one report from several reviewers, each on a concern you name
- **Pre-release review** (`/wf-pre-release`): code, agent instructions, and docs together, for everything committed and
  not yet pushed; pushing stays with you

### Tend

- **Commit** (`/wf-commit`): commits everything in the worktree, new files included, with a conventional message
- **Distill** (`/wf-distill`): rewrites a bloated document into its smallest form, keeping every fact that matters
- **Optimize context** (`/wf-optimize-context`): finds the skills and agents you never use, from the Claude Code session
  transcripts on your machine, and keeps the skills you approve out of context until you start them by name
- **Harness score** (`/wf-harness-score`): scores how ready a codebase is for agents, as an HTML report

## 🚀 Installation

Add to the workspace's `.winter/config.toml`:

```toml
[[standalone_repository]]
name = "winter-workflow"
url = "git@github.com:paul-gross/winter-workflow.git"
path = ".winter/ext/winter-workflow"
```

Then run `winter workspace setup`. The `wf` in the skills' names is the extension's default prefix; set `prefix` in the
declaration to change it.

## 🧩 How it works

Most skills only start a workflow. The workflow itself is a written process that does not depend on one agent harness,
and the [methodology index](./methodology/index.md) routes to all of them. Not sure which way to build? The
[build guide](./methodology/build/index.md) compares them. Some workflows need a harness that can run agents in the
background or keep them between instructions, iceberg above all, and tell you when yours cannot.

Your project's own rules come first. The agents look for the architecture, testing, and verification guidance in your
repositories and hold the work to it, so what you write there changes how they work. Where a project has no written
principles, the architect agent offers a default set to adopt.

## Contributing

winter-workflow is built by its maintainers and the agents they run. Ideas and suggestions are very welcome.
[CONTRIBUTING.md](./CONTRIBUTING.md) says how a change lands here.

## License

Source-available under the Functional Source License 1.1 (FSL-1.1-ALv2). Each version converts to Apache License 2.0 two
years after it is made available. See [LICENSE](./LICENSE).
