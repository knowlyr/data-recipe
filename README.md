<div align="right">

**English** | [中文](README.zh-CN.md)

</div>

<div align="center">

<img src="assets/icon.png" width="128" alt="data-recipe icon">
<br/>

<h1>DataRecipe</h1>

<h3>Automated Dataset Reverse Engineering and Reproduction Cost Estimation</h3>

<p><em>Extract schemas, annotation rubrics, cost models, and 23+ production documents from HuggingFace datasets or specification files.</em></p>

[![CI](https://github.com/knowlyr/data-recipe/actions/workflows/ci.yml/badge.svg)](https://github.com/knowlyr/data-recipe/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/knowlyr-datarecipe?color=blue)](https://pypi.org/project/knowlyr-datarecipe/)
[![Downloads](https://img.shields.io/pypi/dm/knowlyr-datarecipe?color=green)](https://pypi.org/project/knowlyr-datarecipe/)
[![Python 3.10–3.13](https://img.shields.io/badge/python-3.10%E2%80%933.13-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
<br/>
[![MCP Tools](https://img.shields.io/badge/MCP_Tools-12-purple.svg)](#mcp-server)
[![Output](https://img.shields.io/badge/Output-23+_documents-orange.svg)](#output-structure)

[Project Page](https://knowlyr.com/en/opensource/data-recipe.html) · [Installation](#installation) · [Quick Start](#quick-start) · [Output Structure](#output-structure) · [MCP Server](#mcp-server) · [Architecture](#architecture) · [Formal Framework](#formal-framework) · [Ecosystem](#ecosystem) · [References](#references)

</div>

---

**DataRecipe** (`knowlyr-datarecipe`) reverse-engineers AI datasets and requirement documents (PDF, Word, images, text) into actionable reproduction blueprints. A 6-stage analysis pipeline infers schemas, extracts rubrics and prompt templates, models phased human/machine costs, and generates 23+ human-readable and agent-ready files.

## Installation

```bash
pip install knowlyr-datarecipe
```

<details>
<summary>Optional dependencies</summary>

```bash
pip install knowlyr-datarecipe[llm]      # LLM enhancement (Anthropic / OpenAI)
pip install knowlyr-datarecipe[pdf]      # PDF parsing
pip install knowlyr-datarecipe[mcp]      # MCP server
pip install knowlyr-datarecipe[all]      # All extras
```

</details>

## Quick Start

### CLI

```bash
# Analyze a HuggingFace dataset locally (no API key required)
knowlyr-datarecipe deep-analyze tencent/CL-bench

# Enable single-call LLM enhancement for richer domain insights
knowlyr-datarecipe deep-analyze tencent/CL-bench --use-llm

# Analyze a requirement document (PDF / Word / image / text)
knowlyr-datarecipe analyze-spec requirements.pdf

# Interactive mode (use your AI IDE's host LLM, no separate API key)
knowlyr-datarecipe analyze-spec requirements.pdf --interactive
```

<details>
<summary>Python SDK</summary>

```python
from datarecipe import DeepAnalyzer

analyzer = DeepAnalyzer()
result = analyzer.analyze("tencent/CL-bench")
result.save("./projects/CL-bench/")
```

</details>

---

## Output Structure

Generates 23+ structured documents tailored to 6 stakeholder roles (executives, PMs, annotators, engineers, finance, AI agents):

| Role | Directory | Deliverables |
|:---|:---|:---|
| Executives | `01_决策参考/` | Value score, ROI analysis, competitive positioning |
| Project Managers | `02_项目管理/` | Milestones, acceptance criteria, risk register |
| Annotation Team | `03_标注规范/` | Annotation spec, training guide, QA checklist |
| Engineering Team | `04_复刻指南/` | Production SOP, data schema, reproduction strategy |
| Finance | `05_成本分析/` | Phased cost breakdown, human-machine split |
| AI Agents | `08_AI_Agent/` | Structured context JSON, workflow state, executable pipeline YAML |

<details>
<summary>Full output directory tree (23+ files)</summary>

```text
projects/{dataset_name}/
├── README.md                        # Navigation hub
├── recipe_summary.json              # Core summary (Radar compatible)
├── 01_决策参考/EXECUTIVE_SUMMARY.md
├── 02_项目管理/MILESTONE_PLAN.md · INDUSTRY_BENCHMARK.md
├── 03_标注规范/ANNOTATION_SPEC.md · TRAINING_GUIDE.md · QA_CHECKLIST.md
├── 04_复刻指南/REPRODUCTION_GUIDE.md · PRODUCTION_SOP.md · ANALYSIS_REPORT.md · DATA_SCHEMA.json
├── 05_成本分析/COST_BREAKDOWN.md
├── 06_原始数据/enhanced_context.json · *.json
├── 07_模板/data_template.json
├── 08_AI_Agent/agent_context.json · workflow_state.json · reasoning_traces.json · pipeline.yaml
├── 09_样例数据/samples.json · SAMPLE_GUIDE.md
├── 10_生产部署/recipe.yaml · annotation_guide.md · quality_rules.yaml · acceptance_criteria.yaml
└── 11_综合报告/weekly_report_*.md
```

</details>

---

## Key Innovations

### 1. LLM Enhancement Layer

Inserts a single LLM call between analysis and document generation to produce `EnhancedContext` (14 structured fields) consumed by every document generator:

| Document | Without LLM | With LLM Enhancement |
|:---|:---|:---|
| `EXECUTIVE_SUMMARY` | Generic template placeholders | Concrete ROI numbers and positioning |
| `ANNOTATION_SPEC` | Generic spec outline | Domain-specific rules and common pitfalls |
| `REPRODUCTION_GUIDE` | Skeleton structure | End-to-end strategy and risk matrix |

Three execution modes: `auto` (detect environment), `interactive` (host LLM in IDE), and `api` (Anthropic / OpenAI).

### 2. Six-Stage Automated Analysis &amp; Multi-Source Input

Ingests both HuggingFace datasets and requirement documents (PDF / Word / images / text) through the same pipeline, outputting paired Markdown (human-readable) and JSON/YAML (machine-parseable) artifacts. When specs contain difficulty targets, DataRecipe extracts validation configs into `DIFFICULTY_VALIDATION.md`.

### 3. Token-Level Cost Analysis &amp; Radar Integration

Combines token statistics, phased cost modeling, human-machine allocation ratios, and industry benchmarks. Integrates with AI Dataset Radar for batch analysis:

```bash
knowlyr-datarecipe batch-from-radar radar_report.json
knowlyr-datarecipe integrate-report
```

### 4. Agent-Ready Output

`08_AI_Agent/` bundles `agent_context.json`, `workflow_state.json`, `reasoning_traces.json`, and `pipeline.yaml` so downstream agents can execute annotation, synthesis, and validation directly.

---

## MCP Server

```json
{
  "mcpServers": {
    "knowlyr-datarecipe": {
      "command": "uv",
      "args": ["--directory", "/path/to/data-recipe", "run", "knowlyr-datarecipe-mcp"]
    }
  }
}
```

| Tool | Description |
|:---|:---|
| `analyze_huggingface_dataset` | Deep-analyze a HuggingFace dataset |
| `enhance_analysis_reports` | Apply LLM enhancement to analysis outputs |
| `parse_spec_document` | Parse a requirement specification document |
| `generate_spec_output` | Generate 23+ project documents |
| `extract_rubrics` | Extract scoring rubrics |
| `extract_prompts` | Extract prompt templates |
| `compare_datasets` | Compare multiple datasets |
| `profile_dataset` | Annotator profile and cost estimate |
| `get_agent_context` | Fetch structured AI agent context |
| `recipe_template` | Generate annotation template |
| `recipe_diff` | Diff two analysis outputs |
| `get_extraction_prompt` | Get LLM extraction prompt template |

---

## CLI Reference

<details>
<summary>Full CLI command list</summary>

| Command | Description |
|:---|:---|
| `knowlyr-datarecipe deep-analyze <dataset>` | Deep-analyze a HuggingFace dataset |
| `knowlyr-datarecipe deep-analyze ... --use-llm` | Enable LLM enhancement |
| `knowlyr-datarecipe deep-analyze ... --enhance-mode api` | Specify enhancement mode |
| `knowlyr-datarecipe analyze-spec <file>` | Analyze a specification document |
| `knowlyr-datarecipe analyze-spec ... --interactive` | Interactive mode |
| `knowlyr-datarecipe analyze <dataset>` | Quick analysis |
| `knowlyr-datarecipe profile <dataset>` | Annotator profile + cost breakdown |
| `knowlyr-datarecipe extract-rubrics <dataset>` | Extract scoring rubrics |
| `knowlyr-datarecipe deploy <dataset>` | Generate deployment configs |
| `knowlyr-datarecipe integrate-report` | Combined Radar + Recipe report |
| `knowlyr-datarecipe batch-from-radar <report>` | Batch-analyze datasets from a Radar report |

</details>

---

## Architecture

```mermaid
graph LR
    I["Input<br/>HF Dataset / PDF / Word"] --> P["Parser<br/>Document Extraction"]
    P --> A1["Schema<br/>Inference"]
    A1 --> A2["Rubric<br/>Extraction"]
    A2 --> A3["Prompt<br/>Extraction"]
    A3 --> A4["Cost<br/>Modeling"]
    A4 --> A5["Human-Machine<br/>Split"]
    A5 --> A6["Benchmark<br/>Comparison"]
    A6 --> E["LLM Enhancer<br/>EnhancedContext"]
    E --> G["Generators<br/>23+ Documents"]

    style A1 fill:#0969da,color:#fff,stroke:#0969da
    style E fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style G fill:#2da44e,color:#fff,stroke:#2da44e
    style I fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style P fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style A2 fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style A3 fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style A4 fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style A5 fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style A6 fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

### Six-Stage Analysis Pipeline

| Stage | Module | Output |
|:---|:---|:---|
| 1. Schema Inference | `deep_analyzer.py` | Field structure, types, constraints, distributions |
| 2. Rubric Extraction | `rubrics_analyzer.py` | Scoring rubrics and annotation dimensions |
| 3. Prompt Extraction | `prompt_extractor.py` | Prompt templates and variable slots |
| 4. Cost Modeling | `phased_model.py` · `token_analyzer.py` | Phased cost breakdown and token statistics |
| 5. Human-Machine Split | `human_machine_split.py` | Human vs. model workload ratio |
| 6. Benchmark Comparison | `industry_benchmark.py` | Industry reference comparison |

---

## Problem Statement

Reproducing an AI dataset requires answering three questions: **what the data looks like** (Schema), **what it costs** (Cost), and **how to build it** (Methodology).

| Core Problem | Formalization | Limitation of Manual Workflows | DataRecipe Approach |
|:---|:---|:---|:---|
| **Manual Reverse Engineering** | Inferring construction specs requires reading papers, inspecting samples, and authoring guidelines by hand | Slow, subjective, non-reusable across datasets | 6-stage automated pipeline from schema inference to industry benchmarks |
| **Cost Opacity** | Reproduction cost depends on annotation scheme, staffing, and QA ($\sum_i f(t_i, c_i, q_i)$) | Relies on rough guesses without structured models | Token-level analysis + phased cost breakdown + human-machine split |
| **Documentation Fragmentation** | Executives, PMs, annotators, and engineers need different views | Hand-written docs drift in format and numbers | 23+ synchronized documents in Markdown and JSON/YAML |

> DataRecipe is not a dataset viewer — it is a reverse-engineering tool that turns samples or specs into a complete reproduction plan.

---

## Formal Framework

### Dataset Schema Inference

Schema inference produces a 4-tuple $\mathcal{S} = \langle F, T, C, D \rangle$:

| Symbol | Definition | Description |
|:---|:---|:---|
| $F = \{f_1, \ldots, f_n\}$ | Field set | Inferred from samples |
| $T: F \to \{\text{text}, \text{int}, \text{float}, \text{list}, \text{enum}\}$ | Type map | Statistically inferred |
| $C: F \to \text{Constraints}$ | Constraint map | range / enum / length |
| $D: F \to \text{Distribution}$ | Distribution summary | length / frequency / cardinality |

### Cost Model

$$\text{Cost}(D) = \sum_{p \in \text{phases}} \left( c_h(p) \cdot |F_h(p)| + c_m(p) \cdot |F_m(p)| \right)$$

where $c_h, c_m$ are human and machine unit costs, $|F_h|, |F_m|$ are human and machine workloads, and the human-machine ratio $\rho = \frac{|F_h|}{|F_h| + |F_m|}$ is determined by field complexity.

### Complexity Scoring

$$\text{Difficulty}(D) = w_d \cdot d_{\text{domain}} + w_s \cdot d_{\text{schema}} + w_z \cdot d_{\text{size}} + w_q \cdot d_{\text{quality}}$$

combining domain expertise $d_{\text{domain}}$, schema complexity $d_{\text{schema}}$, scale $d_{\text{size}}$, and quality tier $d_{\text{quality}}$.

### LLM Enhancement Layer

$$\text{Docs} = \{g_i(\text{Analysis}, \text{EnhancedContext})\}_{i=1}^{23}$$

---

## Ecosystem

<details>
<summary>Architecture Diagram</summary>

```mermaid
graph LR
    Radar["Radar<br/>Discovery"] --> Recipe["Recipe<br/>Analysis"]
    Recipe --> Synth["Synth<br/>Generation"]
    Recipe --> Label["Label<br/>Annotation"]
    Synth --> Check["Check<br/>Quality"]
    Label --> Check
    Check --> Audit["Audit<br/>Model Audit"]
    Crew["Crew<br/>Deliberation Engine"]
    Agent["Agent<br/>RL Framework"]
    ID["ID<br/>Identity Runtime"]
    Crew -.->|Capability definition| ID
    ID -.->|Identity + memory| Crew
    Crew -.->|Trajectories + rewards| Agent
    Agent -.->|Optimized policies| Crew

    style Recipe fill:#0969da,color:#fff,stroke:#0969da
    style Crew fill:#2da44e,color:#fff,stroke:#2da44e
    style Agent fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style ID fill:#e5534b,color:#fff,stroke:#e5534b
    style Radar fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Synth fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Label fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Check fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Audit fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

</details>

| Layer | Project | Description | Repo |
|:---|:---|:---|:---|
| Discovery | **AI Dataset Radar** | Dataset competitive intelligence and trend tracking | [GitHub](https://github.com/liuxiaotong/ai-dataset-radar) |
| Analysis | **DataRecipe** | Reverse engineering, schema inference, cost modeling, LLM enhancement | You are here |
| Production | **DataSynth** / **DataLabel** | LLM batch synthesis / lightweight annotation | [GitHub](https://github.com/knowlyr/data-synth) · [GitHub](https://github.com/knowlyr/data-label) |
| Quality | **DataCheck** | Rule validation, duplicate detection, distribution analysis | [GitHub](https://github.com/knowlyr/data-check) |
| Audit | **ModelAudit** | Distillation detection, model fingerprinting | [GitHub](https://github.com/knowlyr/model-audit) |
| Identity | **knowlyr-id** | Identity system + AI employee runtime | — |
| Deliberation | **ensoul** | Structured dialectical deliberation, persistent memory, MCP-native | [GitHub](https://github.com/knowlyr/ensoul) |
| Agent Training | **knowlyr-gym** | Gymnasium-style RL framework, process reward models, SFT/DPO/GRPO | [GitHub](https://github.com/knowlyr/knowlyr-gym) |

```bash
# End-to-end data pipeline
knowlyr-datarecipe deep-analyze tencent/CL-bench --use-llm      # Analyze
knowlyr-datalabel generate ./projects/tencent_CL-bench/          # Label
knowlyr-datasynth generate ./projects/tencent_CL-bench/ -n 1000  # Synthesize
knowlyr-datacheck validate ./projects/tencent_CL-bench/          # Validate
```

---

## Development

```bash
git clone https://github.com/knowlyr/data-recipe.git
cd data-recipe
pip install -e ".[dev]" datasets
pytest -q
```

CI runs on GitHub Actions across Python 3.10–3.13. Tag pushes publish to PyPI and GitHub Releases automatically. See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidelines.

---

## References

- **Dataset Documentation** — Gebru, T. et al., 2021. *Datasheets for Datasets.* Communications of the ACM
- **Data-Centric AI** — Zha, D. et al., 2023. *Data-centric Artificial Intelligence: A Survey.* [arXiv:2303.10158](https://arxiv.org/abs/2303.10158)
- **Annotation Guidelines** — Pustejovsky, J. & Stubbs, A., 2012. *Natural Language Annotation for Machine Learning.* O'Reilly
- **Cost Estimation** — Boehm, B., 1981. *Software Engineering Economics.* Prentice Hall
- **Reverse Engineering** — Chikofsky, E.J. & Cross, J.H., 1990. *Reverse Engineering and Design Recovery.* IEEE Software

---

## License

[MIT](LICENSE)

---

<div align="center">
<sub><a href="https://knowlyr.com/en/opensource/data-recipe.html">DataRecipe</a> — automated dataset reverse engineering and reproduction cost estimation</sub><br/>
<sub>Built by <a href="https://github.com/knowlyr">Knowlyr（集识光年）</a> · <a href="https://knowlyr.com">knowlyr.com</a> · <a href="https://knowlyrlab.com">Seven Eighths Lab</a></sub>
</div>
