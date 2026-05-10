# triple-persona-review

> Three readers who don't agree, dispatched in parallel, then consolidated. A Claude Code skill for editorial pressure-testing.

I learned this editing my own essays. One reviewer gives you smoothed-good feedback that doesn't move the piece. Two readers either agree (so it's just one signal) or disagree (and now you don't know who's right). Three readers triangulate.

So this skill picks three personas whose interests don't align — say, an executive who'd evaluate you for a referral, a builder-follower in your inbound funnel, a potential client deciding whether to put you on a call — dispatches them as parallel subagents, and consolidates the result into one editing report.

The report has three tiers. **Consensus issues**, where 2/3 or 3/3 agree — those are the P0 edits, the ones you just do. **Tradeoff points**, where the readers split — those are decisions for the author, surfaced rather than averaged away. **Outlier flags**, where one reader caught something the others missed — judgment calls, often domain-specific.

The contradictions are the most useful signal. The trick is not to smooth them.

## Install

**macOS / Linux:**
```bash
git clone https://github.com/lucasyhzhu-debug/triple-persona-review.git ~/.claude/skills/triple-persona-review
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/lucasyhzhu-debug/triple-persona-review.git $env:USERPROFILE\.claude\skills\triple-persona-review
```

Auto-discovered by Claude Code on the next session start.

## When it's the right tool

A draft you've already structured but want pressure-tested before shipping. Editorial feedback that isn't just averaged-good. Pieces with multiple plausible audiences. After a major rewrite, to check whether it serves all readers or only one. As Phase 5.5 of [`crafting-portfolio-essays`](https://github.com/lucasyhzhu-debug/crafting-portfolio-essays).

Not for: copyediting, skeleton-level drafts, code review, factual-correctness checks.

## How it works

1. **Pick** or build three personas. Three is the default — never go above five. Personas live in `personas/` as standalone `.md` files; `examples/` ships with two calibrated triplets.
2. **Dispatch** in parallel. Single message, three Agent tool blocks. Sequential is broken — you pay 3× wall-clock for the same output.
3. **Consolidate** into the editing report. Distinguish consensus, tradeoff, and outlier — never smooth them into "consider revising."
4. **Hand off** to the author or upstream skill.
5. **Calibrate** persona files when feedback drifts. Every 3–4 rounds at most.

## The example triplets

`examples/portfolio-essays/` — for personal essays and longform:

- **Diane Mathieson** — COO, ex-McKinsey partner. Catches operating-economics gaps, rhetorical buttons, survivor-bias.
- **Nikita Park** — B2B SaaS PM, weekend Claude Code builder. Catches missing topology, absent takeaways, jargon-as-identity.
- **Aarav Mehta** — Series-B FMCG founder, Southeast Asia. Catches operational complexity that doesn't transfer, lone-wolf flexes, FMCG-specific failure modes.

`examples/fundraising-deck/` — for pitch decks and investor materials:

- **Sophia Tan** — Partner, SEA consumer VC. Lead-investor diligence pressure-test.
- **Rajesh Iyer** — Existing seed investor, board observer. Round-vs-prior-promises consistency.
- **Maya Wijaya** — Indonesian angel + family-office principal. SEA-specific operational reality.

These six are calibrated for one author's specific contexts. The point isn't to use them as-is — fork them, use them as templates, and build personas calibrated to *your* readers.

## Files

| File | What it does |
|------|--------------|
| [`SKILL.md`](./SKILL.md) | Workflow, iron rules, output format contract, common mistakes |
| [`briefing-template.md`](./briefing-template.md) | How to write a new persona; the dispatch prompt template |
| [`consolidation-template.md`](./consolidation-template.md) | The editing report schema |
| [`personas/`](./personas/) | The library — one calibrated reader per file |
| [`personas/examples/`](./personas/examples/) | The two triplets above |

## Companion skill

[**crafting-portfolio-essays**](https://github.com/lucasyhzhu-debug/crafting-portfolio-essays) produces the drafts this skill pressure-tests. The editing report flows back as that skill's next-iteration audit input. Closed loop.

## Acknowledgements

Built with Claude (Opus 4.7). Inspired by Anthropic's [`superpowers`](https://github.com/anthropics/skills) skill ecosystem — especially `dispatching-parallel-agents` and `writing-skills`.

The personas are calibrated for one author's specific contexts. The pattern is what the skill teaches — three readers, contradictory verdicts, consolidated tradeoff surfacing.

## License

MIT — see [LICENSE](./LICENSE).

Lucas Zhu · [linkedin.com/in/lucaszhu](https://linkedin.com/in/lucaszhu) · [github.com/lucasyhzhu-debug](https://github.com/lucasyhzhu-debug)
