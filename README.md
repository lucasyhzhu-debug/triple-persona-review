# triple-persona-review

> A Claude Code skill that dispatches three calibrated reader personas in parallel against any draft and consolidates their feedback into a prioritised editing report.

Most draft-review feedback fails because it averages. Asking one editorial agent returns smoothed-good prose; asking one reader returns one perspective. Both produce *less* signal than they look like they produce. This skill picks three readers whose **interests do not align**, dispatches them concurrently as parallel subagents, and treats the *contradictions* in their feedback as the most useful data — surfacing them as **tradeoff points** rather than averaging them away.

Two artifacts ship per round: three independent persona reviews (in a rigid format), and a **consolidated editing report** with consensus issues, tradeoff points, outlier flags, and prioritised P0 / P1 / P2 edits.

## Install

**macOS / Linux:**
```bash
git clone https://github.com/lucasyhzhu-debug/triple-persona-review.git ~/.claude/skills/triple-persona-review
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/lucasyhzhu-debug/triple-persona-review.git $env:USERPROFILE\.claude\skills\triple-persona-review
```

The skill is auto-discovered by Claude Code on the next session start.

## When to use

- Pressure-testing a structurally-complete draft before shipping
- Wanting editorial feedback that isn't *averaged-good* — distinct readers with distinct biases
- Pieces with multiple plausible audiences
- After a major rewrite — to check whether the rewrite serves all readers or only one
- Following a writing skill (e.g. [`crafting-portfolio-essays`](https://github.com/lucasyhzhu-debug/crafting-portfolio-essays)) where the editing report becomes the next iteration's audit input

## Don't use for

- Mechanical copyediting
- Skeleton-level drafts (wait until prose is real)
- Code review or factual correctness checks (it's editorial pressure-test only)
- One-off "is this any good?" requests where the author isn't ready for three answers

## Workflow (5 phases)

1. **PICK** or build personas (3 by default — never exceed 5)
2. **DISPATCH** in parallel as `general-purpose` subagents in a single message
3. **CONSOLIDATE** into an editing report (consensus / tradeoff / outlier / prioritised edits)
4. **HAND OFF** to author or upstream skill
5. **CALIBRATE** persona files when feedback drifts — every 3–4 rounds

## Iron rules

- **Three is the default; never exceed five.**
- **Personas must include reward AND penalise calibration.** Generic personas → generic feedback.
- **Dispatch in parallel — always.** Single message, three Agent tool blocks.
- **The output format contract is rigid.** Free-form prose breaks consolidation.
- **Tradeoff points are the most useful signal — never average them away.**
- **Personas drift — calibrate every 3–4 rounds.**

## Files

| File | Purpose |
|------|---------|
| [`SKILL.md`](./SKILL.md) | Workflow, iron rules, output format contract, common mistakes |
| [`briefing-template.md`](./briefing-template.md) | Schema for writing a new persona; full dispatch prompt template |
| [`consolidation-template.md`](./consolidation-template.md) | Schema for the consolidated editing report |
| [`personas/`](./personas/) | Persona library — each `.md` is one calibrated reader |
| [`personas/examples/`](./personas/examples/) | Two calibrated triplets (portfolio-essays + fundraising-deck) — fork or template from |

## Example personas included

### `personas/examples/portfolio-essays/`
Executive · AI-builder follower · FMCG founder triplet for personal-essay pressure-test:
- **Diane Mathieson** — COO, ex-McKinsey partner; evaluates referral fit
- **Nikita Park** — B2B SaaS PM, evening Claude Code builder; inbound-funnel reader
- **Aarav Mehta** — Series-B FMCG founder; commercial-fit evaluator

### `personas/examples/fundraising-deck/`
Lead investor · existing board member · friendly co-investor triplet for pitch-deck pressure-test:
- **Sophia Tan** — Partner, SEA consumer VC; lead-investor lens
- **Rajesh Iyer** — Existing seed investor, board observer; round-vs-prior-promises consistency
- **Maya Wijaya** — Indonesian angel + family-office principal; SEA-specific operational reality

These six are calibrated for one specific author's contexts. Fork them or use as templates for personas calibrated to *your* readers.

## Companion skill

[**crafting-portfolio-essays**](https://github.com/lucasyhzhu-debug/crafting-portfolio-essays) — extracts an author's voice fingerprint and produces magazine-style essay specs. This skill is its Phase 5.5 editorial pressure-test; the editing report flows back into the next iteration's Phase 1 audit, closing the writing loop.

## Acknowledgements

Built collaboratively with [Claude](https://www.anthropic.com/claude) (Opus 4.7, 1M context). Inspired by Anthropic's [`superpowers`](https://github.com/anthropics/skills) skill ecosystem and especially the `dispatching-parallel-agents` and `writing-skills` meta-skills.

The persona examples are calibrated for one specific author's contexts; the *pattern* (three personas, contradictory verdicts, consolidated tradeoff surfacing) is what this skill teaches.

## License

MIT — see [LICENSE](./LICENSE).

**Author:** Lucas Zhu · [linkedin.com/in/lucaszhu](https://linkedin.com/in/lucaszhu) · [github.com/lucasyhzhu-debug](https://github.com/lucasyhzhu-debug)
