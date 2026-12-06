# Charter

Every session on this project starts from this file. Only the owner changes what's decided. A session edits only **Where things stand**, once, at the end of its batch.

<!-- Fill in each section that has a comment, and delete the comment as you do. Keep the file to what later work needs. -->

## What this is

<!-- Two to four sentences: what it is, who it's for, and what it does for them. Then one line on what it is not. -->

## Done when

<!-- The few outcomes that mean the first release is done, each one checkable. Keep the three below unless you have a reason not to. -->

1. **Day 1:** someone with only the README can use, run, or verify the project without guessing (automated in CI where practical).
2. **Fast feedback:** `ci/check` runs in under 3 minutes.
3. **Everything pinned:** every dependency, tool and action is pinned, and Renovate moves the pins.

## How decisions are made

These are the tests a choice must pass; [AGENTS.md](../AGENTS.md) has how code is written.

- **Derive, don't sync.** Each fact has one source.
- **Upstream first,** weighed case by case.
- **Build for a user that exists,** or one already planned in Next.
- **Inform, don't control.** Refuse only where going on would break something or can't be undone. Otherwise say what was seen, and go on.
- **Subtract first.**
- **Weigh before building.** The gain must beat the cost in code, setup steps and upkeep. Each option set aside gets one line in the PR.
- **Nothing heavy or home-brewed** where a plain, maintained tool does the job.
- **Say what moved.** Every departure from this charter goes in the PR, with what it gives up.

## Decided

<!-- One entry per decision, newest last:
- **Topic** (decided YYYY-MM-DD). The decision, in a sentence or two. Set aside: the option not taken, and why.
-->

## How the work runs

- **Sessions start from [prompts.md](prompts.md).** The owner, or the advisor, starts each builder session with one batch of the current step ([AGENTS.md](../AGENTS.md), Workflow), then a review session with the standing reviewer prompt, then a fix session for any CHANGES. A fix of a few lines that does exactly what was asked is re-checked by the advisor or the owner; a larger one gets a review session. Renovate PRs are handled between batches, not during one.
- **One batch open at a time.** Before starting the next session, confirm the previous session has finished and CI is done (for unattended runs, also verify nothing has been pushed in the last 15 minutes). Never assume.
- **`main` stays green.** After each merge, check `main`'s own CI run, not only the PR's. A PR's run tests a merge commit, so a test that depends on the branch it runs on can pass on every PR and fail on `main`.
- **Spend where it counts.** If your tools let you choose a model, use the strongest for builders, the first review of a code PR and fixes that change code, and a lighter one for re-checks, description-only fixes and release PRs. When unsure, the stronger one. Never trim the first review of a code PR, seeded breaks, or the test-system run of a host change.
- **The test system:** <!-- the deployment agents may use, and what they may run on it; or delete this line -->.
- **Renovate:** patches, digests and pins merge themselves overnight once every check is green. Minors and majors wait for the owner, who clicks **Update branch** and merges each one on green. One that stays red after a re-run goes to the Renovate sweep.
- **Follow-ups are tagged with where they land:** a step in Next, their own named trigger, or the sweep (the small cleanup backlog). Before each release, one batch takes the sweep list and fixes or deletes each item. If the list passes 10, the next batch is the sweep.
- **Releases:** only a release PR leads to a tag ([releasing.md](releasing.md)).
- **Audits,** before a major release: one session per question (does the code guess? does each switch work both ways? what's left over?). An audit reports and fixes nothing. The owner picks which findings to fix. A finding that only moves code, without removing lines or risk, is dropped.
- **Size is measured one way:** <!-- the commands, e.g. test lines: git ls-files 'tests/*' | xargs cat | wc -l; doc words: git ls-files '*.md' | xargs cat | wc -w -->. Targets go under Watch, and growth needs a reason.

## Where things stand

*Updated by each batch. Last updated YYYY-MM-DD (what changed, in one line).*

**Released:** none yet.

**In flight:** nothing.

**Next, in order:**

1. <!-- The next step, then the ones after it. -->

**Follow-ups,** by where they land:

- *Their own trigger:* none. <!-- - **Item** (where it came from), when <the trigger>. -->
- *The sweep:* empty.

**Watch** (no task; check when a batch touches the area): <!-- the size targets, and anything uncertain -->

**Deferred,** each with what brings it back: none.

**Deleted** (don't bring these back without a new reason): none.

**Open decisions for the owner:** none.
