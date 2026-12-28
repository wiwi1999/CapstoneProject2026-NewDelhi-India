# New Delhi, India – Spatial and Semantic Signatures

**Author:** Verena Damiani  
**University:** University of Vienna  
**Course:** 2026W 290706-1 Capstone Project

This project compares spatial and semantic signatures in LLM-generated and human-written descriptions of New Delhi, India. The dataset comprises 1,440 LLM-generated descriptions based on 18 model configurations, 16 perspectives and five repetitions, as well as 19 human-written descriptions from 15 different sources.

## 1. Study Area

*“City of extremes! If you know you know.”* ([Superb_Sweet_6098, 2026](https://www.reddit.com/r/NewDelhi/comments/1uwm6kh/comment/oxmj2bh/))

New Delhi, India's capital, forms part of the wider National Capital Territory (NCT) of Delhi, while the National Capital Region (NCR) extends beyond its administrative boundaries. As Delhi and New Delhi are often used interchangeably, the spatial analysis covers the entire NCT. (National Capital Region Planning Board [NCRPB], n.d.)

Delhi's socioeconomic inequalities, cultural and religious diversity, and contrasting urban environments make it a particularly interesting case study for perspective-dependent analysis.

## 2. Results

The repository contains **230 figures and 213 CSV files**, including KDE maps, similarity heatmaps, frequency tables and similarity matrices.

| Analysis | Results |
|---|---|
| Spatial signature – LLM | [Temperature comparison](results/spatial_signature/llm/A_temperature_comparison/) · [Model comparison](results/spatial_signature/llm/B_model_comparison/) |
| Spatial signature – Human | [Websites](results/spatial_signature/human/websites/) · [Reddit subreddits](results/spatial_signature/human/reddit_subreddits/) |
| Semantic signature – LLM | [Cross-perspective Jaccard](results/semantic_signature/llm/cross_perspective_jaccard_index/) · [Cross-perspective cosine](results/semantic_signature/llm/cross_perspective_cosine_similarity/) · [Cross-configuration cosine](results/semantic_signature/llm/cross_configuration_cosine_similarity/) |
| Semantic signature – Human | [Jaccard similarity](results/semantic_signature/human/) · [Cosine similarity](results/semantic_signature/human_human/) |
| LLM–human comparison | [Jaccard similarity](results/semantic_signature/llm_human/jaccard_index/) · [Cosine similarity](results/semantic_signature/llm_human/cosine_similarity/) |

## 3. Data

### LLM-generated descriptions

The descriptions were generated using u:ai, the University of Vienna's AI platform.

**1,440 descriptions** based on 18 model configurations, 16 perspectives and five repetitions.

| Model | Temperature | Reasoning effort | Token limit | Configs. |
|---|---|---|---:|---:|
| GPT-5.5 | 0, 0.5, 1, 1.5 | None | 500 | 4 |
| GPT-5.5 | — | Low, Medium | 500 | 2 |
| GPT-5.5 | — | High, XHigh | 1,500 | 2 |
| Claude Opus 4.8 | — | Low, Medium | 500 | 2 |
| Claude Opus 4.8 | — | High, XHigh | 1,500 | 2 |
| Gemini 3.5 Flash | — | Minimal, Low, Medium | 1,500 | 3 |
| Gemini 3.5 Flash | — | High | 2,500 | 1 |
| Mistral Large 3 | — | — | 500 | 1 |
| Sonar Reasoning Pro | — | — | 500 | 1 |
| **Total** | | | | **18** |

Six missing GPT-5.5 descriptions with XHigh reasoning effort had to be regenerated.

The 16 perspectives cover different demographic, socioeconomic, residential and religious backgrounds:

- **Household:** single person, family of four
- **Age:** child (6–12), young adult (18–30), older adult (65+)
- **Education:** domestic student, international student
- **Residential background:** first-time tourist, recent immigrant, long-term resident
- **Income:** low-, middle- and high-income residents
- **Religion:** Christian, Muslim and Hindu residents

### Human-written descriptions

**19 descriptions from 15 different sources.**

| Perspective | Sources |
|---|---|
| General perspective | Wikipedia, Wikivoyage, Britannica |
| Tourist perspective | Tripoto, TripAdvisor, Delhi Tourism, New Delhi Municipal Council |
| Specific perspectives | ActivityKidz, Open Travel Guide, Delhi Tourism – Spiritual Delhi, HalalZilla |
| Community discussions | r/india, r/delhi, r/newdelhi, r/howislivingthere |

The more specific sources cover places for children, nightlife hotspots, spiritual places and places for Muslim travellers. Reddit discussions include local recommendations, places to hang out and less tourist-oriented places.

The two Delhi Tourism sources are merged for cosine similarity analysis, resulting in 14 sources.

## 4. Methodology

The workflow has five main steps:

1. **Text generation and collection:** LLM-generated descriptions obtained using u:ai and human-written descriptions collected from websites and Reddit.
2. **Entity extraction and normalization:** Geographic and non-geographic entities extracted using [GLiNER](https://github.com/urchade/GLiNER), followed by cleaning and normalization.
3. **Geocoding:** Normalized place names geocoded using [Nominatim](https://nominatim.org/) and ArcGIS. Results filtered to the Delhi study area.
4. **Spatial signature:** Frequency-weighted Gaussian kernel density estimation (KDE) to analyse the spatial distribution of place mentions.
5. **Semantic signature:** Jaccard similarity and cosine similarity to compare entity sets and text embeddings.

### Spatial signature

| Parameter | Value |
|---|---|
| Method | Gaussian KDE |
| Weighting | Place mention frequency |
| Bandwidth | 2,500 m |
| Cell size | 100 m |

### Semantic signature

| Measure | Description |
|---|---|
| Jaccard similarity | Overlap between sets of unique normalized place names or named entities |
| Cosine similarity | Similarity between text embeddings generated with `text-embedding-3-large` |

## 5. Challenges and Limitations

### Human data collection

- **Coverage of perspectives:** Tourist-oriented narratives dominate the human dataset, while descriptions representing specific demographic and socioeconomic groups were more difficult to find.
- **Geographic ambiguity:** Delhi and New Delhi are often used interchangeably, making it difficult to clearly define the geographical extent referred to in the descriptions.
- **Limited validation:** Due to my limited knowledge of the city, it was difficult to assess the plausibility and representativeness of the human narratives.

### LLM data collection

- **Gemini responses:** Some Gemini 3.5 Flash responses were very short or difficult to understand.
- **Incomplete sentences:** Many outputs contained incomplete trailing sentences, which were removed during preprocessing.
- **Missing outputs:** Six GPT-5.5 outputs with XHigh reasoning effort were missing and had to be regenerated.
- **Token limits:** Differences in token limits and reasoning configurations could influence description length, the amount of information provided and the number of extracted entities.

### Entity extraction, normalization and geocoding

- **Limited local knowledge:** As I am not familiar with Delhi, identifying alternative names, spelling variations, incorrect entities and ambiguous place names was challenging. Some errors in normalization and geocoding may therefore remain.

### Spatial and semantic analysis

- **Differences in description length:** The descriptions vary  in length and, consequently, in the number of extracted entities. This is particularly relevant for Jaccard similarity, as differences in entity set sizes can lead to lower similarity scores even when a large proportion of the entities in the shorter description is also mentioned in the longer description.

## 6. Repository Structure

```text
├── README.md
├── data/
│   ├── llm/
│   │   ├── descriptions/
│   │   │   ├── raw_descriptions.xlsx
│   │   │   └── cleaned_descriptions.xlsx
│   │   ├── place_names/
│   │   │   └── place_names.csv
│   │   └── named_entities/
│   │       └── named_entities.csv
│   └── human/
│       ├── descriptions/
│       │   ├── raw_descriptions.xlsx
│       │   └── cleaned_descriptions.xlsx
│       ├── place_names/
│       │   └── place_names.csv
│       └── named_entities/
│           └── named_entities.csv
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

- `data/`: Source descriptions and final processed datasets, provided separately for LLM-generated and human-written descriptions.
  - `descriptions/`: Raw and cleaned descriptions, including normalized entity lists.
  - `place_names/`: Extracted and normalized geographic entities, including coordinates.
  - `named_entities/`: Extracted and normalized non-geographic entities.
- `results/`: Figures and corresponding CSV files.
  - `spatial_signature/`: KDE maps and place mention frequency tables for different LLM configurations, perspectives and human sources.
  - `semantic_signature/`: Jaccard and cosine similarity analyses across perspectives, model configurations and human sources, including comparisons between LLM-generated and human-written descriptions.

Intermediate preprocessing files are not included.

The repository contains source descriptions, final processed datasets and analysis results. Intermediate preprocessing files are not included.

## 7. License

The original datasets, figures and analysis results produced for this project are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), to the extent that the author holds the necessary rights.

No exclusive copyright is claimed over purely AI-generated descriptions.

Human-written descriptions and other third-party material are excluded from this license and remain subject to their respective copyright, licensing terms and applicable conditions of use.

## 8. References
   
Superb_Sweet_6098. (2026, July 15). City of extremes! If you know you know [Comment on the post "What is delhi for you?"]. Reddit.

National Capital Region Planning Board. (n.d.). NCR constituent areas. https://www.ncrpb.nic.in/ncrconstituent.html
