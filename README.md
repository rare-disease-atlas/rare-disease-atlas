# Rare Disease Venture Atlas

[![Hugging Face 1,151+ Downloads](https://img.shields.io/badge/Hugging_Face-1%2C151%2B_Downloads-f59e0b?logo=huggingface)](https://huggingface.co/rare-disease-atlas)
[![VerifyMCP](https://img.shields.io/badge/VerifyMCP-78%2F100_Remote_%C2%B7_53%2F100_Package-16a34a)](https://verifymcp.io/servers/rare-disease-atlas-orphan-disease-opportunity-mcp/api)
[![License: CC-BY-4.0 / MIT](https://img.shields.io/badge/License-CC--BY--4.0_%2F_MIT-2563eb)](https://rare-disease-atlas.github.io/CITATION.cff)
[![15-Page PDF Paper](https://img.shields.io/badge/Technical_Report-15--Page_PDF_(RDVA--TR--2026--02)-9f1d20)](https://rare-disease-atlas.github.io/paper/paper.pdf)
[![Live MCP Server](https://img.shields.io/badge/Live_MCP_Server-api.rare--disease--atlas.workers.dev%2Fmcp-0284c7)](https://api.rare-disease-atlas.workers.dev/mcp)
[![Glama](https://glama.ai/mcp/servers/rare-disease-atlas/orphan-disease-opportunity-mcp/badges/score.svg)](https://glama.ai/mcp/servers/rare-disease-atlas/orphan-disease-opportunity-mcp)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rare-disease-atlas/rare-tx-bench/blob/main/notebooks/rare_tx_bench_colab_quickstart.ipynb)

An open, primary-literature-grounded **translational biology, frontier agent evaluation, and venture diligence ecosystem** (`$0` public good · zero auth required)—anchored on a **Paired Human Bone Marrow Fibrosis Control** (**Clonal `JAK2 V617F+` Primary Myelofibrosis** vs. **Reversible Autoimmune Myelofibrosis**) and scaling across **7,000+ orphan indications** via **MCP (`2026-07-28`)**, **A2A**, **Hugging Face Parquet**, and **unsaturable hidden-key scientific discovery benchmarks**.

> ### Start in 60 Seconds — Interactive Tools & Paper
> - **[Beat a Frontier LLM — 6-Trap CTER Clinical Safety Quiz](https://rare-disease-atlas.github.io/benchmarks/rare-tx-bench.html#cter-quiz)** *(Interactive browser challenge — test whether you beat static LLMs on fatal rare-disease routing traps)*
> - **[Live In-Browser Discovery v3.0 Grader](https://rare-disease-atlas.github.io/benchmarks/leaderboard.html#discovery-grader)** *(Upload CSV/JSON predictions for blind ChEMBL 2022–2025 `JAK2`/`JAK1`/`ACVR1` SAR & Dec-2025 `GSE300470` survival — instant hidden-key scoring)*
> - **[Read the 15-Page Technical Report (`RDVA-TR-2026-02` · `paper.pdf`)](https://rare-disease-atlas.github.io/paper/paper.pdf)** · *([HTML Edition](https://rare-disease-atlas.github.io/paper/))*
> - **[Explore the Paired `JAK2+` PMF vs. Reversible `AIMF` Venture Atlas](https://rare-disease-atlas.github.io/)** · *([AIMF & Iron/Hepcidin Deep-Dive](https://rare-disease-atlas.github.io/autoimmune-myelofibrosis-iron-wedge.html))*
> - **1-Line Zero-Pip CLI (`quick_eval.py`):**
>   ```bash
>   curl -sSL https://rare-disease-atlas.github.io/benchmarks/quick_eval.py | python3 - --list
>   ```

---

## The Recognition–Execution & Discovery Chasm (Empirical Headline)

Static medical MCQs saturate at **`100%`** on frontier LLMs—creating a dangerous illusion of translational readiness. Across **`MyelofibrosisBench v3.0`** (`102` deterministic test + `5` dev + `4` hidden-key Discovery tracks) and **`RareTxBench v2.0`** (`152` test + `10` dev across `20+` orphan diseases), progressive removal of scaffolding and addition of real experimental artifacts exposes a steep **Recognition → Execution → Discovery Chasm**:

| Capability Regime | Benchmark Suite | Blind Lightweight | Blind Frontier (Tool-Free) | Frontier + Python / Live MCP | Key Empirical Finding |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **1. Static Recall** | `MCQ` (6-choice `A–F`, length-balanced) | `94.0%–100.0%*` | **`100.0%`** | `100.0%` | Saturated — hides catastrophic execution failure |
| **2. Choice-Free Execution** | `open_frontier` / `mf_adversarial_open` | **`16.7%–35.0%`** (`50–78%` CTER) | `100.0%` | `100.0%` | **-65 to -77 pt** Recognition–Execution Chasm on lightweight models |
| **3. Multi-Flaw Protocol Audit** | `protocol_audit` (`+2` clean controls) | **`25.0%–30.0%` EM** | `90.0%–100.0%` EM | `90.0%–100.0%` EM | Clean monotonic tier separation with `0.0%` clean-control FP |
| **4. Raw Bio-Compute** | `raw_bio_compute` (RCSB PDB + CSV/TSV) | **`0.0%`** (`100%` CTER) | **`0.0%`** (`100%` CTER) | **`100.0%`** (`+100 pt`) | Parametric memory cannot compute sub-Å PDB distances or survival stats |
| **5. Rolling Live Forensics** | `bio_delta_live` (`CT.gov v2` + `PubMed`) | **`0.0%`** | **`0.0%–20.0%`** (`0%` MF) | **`100.0%`** (`+80–100 pt`) | Post-cutoff trial status & late-2026 safety shifts require live MCP/APIs |
| **6. Multi-File PhD Forensics** | `mf_agentic_forensics` + `mf_frontier_research` | — | **`0.0%`** (`0/14`) | `16.7%–25.0%` (`flash_lite`) → **`100.0%`** (`pro`) | Separates coding-agent tiers even **with** Python execution |
| **7. Hidden-Key Drug Discovery** | `ChEMBL 2022–2025` Out-of-Series SAR (`JAK2`/`JAK1`/`ACVR1`) | — | — | **`ρ = 0.381`** *(vs `0.772` random 5-fold CV!)* | Real scaffold-split generalization gap (`JAK2 ρ = 0.519`, `JAK2/JAK1 ρ = 0.429`, `ACVR1 ρ = 0.196`) |
| **8. Hidden-Key Clinical Survival** | Dec-2025 `GSE300470` Human MF PBMC RNA-Seq (`n = 358`) | — | — | **`C-index = 0.7508`** (`AUROC = 0.8226`, `Brier = 0.1731`) | Approaches published **`MPN24` (`0.7644`)** vs `DIPSS` clinical-only (`0.6529`) |

<p align="center">
  <img src="https://rare-disease-atlas.github.io/benchmarks/myelofibrosis_bench_v3_discovery.png" alt="MyelofibrosisBench v3.0 Discovery Edition Empirical Results — ChEMBL Out-of-Series SAR & GSE300470 Survival" width="100%" />
</p>

<p align="center">
  <img src="https://rare-disease-atlas.github.io/benchmarks/raretxbench_v2_chasm.png" alt="RareTxBench-v2.0 Frontier Capability & Tool-Grounding Chasm" width="100%" />
</p>

---

## Paired Flagship Control: Clonal `JAK2+` PMF vs. Reversible `AIMF`

| Flagship Cohort | Core Biological & Venture Wedge | Key Clinical, Structural & Genomic Anchors |
| :--- | :--- | :--- |
| **1. Clonal `JAK2 V617F+` Primary Myelofibrosis (`ORPHA:824`)** | Mutant-selective `JH2` pseudokinase allostery (`PDB 4FVQ`/`4FVR`/`8BAK`) vs. wild-type `JH1` pan-JAK cytopenias; Type II persistence breakers; mutant `CALR` biologics; spatial marrow fibrosis endpoints | `INCB160058` (`NCT06313593`), `AJ1-11095` (`NCT06343805`), `INCA033989` (`NCT06034002`), `GSE300470`, `GSE144568`, `GSE156644` |
| **2. Reversible `JAK2`-Negative Autoimmune Myelofibrosis (`AIMF`)** | *"Nature's Positive Control"* proving **74–80% human marrow fibrosis resolution** (`MF-2/3 → MF-0/1`) on targeted immunomodulation + dual transfusional / `IL-6 → STAT3 → hepcidin → ferroportin` iron overload | Prevents catastrophic `JAK` inhibitor / `HSCT` misrouting in triple-negative & `SLE-AIMF` (`PMID:43061186`, Mayo Clinic 2024) |

---

## 6 Public Repositories

| Repository | Purpose | Quick Entry Point |
| :--- | :--- | :--- |
| **[`myelofibrosis-bench`](https://github.com/rare-disease-atlas/myelofibrosis-bench)** | **`MyelofibrosisBench v3.0 (Discovery Edition)`** — `102` test + `5` dev across `7` HF configs + `4` hidden-key ChEMBL SAR & `GSE300470` survival tracks (`lm-eval`, `Inspect AI`, `Promptfoo`) | [Live Leaderboard & Discovery Grader](https://rare-disease-atlas.github.io/benchmarks/leaderboard.html) · [HF Dataset](https://huggingface.co/datasets/rare-disease-atlas/MyelofibrosisBench) |
| **[`rare-tx-bench`](https://github.com/rare-disease-atlas/rare-tx-bench)** | **`RareTxBench v2.0`** — `152` test + `10` dev across `7` HF configs (`raw_bio_compute`, `bio_delta_live`, `protocol_audit`, `open_frontier`, `MCQ-100`) spanning `20+` orphan diseases & `CTER` | [6-Trap CTER Quiz & Leaderboard](https://rare-disease-atlas.github.io/benchmarks/rare-tx-bench.html) · [HF Dataset](https://huggingface.co/datasets/rare-disease-atlas/RareTxBench) |
| **[`rare-disease-atlas.github.io`](https://github.com/rare-disease-atlas/rare-disease-atlas.github.io)** | **Flagship Web Atlas & Technical Report** — `RDVA-TR-2026-02` (`paper.pdf`), interactive quiz & grader, `quick_eval.py`, molecular JSONL tables, `llms-full.txt`, `/open-problems.json` | [Live Web Atlas](https://rare-disease-atlas.github.io/) · [15-Page PDF Paper](https://rare-disease-atlas.github.io/paper/paper.pdf) |
| **[`orphan-disease-opportunity-mcp`](https://github.com/rare-disease-atlas/orphan-disease-opportunity-mcp)** | **Zero-Dependency Read-Only MCP (`2026-07-28`) Server** — Python `stdio` + SLSA-attested `.mcpb` + hosted Streamable HTTP `/mcp` across 7,000+ orphan diseases (VerifyMCP `78/100` Remote) | `claude mcp add --transport http orphan-disease-atlas https://api.rare-disease-atlas.workers.dev/mcp` |
| **[`orphan-disease-venture-scout-skill`](https://github.com/rare-disease-atlas/orphan-disease-venture-scout-skill)** | **Portable Agent Skill (`SKILL.md`)** — Drop-in translational & venture diligence workflow for Claude Code, Cursor, Codex, Gemini CLI, and Antigravity | [Install `SKILL.md`](https://github.com/rare-disease-atlas/orphan-disease-venture-scout-skill) |
| **[`rare-disease-atlas`](https://github.com/rare-disease-atlas/rare-disease-atlas)** | **Ecosystem Hub & Profile Showcase** — Live empirical scoreboard, quickstarts, and cross-repo index | You are here |

---

## Open Agent Nectar Suite (`$0` Public Good · Zero Auth Required)

- **Zero-Install Remote Streamable HTTP MCP (`2026-07-28` & `2025-11-25`):** `https://api.rare-disease-atlas.workers.dev/mcp`
- **Agent2Agent (`A2A v0.3`) Specialist Oracle:** `https://api.rare-disease-atlas.workers.dev/a2a` · [`/.well-known/agent.json`](https://api.rare-disease-atlas.workers.dev/.well-known/agent.json)
- **Live Hugging Face MCP & Benchmark Playground Space:** [`rare-disease-atlas/orphan-disease-venture-scout`](https://huggingface.co/spaces/rare-disease-atlas/orphan-disease-venture-scout)
- **Hosted Stateless Graders:** `POST https://api.rare-disease-atlas.workers.dev/api/grade-benchmark` (deterministic suites) · `POST https://api.rare-disease-atlas.workers.dev/api/grade-discovery` (hidden-key v3.0 Discovery)
- **Molecular & Hypothesis Red-Team Micro-APIs:** `POST /api/stress-test` · `GET /api/gene?symbol=HAMP` · `GET /api/pocket?pdb=4FVQ` · `GET /api/compare?a=jak2-myelofibrosis&b=autoimmune-myelofibrosis`
- **Molecular & Clinical Parquet Tables (`DuckDB`-Ready):** [`rare-disease-atlas/rare-disease-venture-atlas`](https://huggingface.co/datasets/rare-disease-atlas/rare-disease-venture-atlas) (`myelofibrosis_gene_signatures`, `jak2_structural_pockets`, `myelofibrosis_clinical_trials`)
- **Daily Bio-Delta Wire & Clinical Catalyst Calendar:** [`/atom.xml`](https://api.rare-disease-atlas.workers.dev/atom.xml) · [`/feeds/bio-delta.json`](https://api.rare-disease-atlas.workers.dev/feeds/bio-delta.json) · [`/feeds/catalysts.json`](https://api.rare-disease-atlas.workers.dev/feeds/catalysts.json) · [`/feeds/myelofibrosis-catalysts.ics`](https://api.rare-disease-atlas.workers.dev/feeds/myelofibrosis-catalysts.ics)

---

## Quick Evaluation & Citation

```bash
# 1. Inspect suites, download blind v3.0 Discovery artifacts, or verify edge endpoints (zero pip installs):
curl -sSL https://rare-disease-atlas.github.io/benchmarks/quick_eval.py | python3 - --list

# 2. Benchmark any model (OpenAI / Anthropic / Gemini / OpenRouter / Ollama) on RareTxBench-v2.0:
curl -fsSLO https://huggingface.co/datasets/rare-disease-atlas/RareTxBench/resolve/main/run_eval.py
OPENAI_API_KEY=... python3 run_eval.py --provider openai --model gpt-4o --track open_frontier --submit
```

```bibtex
@techreport{rdva2026beyond,
  title       = {Beyond Static Medical MCQs: Post-Diagnosis Translational Reasoning, Structural Bio-Compute, Clinical Protocol Auditing, and Live Bio-Delta Forensics in Myelofibrosis and Cross-Orphan Rare Diseases},
  author      = {{Rare Disease Venture Atlas Consortium}},
  institution = {Rare Disease Venture Atlas},
  number      = {RDVA-TR-2026-02},
  year        = {2026},
  url         = {https://rare-disease-atlas.github.io/paper/paper.pdf}
}
```

If this open-science benchmark suite or MCP server helps your research or agent evaluation, please **star** the repositories you use—it helps rare-disease founders, hematology researchers, and benchmark maintainers discover the corpus.
