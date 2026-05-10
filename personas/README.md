# Persona Library

This is the long-lived asset of the `triple-persona-review` skill. Each `.md` file is one calibrated reader. The library grows over time and is shared across artifact types.

## Structure

```
personas/
├── README.md                    (this file)
├── examples/                    (calibrated personas you can fork)
│   ├── portfolio-essays/
│   └── fundraising-deck/
└── (your own personas go here at the top level)
```

The `examples/` subfolder ships with **two calibrated triplets** — six personas total — for two specific author contexts. Fork them, or use them as templates for personas calibrated to your own readers.

## Example triplets

### `examples/portfolio-essays/`

For pressure-testing personal essays / portfolio writing / longform prose:

| File | Persona | Role | What they catch |
|------|---------|------|-----------------|
| `diane-mathieson-executive.md` | Diane Mathieson | COO, ex-McKinsey partner | Operating-economics literacy; rhetorical buttons; survivor-bias |
| `nikita-park-ai-builder.md` | Nikita Park | B2B SaaS PM, weekend Claude Code builder | Tactical specificity; missing topology; absent takeaways |
| `aarav-mehta-fmcg-founder.md` | Aarav Mehta | Series-B FMCG founder, SEA | Operational complexity that doesn't transfer; lone-wolf flexes; FMCG-specific failure modes |

### `examples/fundraising-deck/`

For pressure-testing pitch decks / investor materials / fundraising prose:

| File | Persona | Role | What they catch |
|------|---------|------|-----------------|
| `sophia-tan-lead-investor.md` | Sophia Tan | Partner, SEA consumer VC | Unit-economics rigor; channel-mix discipline; capital-efficiency story |
| `rajesh-iyer-existing-board.md` | Rajesh Iyer | Existing seed investor, board observer | Round-vs-prior-promises consistency; pivot accountability; cap-table cleanliness |
| `maya-wijaya-angel-co-investor.md` | Maya Wijaya | Indonesian angel + family-office principal | SEA-specific operational reality; Bahasa-context authenticity; founder-character read |

## Choosing personas for other artifact types

The example triplets are starting points. For other artifacts, build a triplet whose three members have **non-aligned interests**:

| Artifact | Suggested triplet archetypes |
|----------|------------------------------|
| Pitch deck | (1) lead investor evaluating term sheet · (2) skeptical board member · (3) friendly co-investor |
| ADR / design doc | (1) current-team engineer who'll implement · (2) on-call engineer six months from now · (3) staff/principal who'll review |
| Marketing copy | (1) target buyer (warm) · (2) churned/ex-customer · (3) journalist evaluating for editorial coverage |
| Talk / lecture script | (1) the audience the talk is for · (2) the heckler in row 4 · (3) the colleague who'll judge your career on the talk |
| README | (1) first-time user trying to install · (2) returning user looking for a specific flag · (3) maintainer evaluating PR-readiness |

Build new personas using `briefing-template.md` (Part A, at the repo root) and save them at the **top level** of `personas/` (not inside `examples/`).

## Calibration philosophy

**Calibrate** when:
- Two personas return interchangeable feedback → tighten reward/penalise differentiation
- A persona is wrong about something the author knew was right → the briefing is too rigid or biased
- A persona missed an obvious flaw → reward profile needs the missing dimension
- A persona drifted out of voice → re-read and tighten the briefing

**Don't calibrate** when:
- A persona was harsh — that's the point
- A persona disagreed with another — that's the point
- A persona's verdict surprised you — verify against the artifact first; the persona may be right

Calibration entries go in each persona file's own `## Calibration log` section — they do not live in the consolidation report.

## What this library is NOT

- A roster of fictional characters. These are *reading instruments*, not story material.
- A substitute for talking to actual readers. Personas are pre-flight pressure-tests; real reader feedback is the in-flight data.
- Reusable across authors as-is. Personas calibrated for one author may be wrong for another — fork and recalibrate.
