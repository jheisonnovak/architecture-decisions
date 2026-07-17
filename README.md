# Architecture Decision Records

Architecture decisions I've made in production systems: the context, the options I
weighed, what I chose, what it cost, and what I'd do differently.

I publish these because decisions with explicit trade-offs are more interesting
than code. Every ADR here includes its negative consequences — if one of them only
lists upsides, I wrote it badly.

## Decisions

| #                                                            | Decision                                            | Context                        | Status   |
| ------------------------------------------------------------ | --------------------------------------------------- | ------------------------------ | -------- |
| [0001](adr/0001-tenant-isolation-with-row-level-security.md) | Tenant isolation with PostgreSQL Row Level Security | Ragion — B2B multi-tenant SaaS | Accepted |

## Format

Context · Options considered · Decision · Consequences · What I'd do differently.

Based on [Michael Nygard's ADR format](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).
Use [`template.md`](template.md) to start a new one.

## Conventions

- Files live in `adr/`, named `NNNN-short-title.md` with a four-digit sequence.
- An ADR is never edited to change a decision. If a decision is reversed, a new
  ADR supersedes it and both link to each other.
- Status: `Proposed` · `Accepted` · `Superseded by ADR-NNNN` · `Deprecated`.

---

**Jheison Novak** — Backend Engineer (NestJS · TypeScript · PostgreSQL)
[LinkedIn](https://www.linkedin.com/in/jheison-novak/) · [GitHub](https://github.com/jheisonnovak)
