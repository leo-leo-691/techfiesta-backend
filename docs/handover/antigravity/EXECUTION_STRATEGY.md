# Antigravity execution strategy

Antigravity agents do not inherit Claude sessions or memory: give every agent the master prompt's section 1-4 plus its slice plan/record paths.
- **Agents:** 5-6 concurrent. 2-3 builders (independent slices), 1 integrator (only one that touches `int/final`), 1 QA runner (owns lanes and full runs), 1-2 independent reviewers (read-only, fresh context, one security, one business-logic). More than 6 queue behind the 8 test lanes.
- **Worktrees:** one per slice at `E:/Hackathon 2026/TechFest/wt-<slice>` on `wip/<slice>`, created from `int/final` with `git worktree add`. One agent per worktree; builders never edit `int/final` or `phase-4/business-modules`.
- **Same-file conflicts:** shared files (capabilities.py/json, route registry, role walk, traceability, CONVENTIONS, `runtime_walk.py`, audit actions, settings) conflict on almost every merge: builders keep their edits minimal and the integrator resolves keeping both sides, regenerates traceability, and re-pins counts.
- **Migrations:** number against current `int/final` leaves before merging; one leaf per app; the integrator renumbers; the registrations guard chain is serialised 4.6c1 -> 4.6d1 -> 4.6d2.
- **Limits:** commit often; write results into the slice record; on a stop, restart from the branch (never from memory). Use lanes by table: 0-5 builders, 6-7 integrator.
- **Daily push:** fast-forward push of real commits (`phase-4/business-modules`, `int/final`, `wip/*`) once a day.
