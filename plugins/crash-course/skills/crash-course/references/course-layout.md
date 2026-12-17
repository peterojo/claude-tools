# Course directory layout and templates

## Layout

```
<technology-slug>/
├── README.md            # how to set up, run tests, and where things are
├── COURSE.md            # syllabus, progress, sources
├── setup/
│   ├── setup.sh         # install deps / build images / start services
│   ├── verify.sh        # proves the environment works
│   └── teardown.sh      # only when Docker or services are used
├── docker-compose.yml   # only when services are needed
├── Dockerfile           # only when the toolchain runs in a container
└── lessons/
    ├── 01-<topic>/
    │   ├── LESSON.md    # explanation notes for this lesson
    │   ├── <starter files with TODOs>
    │   └── <tests>
    └── 02-<topic>/
```

Adapt to the ecosystem's conventions where they're strong. For example, a Go course might use one module at the root with a package per lesson, and a Rust course might use a Cargo workspace with a crate per lesson. Follow whatever layout the technology's own tooling expects, so the learner learns the real conventions too.

If a later lesson builds on code from an earlier one (for a capstone), say so in its `LESSON.md` and either import the earlier code or copy the learner's version forward. Never replace their code with yours.

## COURSE.md template

```markdown
# <Technology> crash course

**Version:** <version>  ·  **Started:** <date>
**Background:** <what the learner already knows>
**Goal:** <why they're learning it / capstone>
**Style:** <explanation depth: "brief, assumes experience" or "from zero, plain language, lots of examples">. The learner writes the lesson code; hints in tiers; write a solution only when asked.

## Lessons
- [ ] 01 <topic>: <one-line summary>
- [ ] 02 <topic>: <one-line summary>
...

## Learner preferences
<!-- Habits and choices the learner makes on purpose, so reviews don't flag them,
     e.g. "keeps commented-out alternatives as notes". -->

## Progress notes
<!-- One entry per finished lesson:
     - <date> · NN done. Tripped on: <what was hard>. Revisit: <concept> in NN.
     Mark a Revisit as ✓ once the learner gets it right in a later lesson. -->

## Sources
- <official docs link>
- ...
```

## README.md template

```markdown
# <Technology> crash course

## Setup
./setup/setup.sh     # one-off
./setup/verify.sh    # checks everything works

## Working on a lesson
Open `lessons/NN-topic/LESSON.md`, then complete the TODOs in <file>.
From the lesson folder:
<test command>        # run the tests
<format command>      # format your code
<lint command>        # catch unidiomatic code (if the ecosystem has a standard linter)

## Cleanup
./setup/teardown.sh   # (if Docker is used)
```

## Setup scripts

- Start with `#!/usr/bin/env bash` and `set -euo pipefail`, and `chmod +x` them.
- Make them idempotent: running `setup.sh` twice should be safe.
- Keep output short, because the learner may paste it into the chat: one line per step (`✓ postgres healthy`), noisy commands redirected to a log file under `setup/.logs/`, and on failure the last ~20 lines of that log plus a clear failure line.
- Long steps (toolchain installs, image builds) must not look frozen. Print a line *before* each one with a time estimate (`… installing elixir with Homebrew (5 min with prebuilt packages, 1-3 h if it compiles from source)`), and show progress while it runs: for example, every 30 seconds print the latest `==>` step from the log, or the elapsed time. A learner watching a silent log for 20 minutes will assume it hung.
- Don't edit a setup script while the learner is running it: bash reads scripts as it goes, so the edit can break the running copy.
- `verify.sh` should check each piece separately and say which one failed (for example "postgres not reachable on localhost:5432"), not just exit non-zero.
- For Docker: use pinned image tags, publish ports from `.env` variables (`"${POSTGRES_PORT}:5432"`), add healthchecks that connect over TCP, and use `docker compose up -d --wait`. Then, before reporting success, retry a real client connection for a few seconds. If the port is taken, fail with a clear message, such as: `port 5432 already in use; set POSTGRES_PORT in .env`.
- Keep secrets out of the scripts. For local-only services, use obvious throwaway credentials in a `.env` file, and say they're for local learning only.

## Starter file conventions

- Give the function or type signatures and leave the bodies as `TODO` comments that describe the behaviour wanted, in plain language.
- The file must compile/parse as given (stub returns are fine), so the learner sees failing tests rather than build errors on the first run, unless the lesson is specifically about fixing build errors. It should also compile **without warnings**, including the tests. Verify this by running it once yourself (see SKILL.md, "Saving tokens").
- Unused stub arguments: use the language's "unused" marker (`_name` in Elixir and Rust) so the starter compiles cleanly, and tell the learner in `LESSON.md` to remove the marker when they use the argument.
- Tests should have descriptive names, since a failing test name is the learner's first hint.
