# Raj Thaker

I work on voice infrastructure and messaging at [Bland](https://www.bland.ai/). I built our SIP stack and RTP media server, led the migration to direct carrier connections and shipped our [iMessage integration](https://www.bland.ai/blog/bland-imessage-a-branded-contact-in-every-customers-phone).

I was the first hire at [Open Ledger](https://www.collective.com/blog/welcome-open-ledger), where I built the core TypeScript API and [React SDK](https://rajthaker.com/#open-ledger) for embedded accounting.

## Langbot

I built [Langbot](https://langbot.ai/) to test trading strategies against recorded Kalshi and Polymarket order books. Its simulator replays the book up to the instant an order would have arrived, then calculates fills at each price level.

[Election replay](https://rajthaker.com/langbot/) · [Python SDK](https://pypi.org/project/langbot-sdk/) · [TypeScript SDK](https://www.npmjs.com/package/@langbotai/sdk) · [MCP server](https://langbot.ai/docs/mcp/) · [Claude Code plugin](https://github.com/langbot-ai/claude-plugins)

I wrote [prediction-fees](https://github.com/langbot-ai/prediction-fees) in Python and TypeScript. The [rounding demo](https://rajthaker.com/fees/) shows 81 cases where floating-point arithmetic adds a cent to the fee.

## Experiments

- [Pip for Mac](https://rajthaker.com/pip/) is a SwiftUI prototype for silent dictation. I compared two decoders on [100 silent clips](https://rajthaker.com/pip/#timing) from one speaker. For the 7B decoder, clips trimmed only at the start accounted for 48 of 49 additional word errors.
- [Shakedown](https://rajthaker.com/shakedown/) runs regression tests for robot policies in MuJoCo. With a one-degree camera pan, doubling the replanning rate cut successful cube transfers from 45 to 25 in [50 paired trials](https://rajthaker.com/shakedown/#seed-study). [Code](https://github.com/rajthaker13/shakedown)
- [Can language models predict behavior?](https://rajthaker.com/personas/) I tested six models on data from up to 1,190 adults. Predictions tracked survey answers much more closely than performance on behavioral tasks. [Working paper](https://rajthaker.com/persona-behavior-gap.pdf) · [Code and results](https://github.com/rajthaker13/llm-persona-behavior)

[More work at rajthaker.com](https://rajthaker.com/)
