# Codebook – DH Lab tagging

Sophia Snycerski · last updated 5 December 2026

This codebook lists every tag in my dataset, what it means and how I decided unclear cases, so someone else could tag a paper the same way.

## Research question

Which platforms, methods, data sources and regions do studies of online climate change discourse use, and what gets left out?

**One row = one research paper.** The dataset has 31 papers. Each paper gets a tag in four categories (platform, method, data collection, region) and can have several tags per category. Zotero's automatic (publisher) tags were kept in Zotero, but they are not used as data; only my own manual tags are counted.

## How the papers were found

I used the same search words in three tools: "Studying climate change discourse with digital methods".

| Papers | Tool | Date | How |
| --- | --- | --- | --- |
| #1–19 | Google search | 10 Oct 2026 | Search, then followed "Related articles" under good results (snowballing) |
| #20–25 | Google Scholar | 13 Nov 2026 | Search, screened results by title and abstract |
| #26–32 | OpenAlex | 13 Nov 2026 | Search, sorted by "Best matches"; screened the first 10 only |

**Inclusion rules.** A paper is selected if all three are true:

1. **Topic:** it studies how climate change is discussed or communicated online.
2. **Method:** it uses a digital method on online material. Manual analysis by hand counts; surveys, interviews and experiments do not.
3. **Type:** it is peer-reviewed (journal article, book chapter, conference paper). Preprints, theses and webpages are out. One exception: Yang 2024 (PhD thesis) is kept and marked.

## Workflow

1. **Search** in Google, Google Scholar and OpenAlex (see above) and note the date.
2. **Screen** title and abstract against the three inclusion rules.
3. **Save** kept papers in Zotero and check the metadata (authors, year, journal, DOI, item type).
4. **Read the methods section** of each paper. The methods section decides, not the abstract.
5. **Tag** each paper in Zotero with the fixed tags below.
6. **Export** the Zotero collection as CSV → `data/DH_Zotero_V3.csv` in the GitHub repo.
7. **Analyse** the CSV in the Jupyter notebook (counts, bar charts, platform × method network).

## Tags

All tags are lowercase, with hyphens instead of spaces, and start with their category and a colon. A paper can have several tags per category. Zotero's automatic (publisher) tags are left alone; only my manual tags count.

### Platform: where the studied material comes from

| Tag | Means | Example |
| --- | --- | --- |
| `platform:twitter` | Twitter / X posts | Shi et al. 2020 |
| `platform:reddit` | Reddit posts or comments | Fariello & Jemielniak 2025 |
| `platform:weibo` | Weibo posts | Ji, Lu & Calabrese 2024 |
| `platform:facebook` | Facebook posts or pages | Bloomfield & Tillery 2019 |
| `platform:instagram` | Instagram posts | Storani et al. 2025 |
| `platform:youtube` | YouTube videos or search results | Segerberg & Magnani 2025 |
| `platform:blogs` | Blog posts | Elgesem et al. 2015 |
| `platform:news` | Online news articles | Chen, Thorson & Lavaccare 2022 |
| `platform:comments` | Reader comments under news or posts | Koteyko, Jaspal & Nerlich 2013 |
| `platform:web` | Websites and hyperlinks between them | Reber 2020 |
| `platform:institutional` | Official websites, e.g. press releases | Brusenbauch Meislová 2025 |
| `platform:other` | Small platforms that appear only once (e.g. Quora, Wattpad) | Gokcimen & Das 2024 |
| `platform:review` | No own material; reviews other studies | Pearce et al. 2019 |

### Method: what the study does with the material

| Tag | Means | Example |
| --- | --- | --- |
| `method:network-analysis` | Networks of users, hashtags, words or links | Falkenberg et al. 2022 |
| `method:topic-modelling` | Finds topics in large text sets (LDA, STM, BERTopic, BTM) | Ji, Lu & Calabrese 2024 |
| `method:sentiment` | Measures tone or emotion | Fariello & Jemielniak 2025 |
| `method:content-analysis` | Codes material into categories, by hand or automated; includes framing analysis and hand-labelling data for a classifier | Anderson & Huntington 2017 |
| `method:discourse-analysis` | Analyses language and argument, incl. rhetorical analysis | Koteyko, Jaspal & Nerlich 2013 |
| `method:classification` | Trains a model to sort texts into classes | Shiwakoti et al. 2024 |
| `method:review` | Literature review | Ghiloufi et al. 2025 |

These build on the six method categories in Ghiloufi et al. 2025 (sentiment, topic modelling, classification, clustering and combinations). I added network, content, discourse and review tags because my dataset also includes network and manual studies.

### Data collection: how the study got its material

| Tag | Means | Example |
| --- | --- | --- |
| `data:api` | Official platform API or research tool, collected live (incl. CrowdTangle) | Falkenberg et al. 2022 (Twitter academic API) |
| `data:scraping` | Own crawler or a third-party tool, no official API named | Marcella 2025 (Twint) |
| `data:archive` | Downloaded from an existing database or archive, incl. paid ones | Chen et al. 2022 (LexisNexis) |
| `data:manual-collection` | People collected material by hand | Böhm & Pfister 2025 |
| `data:literature` | Review papers: literature databases | Sultana et al. 2024 |
| `data:not-reported` | The methods section does not say how data was collected | Yang 2024 |

### Region: where the studied material comes from

| Tag | Means | Example |
| --- | --- | --- |
| `region:global` | No country restriction (often English-only) | Shi et al. 2020 |
| `region:us` | United States | Anderson & Huntington 2017 |
| `region:uk` | United Kingdom | Koteyko, Jaspal & Nerlich 2013 |
| `region:germany` | Germany | Lörcher & Taddicken 2017 |
| `region:switzerland` | Switzerland | Rauchfleisch, Siegen & Vogler 2023 |
| `region:eu` | European Union institutions or EU as a whole | Brusenbauch Meislová 2025 |
| `region:china` | China | Yang, Hu et al. 2025 |
| `region:vietnam` | Vietnam | Dang 2025 |
| `region:multi-country` | A fixed set of three or more named countries compared | Reber 2020 (DE, CH, UK, US) |

## Decision rules

When a case is unclear, these rules decide.

**General**

1. **The methods section decides, not the abstract.** I tag what the paper actually analyses, not what it mentions.
2. **No full text, no guessing.** If I cannot open the full text, I leave data and region empty and note "full text not accessible". `data:not-reported` is only for papers that really don't say.
3. **Twitter and X** are always `platform:twitter`.

**Data collection**

4. Own crawler that uses a named official API (e.g. Weibo API via Scrapy) = `data:api`.
5. Own crawler or tool with no API named (e.g. Twint, Selenium, "using Python") = `data:scraping`.
6. Bought or downloaded historical data (e.g. Gnip, Pushshift, GDELT, Google BigQuery) = `data:archive`.
7. Several routes used = several data tags (e.g. api + scraping + archive).

**Method**

8. Hand-labelling data as the basis for a classifier = `method:content-analysis` (plus `method:classification` if a model is trained).
9. Framing analysis = `method:content-analysis`; rhetorical analysis = `method:discourse-analysis`.
10. Time series, peak detection, regressions and correspondence analysis get no tag.
11. Borderline: Shiwakoti's SAGE is tagged `topic-modelling` because the paper calls it that.

**Region**

12. `region:global` also covers "English-language, no country restriction".
13. Two named countries or regions = tag both. Three or more = `multi-country`.
14. Region can come from the topic when there is no location filter (e.g. Anderson: Colorado floods → us).

## Worked example: Roufas et al. 2025

Roufas et al. 2025 (IFIP workshop proceedings, Springer) shows why rule 1 matters: the abstract says the study uses "Twitter and Reddit", but the methods section shows Reddit only.

| Category | Tags | Evidence (section 4.1) | Rule |
| --- | --- | --- | --- |
| Platform | `platform:reddit` | Posts from r/climate and r/climatechange only; Twitter appears only as future work | 1 |
| Method | `method:sentiment`, `method:classification`, `method:content-analysis` | VADER pre-annotation, then ClimateBERT/BERT fine-tuned on 400 hand-labelled posts; 3 annotators labelled 600 posts (kappa 0.82) | 8 |
| Data collection | `data:archive` | Collected via the Pushshift API, a Reddit archive | 6 |
| Region | `region:global` | No country filter; non-English posts removed | 12 |

The publisher's version was paywalled, even on the university network. I found the free accepted manuscript in a co-author's university repository (University of Portsmouth). Before that, the paper was tagged with Twitter from the abstract, and data and region were left empty (rule 2).

## Excluded papers

| Paper | Why excluded |
| --- | --- |
| Shirali & Ludvig 2026 (#31) | Master's thesis, not peer-reviewed. Was wrongly in Zotero as "Håkansson et al." (a supervisor shown as author by OpenAlex) |
| Ihm & Yang (SSRN) | Preprint |
| Sudhoff et al. (arXiv) | Preprint |
| Salman et al. (SSRN) | Preprint |
| AnnotateThis | Preprint |
| Davidson | Mainly conceptual, no analysis of online material |
| Vimal V | Search trends about the environment in general, not climate discourse |
| "Digital Methods" webpage | Not a research paper |
| Arlt, Ettinger, Koch, Liu & Kuang, Rousseau | Surveys or experiments, not analysis of online material |

## What the model leaves out

The tags record where and how studies look, not what they find or who made them.

- **Language:** not a tag, so an English-only study can still be tagged `region:global`.
- **Time period and dataset size:** not tagged. A study of 6.66 million tweets and a study of a few hundred posts both count as one paper.
- **Manual vs computational:** not a tag.
- **Whether data is shared:** not tagged (e.g. Shiwakoti and Gokcimen share their datasets).
- **Findings:** whether a study found polarization, denial or activism is not tagged.
- **The researchers:** their location and funding are not recorded.
- **One coder:** all tags are my judgement; there is no reliability check.

**Unsure:** `data:` does not say which route belongs to which platform. Rauchfleisch used the API for Twitter, a scraper for news and an archive for the press, but the tags only say api, scraping, archive.
