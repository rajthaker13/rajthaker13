# Raj Thaker

I work on voice infrastructure and messaging at [Bland](https://www.bland.ai/). I led the migration of all calls to direct carriers, built the SIP routing and RTP services for two-way audio, and shipped our [iMessage integration](https://www.bland.ai/blog/bland-imessage-a-branded-contact-in-every-customers-phone).

I was the first hire at [Open Ledger](https://www.collective.com/blog/welcome-open-ledger), where I built the core TypeScript API and [React SDK](https://rajthaker.com/#open-ledger) for embedded accounting.

## Langbot

I built [Langbot](https://langbot.ai/) to test trading strategies against recorded Kalshi and Polymarket order books. Its simulator replays the book up to the instant an order would have arrived, then calculates fills at each price level.

[Election replay](https://rajthaker.com/langbot/) · [Python SDK](https://pypi.org/project/langbot-sdk/) · [TypeScript SDK](https://www.npmjs.com/package/@langbotai/sdk) · [MCP server](https://langbot.ai/docs/mcp/) · [Claude Code plugin](https://github.com/langbot-ai/claude-plugins)

I wrote [prediction-fees](https://github.com/langbot-ai/prediction-fees) in Python and TypeScript. The [rounding demo](https://rajthaker.com/fees/) shows 81 cases where floating-point arithmetic adds a cent to the fee.

## Experiments

- [Pip for Mac](https://rajthaker.com/pip/) is a SwiftUI prototype for silent dictation. I compared two lip readers on [100 clips from one speaker](https://rajthaker.com/pip/#timing). Both made fewer word errors with the full clip than with boundaries picked by motion detection.
- [Shakedown](https://rajthaker.com/shakedown/) runs regression tests for robot policies in MuJoCo. I tested [three camera angles](https://rajthaker.com/shakedown/#angles) on the same 50 starting states. A robot completed 132 of 150 handoffs with a 50-step plan and 97 with a 25-step plan. [Code](https://github.com/rajthaker13/shakedown)
- [Can language models predict behavior?](https://rajthaker.com/personas/) In a 600-person experiment, three cognitive scores raised Haiku 4.5’s mean task correlation from 0.07 to 0.26. Adding 16 survey scores instead brought it to 0.08. [Working paper](https://rajthaker.com/persona-behavior-gap.pdf) · [Code and results](https://github.com/rajthaker13/llm-persona-behavior)

[More work at rajthaker.com](https://rajthaker.com/)
