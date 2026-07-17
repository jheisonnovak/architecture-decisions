# ADR-NNNN: <short title of the decision>

- **Status:** Proposed | Accepted | Superseded by ADR-NNNN | Deprecated
- **Date:** YYYY-MM-DD
- **Project:** <system this decision belongs to>
- **Decided by:** <who>

---

## Context

What is the problem? What forces are in play — technical, operational, commercial?
What breaks if this goes wrong?

Write for someone who has never seen the system. State constraints honestly: team
size, deadline, budget, existing stack. A decision only makes sense against the
constraints that produced it.

---

## Options considered

### Option 1 — <name>

**For:** <honest upsides>

**Against:** <honest downsides>

### Option 2 — <name>

**For:**

**Against:**

### Option 3 — <name> ✅

**For:**

**Against:** see Consequences.

> Rule: every option gets real arguments on both sides. If the alternatives look
> obviously bad, they were straw men and this section is worthless.

---

## Decision

What was decided, and how it is actually implemented. Point at the code.

Be specific about the parts that are load-bearing — the details that, if dropped,
would make the decision fail silently.

---

## Consequences

### Positive

- What actually got better. Not what should theoretically get better.

### Negative

- What this cost. What broke. What is harder now.
- What you had to fix afterwards, and why.
- What you're carrying as conscious debt.

> Rule: this section is the point of the document. A decision with no downside
> either wasn't a decision, or you don't understand it yet. If you don't know a
> number, write that you don't know it — that's a stronger answer than a made-up
> one.

---

## What I would do differently

Written with hindsight. Not self-flagellation — the specific things you'd change
knowing what you know now, and why.

---

## References

- Relevant files, migrations, commits
- External docs, RFCs, papers
- Related ADRs
