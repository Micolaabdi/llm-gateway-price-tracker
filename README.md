# LLM Gateway Price Tracker

Weekly price comparison of **AtmoRouter** vs **OpenRouter** — per-model, per-million-token,
updated automatically by GitHub Actions every Monday.

> Disclosure: maintained by [AtmoRouter](https://atmorouter.dev). Data is fetched live from
> both gateways' public APIs and written by script — nothing here is hand-typed.
> The comparison methodology is open: blended price = (3 × input + 1 × output) / 4,
> the ratio most chat/agent workloads approximate.

## Why

Picking a gateway by price means tabbing between pricing pages. This repo does it
programmatically: one JSON snapshot, one README table, refreshed weekly, full history in
git.

## Latest snapshot

_Auto-updated 2026-11-30T12:39:29Z — 242 models, 164 matched on OpenRouter._

**60% average saving vs OpenRouter** across 164 matched models (138 of them cheaper).

## Cheapest 25 models (blended $/M tokens, 3:1 in:out)

| Model | In $/M | Out $/M | Blended | vs OpenRouter | Context |
|---|---|---|---|---|---|
| `mimotp/mimo-v2.6-flash` | $0.0003 | $0.0007 | $0.0004 | −100% | 1000k |
| `zai/glm-5.3-flash` | $0.0004 | $0.0013 | $0.0006 | −99% | 1000k |
| `mm/MiniMax-M3.1-Flash` | $0.0004 | $0.0015 | $0.0007 | — | 1000k |
| `mm/MiniMax-M3.1-Flash-Preview` | $0.0004 | $0.0015 | $0.0007 | — | 1000k |
| `az/FW-GLM-5.3-Flash` | $0.0005 | $0.0016 | $0.0007 | — | 1000k |
| `zai/glm-4.6v` | $0.0008 | $0.0022 | $0.0011 | −100% | 200k |
| `az/DeepSeek-V4.1-Flash` | $0.0008 | $0.0030 | $0.0013 | — | 1000k |
| `mm/MiniMax-M2.5` | $0.0008 | $0.0030 | $0.0013 | — | 204k |
| `mm/MiniMax-M2.7` | $0.0008 | $0.0030 | $0.0013 | — | 204k |
| `mm/MiniMax-M3` | $0.0008 | $0.0030 | $0.0013 | — | 1000k |
| `mimotp/mimo-v2.6-pro` | $0.0011 | $0.0022 | $0.0014 | −100% | 1000k |
| `cx/gpt-6-luna` | $0.0013 | $0.0063 | $0.0025 | −99% | 400k |
| `mm/MiniMax-M2.5-highspeed` | $0.0015 | $0.0060 | $0.0026 | — | 204k |
| `mm/MiniMax-M2.7-highspeed` | $0.0015 | $0.0060 | $0.0026 | — | 204k |
| `mmcn/MiniMax-M2.5-highspeed` | $0.0015 | $0.0060 | $0.0026 | — | 204k |
| `az/gpt-5.4-mini` | $0.0019 | $0.011 | $0.0042 | −100% | 400k |
| `oai/gpt-6-luna` | $0.0025 | $0.013 | $0.0050 | −98% | 1050k |
| `mv/zai-glm-5-3-flash` | $0.0034 | $0.011 | $0.0053 | — | 1000k |
| `zai/glm-5.3` | $0.0035 | $0.011 | $0.0054 | −99% | 1000k |
| `zai/glm-5.4` | $0.0035 | $0.011 | $0.0054 | — | 1000k |
| `cb/deepseek-v4.1-flash-sg` | $0.0034 | $0.013 | $0.0059 | — | 1000k |
| `orca/deepseek/deepseek-v4.1-flash-1017` | $0.0037 | $0.015 | $0.0066 | −98% | 1048k |
| `ag/gemini-4-hydrogen` | $0.0037 | $0.019 | $0.0075 | −100% | 1048k |
| `mv/mistral-medium-3-5` | $0.0037 | $0.019 | $0.0075 | −100% | 262k |
| `cb/glm-5.3-flash` | $0.0053 | $0.018 | $0.0083 | −82% | 1000k |

_Full data for all 242 models: [`data/data.json`](data/data.json)._

## How it works

- `scripts/fetch_prices.py` — pulls both public APIs (no auth needed), normalizes to $/M
  tokens, matches AtmoRouter model ids to OpenRouter by suffix, writes `data/data.json`
- GitHub Actions (`.github/workflows/update.yml`) runs it weekly, commits if changed
- Every commit = a historical price point; `git log data/data.json` is the price history

## Use the snapshot yourself

```bash
curl -s https://raw.githubusercontent.com/Micolaabdi/llm-gateway-price-tracker/main/data/data.json | jq '.models[0]'
```

Or fetch the live sources directly:

- AtmoRouter: `https://atmorouter.dev/api/dashboard/catalog` (public, no auth)
- OpenRouter: `https://openrouter.ai/api/v1/models` (public, no auth)

## Contributing

Found a mismatch or want another gateway added to the comparison? Open an issue or PR —
the fetcher is one Python file with no dependencies.

## License

MIT
