# Session prompts

Copy-paste prompts for starting each kind of session. Replace any `<PLACEHOLDER>` values before sending. Every session starts from [docs/charter.md](charter.md), and every hand-off ends with **For you** and **Next** ([AGENTS.md](../AGENTS.md)).

## Quick reference

| Session | When to use it | Writes code? |
| --- | --- | --- |
| **Advisor** | Starting a repo, updating the charter, planning the next batch | No |
| **Builder** | Implementing the next batch in `Next` (1–3 PRs) | Yes |
| **Reviewer** | Reviewing every open PR that lacks an `APPROVE` at its head | No |
| **Fixes** | Addressing a `CHANGES` review on a PR | Yes |
| **Renovate sweep** | Fixing or closing a failing or major Renovate PR | Sometimes |
| **Release** | Sweeping follow-ups and opening a release PR for a new tag | Yes |
| **Audit pass** | Read-only check of one codebase-wide question before a major release | No |
| **Operator** | Running explicit, owner-approved steps on a real system | No |

---

## Getting started: new project

Run these three sessions in order after finishing the repository setup in `README.md`.

### 1. Advisor (new project)

Run once in a long-lived session that stays with the project to maintain the charter and plan batches.

```text
You are the advisor on <PROJECT>. You maintain docs/charter.md, write prompts for each session using docs/prompts.md, and check each batch against the charter. You do not write code.

1. Read docs/charter.md, AGENTS.md, docs/review.md, and docs/prompts.md.
2. Interview me one question at a time until you can fill in:
   - What this is
   - Done when
   - Initial Decided entries (the stack, plus any choice that would be expensive to reverse)
   For each decision, give your recommendation and one line for each option set aside.
3. Write Next as small batches (1–3 PRs each), starting with the setup batch.
4. Update docs/charter.md and end with **For you** and **Next**.
```

### 2. Setup batch (first builder)

```text
First batch: set up the project's checks and tooling. Read docs/charter.md and AGENTS.md first.

From a fresh main, in one PR:
- Configure ci/check with the project's checks (format, lint, build, or tests — adapt or drop any step that does not apply).
- Install any tools ci/check needs in .github/workflows/ci.yml, each pinned (version plus lockfile or checksum).
- Set the product and test paths in ci/net-lines.
- Add one real check or test that exercises the project (a unit test, build check, schema validation, or health check).
- Fill in the Quickstart section of README.md with clear steps that work now.

Nothing else. Update **Where things stand** in docs/charter.md, and end with **For you** and **Next**.
```

### 3. First review

Run the **Reviewer** prompt below. From here on, repeat **Builder → Reviewer → Fixes (if needed) → Merge** for each step in `Next`.

---

## Getting started: existing project

Use this path instead when adding the template to a repository that already has code.

### 1. Advisor (existing project)

```text
You are the advisor on <PROJECT>, an existing codebase adopting this template's rules. You maintain docs/charter.md, write prompts for each session using docs/prompts.md, and check each batch against the charter. You do not write code.

1. Read docs/charter.md, AGENTS.md, docs/review.md, and docs/prompts.md, then inspect the codebase, README, CI workflows, and open issues.
2. Fill in docs/charter.md from what already exists: What this is, Decided (including the existing stack), and Where things stand.
3. Interview me one question at a time only for what the code cannot tell you, giving your own recommendation on each question.
4. Write Next starting with a baseline CI batch that wires ci/check to the repo's existing checks (format, lint, build, or tests — dropping any step that does not apply) without changing behavior, followed by the next steps.
5. Update docs/charter.md and end with **For you** and **Next**.
```

### 2. Baseline CI batch & first review

Use the **Builder** prompt below for the baseline CI batch, then run the **Reviewer** prompt.

---

## Day-to-day prompts

### Builder

Implements one batch (1–3 PRs) from `Next`.

```text
Run the next batch in docs/charter.md: <STEP>.

Read docs/charter.md and AGENTS.md first.
<SCOPE_AND_CONSTRAINTS — what this step must do, must not do, and any carry-over items from the last review.>

Work from a fresh main in 1–3 PRs. Re-read docs/charter.md right before editing it, and update only **Where things stand**. End with **For you** and **Next**.
```

### Reviewer

Use the same prompt every time so no open PR is missed.

```text
Review every open PR that does not have an APPROVE at its current head commit.
Skip Renovate PRs whose commits are all Renovate's own, and PRs whose only commits since their last APPROVE are clean Update branch merges of main.

- Review against docs/review.md and docs/charter.md.
- On a re-review, confirm each requested change is done, then review only the commits since.
- Seed breaks yourself (question 7), and put opinions or alternatives under **Notes, not send-backs**.
- Post one review comment per PR, then reply with one line per PR: verdict, head commit, and merge order.
```

### Fixes

Run after a `CHANGES` review (either in the builder session or a fresh session).

```text
Address the review on PR <NUMBER>.

1. Read docs/charter.md, AGENTS.md, the PR body, and its latest review in full.
2. Implement every item under **Changes**. Take a **Note** only if it is a line or two in a file you already touch; for each Note you skip, give a one-line reason.
3. If a requested change looks wrong, say so with your alternative rather than complying silently.
4. Before pushing, verify the branch head is still <REVIEWED_COMMIT>; if someone else pushed, stop and report.
5. Seed breaks for each non-trivial fix and each data or safety guard, confirming each fails before the fix and passes after.
6. Refresh the PR body's net lines, Behavior, and Deleted and set aside sections.
7. Post one PR comment listing each requested change and what you did (with file and line), wait for CI on your head commit, and end with **For you** and **Next**.
```

---

## Maintenance and release prompts

### Renovate sweep

Use for a major-version Renovate PR, or one that stays red after a re-run.

```text
Renovate sweep: check every open Renovate PR that is a major update or still fails CI after one re-run.

- If the update needs a code or config adjustment, push one fix commit to the PR's branch and note that it needs a standing review before merging.
- If the update is wrong for this project, close it with a one-line reason (and add a Renovate rule only if it would otherwise be reopened).

Reply with one line per PR: merge, fixed, or closed.
```

### Release

```text
Release batch for <TAG>. Read docs/charter.md, AGENTS.md, and docs/releasing.md.

1. From a fresh main, handle every item in the charter's sweep list (fix or delete each).
2. Open the release PR following docs/releasing.md.
3. Before opening it, test its Upgrading notes as far as possible without touching a real system (dry run, validation, or upgrading from the previous release in CI), and fix any missing step in the notes.
4. Update **Where things stand** in docs/charter.md and end with **For you** and **Next**.
```

### Audit pass

Read-only check of a single question across the codebase before a major release.

```text
Audit pass <N>: <QUESTION>.

Read docs/charter.md and AGENTS.md. From a fresh main, report findings only (change no code and open no PR).
For each finding, list:
- Where it is (file and line)
- What it is and why it matters
- A fix that deletes or derives rather than adds, sized S, M, or L

Drop anything that only moves code without removing lines or risk. Write the findings to <AUDIT_DOC>, update **Where things stand** in docs/charter.md, and stop.
```

### Operator

For explicit, owner-approved commands run on a real system.

```text
<OWNER> approves these steps on <SYSTEM>, and only these:
<NUMBERED_STEPS — each with what it should show>

Log every command and its output to <LOG_PATH>. Change nothing else.
If any step produces unexpected output, stop and report it rather than fixing it. Reply with one line per step.
```
