# What comes back

One HTML file, nine pages, ranked by what things cost rather than
alphabetically. It opens in any browser, works offline, and prints.

The first three pages are about you and ask nothing of you. Only then does the
report start asking for work, and it opens that half with the most expensive
thing first.

## 1 · Your style

Described, not graded. How many sessions, across how many projects, how long the
median one ran, how many turns you get per step-in. Your working pattern, named
from the evidence behind it. An **Automation Index** out of 100: how far your
agents get before you step in, derived from interruptions, blocked actions and
failed calls — reproducible from the transcripts and re-measurable after you
change something.

## 2 · Stats

Everything measured, in one place. Where you sit on the token ladder, the
achievements you have earned, every model you ran with its share of the work,
tokens by model over time, and the tools your agents actually reach for. The
ladder measures volume, not skill — someone running a large migration will
out-token a careful reviewer every time.

## 3 · Fun facts

No lessons on this page. Your hour of the day, your longest unbroken run, the
odd true things that fall out of a few hundred sessions.

## 4 · Holding it back

The findings, priced. Each one carries:

- **Severity in plain words** — *worth attention*, *worth a look*, *minor*. It
  guides, it does not grade.
- **The price** — wall-clock minutes, derived from real event timestamps. No
  price, no finding.
- **The rule** — `aidascore examples <rule-id>` replays every case behind it.
- **The trend** — first seen, last seen, direction. A stale habit gets demoted
  rather than sold to you.

Above the detail sits the shortlist: what to do first, in order, with what each
one is worth. Below it, what to learn, in the order the evidence suggests.

## 5 · Why agents fail

Agents rarely fail because the model is weak. They fail because something in the
work makes finishing impossible. Twenty-five specific ways that happens, in
three groups — the repository, your practices, how the work is articulated —
each checked against your own sessions and marked present or clear.

## 6 · What works

Patterns already paying off, each with the number that earned it. The strength
thresholds invert the rule thresholds, so nothing is ever both a strength and a
finding.

## 7 · Repo readiness

Autonomy is not only about the agent. A repository an agent can verify,
navigate and understand lets it finish work alone; one it cannot sends every
correction back through you. A weighted score out of 100 — being able to verify
a change counts for far more than having a README — plus the individual checks
and what to change. Needs a single repository to point at.

## 8 · Coding practices

Security and practice signals found in your sessions and in the code your agents
wrote: sandbox state, suppressed approvals, credential-shaped values in
transcripts, irreversible commands. These are observations, not verdicts. We
report what appeared and explain why the mechanism matters; whether it actually
mattered depends on the workspace and what was at stake.

This is **not a security audit**. An empty page means our checks found nothing,
not that there is nothing to find.

## 9 · Owning it

What you handed over, and what you kept. The levers you can pull today — the
specific config changes, each naming the rules it addresses — and one goal for
the next thirty days with a re-measure date and the exact command to run.

---

## Where the numbers come from

Nothing is invented and nothing is estimated. Costs are wall-clock, derived from
event timestamps in your own transcripts. Every finding names the rule that
produced it, and every rule can be replayed:

```bash
npx aidascore rules                                  # the whole rule set
npx aidascore examples practices/repeated-failure-loop   # every case behind one
```
