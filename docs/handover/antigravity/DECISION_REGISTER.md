# Decisions (summary; the canonical text is `docs/AI_DECISION_REGISTER.md` on `phase-4/business-modules`, plus `docs/OPEN_DECISIONS.md` and `docs/phase-4/CADO-DECISION-LOG.md`)

Rules: **Class A** technical (the engineering team may decide); **Class B** defensible default labelled "AI-RECOMMENDED, PENDING OWNER REVIEW"; **Class C** owner/institutional, never decided by AI. Record every new owner decision in the register. Do not modify SRS v1.4.

## Approved by the owner (binding)
- **Admin Portal access:** only President and Vice President are Admin; max two non-suspended Admins (SD-121, server-enforced). Staff are individual, least-privilege accounts; only Admins create/approve/suspend/revoke staff; no staff sees medical, accessibility, gender or emergency-contact data (**ED-C16**).
- **PROCTOR grant/revoke is Admin-only** (**ED-C17**); lab-session scoped; counts for the result upload window after the session closes, never for lookup, check-in or start.
- **ED-C19 team confirmation (option c):** a ready paid team confirms; a member removal below the minimum demotes the rest to pending, keeping coins/QR; no second reward (**ED-37**).
- **ED-C26 team reward cap (12 Dec 20:10):** team total reward <= configured R, equal split `floor(R/n)` with the remainder one coin each to the first `R mod n` registrations by ascending id; net issuance (rewards minus reversals) never exceeds R; newcomers share only the unissued remainder; removal returns the reversed amount to the pool. `ceil(R/n)` is retired.
- **ED-C6 coin expiry (option a):** scoped expiry by Admin-only cohorts defined by stored attributes (participant type, campus); never named individuals.
- **ED-C1 export/purge (option i):** purge details for 4.15b as recorded; backup expiry = provider point-in-time-recovery window; keep `source_address` handling as registered.
- **Welfare data:** gender mandatory from an Admin-maintained list; welfare reads are audited POSTs with a stated purpose; 120-character notes in a purgeable table; no welfare data in logs, URLs, analytics or exports beyond the approved warden export; no real student welfare data in dev/test.
- **Accommodation:** `intake_mode` CLOSED / REQUESTS / BOOKING, default CLOSED, with launch gates; intake stays CLOSED until institutional approval.
- Handles unique case-insensitively (ED-16); standard-library xlsx reader (no new dependency); delegated technical authority (the team decides technical matters; ask the owner only for business, SRS, policy, git/DB/deploy authorisations).

## Pending owner items (do not decide; build the safe interim)
ED-C5, ED-C14, ED-C15 (accommodation privacy approval, retention, gender values), ED-C18 (any offline copy of welfare data; default no), ED-C20(b), ED-C21, ED-C22, ED-C23 (top-up stock-guard margin; 4.11b2 not built), ED-C24 (recommended: extension never debits afterwards; built), ED-C25 (cohort minimum; none enforced), leaderboard names, vendor booth-visit confirmation, evidence retention, 4.14 C-1/C-2, 4.12b2 items, export handling-rule text (C-5), OD-01 payment gateway, OD-02 email provider, OD-04 production domain, prices and retention values.

## Prohibited
Inventing institutional values, prices, retention periods or gender lists; real payment/email credentials; enabling `TEAM_CHECKOUT_ENABLED` or opening accommodation intake without the owner; editing SRS v1.4; pushing/deploying without the owner's authorisation (a daily push of real work is authorised: see below).
