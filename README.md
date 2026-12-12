# Claude Forex Intraday Trader

A Claude skill for analyzing liquid Forex pairs with an intraday, risk-first approach.

## Install in Claude Code

Clone or download this repository, then copy the skill folder into Claude Code's personal skills directory:

```bash
git clone https://github.com/shoaibmanuk-lang/claude-forex-trader.git
mkdir -p ~/.claude/skills
cp -r claude-forex-trader/.claude/skills/forex-intraday-risk ~/.claude/skills/
```

Restart Claude Code and invoke it with `/forex-intraday-risk` or ask Claude to use the Forex intraday risk skill.

## Install in a Claude Project

1. Download `SKILL.md` from `.claude/skills/forex-intraday-risk/`.
2. Open the Claude Project and add `SKILL.md` as a project knowledge file.
3. Start a conversation and mention that Claude should follow the intraday risk rules from the project file.

## Usage

Provide market data or chart observations, such as:

- Pair and timeframe
- Current price and recent candle highs/lows
- 1-hour and 4-hour trend context
- Economic events scheduled nearby
- Account currency and usable risk tolerance

Claude should respond with setup quality, invalidation, entry, stop, target planning, and position size guidance. It does not place orders or connect to a broker.

## Risk warning

This project is educational and is not financial advice. Forex trading can result in losing all capital. Always test on a demo account and verify calculations independently.
