# Codebase architecture (paths verified on `int/final` worktree)

```
backend/
  manage.py  pyproject.toml  uv.lock  Dockerfile.dev
  config/settings/{base,dev,prod,test}.py   config/urls.py
  apps/  access accommodation accounts analytics attendance audit content core events
         festival idempotency ledger notifications payments predictions reconciliation
         redemption registrations sidequest topups
  tests/            pytest on PostgreSQL (transactional-rollback style)
  tests_committed/  race tests on committed rows (separate suite)
admin-portal/       React/TS portal: src/{api,auth,components,hooks,pages,styles,test,types}
frontend/           (placeholder; participant site is the separate fork)
scripts/            test-isolated.sh  runtime_walk.py  srs_trace.py  seed_demo_*.py
docker/  docker-compose.yml
docs/               see PROJECT_OVERVIEW.md
```
- **Pattern:** one Django app per bounded area; services hold the transaction, locking, audit and email; DRF views stay thin. Every route must appear in the route registry (`backend/tests/security/test_route_registry.py`) and the role walk; capabilities live in `apps/access/capabilities.py` and are mirrored in `admin-portal/src/auth/capabilities.json` (a drift test pins the counts).
- **Auth/RBAC:** server-side sessions (`apps/accounts`), CSRF on every unsafe call, a deny-by-default security-state gate, capability checks per route, grants read per request. Admin Portal access is Admin-only plus least-privilege staff; welfare data (medical, accessibility, gender, emergency contact) is Admin-only via audited, purpose-stated POST reads.
- **Database:** PostgreSQL with append-only tables (REVOKE + triggers; `SET search_path = pg_catalog, public, pg_temp` on trigger functions), composite FKs, partial unique indexes, CHECKs. Migrations run only as the owner role (`TF_DB_ROLE=owner`); the app role owns no table. Reverse migrations carry a TD-42 guard (refuse while rows exist) as the last operation.
- **Ledger:** `apps/ledger` Base Coin ledger (append-only), lock order G1 -> G3 -> G8 -> G11 -> G12 via `ledger.lock()`; reversals via `corrections.reverse_linked`; payments seam S-1..S-11 between `apps/payments` and payables.
- **Background:** Celery worker + beat (Redis broker/cache). Beat jobs include coin expiry, registrations re-evaluation, event-cancellation cascade, email retry, session purge.
- **Integrations:** payments use a signed fake gateway only (OD-01 open); email goes to a private file/console (OD-02 open). Never invent credentials.
- **Docker:** `docker-compose.yml` (db, redis, worker, beat). `scripts/test-isolated.sh` starts disposable containers `techfiesta-test-db-laneN` / `techfiesta-test-redis-laneN`. Never touch `*_campusloop` containers.
- **Config files:** `backend/pyproject.toml` (ruff line length 110), `backend/config/settings/*.py` (festival settings live in `apps/festival`; an integer SETTING_FIELD must appear, in SORTED order, in the `festival_ps_values_positive` CHECK or `makemigrations --check` drifts).
- **Registration guard function** `registrations_registration_guard()` is replaced by several migrations (4.6b1, 4.6e, 4.6c1, 4.6d1); each must edit the installed text with predecessor/successor checks; a test pins the exact edge set.
