# DataAgent

**A browser-based analytical workbench with retrieval-assisted AI planning and numerical checks.**

DataAgent is an AI-assisted portfolio prototype for analyzing CSV datasets without a Python server, API key, or local software installation.

## Try it

Open the [live application](https://sajjhossain.github.io/DataAgent/). Select a sample question and click **Run analysis**. Upload your own CSV (up to 5 MB) and optionally paste a data dictionary. Use exact column names in instant mode.

## Version 3

A sage-green analytics workspace with live dataset metrics, a six-row data preview, responsive layout, and separate results, supporting context and execution trace panels.

## Features

- Instant rule-based planning: descriptive statistics, group means, Pearson correlation and missing-cell counts.
- Optional WebLLM planner: retrieves relevant context, selects an allowlisted tool via JSON, and retries once on failure.
- Numerical consistency checks, execution traces, group charts and JSON export.
- Browser-local dataset processing; no application backend.

## Architecture

```mermaid
flowchart TD
 A[CSV and question] --> B[Schema inspection]
 B --> C[Lexical document retrieval]
 C --> D{Mode}
 D --> E[Rule planner]
 D --> F[Optional WebLLM planner]
 E --> G[Allowlisted analytical tools]
 F --> G
 G --> H[Numerical checks]
 H --> I[Results, context and execution trace]
 H -. AI retry on failure .-> F
```

## Deployment

Upload the contents of this folder to the root of a public GitHub repository. In Settings > Pages select Deploy from a branch, main, / (root), then Save. No build step is required.

## Evaluation status

Eighteen Node.js unit tests pass, covering CSV parsing, summary, grouped means, correlation, missing cells, retrieval invalid inputs, numeric grouping column order and large-offset correlation. Run `npm test` with Node.js if desired (not required to use the website). V2 live sample group comparison and correlation were confirmed via screenshots. V3 browser interaction and actual WebLLM inference remain unverified. No accuracy or latency benchmark is claimed.

## Limitations

Instant mode is not an LLM. The optional AI mode uses SmolLM2-360M-Instruct through WebLLM; it needs WebGPU, shader-f16 support, memory and a first-use model download. The tiny model may select incorrect tools, and numerical checks do not prove that the selected analysis answers the question. Retrieval is lexical, not semantic. The synthetic sample is illustrative, not a real transportation study. Ten analytical tools are implemented. New tools are not independently numerically verified except for a distribution bin-count consistency check. Charts show bar magnitudes with signed numeric labels. Third-party CDN/model availability and GitHub Pages uptime are not guaranteed. The application does not intentionally transmit dataset values to a server; third-party model assets are fetched in AI mode. Do not upload sensitive data without independently reviewing the code and dependencies.

## References

- [WebLLM](https://github.com/mlc-ai/web-llm)
- [Model catalog](https://webllm.mlc.ai/models/)
- [GitHub Pages documentation](https://docs.github.com/en/pages)

## Development disclosure

Initial implementation and documentation generated with AI assistance. Demo recording, deployed link, and live model evaluation should be added after validation.

## Additional V3 tools

Load the numeric or fictional customer-feedback sample. Exact-column examples: `Text profile comment`, `Word frequency comment`, `Search comment for helpful service`, `Regression of rentals on temperature`, `Distribution rentals`, `Outliers rentals`. Text search ranks records by distinct query-token overlap; it does not use embeddings or generate summaries. Text frequency excludes a small English stopword list. Regression is descriptive simple OLS; outliers use 1.5 IQR fences. New results explicitly distinguish unverified outputs from checked outputs. CSV remains the only upload format.
