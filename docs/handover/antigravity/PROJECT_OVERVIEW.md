# Project overview: NMIMS TechFiesta'27 platform

Written 12 December 2026, 22:30 IST, from the repository (not from memory). Owner: Arindam Gogoi (GitHub `leo-leo-691`).

## What it is
The backend, Admin Portal and operations layer of the NMIMS TechFiesta'27 festival: participant accounts, event registration and payment, a Base Coin ledger, redemption stalls, prediction markets, SideQuest lab challenges, hostel accommodation, announcements, analytics and close-out. The participant website is a separate fork (`E:/Hackathon 2026/TechFest/techfiesta-ui`, Team A's repo; never modify it from here).

## Source of truth
- Requirements: `docs/TECHFIESTA26-ADMIN-PORTAL-SRS.md` (v1.4, **protected, never modify**), `docs/SRS_ANALYSIS.md`, `docs/OPEN_DECISIONS.md`.
- Decisions: `docs/AI_DECISION_REGISTER.md` (see DECISION_REGISTER.md here).
- Design: `docs/design/SECURITY_ARCHITECTURE.md`, `docs/design/RELIABILITY_AND_LOCKING.md`, `docs/ARCHITECTURE.md`, `docs/api/CONVENTIONS.md` (API contract and error catalogue pinned to SRS 15.5).
- Phase 4 plans and slice records: `docs/phase-4/` (`*-CP0-PLAN.md`, `*-SLICE-RECORD.md`, `PHASE-4-EXECUTION-BOARD.md`).

## Roles
President and Vice President = Admin (the only roles with full Admin Portal access; at most two non-suspended Admins, enforced in code). Staff roles (Coin Manager, SideQuest Manager, Event Coordinator, Volunteer, Vendor) are least-privilege, created/approved/suspended only by Admins. Participants are NMIMS or external. PROCTOR is a grant (Admin-only to grant/revoke, session-scoped for the lab).

## Stack
Python 3.12 + uv, Django 5.2, DRF, PostgreSQL 17, Redis 7, Celery (worker + beat); Admin Portal React 19 + TypeScript + Vite 7 + Vitest (`admin-portal/`); participant site React 18/Vite 5 (fork).

## Main workflows
Sign-up (NMIMS / external with ID document, OTP, approval) -> events and registration checkout -> payment capture (fake gateway only; no real gateway) -> confirmation + QR + registration reward -> check-in -> SideQuest lab attempts and results -> coin ledger (append-only), top-ups, redemption, predictions -> settlement, analytics, reconciliation and close-out -> export and purge (4.15b). Accommodation intake exists but is CLOSED.
