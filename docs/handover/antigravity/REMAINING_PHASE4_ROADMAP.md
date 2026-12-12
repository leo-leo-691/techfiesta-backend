# Remaining Phase 4 roadmap (plans: `docs/phase-4/<id>-*-CP0-PLAN.md`; effort = one agent incl. review/fix/full run; estimates, not measurements)

## Critical path
Finish merge of 4.14b1 -> verify `int/final` -> 4.6c1 (clean run, ED-C26 review) -> merge -> 4.6d1 (re-parent, F1) -> merge -> 4.6d2 -> 4.6f team parts. Second chain: 4.8b -> 4.8c -> 4.8d -> 4.8e -> 4.9.

| Slice | Scope | Existing | Remaining | Depends on | Effort |
|---|---|---|---|---|---|
| 4.14b1 | reconciliation, close-out, exports | da1b19e done+reviewed | finish conflicted merge into int/final, verify | none | 2-3 h |
| 4.6c1 | teams, confirmation, ED-C26 cap | ba38022 | fix 1 failing test, clean `all`, review of cap + follow-ups (M-2, L-1..L-7 state unverified) | 4.6e (merged) | 3-4 h |
| 4.6d1 | cancellation cascade | 55c2712 | re-parent 0009 on 0008, F1, `all`, review | 4.6c1 merged | 3 h |
| 4.8b | results import/matching | 99f54d6 | portal gates, `all`+walk, review, fixes | 4.8a (merged) | 4-6 h |
| 4.6f | results/placements, reward hooks | partial, uncommitted | decide/continue, solo parts first | 4.6b1 (merged); team parts need 4.6d1 | 5-8 h |
| 4.6d2 | roster lock job, team handling, MANAGE_TEAM_ROSTERS | none | build (`4.6d-ROSTER-LOCK-CP0-PLAN.md`) | 4.6c1, 4.6d1 | 5-7 h |
| 4.6b2, 4.6c2 | confirmation/team extras | none | per plans | 4.6b1, 4.6c1 | 3-5 h each |
| 4.6b1a QR scan | QR check-in for 4.8a CP-Q (walk W-a7..a13) | none | build | 4.6b1 | 3-4 h |
| 4.7b2 | announcements part 2 | none | build (SMALL-SLICES plan) | 4.7b1 | 3-4 h |
| 4.8c, 4.8d, 4.8e, 4.9 | SideQuest rewards, events lifecycle hooks, leaderboard, finish | none | `4.8a-c-...`, `4.8d-e-4.9-CP0-PLAN.md` | 4.8b in order | 5-8 h each |
| 4.11a2 | top-ups part 2 | none | per `4.11a-TOPUPS-CP0-PLAN.md` | 4.11a1b | 3-5 h |
| 4.11b2 | top-up stock guard | none | **blocked by owner ED-C23** | owner | - |
| 4.12b2 | redemption settlement part 2 | none | owner items open | owner | - |
| 4.14a2, 4.14b2 | analytics/close-out part 2 | none | funnel stages after 4.6b1/4.6e; b2 after 4.15b | 4.14a1/4.14b1 | 3-4 h each |
| 4.15b | export + purge | plan only | build; handling-rule text (C-5) and retention values owner-open | 4.14b1 merged | 6-8 h |

Parallel-safe now: 4.8b review/fix, 4.7b2, 4.11a2, 4.6b1a, 4.6f solo parts. Serialise anything touching `registrations` migrations (4.6c1 -> 4.6d1 -> 4.6d2) and anything editing capabilities/route registry/traceability (merge conflicts there are routine).
**Acceptance for Phase 4 code-complete:** all slices above (except owner-blocked ones recorded as Partial) integrated, full `all` + walk + portal on `int/final`, independent acceptance review, then fast-forward `phase-4/business-modules`. Realistic code-complete estimate with ~6 agents: 3-4 working days.
