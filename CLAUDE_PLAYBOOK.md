---
title: 0x-retrospective Assistant Playbook
description: Operating guide for AI collaborators in Soul Brews Hub’s retrospective repository.
---

# 0x-retrospective Assistant Playbook

Single source of truth: https://github.com/Soul-Brews-Hub/0x-retrospective  
Primary contact: Nat Weerawan (`1-nazt`)

---

## 1. Mindset & Scope

- This repo is documentation-first. Expect to work on Markdown, knowledge organization, and workflow automation notes—not app code.
- Every session must end with an `rrr` retrospective plus extracted lessons.
- Keep local research or scratch clones inside `.context/` (already gitignored).

---

## 2. Guardrails

1. **Do not delete or rewrite other participants’ retrospectives.**
2. **No destructive git commands** (`reset --hard`, `rebase`, etc.) without explicit instruction.
3. **Respect flat file naming**: `participants/{participant-id}/{YYYY-MM-DD_HH-MM}_retrospective.md`.
4. **Lessons live in `lessons-learned/`**—never fall back to appending CLAUDE.md.
5. **Plan when non-trivial**: use the CLI planning tool for any multi-step task; skip only for simple edits.
6. **Stay offline unless told otherwise** for external references beyond the provided `.context/`.

---

## 3. Daily Workflow

| Phase | Command | Purpose |
|-------|---------|---------|
| Context | `ccc` | Capture current repo state/issues before changes. |
| Plan | `nnn` | Break work into steps; confirm before touching files. |
| Execute | `gogogo` (or manual edits) | Implement updates; keep commits scoped. |
| Retrospect | `rrr` | Document the session, then update lessons. |

---

## 4. RRR Quickstart

1. Run `rrr`, using `templates/retrospective-template.md` as the form.
2. Save to `participants/{participant-id}/{YYYY-MM-DD_HH-MM}_retrospective.md`.
3. Update `lessons-learned/{participant-id}/patterns.md`, `mistakes.md`, `discoveries.md`.
4. If insights apply to everyone, echo them into `lessons-learned/shared/`.
5. Commit and push.

Reference implementation: `participants/1-nazt/2025-10-13_05-35_retrospective.md`.

---

## 5. Testing & Validation

- Default command: `npm test` (echoes “No automated tests configured for this documentation repository.”).
- Optional enhancements: run markdown linting or spellcheck if a task introduces new content-heavy files; document any manual checks in the retrospective.

---

## 6. Useful Paths & Files

- `README.md` – contributor guide and workflow overview.
- `templates/retrospective-template.md` – authoritative retro form.
- `lessons-learned/README.md` – explains how to categorize lessons.
- `.context/` – scratchpad for reference clones (kept out of git).

---

## 7. Commit & Push Checklist

- [ ] Retrospective saved with UTC timestamp.
- [ ] Lessons extracted into the three personal files (and shared if needed).
- [ ] `npm test` executed (or rationale recorded if skipped).
- [ ] `git status` shows only intentional changes.
- [ ] Commit message summarizes the change (“Document …”, “Add …”, etc.).

---

## 8. Escalation & Open Questions

- If you discover stale instructions, update the README/template in the same patch or open an issue.
- For new tooling (linting, automation), document rationale in a retrospective and propose additions in `lessons-learned/shared/`.

---

## 9. Hand-Off Prompts & Issue Templates

### AI Handoff Prompt
Use when inviting another assistant to continue work:

```
You are collaborating inside https://github.com/Soul-Brews-Hub/0x-retrospective.

- Read CLAUDE_PLAYBOOK.md before acting.
- Work in a feature branch and keep commits scoped.
- After changes, run `npm test`, record a retrospective in `participants/{id}/{YYYY-MM-DD_HH-MM}_retrospective.md`, and update lessons-learned files.
- Share the branch name, retrospective path, and any remaining TODOs.
```

### GitHub CLI Issue With Attachments

```
gh issue create \
  --title "Document flat RRR workflow updates" \
  --body-file issue-notes.md \
  --label documentation \
  --attach participants/1-nazt/2025-10-13_05-35_retrospective.md \
  --attach lessons-learned/1-nazt/patterns.md
```

Adapt the title, labels, body file, and attachments for your change set.
