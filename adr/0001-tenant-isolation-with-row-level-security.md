# ADR-0001: Tenant isolation with PostgreSQL Row Level Security

- **Status:** Accepted
- **Date:** 2025-12-11 (14 days after the project's first commit)
- **Project:** Ragion — B2B multi-tenant SaaS for contextual AI (RAG)
- **Decided by:** Jheison Novak (backend)

---

## Context

Ragion is a B2B SaaS where each customer organization owns its knowledge base,
conversations, API keys, AI configuration and billing data. All organizations
share a single PostgreSQL database.

In this model there is one failure with no recovery path: **one organization
reading another organization's data**. It is not a bug you patch and apologize
for — it ends the product. We sell governance, isolation and traceability for
B2B operations; a cross-tenant leak contradicts the entire proposition.

Three things make the risk concrete here:

**1. Multiple entry points.** Data is reached through the web app (Clerk
sessions), the public API (API keys) and the embeddable widget. Every path is a
chance to forget the filter.

**2. Not every read goes through the ORM.** RAG retrieval runs as a SQL function
over pgvector (`match_knowledge`), not through the TypeORM query builder. Any
protection that depends on the ORM does not cover that path — and that path is
exactly the one reading customer documents.

**3. Wide and growing surface.** 12 tables carry `organization_id`: knowledge,
conversations, usage, AI configuration, API keys, subscriptions, invoices,
payments. Every new feature adds more.

The core problem: with application-layer filtering, isolation is only correct if
**every developer gets every query right, forever**. One missing `WHERE
organization_id` in a new query, or a `JOIN` that drops the scope, and the leak
happens silently — no error, no log, no alert. The code "works". It just returns
more rows than it should.

This decision was made 14 days into the project, before there was meaningful code
to retrofit. That timing was deliberate: bolting isolation onto a populated
schema is expensive and tends to miss tables — which, as the consequences below
show, happened anyway even starting this early.

---

## Options considered

### Option 1 — Application-layer filtering

Scope applied in repositories, through the ORM, with code review as the barrier.

**For:** simple; no coupling to a PostgreSQL-specific feature; easy to unit test;
no local-dev ceremony; no query cost.

**Against:** security becomes discipline instead of architecture. It fails by
omission, which is the hardest failure mode to detect — nothing breaks. It does
not cover raw SQL or SQL functions (`match_knowledge`), which is where the
documents live. Code review is a probabilistic barrier, not a deterministic one:
it works until the day it doesn't.

### Option 2 — Schema per tenant

**For:** strong, legible isolation; per-customer backup and restore; no forgotten
filter.

**Against:** every migration has to run across N schemas — with 39 migrations so
far, that is too much operational load for this stage. It complicates connection
pooling. It does not scale to thousands of organizations. Customer onboarding
stops being an INSERT and becomes a DDL procedure.

### Option 3 — Database per tenant

**For:** maximum isolation; satisfies the strictest enterprise requirements.

**Against:** infrastructure and operational cost incompatible with a new product
maintained by one backend developer. Per-customer provisioning, migration,
monitoring and backup. Premature optimization for a scale that does not exist.

### Option 4 — PostgreSQL Row Level Security ✅

Policies in the database itself, with tenant context injected per request and an
application user that **cannot** bypass those policies.

**For:** the barrier moves from discipline to mechanism. The database denies by
default. It covers the ORM, raw SQL and SQL functions equally — including pgvector
retrieval. A forgotten filter returns **zero rows instead of leaking**: the bug
surfaces as broken functionality (noticed immediately) instead of a silent breach
(noticed when a customer calls).

**Against:** see Consequences. It is not free.

---

## Decision

Adopt **PostgreSQL RLS as the primary tenant isolation barrier**, keeping
application-layer filtering as an additional layer — defense in depth, not
replacement.

The implementation has four parts, and all four are required:

**1. Segregated database users.**
The application user does not own the tables and does not have `BYPASSRLS`. A
separate user runs migrations (`db-setup-migrations-user.sql`). This is not
bureaucracy: **in PostgreSQL, a table owner bypasses RLS by default.** Had the
application connected as the owner, the policies would exist and protect nothing —
a false sense of security worse than having no RLS at all.

**2. `FORCE ROW LEVEL SECURITY`.**
Applied so that even the owner is subject to the policies, closing the gap above
on the administrative path too.

**3. Tenant context scoped to the transaction.**
The current organization is injected via `set_config(..., true)` inside the
request's transaction — `LOCAL` scope, never leaking across pooled connections.
Policies read that value.

**4. Policies on every table carrying `organization_id`.**
Deny by default: with no context set, no rows. A new table without a policy is a
security bug, not a backlog item.

---

## Consequences

### Positive

- **An application bug returns zero rows instead of leaking.** The failure mode
  moved from silent to loud. That is the whole point.
- RAG vector retrieval is protected by the same mechanism as everything else,
  despite not going through the ORM.
- Web sessions (Clerk) and API keys converge on a single control point, instead of
  two scoping implementations that have to agree with each other.
- Adding a table has an objective checklist instead of "remember to filter".

### Negative — and we paid for them

RLS is not free, and the migration history documents the exact price:

| Migration                     | What broke                                                                                              |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- |
| `010_fix_api_key_rls`         | `api_keys` policy was wrong on the first attempt                                                        |
| `013_fix_payment_invoice_rls` | Billing tables were left out of the initial scope                                                       |
| `018_fix_local_postgres_rls`  | Local PostgreSQL diverged from production                                                               |
| `019_fix_usage_rls_update`    | `UPDATE` needs both `USING` **and** `WITH CHECK` — `USING` alone allows writing a row out of the tenant |
| `027_fix_rls_empty_string`    | An empty string in the context is not the same as an absent context                                     |
| `031_fix_api_keys_rls_scope`  | API key scope was broader than intended                                                                 |
| `037_harden_tenant_rls`       | General policy review and hardening                                                                     |

Seven corrective migrations after the introduction. Each one is a case where the
mechanism was in place and **did not** protect what I assumed it protected.

Other real costs:

- **Debugging gets harder.** "The query returns nothing" now has two possible
  causes: there is no data, or a policy blocked it. With no context set,
  everything disappears — and the symptom is identical to an empty table.

- **`SET LOCAL` requires a transaction.** Every scoped operation must run inside
  one. That constrains how the connection pooler can be configured.

- **Paths without a session.** Stripe webhooks do not arrive with a user session.
  The answer was **not** a privileged bypass path — that would reopen, in a
  rarely-reviewed corner, exactly the risk RLS closes. Instead the organization
  travels in the checkout session's `metadata`, written by our own backend at
  creation time, and is read back in the handler
  (`session.metadata.organizationId`) to populate the usual context. The webhook
  goes through RLS like any other request.

    The cost is an explicit trust chain: **verified Stripe signature → authentic
    payload → authentic metadata → trustworthy tenant context**. Isolation on this
    path is only as strong as signature verification and the correctness of the
    metadata at session creation. That is a conscious trade-off, and it is why
    signature verification and idempotent webhook deduplication
    (`035_add_stripe_webhook_events_dedup`) are not optional here: they hold up the
    isolation guarantee, not just the billing one.

    Corollary: missing metadata must fail loudly — reject the event — and never fall
    through as an empty context, or it lands squarely in the `027` case above.

- **Dev/prod parity.** Local PostgreSQL configuration diverged from production
  (migration 018), making RLS behave differently across environments — the worst
  kind of bug.

- **Performance cost: not measured.** There is no benchmark comparing queries with
  and without policies. The cost was accepted without quantification, on the
  argument that the alternative — cross-tenant leakage — has no acceptable price.
  This is conscious engineering debt, not an oversight: if RLS shows up as a
  bottleneck in an execution plan, the decision gets revisited with data. Until
  then, I don't know the number and I won't pretend I do.

---

## What I would do differently

- **Write the isolation test before the first policy.** A test that creates two
  organizations, inserts data into each, and asserts neither can see the other —
  running against every new table, in CI. It would likely have eliminated most of
  the seven corrective migrations, since each one is a case a test would have
  caught before deploy.

- **Introduce RLS across all tables at once, not incrementally.** Migrations 013
  and 031 exist because tables arrived later and fell outside the scope. Partial
  RLS is the worst outcome: it grants the confidence of being protected without
  the coverage.

- **Treat `FORCE ROW LEVEL SECURITY` and the non-`BYPASSRLS` user as part of the
  definition of RLS, not as later hardening.** Without both, policies are
  decorative.

- **Standardize policy naming and shape from `003` onward.** Migration 037 spent
  effort reconciling what should have been uniform from birth.

- **Measure the cost before needing to.** An `EXPLAIN ANALYZE` of the hottest
  queries with and without policies, captured at introduction, would have cost an
  afternoon and given a baseline to decide with data if the cost ever surfaces.
  Without it, any future discussion about RLS performance starts from zero.

---

## References

- `migrations/003_row_level_security.sql` — introduction
- `migrations/004_app_user_setup.sql`, `db-setup-users.sql` — user segregation
- `migrations/037_harden_tenant_rls.sql` — hardening
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
