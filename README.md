# CDS 303 Final Project: Explainable Cluster Analysis of New York City Airbnb Listings

**Team members:** Seohyun Hong, Sieun Woo, Seoyoung Yun

## Project Overview
We apply a four-step explainable cluster analysis framework (preprocessing → dimensionality reduction → clustering → classification for explainability) to New York City Airbnb listing data. Our goal is not only to group listings into profiles but also to explain *what characterizes* each profile, using a classifier trained on the resulting cluster labels.

## Research Question
> How do NYC Airbnb listings differ in their surroundings (nearby restaurants, museums, parks, transit, airports, competing Airbnb listings, building type, local rent, NYPD reports, and 311 noise complaints), in the settings a host controls (nightly price, minimum stay, calendar availability, and guest capacity), and in their booking activity (reviews and estimated booked nights in the past year), and which of these characteristics vary together?

## Dataset
| Item | Details |
|---|---|
| Name | Inside Airbnb – New York City Listings |
| Snapshot | September 14, 2026 |
| Source | [insideairbnb.com/get-the-data](https://insideairbnb.com/get-the-data/) |
| File | `listings.csv.gz` (detailed listings) |
| Size | 29,918 listings × 90 variables |
| Unit of analysis | One Airbnb listing |

The dataset describes each listing's location (borough, neighbourhood, coordinates), property and room type, nightly price, availability over the next 30–365 days, minimum-stay rules, host information, and review activity and scores. Thirteen columns are entirely empty in this snapshot, and `price` is missing for about 35% of listings, so data preparation is a key part of the project.

We studied which neighborhood characteristics, host settings, and signs of booking activity occur together in NYC Airbnb listings. Our audience is hosts who manage one or a few listings and compare prices, stay rules, and calendar availability with similar listings.

Project 2 joined the September 14, 2026 Inside Airbnb snapshot with ten supplementary datasets and produced the PCA scores. Project 3 used the nine retained scores to form four profiles from **19,406 priced listings**. A Random Forest reproduced the profile labels and TreeSHAP explained its predictions.

The feedback revision documents the joins and distributions, clarifies where reported license status enters the analysis, and fits two alternatives to check the effect of including neighborhood counts in PCA. The short-stay, high-estimated-activity pattern appears in both alternatives. Membership across all four groups is more sensitive when seven neighborhood counts are removed.

## Reports, notebooks, and data

| Stage | Report and notebook |
|---|---|
| Project 0 · Explore the starting data | [Project 0 notebook](Projects/Project0_Airbnb.ipynb) |
| Project 1 · Select variables | [Project 1 report](Project1.md) · [Notebook](Projects/Project1_Airbnb.ipynb) |
| Project 2 · Integrate data and apply PCA | [Project 2 report](Project2.md) · [Notebook](Projects/Project2/CDS303_Final_Project2_Final_Demo06.ipynb) |
| Project 3 · Build and explain profiles | [Revised Project 3 report](Project3.md) · [Executed notebook](Projects/Project3/CDS303_Final_Project3_Clustering_XAI.ipynb) |

[Data source inventory, join rules, and descriptive statistics](DATA_SOURCES.md) · [Repository data folder](data/) · [Published Project 2 analysis CSVs](Projects/Project2/data/)

## Reproduce Project 3

1. Clone or download this team repository with its folder structure.
2. Install the dependencies with `python -m pip install notebook numpy pandas scipy scikit-learn matplotlib seaborn "shap>=0.47"`.
3. Open the [Project 3 notebook](Projects/Project3/CDS303_Final_Project3_Clustering_XAI.ipynb) and choose **Run All**. Start from the repository root or from `Projects/Project3/`. The notebook uses the published Project 2 CSVs `airbnb_integrated_part1.csv`, `pca_scores.csv`, and `pca_explained_variance.csv`. For a standalone notebook copy, place the same three CSVs in a `data/` folder next to the notebook.
4. The notebook recreates the [plots](Projects/Project3/figures/) and [summary tables](Projects/Project3/tables/). For source files and how Project 2 built the CSVs, use the [data documentation](DATA_SOURCES.md#access-and-reproducibility).

Saved outputs were checked with Python 3.13.9, NumPy 2.3.5, pandas 2.3.3, SciPy 1.18.1, scikit-learn 1.9.1, Matplotlib 3.11.2, seaborn 0.13.2, and SHAP 0.53.0.

## Generative AI use

OpenAI ChatGPT/Codex assisted with drafting and revising notebook code, designing and running the PCA sensitivity and train-only checks, verifying outputs, and editing the report, data documentation, and README. This disclosure covers the original AI-assisted drafting and the feedback revision. The team is responsible for the final analysis, interpretation, and submission.

