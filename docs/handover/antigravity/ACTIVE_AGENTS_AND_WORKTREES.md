# Active agents and worktrees

## Agents (Claude subagents)
Every agent was last seen **stopped by the 5-hour usage limit at ~20:20-20:25 IST (reset 22:00)**; their real state now is **unknown/assumed stopped**. Antigravity cannot message them. Treat the branches and worktrees below as the only source of truth. Agent IDs (Claude-internal, for the record): integrator `a81e4d92...`, 4.6c1 `a4e61810...`, 4.6d1 `a7747cbf...`, 4.8b `ae160bc7...`, 4.6f `a382548a...`. Completed earlier: 4.6e, 4.8a, 4.14a1, 4.14b1, 4.11a1b builders and all reviewers.

## Worktrees (all under `E:/Hackathon 2026/TechFest/`)
| Worktree | Branch @ head | Uncommitted | Resume how |
|---|---|---|---|
| `techfiesta-backend` (main checkout) | phase-4/business-modules @ f07df12 | `.claude/` untracked, `backend/tests/festival/test_identity_migrations.py` (line endings only): **never commit either** | docs and decision register work only |
| `wt-int-final` | int/final @ 1bd689a | mid-merge of wip/4.14b1 (10 conflicts, listed in CURRENT_PROJECT_STATUS.md) | `git status`; resolve each conflict keeping BOTH sides (capability counts 33->35+, route registry, nav, settings, urls, audit actions, traceability: regenerate); then `makemigrations --check`; commit with identity flags; then full `all` + walk + portal on lane 6/7 |
| `wt-4.6c1-teams` | wip/4.6c1-teams @ ba38022 | clean | find the 1 failing test from the 20:31 lane-0 run (`.test-runs/20261212T202122-29db05`); clean `all` + CP-1 walk; request independent review of the ED-C26 reward cap |
| `wt-4.6d1-cancel` | wip/4.6d1-cancellation @ 55c2712 | clean | after 4.6c1 is in `int/final`: merge it, re-parent `0009_cancellation` on `registrations.0008_team_keys`, clear `held_reason`/`held_at` in `cancel_locked` and `hooks.void_held_at_end`, swap the BODY_4_6C1 test fixture for the real 0007 body, chained CP-1 walk, `all` |
| `wt-4.8b-results` | wip/4.8b-results @ 99f54d6 | untracked 4.8b slice record | run portal gates, clean `all` + CP-1 walk, request review |
| `wt-4.6f-results` | wip/4.6f-results @ e55db4d | 35 modified files (capabilities, events lifecycle/hooks, ledger corrections/sources, registrations payable, templates, settings...) | inspect `git diff`, decide whether to continue (plan: `docs/phase-4/4.6f-RESULTS-CP0-PLAN.md`); commit only coherent work |
| `wt-4.8a-lab`, `wt-4.14a1-analytics`, `wt-4.14b1-closeout`, `wt-4.6e-checkin`, `wt-4.11*`, `wt-4.12b1-settle`, `wt-4.13*`, `wt-4.7b1-announcements`, `wt-4.6a*`, `wt-4.6b1-confirm`, `wt-4.5-payments`, `wt-4.10*`, `wt-admin-policy`, `wt-phase2-polish`, `wt-int-4.10`, `wt-int-preview` | their wip/int branches | clean | finished/merged work; keep, do not delete |

## Rules for resuming
`git worktree list` first. One agent per worktree. Never `reset --hard`, `clean`, rebase published commits, or delete worktrees/branches. Test containers: none were running at 22:27 except the dev `techfiesta-db-1`, `techfiesta-redis-1` (and unrelated `*_campusloop`).
