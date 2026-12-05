# Project name

> **Template:** Replace this section with your project's details, and delete everything below the divider once setup is complete.

One short paragraph explaining what this project is, who it's for, and what it does.

## Quickstart

The fewest commands needed to go from a clean machine to a working result. CI runs these same commands so they cannot drift.

## Working on this repository

- [docs/charter.md](docs/charter.md) — project scope, decisions, and current status
- [AGENTS.md](AGENTS.md) — coding standards, hard stops, and PR workflow for humans and agents
- [docs/review.md](docs/review.md) — pull request review checklist
- [docs/prompts.md](docs/prompts.md) — copy-paste prompts for each session type
- [docs/releasing.md](docs/releasing.md) — release and tagging process

Before pushing, run `bash ci/check`. CI runs the same script.

## License

State the license here and place its full text in `LICENSE`.

---

# Using this template

This repository provides language-agnostic rules, CI checks, and agent workflows for **long-lived repositories meant to stay clean under multi-agent development** (not throwaway prototypes). It contains no application code and assumes no specific stack.

## Option 1: Start a new project

### 1. Create and configure the repository

1. Click **Use this template** on GitHub, then clone your new repository.
2. Add a `LICENSE` file and set your timezone in `renovate.json`.
3. Configure GitHub repository settings:
   - **Ruleset on `main`:** require pull requests, require the `ci` status check, require branches to be up to date before merging, and block force-pushes and branch deletion.
   - **Merge method:** enable one merge method (merge commits preserve each PR's reviewed commits).
   - **Auto-merge:** keep GitHub auto-merge **off** (Renovate merges its own overnight patch/pin PRs).
   - **Security:** enable private vulnerability reporting (**Security** tab) and secret scanning with push protection where available.
   - **Renovate:** install the Renovate GitHub app on the repository.

### 2. Run the initial setup sessions

Use the prompts under **Getting started: new project** in [docs/prompts.md](docs/prompts.md):

1. **Advisor** — interviews you and fills in `docs/charter.md`.
2. **Stack batch (first builder)** — installs your stack's pinned tools in `.github/workflows/ci.yml`, fills in `ci/check` and `ci/net-lines` (both fail loudly until configured), adds one real test, and writes the `README.md` Quickstart.
3. **Reviewer** — reviews the stack PR before you merge.

Once merged, replace the top of this `README.md` with your project's details and delete everything below the `---` divider.

## Option 2: Add to an existing project

The rules apply to every PR going forward; existing code is not rewritten upfront.

1. **Copy files without overwriting** (excluding `.git`):

   ```bash
   git clone <template-repo-url> new-project-template
   rsync -a --ignore-existing --exclude=.git new-project-template/ <your-repo>/
   ```

   For files you already have (`README.md`, `.gitignore`, CI workflows), keep yours and merge in the safeguards from the table below.
2. **Apply the GitHub settings** from Option 1, Step 1. If `main` already requires other checks, add `ci` beside them in its own `Gate: …` PR.
3. **Run the existing-project setup sessions** in [docs/prompts.md](docs/prompts.md). The advisor fills in `docs/charter.md` from your current codebase, and the first builder wires `ci/check` to your existing commands without changing behavior. Any check that does not pass yet goes under **Watch** with its reason rather than being skipped silently.

## Customization

- **Other coding agents:** If you use an agent other than Claude Code, add its deny list alongside `.claude/settings.json` with the same rules, and keep both updated in the same PR.
- **Charter location:** Keep the charter in one place only — either in `docs/charter.md` (updated at the end of each batch) or in an external planning doc (updating the links in `AGENTS.md` and `docs/review.md`). Never keep two copies.

## What each file guards against

| File | What it prevents |
| --- | --- |
| `AGENTS.md`, `CLAUDE.md` | Sessions inventing their own rules; agents merging, tagging, or touching secrets; silent compliance instead of clear opinions |
| `docs/charter.md` | Re-arguing settled decisions; scope drift; lost follow-ups |
| `docs/review.md` | Builders grading their own work; unexplained growth, guessing, needless refusals, duplicate sources of truth, and vacuous tests |
| `docs/prompts.md` | Inconsistent session starts and skipped steps |
| `.github/pull_request_template.md`, `ci/net-lines` | Unexplained code growth and undocumented behavior changes |
| `ci/check`, `.github/workflows/ci.yml` | Local-vs-CI check drift; committed secrets (even ones deleted in a later commit) |
| `renovate.json` | Stale pins or unpinned dependency drift |
| `.claude/settings.json` | Accidental merges, force-pushes, or credential reads |
| `CHANGELOG.md`, `docs/releasing.md` | Unsafe upgrades and moving release tags |
| `.editorconfig`, `.gitattributes`, `.gitignore` | Line-ending/whitespace noise in diffs; committed local files or secrets |
| `SECURITY.md` | Security vulnerabilities disclosed in public issues |
