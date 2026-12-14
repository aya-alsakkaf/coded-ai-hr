# AI Fundamentals for HR

The workshop site for **AI Fundamentals for HR**, a three-day CODED Professionals open workshop on Microsoft Copilot for HR teams.
Cohort 2: Sun 13 to Tue 15 December 2026, 09:00-14:00, CODED, Alsharekh room, Frontend Campus. Trainer: Aya. Cohort: AIFHR-Dec/Dec-26.
Cohort 1 (AIFHR-Nov/Nov-26) ran Tue 17 to Thu 19 November 2026 with the same content; its portal forms are listed at the end.

Live site: https://coded-ai-hr.vercel.app

## Pages

| Short link | Page | Who |
| --- | --- | --- |
| `/` | Workshop home (all 3 days, MAP QR codes, files) | Participants |
| `/day1`, `/day2`, `/day3` | Day pages: run of show, outcomes, slides, prompt sheet, lab, files | Participants |
| `/slides1`, `/slides2`, `/slides3` | Slide decks (61, 70 and 57 slides). Arrows to move, F for full screen | Room |
| `/prompt-sheet-day-1` to `-3` | Every prompt of the day with COPY buttons | Participants |
| `/lab-day-1` to `-3` | Self-paced labs with done marks and checks | Participants |
| `/cheat-sheet`, `/safe-use-card`, `/take-home-guide` | Reference pages | Participants |
| `/staff` | Trainer index (password) | Trainers |
| `/lesson-plan`, `/facilitator-kit` | Lesson plan and facilitator kit (MAP answer key inside) | Trainers |
| `/presenter-notes-day-N` | Speaker notes per slide | Trainers |
| `/answer-key-day-N`, `/demo-runbook-day-N`, `/backup-outputs-day-N` | Answer keys, demo runbooks, backup outputs | Trainers |

The 31 fictional sample files (Mutla Oil Company) are served from the site root, for example `/mutla-leave-policy-2026.docx`.

## MAP tests and survey (CODED portal)

| Short link | Form | When |
| --- | --- | --- |
| `/pre` | [Pre-MAP test](https://platform.joincoded.com/sv/coded-ai-fundamentals-for-hr-dec-2026-map-test-pre-day-1) | Day 1 · Sun 13 Dec · 09:10 |
| `/post` and `/survey` | [Post-MAP test and final survey](https://platform.joincoded.com/sv/coded-ai-fundamentals-for-hr-dec-2026-map-test-post-day-3) (one form) | Day 3 · Tue 15 Dec · 14:20 |

Cohort 1 forms (closed cohort, kept for its results): [pre](https://platform.joincoded.com/sv/coded-ai-fundamentals-for-hr-map-test-pre-day-1) (57d00a52), [post and final survey](https://platform.joincoded.com/sv/coded-ai-fundamentals-for-hr-map-test-post-day-3) (310d6449).

## Build

```bash
bash _source/build/build.sh          # sample files, decks, pages, staff pages, config, survey payloads, then the validator
python3 _source/class_plan.py        # CLASS-PLAN.md from the kit
```

The validator must print `PROBLEMS: 0`. Edit the kit in `_source/kit/` only; never edit `public/` or `_source/build/` (the engine).
See `CLAUDE.md` for the rules and decisions.

## Deploy

The repo is linked to Vercel (framework Other, no build command, output `public/` from `vercel.json`). A push to `main` deploys production.
The trainer pages under `/staff` need `STAFF_PASSWORD` in Vercel → Project → Settings → Environment Variables (Production), then a redeploy.
Without it, `/staff` stays locked.
