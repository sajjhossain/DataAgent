# DataAgent

**A browser-based analytical workbench with retrieval-assisted AI planning and numerical checks.**

DataAgent is an AI-assisted portfolio prototype for analyzing CSV datasets without a Python server, API key, or local software installation.

## Try it

Open the [live application](https://sajjhossain.github.io/DataAgent/). Select a sample question and click **Run analysis**. Upload your own CSV (up to 5 MB) and optionally paste a data dictionary. Use exact column names in instant mode.

## Version 6

A sage-green analytics workspace with live dataset metrics, a six-row data preview, responsive layout, and separate results, supporting context and execution trace panels.

## Features

- Instant rule-based planning: descriptive statistics, group means, Pearson correlation and missing-cell counts.
- Optional WebLLM planner: retrieves relevant context, selects an allowlisted tool via JSON, and validates tool names, column types and explicit rule-recognized requests; up to three attempts, then a labeled rule-based fallback when supported.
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
 V --> G
 G --> H[Numerical checks]
 H --> I[Results, context and execution trace]
 F --> V[Plan validation]
 V -. Invalid: bounded retry .-> F
 V -. Exhausted: labeled fallback .-> E
```

## Deployment

Upload the contents of this folder to the root of a public GitHub repository. In Settings > Pages select Deploy from a branch, main, / (root), then Save. No build step is required.

## Evaluation status

Twenty-eight Node.js unit tests pass (including simulated malformed JSON, invented columns, retries and fallback), covering CSV parsing, summary, grouped means, correlation, missing cells, retrieval invalid inputs, numeric grouping column order and large-offset correlation. Run `npm test` with Node.js if desired (not required to use the website). V2 live sample group comparison and correlation were confirmed via screenshots. V3 model initialization was confirmed by the user; live planning returned malformed JSON and an invented column. V4 recovery has passed simulated tests, but live model planning remains unverified. No accuracy or latency benchmark is claimed.

## Limitations

Instant mode is not an LLM. The optional AI mode uses Qwen2.5-1.5B-Instruct through WebLLM; it needs WebGPU, shader-f16 support, memory and a first-use model download. The tiny model may select incorrect tools, and numerical checks do not prove that the selected analysis answers the question. Retrieval is lexical, not semantic. The synthetic sample is illustrative, not a real transportation study. Ten analytical tools are implemented. New tools are not independently numerically verified except for a distribution bin-count consistency check. Charts show bar magnitudes with signed numeric labels. Third-party CDN/model availability and GitHub Pages uptime are not guaranteed. The application does not intentionally transmit dataset values to a server; third-party model assets are fetched in AI mode. Do not upload sensitive data without independently reviewing the code and dependencies.

## References

- [WebLLM](https://github.com/mlc-ai/web-llm)
- [Model catalog](https://webllm.mlc.ai/models/)
- [GitHub Pages documentation](https://docs.github.com/en/pages)

## Development disclosure

Initial implementation and documentation generated with AI assistance. Demo recording, deployed link, and live model evaluation should be added after validation.

## Additional V3 tools

Load the numeric or fictional customer-feedback sample. Exact-column examples: `Text profile comment`, `Word frequency comment`, `Search comment for helpful service`, `Regression of rentals on temperature`, `Distribution rentals`, `Outliers rentals`. Text search ranks records by distinct query-token overlap; it does not use embeddings or generate summaries. Text frequency excludes a small English stopword list. Regression is descriptive simple OLS; outliers use 1.5 IQR fences. New results explicitly distinguish unverified outputs from checked outputs. CSV remains the only upload format.

## V4 planner notes
The model is prompted to return JSON; this is not grammar-constrained decoding. Explicit requests recognized by the rule planner are cross-checked against model plans. This conservative guard can reject legitimate alternative interpretations. Up to three model attempts receive error feedback; if exhausted, only a supported rule-based plan is executed, with the actual mode recorded in the status, trace and JSON export. Unsupported requests can still fail. Model-based accuracy is not established by simulated tests.

### V5 planner update
Uses WebLLM JSON-schema constrained generation with enumerated tool and column identifiers, simplified prompts and bounded raw-response diagnostics. Schema constraints do not guarantee correct intent. Actual browser inference remains to be validated. 30 automated tests include simulated responses, not live LLM inference.

### V6 planner update
The deployed V5 model repeatedly selected `summary` for a word-frequency request. V6 changes the model to Qwen2.5 1.5B (larger initial download and GPU memory requirement) and separates constrained tool selection from typed argument generation. Both stages are model-generated, validated and logged; rule-based fallback remains explicitly labeled. The exact V5 failure is included in a simulated regression test. Live inference remains unverified for V6, and simulated tests do not establish model accuracy.
