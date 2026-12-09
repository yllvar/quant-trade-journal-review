---
name: trade-journal-review
description: Review a paper/live trade journal against the backtest — compare fills, slippage and rule adherence, quantify backtest-vs-live decay, and extract one lesson per day. Use when someone has logged trades and wants an end-of-day or weekly review, or asks why live results differ from the backtest.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE
---

# Trade journal review

## When to use / when not

- Use when: journal/log data exists and needs review against the strategy spec and backtest assumptions.
- Do not use for: setting up paper trading in the first place (use `paper-trading-runbook`); fixing backtest code (use `backtest-skeptic`).

## Workflow

1. **Load the journal** (template in `assets/journal-template.csv`: date, signal, order, fill, slippage, rule-break flag, note). No journal ⇒ set one up from the template first; never reconstruct trades from memory.
2. **Compare fills to backtest assumptions.** Slippage per trade vs the modelled cost; fill timing vs next-bar assumption; missed/partial fills. Quantify the gap — it is usually the whole live-vs-backtest difference.
3. **Audit rule adherence.** Every trade checked against the spec: right signal? right size? kill-switch respected? List breaks plainly, with counts.
4. **Measure decay.** Paper/live Sharpe and drawdown vs backtest (full and hold-out); flag if paper Sharpe < half of backtest — that fails the usual graduation rule.
5. **One lesson per day.** End each review day with exactly one concrete lesson and one process change if needed. Weekly: aggregate lessons, update the runbook/spec log, never silently edit rules mid-stream (log variants).

## Rules

- Never edit history: append corrections, don't rewrite rows.
- A rule break that made money is still a break — report it as one.
- Educational only, not financial advice.

## Worked example

Review excerpt: 'Slippage avg 6.1 bps vs 10 bps assumed (ok), but 3/22 trades filled a bar late vs next-bar assumption; rule-breaks: 2 (size). Paper Sharpe 0.3 vs backtest 0.9 -> below graduation floor. Lesson: check data freshness pre-open.'

## Decision table

| Situation | Action |
|---|---|
| Request matches this skill's description | Follow the workflow above |
| Request fits a sibling skill better | Route there (see *When to use / when not*) |
| Run under `--synthetic` looks brilliant | Leakage/bug hunt before any real-data claim |
| Inputs missing (market, size, dates) | Ask one question; otherwise use stated defaults and say so |

## Failure modes

Reconstructing trades from memory; hiding rule-breaks that made money; silently editing history or rules mid-stream.

## Troubleshooting

- **Skill doesn't fire** — phrase the request like the examples in the README, or invoke `/trade-journal-review` directly; check it is installed at `~/.claude/skills/trade-journal-review/SKILL.md`.
- **Conflicting skill fires** — see *When to use / when not* above for the routing boundary.
- **Missing context** — add your market, account size, coding/maths level and time horizon; most weak answers are weak prompts.

## References

- `references/workflows.md` — pipeline step 7 (review & journal).
- `references/glossary.md` — plain-English terms, when present.
