---
title: Studying climate change discourse with digital methods
permalink: /
---
---
## Research question
Which platforms, methods, data sources and regions do studies of online climate change discourse use, and what gets left out?

## The data
The dataset is my own Zotero bibliography: **31 studies** about climate change discourse online.

- **Found via:** Google search + "Related articles" (10 Oct 2026), Google Scholar (13 Nov 2026) and OpenAlex (13 Nov 2026), all with the same search query "Studying climate change discourse with digital methods".
- **Tagged by hand** after reading each paper's methods section, with four categories and a fixed vocabulary (several values per paper are allowed):
  - `platform:` e.g. twitter, reddit, weibo, news, blogs
  - `method:`e.g. network-analysis, topic-modelling, sentiment, content-analysis
  - `data:` how the data was collected e.g. api, scraping, archive, manual-collection)
  - `region:` e.g. global, us, china, switzerland, multi-country
- Exported from Zotero as CSV.

## What's in this repo

| Folder | Contents |
|---|---|
| `data/` | `DH_Zotero_V3.csv` – Zotero export with all tags |
| `model/` | Data model diagram (draw.io) |
| `notebook/` | Jupyter notebook with the analysis and charts it produces |

## Files

| What | Link |
|---|---|
| Data (Zotero CSV, 31 papers) | [data/](https://github.com/SophiaSnycerski/DH_Lab/tree/main/data) |
| Analysis notebook | [notebooks_DH Project_DH_Lab_analysis.ipynb](https://github.com/SophiaSnycerski/DH_Lab/blob/main/notebook/notebooks_DH%20Project_DH_Lab_analysis.ipynb) |
| Data model | [model/](https://github.com/SophiaSnycerski/DH_Lab/tree/main/model) |
| Codebook (tagging rules) | [codebook/codebook.md](codebook/codebook.md) |

## Results

### Platforms
![Papers per platform](notebook/platform.png)

### Methods
![Papers per method](notebook/method.png)

### How the data was collected
![Papers per data collection route](notebook/data.png)

### Regions
![Papers per region](notebook/region.png)

### Which methods are used on which platforms
![Platform × method network](notebook/platform_method.png)

## Analysis
The notebook (Python, pandas) splits the Zotero tags into a table, counts them per category (4 bar charts) and draws a network showing which platforms are studied with which methods.

## How to reproduce
1. Open the notebook in JupyterLab (I used jupyter.org/try-jupyter).
2. Download the repo, put the notebook and data/DH_Zotero_V3.csv in the same folder, then run all cells.
3. Run all cells.

## Limits
Small, hand-collected sample with English search words and one coder, so these are patterns in my sample, not in all research. More detail will follow in the write-up (coming after the presentation on 8 Dec 2026).

## AI use
The research decisions, reading and tagging are my own work. I used Claude (Anthropic) to write the notebook code, draft the codebook from my tagging decisions, and guide me through GitHub.

## Licence
Data and content: [CC0 1.0 Universal](LICENSE) – free to use for any purpose, no credit required.
