# LLM API Pricing (2026-07-08)

Current pay-as-you-go prices for the major LLM APIs — OpenAI, Anthropic, Google — in one table, with dates and sources. Standard tier, USD per **1 million tokens**. Batch/cache discounts noted where material.

> 🧮 **Interactive version:** [calcsays.com/business/llm-cost](https://calcsays.com/business/llm-cost) — plug in your own token volumes, compare monthly costs across models, and get a verdict on which model fits your workload. Exact math, no signup.

## OpenAI

| Model | Input $/1M | Output $/1M | Context | Notes |
|---|---|---|---|---|
| GPT-5.6 Sol | $5.00 | $30.00 | 1M |  |
| GPT-5.6 Terra | $2.50 | $15.00 | 1M |  |
| GPT-5.6 Luna | $1.00 | $6.00 | 400K |  |
| GPT-5.5 | $5.00 | $30.00 | 1M | Cached input $0.50/M; Batch/Flex halves price |
| GPT-5.4 | $2.50 | $15.00 | 1M |  |
| GPT-4.1 nano | $0.10 | $0.40 | 128K |  |

## Anthropic

| Model | Input $/1M | Output $/1M | Context | Notes |
|---|---|---|---|---|
| Claude Fable 5 | $10.00 | $50.00 | 1M |  |
| Claude Opus 4.8 | $5.00 | $25.00 | 1M |  |
| Claude Sonnet 5 | $3.00 | $15.00 | 1M | Intro pricing $2/$10 through 2026-08-31 |
| Claude Haiku 4.5 | $1.00 | $5.00 | 200K |  |

## Google

| Model | Input $/1M | Output $/1M | Context | Notes |
|---|---|---|---|---|
| Gemini 3.5 Flash | $1.50 | $9.00 | 1M |  |
| Gemini 3.1 Pro | $2.00 | $12.00 | 1M | Input rate doubles beyond 200K-token prompts |
| Gemini 3.1 Flash-Lite | $0.25 | $1.50 | 1M |  |
| Gemini 2.5 Pro | $1.25 | $10.00 | 1M | Repriced 2026-07-02 |
| Gemini 2.5 Flash | $0.30 | $2.50 | 1M | Repriced 2026-07-02 |
| Gemini 2.5 Flash-Lite | $0.10 | $0.40 | 1M |  |

## Sources

- [OpenAI pricing docs](https://developers.openai.com/api/docs/pricing)
- [Google Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [Anthropic pricing](https://platform.claude.com/docs/en/pricing)

Last verified: **2026-07-08**. Prices change often — if you spot a stale number, open an issue or PR.

## Data

[llm-pricing.json](./llm-pricing.json) — same data, machine-readable. CC0 / public domain; cite [calcsays.com](https://calcsays.com) if it helps others find the live version.
