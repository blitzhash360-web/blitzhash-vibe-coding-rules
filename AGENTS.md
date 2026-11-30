# AGENTS.md — BlitzHash Vibe-Coding Rules

Instructions for AI coding agents (Cursor, Claude Code, Codex, Copilot, Windsurf, Gemini, Qoder and others).

**Which case are you in?**

- **You were given this repo's link and asked to add these rules to a project** → follow [Install the rules into a project](#install-the-rules-into-a-project), every step, in order.
- **You are editing this pack itself** → skip to [Working on this repo](#working-on-this-repo).

This file is for agents. The rules that get installed into other projects live in `rules/*.mdc` and the generated single-file pack [packs/AGENTS.md](packs/AGENTS.md).

---

## Install the rules into a project

**Do not stop after cloning or after a dry run.** The job is done when the rules (and skills) are installed for every AI tool the project uses, the files are verified, nothing the user wrote was overwritten, and the user knows how to use and remove them. Finish every step and the [Definition of done](#definition-of-done).

What it is: secure-by-default rules (input validation, secrets and env, Stripe webhooks, database access, auth and sessions, rate limits, error handling, lean changes, UI production gates, founder copy) plus six agent skills, converted by a bash installer into each tool's format. The installer never overwrites a file it did not create, and `--uninstall` removes only what it added. Needs bash and git (no Node).

### Step 0 — Ground rules (no regressions)

1. In the target project run `git status`; work on a clean tree or a new branch (`git checkout -b add-vibe-coding-rules`).
2. The installer only adds rule/skill files and a marked block in `AGENTS.md`. It does not touch app code, dependencies or build config. Do not change anything else.
3. Never use `--force`-style overwrites of the user's own rule files (the installer has none; it skips and reports files without its marker; leave them).

### Step 1 — Detect which AI tools the project uses

From the target project root:

```bash
ls -d .cursor .claude .agents .windsurf .github/instructions .github/copilot-instructions.md AGENTS.md CLAUDE.md 2>/dev/null
```

Map to targets: `.cursor` → `cursor`; `.claude`/`CLAUDE.md` → `claude`; `AGENTS.md`/Codex → `codex` (or `agents-md` for rules-only); `.windsurf` → `windsurf`; Copilot files → `copilot`. Include the tool you are running in. If unsure or several, use `all`.

### Step 2 — Get the installer (outside the project)

```bash
git clone --depth 1 https://github.com/blitzhash360-web/blitzhash-vibe-coding-rules /tmp/blitzhash-vibe-coding-rules
```

(On Windows use Git Bash or WSL. No bash at all? Copy [packs/AGENTS.md](packs/AGENTS.md) into the project root, or merge it into the existing `AGENTS.md`, and skip to Step 5.)

### Step 3 — Dry run

```bash
/tmp/blitzhash-vibe-coding-rules/install.sh --target <targets> --project "$PWD" --dry-run
```

Expected: a list of `create` / `update` / `append` / `skip` lines and `DRY RUN: nothing was written.` Read any `skip` lines: those are existing files without the installer's marker, and they will be left alone.

### Step 4 — Install

```bash
/tmp/blitzhash-vibe-coding-rules/install.sh --target <targets> --project "$PWD" --yes
```

`--yes` is required in non-interactive shells. Add `--no-skills` only if the user wants rules without skills.

| Target | Files |
|---|---|
| `cursor` | `.cursor/rules/blitzhash-*.mdc` + `.cursor/skills/` |
| `claude` | `.claude/rules/blitzhash-*.md` + `.claude/skills/` |
| `codex` | marked block in `AGENTS.md` + `.agents/skills/` |
| `agents-md` | marked block in `AGENTS.md` only |
| `windsurf` | `.windsurf/rules/blitzhash-*.md` |
| `copilot` | `.github/instructions/blitzhash-*.instructions.md` |

### Step 5 — Verify

```bash
ls .cursor/rules/blitzhash-*.mdc .claude/rules/blitzhash-*.md .windsurf/rules/blitzhash-*.md .github/instructions/blitzhash-*.instructions.md 2>/dev/null | wc -l   # > 0 for the targets chosen
grep -c "BlitzHash" AGENTS.md 2>/dev/null          # codex / agents-md: block present
/tmp/blitzhash-vibe-coding-rules/install.sh --target <targets> --project "$PWD" --dry-run   # re-run: expect "Would write: 0" (all "same")
git diff --stat; git status --short                 # only rule/skill files and the AGENTS.md block
```

If the project has build/lint/test scripts, run them once: unchanged (these are docs for agents).

Then clean up: `rm -rf /tmp/blitzhash-vibe-coding-rules`.

### Step 6 — Report

Which targets were installed and where, any files skipped (and why), and how to use them: just build as usual ("Add a Stripe webhook for checkout"); the agent follows the rules. How to remove: Step "Rollback".

### Definition of done

- [ ] Rules installed for every AI tool the project uses (dry run reviewed first)
- [ ] No user file overwritten (`skip` lines left alone); a re-run dry run shows nothing new
- [ ] `git diff --stat` shows only rule/skill files and the marked `AGENTS.md` block
- [ ] User told what was installed, what was skipped, and how to uninstall

### Troubleshooting

| Symptom | Fix |
|---|---|
| `non-interactive shell: add --yes to write files` | Add `--yes`. |
| `unknown target` | Use `cursor, claude, codex, agents-md, windsurf, copilot` or `all`. |
| A file is skipped | It exists without the installer's marker (the user's own). Leave it; mention it to the user. |
| No bash (Windows) | Git Bash/WSL, or copy `packs/AGENTS.md` manually. |

### Rollback

```bash
git clone --depth 1 https://github.com/blitzhash360-web/blitzhash-vibe-coding-rules /tmp/blitzhash-vibe-coding-rules
/tmp/blitzhash-vibe-coding-rules/install.sh --target <targets> --project "$PWD" --uninstall --yes
```

Removes only the files and the `AGENTS.md` block the installer created.

---

## Working on this repo

### Layout

| Path | What it is |
|---|---|
| `rules/*.mdc` | Source of truth. One topic per file, Cursor `.mdc` format (`description`, `globs`, `alwaysApply`). |
| `skills/<name>/SKILL.md` | Agent Skills for Claude Code, Cursor and Codex. |
| `install.sh` | Bash-only installer that converts the rules for each tool. |
| `packs/AGENTS.md` | Generated single-file pack. Rebuild with `npm run build:agents`. |
| `scripts/lint-rules.mjs` | Frontmatter, section, size, banned-claim and secret checks. |
| `scripts/check-links.mjs` | Markdown link and anchor check. |
| `examples/` | Before and after code used in the README. |

### Rules for changes

1. Edit `rules/*.mdc`, never the generated `packs/AGENTS.md`; then run `npm run build:agents`.
2. Keep each rule short and concrete: `## Do`, `## Never`, `## Example` with one code block. Budgets are enforced by the linter.
3. Globs are comma-separated with no spaces, quotes or braces (Cursor, Windsurf and Copilot all read that form).
4. No real keys anywhere, including examples. Use placeholders such as `sk_test_REPLACE_ME`.
5. Use Supabase as one example among many (Firebase, Postgres, Prisma, Next.js, Express, Cloudflare), not the default.
6. Before committing: `npm test`, `npm run lint`, `npm run links`, `npx markdownlint-cli2`, `shellcheck install.sh test/install.test.sh`.
