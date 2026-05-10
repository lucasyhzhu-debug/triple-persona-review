# Editing Report Schema (Consolidation Template)

Save the consolidated report to `{drafts-or-docs}/editing-report-{slug}.md`. The slug should match the artifact's slug.

The report is the deliverable. The author or upstream skill consumes it. Treat it like a contract: every persona's feedback must be traceable somewhere in this report — either as consensus, tradeoff, outlier, or surfaced in the prioritised edits.

---

```markdown
# Editing Report — {Artifact title}

> Reviewed: {YYYY-MM-DD}
> Source artifact: `{path}`
> Companion spec (if any): `{path}`
> Personas dispatched: {N} — {Persona A}, {Persona B}, {Persona C}
> Round: {1, 2, 3...} (track iterations on the same artifact)

## Executive summary

{One paragraph. What's working. The main thing to fix. The author should be able to read this paragraph and know what to do next.}

## Verdict tally

| Persona | Reader-action verdict | One-line reason |
|---------|----------------------|-----------------|
| {Persona A} | {verdict} | {reason} |
| {Persona B} | {verdict} | {reason} |
| {Persona C} | {verdict} | {reason} |

**Read of the tally:** {One sentence on what the tally signals — e.g. "3/3 positive engagement at different commitment levels: the piece works but each reader wants different completion."}

## Consensus issues (2/3 or 3/3)

The high-priority edits. These are the points where the audiences agreed.

### {Issue 1 — short title}
- **Raised by:** {Persona A, Persona B, Persona C}
- **Evidence (verbatim from reviews):**
  - {Persona A}: "{quote}"
  - {Persona B}: "{quote}"
- **Edit:** {Specific action — paragraph or sentence-level. Include where it goes.}

### {Issue 2 — short title}
- **Raised by:** {...}
- **Evidence:** {...}
- **Edit:** {...}

(Aim for 2–4 consensus issues. If you have more, reconsider — some are probably tradeoffs in disguise.)

## Tradeoff points (split readers)

The most valuable signal. Surface the choice; do not average it away.

### {Tradeoff 1 — short title}
- **{Persona A}:** {what they liked about it OR wanted}
- **{Persona B}:** {what they wanted instead}
- **The tension:** {one sentence naming the editorial choice}
- **Recommended resolution:** {one option, with rationale; mark clearly as a recommendation, not a fix}
- **If author chooses the other side:** {what they need to do to honour the disagreed-with persona}

### {Tradeoff 2 — short title}
- {...}

(0–3 tradeoffs typical. Zero is suspicious — you may be averaging.)

## Outlier flags (1/3)

Issues raised by only one persona. These are judgment calls — often domain-specific.

### {Flag 1 — short title}
- **Raised by:** {Persona}
- **Severity:** {high / medium / low}
- **Evidence:** "{quote}"
- **Why it matters:** {one sentence on the audience segment this represents}
- **Edit (optional):** {action OR explicit "leave as is — author's call"}

### {Flag 2 — short title}
- {...}

## Prioritised edit list

The action surface. Every consensus issue and tradeoff resolution should land here. Outlier flags land here only if severity ≥ medium.

**P0 — must do before next ship:**
- [ ] §{section} ¶{n}: {action} — {one-line reason}
- [ ] §{section} ¶{n}: {action} — {one-line reason}

**P1 — should do this round:**
- [ ] §{section} ¶{n}: {action} — {one-line reason}

**P2 — judgment calls / nice-to-have:**
- [ ] §{section} ¶{n}: {action} — {one-line reason}

## Open questions for the author

Things the personas couldn't decide because they need author input.

- {Question 1 — phrased so a Yes/No or short answer resolves it.}
- {Question 2 — ...}

## Persona calibration notes

If any persona returned feedback that felt off this round, note here. Triggers an update to `personas/{name}.md` calibration log.

- **{Persona A}:** {observation — e.g. "feedback was indistinguishable from Persona B in 2 of 5 'What landed' bullets — needs sharper reward differentiation"}
- **{Persona B}:** {none / observation}
- **{Persona C}:** {none / observation}

(Empty is fine — most rounds shouldn't trigger calibration. Calibrate every 3–4 rounds at most.)

## Appendix — Full persona reviews

For traceability. Paste each persona's full review here, unedited.

### {Persona A}
{full review}

### {Persona B}
{full review}

### {Persona C}
{full review}
```

---

## Notes on filling out the template

**Executive summary:** write this LAST. It's a synthesis of the rest. Aim for ~80 words.

**Consensus vs tradeoff vs outlier:** the distinction is the whole point. If you find yourself unsure which bucket an issue belongs in, re-read the three reviews. Consensus = same complaint, same direction. Tradeoff = same paragraph or device, opposite reactions. Outlier = only one persona engaged with it.

**Prioritised edits:** every P0 should map to a consensus issue or a strong tradeoff resolution. Every P1 should map to either a tradeoff or a medium-severity outlier. P2 is for nice-to-haves and outlier flags the author flagged as low-priority.

**Calibration notes:** keep these short. If a persona was clearly miscalibrated, the *fix* lives in the persona's own file, not in this report.

**Appendix:** this is non-negotiable. Future rounds need to see what each persona said in round N to judge whether persona drift is real.
