# Circle Pricing Lab

An interactive sketch of a subscription rule for **circles** — communities that
constitute themselves inside a broader community by paying a collective
subscription.

**▶ Play with it:** https://mzargham.github.io/circle-pricing-lab/
(single file, no build, no dependencies — you can also just open
[`index.html`](index.html) in a browser)

## The idea

We want the cost a circle pays to scale **sublinearly** with its member base:
adding a member should always *increase the circle's total* but *decrease what
each member pays*. Growth is then good for the circle twice over — more people,
and cheaper per person — without the circle ever becoming free-riding-cheap for
the broader community that hosts it.

The rule in the widget:

```
C(n) = b + p · nᵅ
```

| symbol | meaning |
|---|---|
| `n` | number of members in the circle |
| `p` | anchor price — what a circle of one pays (before base fee) |
| `α` | sublinearity exponent, 0.5–1.0; `α = 1` is ordinary linear pricing |
| `b` | optional base fee — a flat cost for the circle existing at all |

Properties that make it interesting:

- **Total cost is strictly increasing** in `n` — a bigger circle always pays the
  broader community more.
- **Per-capita cost `C(n)/n` is strictly decreasing** whenever `α < 1` or
  `b > 0` — every new member is a small gift to every existing member.
- **Marginal cost `C(n+1) − C(n)` shrinks** as the circle grows (for `α < 1`) —
  the "next member" is always cheaper to absorb than the last one was.

The widget lets each circle set its own `p`, `α`, and `b` — the broader
community would only need to agree on the *shape* of the rule (and perhaps
bounds on the parameters — see open questions).

## Status

This is the artifact of one hack session. We didn't get far past the basic
rule, but the sketch is narratively useful: it makes the mechanism tangible
enough to argue about. The open questions below are where the argument should
start.

## Open questions

1. **Who absorbs the sublinearity?** If circles pay sublinearly, the broader
   community's revenue per member falls as circles grow. That's fine if the
   *real* cost of serving a member is also sublinear (shared infrastructure
   usually is), but the sustainability condition — host's cost curve vs. the
   pricing curve — is unexamined.
2. **Who sets the parameters?** The widget lets each circle choose its own
   `p`, `α`, `b`. Unconstrained, everyone slides `α` to the minimum. Presumably
   the broader community constrains the parameter space (floors on `α` and `p`,
   or a menu of sanctioned curves) and circles choose within it. What does that
   negotiation look like?
3. **Which lever should carry the sublinearity?** A base fee `b > 0` produces
   falling per-capita cost even at `α = 1` (the fixed cost just amortizes).
   That's a different claim than `α < 1`, which discounts *every* marginal
   member. Do we want amortization, genuine bulk discount, or both?
4. **Merge/split incentives.** The rule is subadditive: `C(n + m) < C(n) + C(m)`.
   Two circles can always cut costs by merging into one mega-circle, and there
   is never a cost reason to split. Is that a feature (encourages consolidation)
   or a bug (erodes the plurality of circles the design is meant to support)?
5. **Sybil pressure.** Padding a circle with fake members lowers everyone's
   per-capita cost. The rule assumes membership is verified or at least costly
   to fake. What's the membership-attestation story?
6. **Multi-membership.** People will belong to several circles. Should a
   person's dues across circles interact (a personal cap, a discount), or is
   each circle priced independently?
7. **Where do dues go, and what do they buy?** We modeled the cost curve, not
   the value flow — what the circle receives from the broader community, and
   whether entitlements should also scale sublinearly.

## For the technically inclined friend

- Everything is in [`index.html`](index.html): vanilla JS, inline SVG charts,
  zero dependencies, no build step.
- The model is one function — `cost(c, n)` — everything else is rendering.
  Swap in a different curve there (e.g. a capped/logistic rule, or per-tier
  pricing) and the whole widget follows.
- State is a plain object (`state.circles`); every slider input mutates it and
  triggers a full redraw. No framework, intentionally.
- Charts redraw wholesale on each input; at ≤5 circles × ~240 sample points
  that's comfortably instant.
- Theming is CSS custom properties with light/dark variants; the series colors
  come from a colorblind-validated categorical palette.
- PRs welcome — alternative cost curves, a host-revenue view (sum over
  circles), or shareable parameter presets are the obvious next moves.

## License

MIT — see [LICENSE](LICENSE).
