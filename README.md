# Félix Mora-Camino

**Air Traffic Management (ATM) · Operations Research · Scientific Computing & Developer Tooling**

Research and open-source engineering focused on continental-scale aviation telemetry, combinatorial optimization of Air Traffic Control (ATC) airspace architectures (**Functional Airspace Blocks — ICAO AFI region**), reproducible local LLM evaluation, and lightweight **Model Context Protocol (MCP)** tooling.

---

## Featured Open-Source Repositories

| Repository | Domain | Highlights |
| :--- | :--- | :--- |
| **[`vols-afrique-traitement`](https://github.com/cartel916/vols-afrique-traitement)** | Aviation · Streaming ADS-B · Geospatial | Zero-storage streaming pipeline ingesting `2.0–3.5 GiB/day` [`adsb.lol globe_history`](https://adsb.lol) archives across a `0.025°` (`~2.8 km`) spherical lookup grid covering **40 ICAO AFI FIRs**, sub-FIR sectors, and 54 African territories (`Apache Parquet` outputs, MIT). |
| **[`afi-fab-airspace-design`](https://github.com/cartel916/afi-fab-airspace-design)** | Operations Research · Airspace Design | Cross-midnight trajectory consolidation, co-traversal ($D_{jj'}$) & direct ATC boundary handoff ($T_{jj'}$) matrices across **1,101,271 flights** and **820,169 FIR→FIR handoffs**, plus combinatorial heuristics & open OR benchmark instances for African Functional Airspace Blocks (*SBPO*, MIT / ODbL 1.0). |
| **[`local-llm-eval-bench`](https://github.com/cartel916/local-llm-eval-bench)** | AI Evaluation · Reasoning Models | Zero-dependency sequential benchmark harness (`GPQA Diamond`, `MMLU-Pro`, `AIME`) for OpenAI-compatible local inference servers (`vLLM`, `MLX`, `llama.cpp`) featuring `<think>` scratchpad isolation, `finish_reason=length` truncation accounting, Wilson 95% CIs, and anti-contamination dataset builders (MIT). |
| **[`macos-stdio-mcp`](https://github.com/cartel916/macos-stdio-mcp)** | Model Context Protocol · macOS | Single-file stdlib Python 3 `stdio` MCP server (`2024-11-05` → `2025-06-18`) exposing Spotlight (`mdfind`) search, `ripgrep` code lookup, 80-digit safe AST `Decimal` math, and read-only system diagnostics for Claude Code & Claude Desktop (MIT). |

---

## Research & Technical Focus

- **Airspace Architecture & Combinatorial Optimization:** Graph partitioning, contiguity- and capacity-constrained facility/sector clustering, longitudinal ADS-B coverage normalization, and inter-center ATC coordination minimization across the ICAO AFI region (*Zombré, Olanweraju, Krykhtine & Mora-Camino — "Designing extended air traffic control areas", SBPO*).
- **High-Throughput Open-Data Pipelines:** Zero-storage streaming tar/JSON parsers (`orjson`, `numpy`, `pyarrow`, `DuckDB`) capable of distilling `>1 TiB/year` of raw global transponder telemetry on commodity CI workers.
- **Reproducible AI & Agent Tooling:** Contamination-safe local LLM evaluation harnesses and zero-dependency `stdio` MCP servers on Apple Silicon & Linux.
