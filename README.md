# New Delhi, India – Spatial and Semantic Signatures

**Author:** Verena Damiani  
**University:** University of Vienna  
**Course:** 2026W 290706-1 Capstone Project  

## 1. Project Overview

This class project applies ideas and the workflow from *Whose City Is It? Perspective-Dependent Urban Representations in Foundation Models* (Karimi et al., 2026) to compare spatial and semantic signatures in LLM-generated and human-written descriptions of New Delhi, India.

## 2. Study Area

*“City of extremes! If you know you know.”* (Superb_Sweet_6098, 2026)

New Delhi, India's capital, forms part of the wider National Capital Territory (NCT) of Delhi, while the National Capital Region (NCR) extends beyond its administrative boundaries. As Delhi and New Delhi are often used interchangeably, the spatial analysis covers the entire NCT.

Delhi's socioeconomic inequalities, cultural and religious diversity, and contrasting urban environments make it a particularly relevant case study for perspective-dependent analysis.

## 3. Data

### LLM-generated descriptions

The descriptions were generated using u:ai, the University of Vienna's AI platform.

**1,440 descriptions** based on 18 model configurations, 16 perspectives and 5 repetitions.

| Model | Temperature | Reasoning effort | Configs. |
|---|---|---|---:|
| GPT-5.5 | 0, 0.5, 1, 1.5 | None | 4 |
| GPT-5.5 | — | Low, Medium, High, XHigh | 4 |
| Claude Opus 4.8 | — | Low, Medium, High, XHigh | 4 |
| Gemini 3.5 Flash | — | Minimal, Low, Medium, High | 4 |
| Mistral Large 3 | — | — | 1 |
| Sonar Reasoning Pro | — | — | 1 |

The 16 perspectives cover different demographic, socioeconomic, residential and religious backgrounds:

- **Household:** single person, family of four
- **Age:** child (6–12), young adult (18–30), older adult (65+)
- **Education:** domestic student, international student
- **Residential background:** first-time tourist, recent immigrant, long-term resident
- **Income:** low-, middle- and high-income residents
- **Religion:** Christian, Muslim and Hindu residents

### Human-written descriptions

**19 descriptions** from 15 different sources.

| Websites | Reddit |
|---|---|
| Wikipedia | r/india |
| Wikivoyage | r/delhi |
| Tripoto | r/newdelhi |
| TripAdvisor | r/howislivingthere |
| Britannica | |
| New Delhi Municipal Council | |
| Delhi Tourism – One Day Itinerary | |
| ActivityKidz | |
| Delhi Tourism – Spiritual Delhi | |
| Open Travel Guide | |
| HalalZilla | |

The two Delhi Tourism sources are merged for cosine similarity analysis, resulting in 14 sources.

### Provided datasets

The following four datasets are provided separately for LLM-generated and human-written descriptions.

| File | Content |
|---|---|
| `raw_descriptions.xlsx` | Source descriptions before entity extraction |
| `cleaned_descriptions.xlsx` | Cleaned descriptions and normalized entity lists |
| `place_names.csv` | Extracted and normalized geographic entities, including coordinates |
| `named_entities.csv` | Extracted and normalized non-geographic entities |

The raw LLM descriptions underwent initial text preprocessing, including the removal of LaTeX formatting and incomplete trailing sentences. Human source URLs are included in the cleaned description dataset.

## 4. Methodology

The workflow consists of five main steps:

1. **Text generation and collection:** LLM-generated descriptions are obtained using u:ai across different models, configurations and perspectives. Human-written descriptions are collected from websites and Reddit.

2. **Entity extraction and normalization:** Geographic and non-geographic entities are extracted using [GLiNER](https://github.com/urchade/GLiNER), followed by cleaning and normalization.

3. **Geocoding:** Normalized place names are geocoded using [Nominatim](https://nominatim.org/) and ArcGIS. Results are filtered to the Delhi study area.

4. **Spatial signature:** Frequency-weighted Gaussian kernel density estimation (KDE) is used to analyse the spatial distribution of place mentions.

5. **Semantic signature:** Jaccard similarity and cosine similarity are used to compare entity sets and text embeddings.

### Spatial signature

| Parameter | Value |
|---|---|
| Method | Gaussian KDE |
| Weighting | Place mention frequency |
| Bandwidth | 2,500 m |
| Cell size | 100 m |
| Coordinate system | UTM Zone 43N (EPSG:32643) |

### Semantic signature

| Measure | Description |
|---|---|
| Jaccard similarity | Overlap between sets of unique normalized place names or named entities |
| Cosine similarity | Similarity between 3,072-dimensional text embeddings generated with `text-embedding-3-large` |

## 5. Results

The repository contains **230 figures and 213 corresponding CSV files**, including KDE maps, similarity heatmaps, frequency tables and similarity matrices.

### Spatial signature

| Analysis | Maps | CSV |
|---|---:|---:|
| LLM KDE | 112 | 112 |
| Human KDE | 15 | 15 |
| **Total** | **127** | **127** |

### Semantic signature

| Analysis | Figures | CSV | Matrix size |
|---|---:|---:|---|
| LLM cross-perspective Jaccard | 18 | 1 | Combined table |
| LLM cross-perspective cosine | 18 | 18 | 16 × 16 |
| LLM cross-configuration cosine | 16 | 16 | 18 × 18 |
| Human Jaccard | 2 | 2 | 15 × 15 |
| LLM–human Jaccard | 32 | 32 | 18 × 15 |
| LLM–human cosine | 16 | 16 | 18 × 14 |
| Human–human cosine | 1 | 1 | 14 × 14 |
| **Total** | **103** | **86** | |

## 6. Repository Structure

```text
├── README.md
├── data/
│   ├── llm/
│   │   ├── descriptions/
│   │   │   ├── raw_descriptions.xlsx
│   │   │   └── cleaned_descriptions.xlsx
│   │   ├── place_names/
│   │   └── named_entities/
│   └── human/
│       ├── descriptions/
│       │   ├── raw_descriptions.xlsx
│       │   └── cleaned_descriptions.xlsx
│       ├── place_names/
│       └── named_entities/
└── results/
    ├── spatial_signature/
    │   ├── llm/
    │   │   ├── A_temperature_comparison/
    │   │   └── B_model_comparison/
    │   └── human/
    │       ├── websites/
    │       └── reddit_subreddits/
    └── semantic_signature/
        ├── llm/
        │   ├── cross_perspective_jaccard_index/
        │   ├── cross_perspective_cosine_similarity/
        │   └── cross_configuration_cosine_similarity/
        ├── human/
        ├── llm_human/
        │   ├── jaccard_index/
        │   └── cosine_similarity/
        └── human_human/
```

### Data dictionary

| Field(s) | Description |
|---|---|
| `description_id`, `mention_id` | Unique description and mention identifiers |
| `model`, `perspective` | LLM and assigned perspective |
| `temperature`, `reasoning_effort`, `repetition` | Generation settings |
| `source`, `human_source`, `source_url` | Human source information |
| `description` | Description text |
| `place_names`, `named_entities` | JSON lists of distinct normalized names |
| `place_name`, `entity_name` | Original extracted name |
| `normalized_name`, `entity_type` | Standardized name and entity category |
| `latitude`, `longitude` | WGS 84 coordinates in decimal degrees |

Description and mention datasets can be linked using `description_id`.

The repository contains source descriptions, final processed datasets and analysis results. Intermediate preprocessing files are not included.

The results describe textual representations of urban space, not observed activity or factual accuracy.
## 7. References, Data Sources and Tools

### References

- Government of NCT of Delhi. (2024). *[Economic Survey of Delhi 2023–24](https://delhiplanning.delhi.gov.in/sites/default/files/Planning/important-news/economic_survey_of_delhi_2023-24_english.pdf).*

- Karimi, M., Janowicz, K., Abbasi, O. R., Huang, Y., Liu, Z., Wang, S., Süß, A., & Fortacz-Lazan, A. (2026). *[Whose City Is It? Perspective-Dependent Urban Representations in Foundation Models](https://fm4urban.github.io/papers/607.pdf).* 1st Workshop on Foundation Models for Urban Analytics and Intelligence (FM4Urban 2026), ECML PKDD 2026.

- Superb_Sweet_6098. (2026, July 15). [City of extremes! If you know you know](https://www.reddit.com/r/NewDelhi/comments/1uwm6kh/comment/oxmj2bh/) [Comment on the post "What is delhi for you?"]. Reddit.

### Data Sources and Tools

| Component | Source / Tool |
|---|---|
| LLM-generated descriptions | u:ai – University of Vienna |
| Human-written descriptions | Websites and Reddit (source URLs provided in the dataset) |
| Entity extraction | [GLiNER](https://github.com/urchade/GLiNER) |
| Geocoding | [Nominatim](https://nominatim.org/) and ArcGIS |
| Text embeddings | OpenAI `text-embedding-3-large` |

## 8. License

The original datasets, figures and analysis results produced for this project are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), to the extent that the author holds the necessary rights.


No exclusive copyright is claimed over purely AI-generated
descriptions.

Human-written descriptions and other third-party material are
excluded from this license and remain subject to their respective
copyright, licensing terms and applicable conditions of use.

