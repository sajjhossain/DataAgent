<div align="center">

# DataAgent

**A serverless analytical workspace with retrieval-augmented AI planning, self-correction, and numerical verification.**

[![Live application](https://img.shields.io/badge/Live%20application-Open%20workspace-495C50?style=for-the-badge)](https://sajjhossain.github.io/DataAgent/)
[![Release](https://img.shields.io/badge/Release-v6-789385?style=for-the-badge)](https://github.com/sajjhossain/DataAgent)

![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-F7DF1E?logo=javascript&logoColor=black) ![WebGPU](https://img.shields.io/badge/Inference-WebGPU-495C50) ![Tests](https://img.shields.io/badge/Unit%20tests-34%20passed-347C65) ![Hosting](https://img.shields.io/badge/Hosting-GitHub%20Pages-24292f?logo=github)

[Launch DataAgent](https://sajjhossain.github.io/DataAgent/) · [Architecture](#system-architecture) · [Evaluation](#evaluation) · [Usage](#getting-started)

</div>

## Overview

DataAgent is a browser-based portfolio project for exploring numerical and textual datasets through natural-language analytical requests. Instead of asking a language model to invent statistical results, it separates analytical planning from computation: a local-in-browser language model selects a tool and its arguments, while deterministic JavaScript functions perform the actual analysis.

Dataset documentation can be retrieved to provide context during planning. Plans are checked against the dataset schema and supported operations before execution. Invalid plans trigger bounded retries, and a supported rule-based alternative is explicitly labeled when AI planning fails.

The application is hosted on GitHub Pages and requires no installed software, account, or paid inference API. Optional AI inference requires compatible browser hardware and a model download.

## Key features

| Capability | Implementation |
| --- | --- |
| Numerical and text analytics | Ten predefined analytical tools |
| Browser-local inference | Qwen2.5-1.5B-Instruct, quantized, through WebLLM |
| Retrieval-augmented planning | Lexical retrieval of relevant dataset documentation |
| Two-stage planning | Model-generated tool selection followed by typed arguments |
| Structured generation | JSON-schema-constrained outputs |
| Self-correction | Validation feedback and up to three AI attempts |
| Transparent fallback | Rule-based execution explicitly identified in results |
| Numerical checks | Independent checks for selected tools; distribution count consistency check |
| Auditability | Tool responses, validation errors, retries and execution mode |
| Interactive workspace | CSV preview, completeness metrics, result tables and bar charts |
| Export | Downloadable JSON results, context and execution trace |

## Getting started

Open **[the live workspace](https://sajjhossain.github.io/DataAgent/)**.

1. Select **Load numeric sample**, **Load text sample**, or upload a CSV.
2. Optionally paste a data dictionary or methodology notes into **Dataset context**.
3. Choose an execution mode:
   - **Instant analysis:** rule-based planning; no model download.
   - **AI planner:** select **Initialize AI model**, then wait for the model-ready status. Requires WebGPU and sufficient memory.
4. Enter a question or choose a suggested analytical operation.
5. Select **Run analysis** and inspect the results, supporting context and execution trace.
6. Use **Export result JSON** to save the output.

### Supported analytical tools

| Tool | Example question | Sample |
| --- | --- | --- |
| Descriptive statistics | Summarize rentals | Numeric |
| Group comparison | Average rentals by weather | Numeric |
| Pearson correlation | Correlation between temperature and rentals | Numeric |
| Missing values | Check missing values | Either |
| Simple linear regression | Regression of rentals on temperature | Numeric |
| Distribution | Distribution rentals | Numeric |
| IQR outliers | Outliers rentals | Numeric |
| Text profiling | Text profile comment | Text |
| Word frequency | Word frequency comment | Text |
| Text record retrieval | Search comment for helpful | Text |

Instant mode works best with explicit column names and the supported question patterns. AI mode can interpret more flexible wording, but it is still limited to the available tools.

### Dataset format

- Comma-separated CSV, up to 5 MB (5,000,000 bytes).
- First row contains unique, nonempty column names; subsequent rows have consistent field counts.
- Numeric and text columns are supported, with empty cells treated as missing.
- A column is numeric when all nonempty values are parseable as numbers and at least one numeric value exists.
- Excel, JSON input, raw documents and advanced NLP tasks are not currently supported.

Example:

```csv
temperature,weather,rentals
18,Clear,120
22,Clear,160
20,Cloudy,100
16,Rain,50
```

The included bike-demand and customer-feedback datasets are synthetic demonstration data, not empirical research datasets.

## System architecture

```mermaid
flowchart TD
    A[CSV dataset and analytical question] --> B[Dataset schema inspection]
    D[Optional dataset documentation] --> C[Lexical context retrieval]
    B --> C
    C --> M{Execution mode}
    M -->|Instant| R[Rule-based planner]
    M -->|AI| T[Qwen: select analytical tool]
    T --> P[Qwen: select typed arguments]
    P --> V[Validate schema and supported intent]
    V -->|Valid| E[Deterministic analytical engine]
    V -->|Invalid: retries remain| T
    V -->|Attempts exhausted| R
    R --> E
    E --> K[Available numerical or consistency checks]
    K -->|Failed in AI mode: retries remain| T
    K --> O[Results, supporting context and audit trail]
    O --> J[JSON export]
```

### Planning and execution

The planner retrieves up to three documentation passages by lexical overlap. In AI mode, Qwen selects an available tool using constrained JSON generation, then generates the arguments required by that tool (the missing-value tool needs no arguments). The validator checks column existence, inferred data types and supported parameters. When the rule planner recognizes an explicit analytical request, its plan is also used as a conservative intent guard.

An incorrect plan is rejected and its validation error is supplied to the next model attempt. After three unsuccessful attempts, a supported rule-based plan may be executed instead. Unsupported requests can still fail. The execution trace and export identify which mode actually produced the result.

For example, the live word-frequency test initially selected `text_search`. The validator rejected it, and the second model attempt produced:

```json
{"tool":"word_frequency","column":"comment"}
```

This is an observed example of plan correction, not a guarantee that the model will recover from every error.

## Evaluation

### Automated tests

The V6 source passes **34 of 34 automated Node.js tests**, covering analytical operations, CSV handling, invalid plans, simulated model responses, retries and fallback. These are software tests, not 34 live LLM inference trials.

For developers with Node.js installed:

```bash
npm test
```

No Node.js installation is necessary to use the hosted application.

### Preliminary live AI-planner evaluation

Ten questions (one per analytical tool) were run in the deployed V6 application with Qwen2.5-1.5B-Instruct on the two built-in synthetic datasets. The following results were recorded from the live execution traces.

| Task | Planning outcome | Result check |
| --- | --- | --- |
| Word frequency | AI success after retry | Not implemented |
| Pearson correlation | AI success, first attempt | Independent check passed |
| Linear regression | AI success, first attempt | Not implemented |
| Group comparison | AI success, first attempt | Independent check passed |
| Descriptive statistics | Rule-based fallback | Independent check passed |
| Missing-value analysis | AI success, first attempt | Independent check passed |
| Distribution | AI success, first attempt | Bin-count consistency passed |
| Outlier detection | AI success, first attempt | Not implemented |
| Text profiling | AI success, first attempt | Not implemented |
| Text record retrieval | AI success, first attempt | Not implemented |

| Metric | Observed result |
| --- | ---: |
| First-attempt AI planning success | 8/10 (80%) |
| AI planning success including retries | 9/10 (90%) |
| Rule-based fallback usage | 1/10 (10%) |
| Valid plan and execution including fallback | 10/10 (100%) |

These results measure planning outcomes on a small, manually selected test set. They are not a general-purpose accuracy benchmark, an independent assessment of every numerical result, or evidence of superiority over other systems. No latency or comparative RAG benchmark was conducted.

## Technology stack

| Layer | Technology |
| --- | --- |
| Interface | HTML5, CSS3, native JavaScript |
| Analytical engine | Deterministic JavaScript functions |
| AI inference | WebLLM 0.2.79, WebGPU |
| Model | Qwen2.5-1.5B-Instruct (q4f16_1) |
| Retrieval | Lexical token overlap |
| Testing | Node.js built-in test runner |
| Hosting | GitHub Pages |

## Repository structure

```text
DataAgent/
├── index.html     # Workspace interface
├── style.css      # Dashboard design
├── app.js         # Browser events, model integration and rendering
├── engine.js      # CSV, retrieval and analytical tools
├── planner.js     # Planning, validation, retries and fallback
├── tests.mjs      # Automated tests
├── package.json   # Test command configuration
└── README.md      # Project documentation
```

## Deployment

This is a static website with no application server or build step. Publish the repository root from the `main` branch using **Settings → Pages → Deploy from a branch**. The deployed application is available at [sajjhossain.github.io/DataAgent/](https://sajjhossain.github.io/DataAgent/).

## Privacy and limitations

- Dataset processing and model inference occur in the browser; application code does not intentionally upload dataset contents. AI mode fetches third-party libraries and model assets. This is not a formal security or privacy certification; review the dependencies before using sensitive data.
- Full AI mode depends on WebGPU, compatible hardware, memory and initial model download. Instant mode remains available without the model.
- Retrieval uses lexical matching rather than semantic embeddings; relevant passages may be missed or absent.
- The language model may misinterpret questions or choose incorrect tools. Retries and fallback reduce some failures but do not eliminate them.
- Independent checks cover selected operations only. Other outputs are explicitly marked as not independently verified; a valid plan is not proof of numerical or scientific correctness.
- Regression is simple descriptive OLS; statistical association does not imply causation. Advanced modeling, sentiment analysis and document summarization are outside the V6 scope.
- Free hosting and third-party model availability are not guaranteed indefinitely.

## References

- [WebLLM — browser-based LLM inference](https://github.com/mlc-ai/web-llm)
- [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)
- [GitHub Pages documentation](https://docs.github.com/en/pages)

## Development disclosure

DataAgent is an AI-assisted portfolio project. The implementation and documentation were generated with AI assistance; the repository owner deployed the application, selected the visual direction and conducted the documented live browser tests. V6 is a functional prototype, not a peer-reviewed research contribution or production-certified analytical platform.
