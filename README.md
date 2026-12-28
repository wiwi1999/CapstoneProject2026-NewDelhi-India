<<<<<<< HEAD
# New Delhi, India – Spatial and Semantic Signatures

**2026W 290706-1 Capstone Project | University of Vienna**

This class project applies ideas and the workflow from *Perspective-Dependent Representation of Urban Regions in Foundation Models* to compare LLM-generated and human-written descriptions of New Delhi, India.

## Data

### LLM-generated descriptions

**1,440 descriptions** = 18 model configurations × 16 perspectives × 5 repetitions.

| Model | Temperature | Reasoning effort | Configs. |
|---|---|---|---:|
| GPT-5.5 | 0, 0.5, 1, 1.5 | None | 4 |
| GPT-5.5 | — | Low, Medium, High, XHigh | 4 |
| Claude Opus 4.8 | — | Low, Medium, High, XHigh | 4 |
| Gemini 3.5 Flash | — | Minimal, Low, Medium, High | 4 |
| Mistral Large 3 | — | — | 1 |
| Sonar Reasoning Pro | — | — | 1 |

A dash indicates an unspecified or inapplicable setting.

**Perspectives:** single person, family of four, domestic student, international student, child (6–12), young adult (18–30), older adult (65+), first-time tourist, recent immigrant, long-term resident, low-, middle- and high-income residents, and Christian, Muslim and Hindu residents.

### Human-written descriptions

**19 non-empty descriptions** collected from the following sources:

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

Original source URLs are included in `data/human/descriptions/descriptions.xlsx`. The two Delhi Tourism source labels are merged in the cosine similarity analysis, yielding 14 sources instead of 15.

The final mention datasets contain 32,334 LLM and 1,235 human place mentions, and 14,395 LLM and 697 human named entity mentions.

## Methodology

- **Entity extraction:** GLiNER (named entity recognition), followed by cleaning and normalization using final normalization dictionaries.
- **Geocoding:** Nominatim (OpenStreetMap) and ArcGIS; filtered results within the Delhi study area.
- **Spatial signature:** Frequency-weighted Gaussian kernel density estimation (KDE), with a 2,500 m bandwidth and 100 m cell size in UTM Zone 43N (EPSG:32643).
- **Semantic signature:** Jaccard similarity between normalized entity sets and cosine similarity between text embeddings generated with `text-embedding-3-large`.

### Similarity measures

- **Jaccard index:** |A ∩ B| / |A ∪ B| on sets of unique normalized place names or named entities (0 = no overlap, 1 = identical). For the LLM–LLM comparisons, pairs involving empty entity sets are excluded from the mean.
- **Cosine similarity:** Calculated using 3,072-dimensional embeddings of complete descriptions. Texts exceeding 8,000 tokens are split into chunks, averaged using token-count weights and normalized again. Human texts are aggregated by source.
- **LLM–LLM cosine heatmaps:** Diagonal cells are the mean over the 10 distinct repetition pairs; off-diagonal cells are the mean over 25 comparisons.
- **LLM–Human cosine heatmaps:** Each cell is the mean over five repetitions for one perspective, model configuration and human source.

## Repository structure

```text
├── README.md
├── data/
│   ├── llm/
│   │   ├── descriptions/
│   │   ├── place_names/
│   │   └── named_entities/
│   └── human/
│       ├── descriptions/
│       ├── place_names/
│       └── named_entities/
└── results/
    ├── spatial_signature/
    │   ├── llm/
    │   └── human/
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

## Results

| Analysis | Figures | CSV | Matrix size |
|---|---:|---:|---|
| LLM KDE | 112 | 112 | — |
| Human KDE | 15 | 15 | — |
| LLM cross-perspective Jaccard | 18 | 1 | Combined table |
| LLM cross-perspective cosine | 18 | 18 | 16 × 16 |
| LLM cross-configuration cosine | 16 | 16 | 18 × 18 |
| Human Jaccard | 2 | 2 | 15 × 15 |
| LLM–human Jaccard | 32 | 32 | 18 × 15 |
| LLM–human cosine | 16 | 16 | 18 × 14 |
| Human–human cosine | 1 | 1 | 14 × 14 |
| **Total** | **230** | **213** | |

## Data dictionary

| Fields | Description |
|---|---|
| `description_id`, `mention_id` | Description and individual mention identifiers. Join tables using `description_id`. |
| `model`, `perspective` | LLM identifier and assigned perspective. |
| `temperature`, `reasoning_effort`, `repetition` | Generation settings and repetition number. |
| `source`, `human_source`, `source_url` | Human source category, website/subreddit and URL. |
| `description` | Description text used in the analysis. |
| `place_names`, `named_entities` | JSON lists of distinct normalized names per description. |
| `place_name`, `entity_name` | Original extracted name. |
| `normalized_name`, `entity_type` | Final standardized name and entity category. |
| `latitude`, `longitude` | WGS 84 coordinates in decimal degrees. |

LLM = large language model; KDE = kernel density estimation; T = temperature; R = reasoning effort; XHigh = extra high. The description files retain the cleaned texts used in the analysis. Results describe textual representations, not observed activity or factual accuracy.

## Sources and tools

- Background paper: *Perspective-Dependent Representation of Urban Regions in Foundation Models*.
- Entity extraction: [GLiNER](https://github.com/urchade/GLiNER).
- Geocoding: [Nominatim](https://nominatim.org/) and ArcGIS.
- Text embeddings: OpenAI `text-embedding-3-large`.
- Human descriptions: source-specific URLs are provided in the dataset.
=======
# CapstoneProject2026-NewDelhi-India
Capstone Project 2026: Analysis of spatial and semantic signatures in descriptions of New Delhi, India, generated by large language models and written by humans, using named entity recognition, geocoding, kernel density estimation, Jaccard similarity and text embeddings.
>>>>>>> 0ed8c7752ef99c3dec32144b3c70230fc6883e81
