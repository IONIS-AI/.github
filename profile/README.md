# IONIS-AI — Ionospheric Neural Inference System

*The logs were speaking for decades, but nobody was listening. Now we're listening.*

IONIS is an open-source HF radio propagation prediction system. It predicts signal-to-noise ratio
for any HF path on Earth using real-time solar conditions.

**The numbers, and what each one counts:**

| | |
|:--|:--|
| **13.9 billion** observations collected | WSPR, RBN, PSK Reporter, contest logs and DXpeditions |
| **10.2 billion** used to build the signatures | what passed the quality filters |
| **175 million** propagation signatures | published on [Hugging Face](https://huggingface.co/datasets/ionis-ai/ionis-signatures) |
| **38.8 million** training samples | drawn from the WSPR, contest and DXpedition signatures |

**[Try it in your browser](https://huggingface.co/spaces/ionis-ai/path-prediction)**: no install, two grid
squares, a band and the conditions, on a world map.

## Where the project stands (December 2026)

**The data has been rebuilt; the next model has not been trained yet.**

| Stage | Status |
|:------|:-------|
| V22-gamma, the published model | Available, but it does not generalise to independent data (see [Model](#model)) |
| Raw data ("bronze") | Rebuilt from the original source files: 24 tables, about 31.9 billion rows. Passed an independent audit on 19 December |
| Cleaned data ("silver") | Built: 13.3 billion WSPR reports, linked to WsprDaemon's. Accepted with fixes by an independent audit on 30 December |
| V28-Spectre, the next model | In preparation. Its test data was locked away before any training |

Every table, column and known defect is written down in the public [IONIS Data Spec](https://github.com/IONIS-AI/ionis-core/blob/main/docs/IONIS-DATA-SPEC-TABLES.md).
The signatures and model below were built before this work and have not been rebuilt from the new layers.

## What It Does

- Predicts HF propagation (SNR) between any two points, any band, any time
- Built on the largest curated amateur radio propagation dataset that we know of
- Uses real-time solar flux (SFI) and geomagnetic (Kp) indices
- Passes all 17 operator-grounded path tests, but shows almost no skill on independent data; both are stated under [Model](#model)

## Packages

| Package | Language | Description |
|:--------|:---------|:------------|
| [ionis-apps](https://github.com/IONIS-AI/ionis-apps) | Go | Downloaders and ingesters for WSPR, WsprDaemon, RBN, contest logs, PSK Reporter and solar data |
| [ionis-core](https://github.com/IONIS-AI/ionis-core) | SQL/Shell | The IONIS Data Spec, the ClickHouse schemas, the silver build and the checks that test the data against the spec |
| [ionis-cuda](https://github.com/IONIS-AI/ionis-cuda) | C++/CUDA | GPU-accelerated signature embedding engine |
| [ionis-training](https://github.com/IONIS-AI/ionis-training) | Python | Model training, the evaluation harness and the training extract for V28 |
| [ionis-mcp](https://github.com/qso-graph/ionis-mcp) | Python | MCP server for AI-assisted propagation analytics ([PyPI](https://pypi.org/project/ionis-mcp/)) |
| [ionis-jupyter](https://github.com/IONIS-AI/ionis-jupyter) | Python/Jupyter | Interactive notebooks for propagation research — 10 starter notebooks |
| [ionis-validate](https://github.com/IONIS-AI/ionis-validate) | Python | Model validation CLI ([PyPI](https://pypi.org/project/ionis-validate/)) |
| [ionis-hamstats](https://github.com/IONIS-AI/ionis-hamstats) | Python/MkDocs | [ham-stats.com](https://ham-stats.com) — live HF propagation reports |
| [ionis-docs](https://github.com/IONIS-AI/ionis-docs) | MkDocs | [Documentation site](https://ionis-ai.github.io/ionis-docs/) |

## Datasets

175 million propagation signatures, built from 10.2 billion of the 13.9 billion observations
collected. Published on [Hugging Face](https://huggingface.co/datasets/ionis-ai/ionis-signatures) as
Parquet, and on [SourceForge](https://sourceforge.net/projects/ionis-ai/) as CSV.gz and SQLite: the
same signatures, with the same checksums.

| Source | Signatures | Built from | Collected | Years |
|:-------|-----------:|-----------:|----------:|:------|
| WSPR | 93.6M | 8.91B beacon spots | 10.9B | 2008–2026 |
| Reverse Beacon Network | 67.3M | 1.17B CW/RTTY spots | 2.26B | 2009–2026 |
| PSK Reporter | 8.4M | 94.7M FT8/WSPR spots | 514M+ | 2026+ |
| CQ Contest Logs | 5.7M | 31.1M SSB/RTTY QSOs | 234M | 2005–2025 |
| DXpeditions | 260K | 3.1M rare-grid spots | 3.9M | 2009–2025 |
| **Total** | **175M** | **10.2B** | **13.9B** | |

*Collected* is the raw corpus; *built from* is what passed the filters (at least 5 observations per
signature, SNR outliers and duplicates removed) and went into the signatures. These are the figures
for the published version 1 signatures; the rebuilt raw layer is larger. Solar indices (77K daily and 3-hour records, 2000–2026)
are used for training but are not part of the published dataset.

## Model

**IONIS V22-gamma + PhysicsOverrideLayer** (Production) — 205K parameter PyTorch model
with physics-constrained solar and geomagnetic sidecars, plus a deterministic
post-inference clamp for high-band night closure. Trained on 38.8M samples drawn from the
WSPR, contest and DXpedition signatures. Weights on
[Hugging Face](https://huggingface.co/ionis-ai/ionis-v22-gamma).

| Metric | IONIS V22-gamma |
|:-------|:----------------|
| KI7MT operator-grounded tests | **17/17** |
| TST-900 band × time | **9/11** |
| Validation RMSE (held-out split of the training sources) | 0.835σ |
| Validation Pearson correlation (same split) | +0.459 |
| **PSK Reporter, never used in training** (8.37M paths) | **Pearson +0.021**, RMSE ~10 dB |

The operator and TST-900 tests come from `ionis-validate test`; the validation figures come from the training
run's record. The split comes from the same sources as the training data, so it measures fit. On independent
data the model doesn't generalise yet: it learned "how strong a path is when heard" rather than "whether it is
open". The [model card](https://huggingface.co/ionis-ai/ionis-v22-gamma) has the full evaluation and its
limits, and the fix for the next version is being worked out in the open in
[ionis-training#3](https://github.com/IONIS-AI/ionis-training/issues/3).

## Data Pipeline

Every feed's original files are kept, and each download is recorded with a checksum. Downloaders write to disk;
ingesters load the raw tables, which hold what arrived. The cleaned tables are built from those in
[ionis-core](https://github.com/IONIS-AI/ionis-core).

| Source | Downloader | Ingester | Schedule |
|:-------|:-----------|:---------|:---------|
| WSPR | `wspr-live-download` | `wspr-live-ingest` | Daily |
| WsprDaemon | `wsprdaemon-download` | `wsprdaemon-ingest` | Daily |
| RBN | `rbn-download` | `rbn-ingest` | Daily |
| Contest | `contest-download` | `contest-ingest` | Weekly |
| PSK Reporter | `pskr-capture` (continuous) | `pskr-capture-ingest` | Hourly |
| Solar and geomagnetic indices | one per source | one per source | Daily |
| Real-time solar wind | `dscovr-ingest` | `dscovr-ingest` | 15 min |

## Five ways in

**1. In your browser:** [open the demo](https://huggingface.co/spaces/ionis-ai/path-prediction). Nothing to install.

**2. The data, in Python:** 175M signatures as Parquet, five subsets, one schema.

```python
from datasets import load_dataset
wspr = load_dataset("ionis-ai/ionis-signatures", "wspr")
```

**3. The model:** predict any path and run the test suites, on any platform. CPU is enough.

```bash
uv tool install ionis-validate
ionis-validate predict --tx-grid FN20 --rx-grid IO91 --band 20m --sfi 150 --kp 2 --hour 14 --month 6
```

**4. Ask your AI assistant:** an MCP server that answers propagation questions from the signatures.

```bash
uv tool install ionis-mcp
ionis-download --bundle minimal   # 454 MB: contest + solar + grids
```

**5. Run the pipeline:** the ingesters and ClickHouse schemas, for Rocky Linux and RHEL 9 and 10 (via COPR).

```bash
dnf copr enable ki7mt/ionis-ai
dnf install ionis-apps ionis-core
```

## License

GPLv3 — See individual repositories for details.
