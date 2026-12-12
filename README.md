# Free LLM API Limits 2026 — verified table

Five providers that get quoted as "free API" — what each one actually grants a free account, whether the allowance resets, and the catch that decides whether you can build on it. All rows read from vendor docs on **2026-12-09**. Nothing here is community-reported.

Full write-up + print-ready A4 PDF (3 pages) + CSV:
**https://gearsifted.com/printables/free-llm-api-limits-2026/**
CSV: https://gearsifted.com/data/free-llm-api-verified-2026.csv

## The table

| Provider | Free allowance | Reset | Card | The catch | Source |
| --- | --- | --- | --- | --- | --- |
| Groq | 10 RPM / 100 RPD / 1.2K TPM / 3.6K TPD (example: canopylabs models) | Per-minute and per-day | Yes (account) | Limits are per model; the free plan sits below Developer — one model's number is not the whole account | console.groq.com/docs/rate-limits |
| OpenRouter | 10,000 requests/day by default (free models) | 00:00 UTC, daily | Yes (account) | Free-model requests are capped separately from paid; overflow returns 429 | openrouter.ai/docs/api-reference/limits |
| Cloudflare Workers AI | 10,000 Neurons/day | Daily | Yes (account) | Past 10,000 Neurons you need Workers Paid: $0.011 per 1,000 Neurons | developers.cloudflare.com/workers-ai/platform/pricing |
| HuggingFace | No free inference credits by default | n/a | Yes | Free accounts must buy credits or upgrade to PRO — "free serverless inference" is outdated | huggingface.co/docs/api-inference/pricing |
| Mistral | Free mode: monthly in-product allowance (Vibe / Studio), no API usage | Monthly (in-product) | Yes | Free tier has no API usage at all; the allowance is inside the product | docs.mistral.ai — billing usage limits |

## What the internet gets wrong

| Provider | Circulating claim | Official figure | Why it matters |
| --- | --- | --- | --- |
| OpenRouter | 200 requests/day for free models | 10,000 requests/day by default | The real allowance is about 50× the quoted one |
| HuggingFace | "Free serverless inference" | No inference credits for free accounts | A prototype that assumes free inference stops at the first call |
| Mistral | "Has a free API tier" | Free mode has no API usage | An API key on a free account does nothing on the API |

## How to read it

- **Requests per day beats tokens per minute** for planning. A rate limit you can pause around is not the same as a daily cap you cannot refill.
- **Card required is not the same as paid.** All five want a card on the account; none charges for the free allowance itself.
- **Per-model numbers do not generalise.** Groq publishes limits per model — the canopylabs row is an example, not an account ceiling.

"Has a free tier" and "has free API calls" are different claims. Two of the five entries here (HuggingFace, Mistral) are on the list **because** their free tier excludes API usage — that is the correction, not a footnote.

Figures re-checked: 2026-12-09. Corrections via issues.

Machine-readable copy: [`data/free-llm-api-limits-2026.csv`](data/free-llm-api-limits-2026.csv) — same rows, same dates.
