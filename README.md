[![LLM Standings: models ranked by independent evaluations](docs/screenshot.png)](https://acrab-agentic-labs.github.io/llm-standings/)

# LLM Standings

**The leaderboard of leaderboards, built from independent evaluations.**
How close is a 100B open model to the frontier? Updated every two days.

**[Live leaderboard →](https://acrab-agentic-labs.github.io/llm-standings/)**

<!-- badges:start -->
![updated every 2 days](https://img.shields.io/badge/updated-every%202%20days-4c78a8) ![code MIT](https://img.shields.io/badge/code-MIT-555) ![data CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-555) ![models 133](https://img.shields.io/badge/models-133-d9734e) ![benchmarks 474](https://img.shields.io/badge/benchmarks-474-d9734e) ![sources 226](https://img.shields.io/badge/sources-226-d9734e)
<!-- badges:end -->

---

Every lab publishes its own benchmark table, and every leaderboard measures something slightly different. LLM Standings
collects results from independent leaderboards, papers and vendor reports, keeps a source link for every number, and
combines them into one ranking per category. It is updated every two days.

We built it to answer a practical question for on-device agents: which open model in the ~100B class should you run,
and how much do you give up compared with the closed frontier?

## What makes it different

- **Independent results first.** Rankings use third-party and community evaluations by default. Vendor self-reports are shown on every chart but count only if you switch them on.
- **One publisher, one vote.** A site that runs ten evals gets the same weight as a site that runs one, so no single publisher decides the ranking.
- **Thin evidence can't top the list.** A model's score is pulled toward the middle when it has been measured on only a few benchmark families.
- **Effort and harness are kept apart.** The same model at `low` and `max` reasoning effort, or in Claude Code versus mini-swe-agent, is recorded separately. On the same benchmark, the harness alone typically moves a score by about 5 points, and by more than 10 in some agentic-coding results.

The full method, including how saturated and stale benchmarks are handled, is in [METHODOLOGY.md](METHODOLOGY.md).

## Snapshot

Overall percentile across categories, independent results only. As of **2026-12-19**; see the [live leaderboard](https://acrab-agentic-labs.github.io/llm-standings/) for today's numbers.

| | Model | Size | Overall | Rank | Evidence |
|---|---|---|---:|---:|---|
| Closed frontier | GPT-6.3 Astra | undisclosed | 79.9 | 1 / 107 | 62 evals · 9 categories |
| Best open model | Kimi K3.1 Pro | 2.8T, 104B active | 58.1 | 21 / 107 | 65 evals · 10 categories |
| Best open, 40–150B | Mistral 5 Nano | 95.2B, 6.7B active | 55.2 | 28 / 107 | 7 evals · 2 categories |

GPT-6.3 Astra leads with 62 evals in 9 of 11 categories, ahead of Claude Fable 5.2 (78.1, 63 evals, 9 categories) and Gemini 4 Neon (77.0, 8 categories). The new Gemini Helium enters at #5 (73.9), but with only 22 evals in 4 categories, ahead of Claude Opus 5.5 (73.6, 89 evals across all 11 categories). Gemini 4 Neon and especially Gemini Helium have thin coverage, so their positions are less certain. The new open-weight Mistral 5 Nano tops the 40–150B band on just 7 evals in 2 categories.

## Using the data

Everything shown on the page is in [`data.json`](data.json). Each score row records the model, benchmark, value, reasoning effort, harness, source type, date and source URL.

```python
import json, urllib.request
data = json.load(urllib.request.urlopen("https://acrab-agentic-labs.github.io/llm-standings/data.json"))
print(len(data["models"]), "models,", len(data["scores"]), "scores")
```

The raw tables (models, benchmarks, sources, scores) are under [`data/`](data/).

## Corrections

If a number is wrong or a source is missing, please [open an issue](https://github.com/Acrab-Agentic-Labs/llm-standings/issues/new/choose). We use two templates: **Wrong score** and **Add a source or model**. Accepted corrections are logged in [`data/corrections.json`](data/corrections.json) and shown on the leaderboard's *About* tab.

## Running it yourself

[`llm_bench.py`](llm_bench.py) uses only the Python standard library and calls Claude to read and extract leaderboard pages. A full update takes 15–25 minutes. See [docs/UPDATING.md](docs/UPDATING.md) for setup, commands and configuration.

## Citation

```bibtex
@misc{llmstandings2026,
  title  = {LLM Standings: A Leaderboard of Leaderboards},
  author = {Zhang, Yiran and {Acrab Research}},
  year   = {2026},
  url    = {https://github.com/Acrab-Agentic-Labs/llm-standings}
}
```

## Contact

LLM Standings is maintained by Yiran Zhang at [Acrab AI](https://acrab.ai). For data issues, please open an issue; for anything else, write to [yiran.zhang@acrab.ai](mailto:yiran.zhang@acrab.ai).

## License

Code is released under the [MIT License](LICENSE). Curated data in [`data/`](data/) is released under [CC BY 4.0](data/LICENSE). Individual scores remain subject to the terms of their original sources, which are linked from every data point. The bundled [ECharts](https://echarts.apache.org) library is Apache-2.0 (see [NOTICE](NOTICE)).
