# IntelliRadar

[![ICSE 2026](https://img.shields.io/badge/ICSE%202026-10.1145%2F3744916.3773113-blue)](https://doi.org/10.1145/3744916.3773113)
[![arXiv](https://img.shields.io/badge/arXiv-2409.15049-b31b1b)](https://arxiv.org/abs/2409.15049)
[![Website](https://img.shields.io/badge/Browse%20the%20data-maliverse.org-green)](https://www.maliverse.org/)

New malicious npm and PyPI packages are often reported first in a blog post or a tweet, and reach vulnerability databases later or not at all. IntelliRadar reads these reports directly. It monitors 24 public sources and uses a large language model (LLM) to turn each report into a structured record with the package name, version, attack method, and indicators of compromise.

This repository contains the code, prompts, and data for our ICSE 2026 paper, [*IntelliRadar: A Comprehensive Platform to Pinpoint Malicious Packages from Cyber Intelligence*](https://doi.org/10.1145/3744916.3773113).

## How it works

<p align="center">
  <img src="assets/workflow.png" alt="IntelliRadar workflow: source identification, intelligence collection, intelligence extraction with an LLM, and aggregation by voting" width="100%">
</p>

1. **Source identification**: find websites that report malicious packages through keyword search and link expansion.
2. **Collection**: crawl these sources and keep the pages related to malicious packages.
3. **Extraction**: use an LLM to extract entities, link them to packages, and verify the result against the original text.
4. **Aggregation**: merge reports about the same package and resolve conflicts by voting.

## Project structure

```
IntelliRadar/
├── Core/
│   ├── Keywords/           # Keyword selection (LDA, TF-IDF)
│   ├── SourceDiscovery/    # Web search and link expansion
│   ├── UrlAnalysis/        # Statistics on the discovered URLs
│   ├── Collection/         # Crawlers, page parsers, and text filters
│   ├── Analysis/           # LLM extraction and prompts
│   ├── Aggregation/        # Merging and voting
│   ├── Verification/       # Comparison with Snyk, OSV, and GitHub Advisory
│   └── Downstream/         # PyPI mirror scanning
├── Configs/                # LLM settings and HTTP headers
├── Dataset/                # Collected pages, LLM output, and spreadsheets
├── Experiment/             # Evaluation scripts and model outputs
└── Case/                   # Malicious package sample (see Safety)
```

## Data

To look up packages, use **[maliverse.org](https://www.maliverse.org/)**. This repository holds the raw and intermediate files:

| Path | Contents |
| --- | --- |
| `Core/Collection/pagelinks/collected_pagelinks.txt` | Links to 28,593 collected reports |
| `Dataset/Content/` | Text of the collected pages, grouped by source |
| `Dataset/LLM-Output/` | LLM output for each page. Files with `verify` in their name hold the final step |
| `Dataset/CSV/` | Spreadsheets of extracted records |

The LLM output has not been aggregated or validated, so some names in it are not confirmed malicious packages.

## Usage

The example below extracts packages from a report of your own, saved as `report.txt`. It needs an Azure OpenAI deployment named `gpt-4o`.

```bash
git clone --depth 1 https://github.com/lxyeternal/IntelliRadar.git   # more than 1 GB
cd IntelliRadar
pip install openai tiktoken nltk requests

# English word list, used to filter ordinary words out of the candidate names
mkdir -p Archive && cp /usr/share/dict/words Archive/words.txt

# Empty placeholders for ablation prompts that are loaded but not used
touch Core/Analysis/Prompts/{entityextract,entityrelation,infoverify}{,_cot}
```

Set `azure_api_key`, `azure_api_base`, and `azure_api_version` in `Configs/config.json`, then run this from the repository root:

```python
from Core.Analysis.llm_analyzer import LTMGPT

LTMGPT().process_content("output", "report.txt", "report.txt")
```

The result is written to `output/gpt-4o/cot_fewshot/`.

This is a research snapshot. The other stages are run script by script, and some scripts contain local paths that you need to change first. The repository cannot be checked out on Windows outside WSL, because some folder names contain a colon.

## Safety

This repository contains real malicious URLs, and `Case/pycryptdome-4.4.2.tar.gz` is a **real malicious package** kept for research. Do not install it or run its code.

## Citation

```bibtex
@inproceedings{guo2026intelliradar,
  author    = {Guo, Wenbo and Liu, Chengwei and Wang, Limin and Zhang, Yiran and Wu, Jiahui and Xu, Zhengzi and Liu, Yang},
  title     = {{IntelliRadar}: A Comprehensive Platform to Pinpoint Malicious Packages from Cyber Intelligence},
  booktitle = {Proceedings of the 2026 IEEE/ACM 48th International Conference on Software Engineering},
  series    = {ICSE '26},
  year      = {2026},
  pages     = {1507--1519},
  publisher = {Association for Computing Machinery},
  doi       = {10.1145/3744916.3773113},
  url       = {https://doi.org/10.1145/3744916.3773113}
}
```

## License

This project is released for research purposes.
