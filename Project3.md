# CDS 303 Final Project 3
## Explainable Cluster Analysis of New York City Airbnb Listings

**Team members:** Seohyun Hong, Sieun Woo, Seoyoung Yun

The notebook contains the complete analysis, saved outputs, and instructions for running from the repository or as a standalone copy. [Project 3 notebook](Projects/Project3/CDS303_Final_Project3_Clustering_XAI.ipynb)

## 1. Research Question and Audience

How do NYC Airbnb listings differ in their surroundings, in the settings a host controls (nightly price, minimum stay, calendar availability, and guest capacity), and in their booking activity? Which of these characteristics vary together?

We focus on NYC hosts who manage one or a few listings and small-property managers who compare prices, minimum stays, and calendar availability. The profiles give hosts a way to identify listings with similar settings and surroundings.

## 2. Data Integration and PCA

The base is the September 14, 2026 Inside Airbnb NYC snapshot. Project 2 combined calendar data and nine other sources with the listing file. We joined listing-level calendar summaries and precomputed bus-stop counts by listing ID, calculated straight-line distances and nearby counts from listing coordinates, and joined median rent from the American Community Survey (ACS), the U.S. Census Bureau's ongoing household survey. ACS rent is reported by census tract, a small neighborhood-sized area defined by the Census Bureau, and we placed each listing in its tract using the Census Bureau's TIGER/Line boundary files. From PLUTO (Primary Land Use Tax Lot Output), the NYC Department of City Planning's lot-level building records, we used median floors and construction year within 200 m to characterize surroundings given approximate listing locations. We retained 29,918 unique listing rows. Because price was missing for 10,512 (35.1%), this analysis uses the 19,406 listings with positive reported prices. The data guide documents each source, join key, coverage window, and descriptive summary. [Data sources and join checks](DATA_SOURCES.md) · [Project 2 report](Project2.md) · [Published Project 2 exports](Projects/Project2/data/)

### Which variables enter PCA?

**Reported license and OSE status.** OSE is the NYC Mayor's Office of Special Enforcement, which runs the city's short-term rental registration. Project 2 PCA and Project 3 K-means use no OSE indicator or license status. Borough, room type, and host listing count are also held out. We use the license text to distinguish reported OSE numbers, reported exemptions, and other or unreported entries. We describe those categories after forming the clusters and one-hot encode them for the forest, so each category becomes its own 0/1 column. The categories describe listing text, with official status verification outside the analysis.

**Numeric measurements and discrete counts.** Distances, price, and rent have meaningful numeric differences. A museum count also measures a meaningful quantity, but it is discrete, right-skewed, and **47.9% of priced listings have zero museums within 1 km**. Its median is one and the maximum is 14. We keep this measure in the reference PCA because cultural amenities are relevant to the location question. Project 2 used `log1p` for museums and selected other skewed measures. This keeps zero and compresses large values. The transformation leaves the concentration at zero in place, so we measure the effect of including these counts below.

Bounded open-day counts, review-based estimated booked nights, and the bus-stop count enter in their original units before standardization. Price and minimum nights are capped at their 99th percentiles (USD 2,000 and 60 nights) before log transformation. We fill remaining gaps with medians on the transformed scale and standardize all 20 numeric features. PCA is a linear summary of the resulting covariation. Skew, shared zeros, correlated inputs, and the selection of measures still affect that summary. Review counts and estimated booked nights share a data source and interpretation. The full input summary specifies the treatment and distribution of each column. [20-input summary](Projects/Project3/tables/pca_input_summary.csv)

![Distribution of museum counts within 1 km of priced listings](Projects/Project3/figures/museum_count_distribution.png)

**Reference PCA handoff.** We match the Project 2 score rows by listing ID. PC1 reflects central amenities and density (29.79% of the variation), PC2 reflects estimated activity and shorter stays (13.15%), and PC3 contrasts lower- and higher-priced listings (9.98%). Nine scores explain **82.69%** cumulatively, the first number meeting the team's 80% target. We retain their original scales, giving greater weight to components with larger variance. In the notebook we reconstruct the transformations and verify the variance ratios and score values against the saved exports, allowing for a reversal of PCA signs.

## 3. Clustering Method and Evaluation

We followed CDS 303 Demo 07 by fitting Euclidean K-means and comparing both silhouette and within-cluster sum of squared distances (SSE). K-means gives each group a center that can be described using the Project 2 PCs. We used K-means++ initialization, which picks starting centers that are spread far apart so that K-means is less likely to settle on a poor solution, along with 10 starts per fit and seed 2025. Silhouettes use the same 3,000-listing sample at every *k*. SSE and cluster sizes use all priced listings.

| Clusters | Silhouette | SSE | Smallest cluster |
|---:|---:|---:|---:|
| 2 | 0.217 | 242,773 | 9,244 |
| 3 | 0.181 | 209,878 | 3,193 |
| **4** | **0.193** | **186,272** | **2,819** |
| 5 | 0.166 | 172,597 | 2,374 |
| 6 | 0.159 | 164,168 | 1,476 |
| 7 | 0.154 | 155,864 | 1,486 |
| 8 | 0.145 | 149,694 | 1,436 |

Two clusters give the highest silhouette. At two or three clusters, every group has a median minimum of 30 nights and zero median estimated booked nights. At four clusters, a group with a one-night median minimum and 255 median estimated booked nights emerges. Silhouette rises from three to four as the SSE gains begin to taper. At five clusters, a profile with a USD 582 median nightly price and a median of six museums within 1 km emerges. That profile offers a more detailed look at premium listings. The silhouette falls to 0.166, and the additional drop in SSE is smaller. Four clusters capture the main booking and location contrasts in a useful number of peer groups.

![Silhouette and SSE by K-means cluster count](Projects/Project3/figures/kmeans_selection.png)

### What the stability measures mean

Silhouette compares each listing's within-group distance with its distance to the closest alternative group. A value near zero suggests overlap. SSE measures squared spread around centers and falls with more clusters, so the decrease and usefulness of the groups matter. 

The **adjusted Rand index (ARI)** compares two partitions of the same listings. It counts agreement on which pairs are together or apart and adjusts for expected chance agreement. Cluster numbers themselves are arbitrary. An ARI of 1 means identical memberships, near 0 means chance-level agreement, and negative values represent less agreement than expected by chance. We use it to compare input choices, seeds, and algorithms.

The PC1–PC5 and PC1–PC9 four-cluster solutions agree closely (adjusted Rand index, or ARI, 0.971). A four-cluster Ward model, a hierarchical method that repeatedly merges the two groups whose merge adds the least within-group spread, agrees less with K-means on the same 2,000-listing sample (ARI 0.680). On the same 2,000 listings, both Ward and K-means give a higher silhouette at k = 4 than at k = 5 (Ward 0.180 vs. 0.169; K-means 0.194 vs. 0.166), and the two methods agree more at k = 4 (ARI 0.680) than at k = 5 (ARI 0.439). Three alternative K-means seeds (7, 42, and 303) yield ARIs of 0.988, 0.991, and 0.992 against the main run. The solution is consistent across these initializations and varies more across algorithms. The modest silhouette and visual overlap suggest approximate boundaries. PC1 and PC2 display about 42.9% of the original variance. The fitted clusters use nine dimensions. [Ward dendrogram](Projects/Project3/figures/ward_dendrogram.png)

![K-means clusters and centers on the first two PCs](Projects/Project3/figures/clusters_pc1_pc2.png)

### Sensitivity to museum and neighborhood counts

We refit PCA and K-means after removing the museum count and, in a separate check, seven neighborhood counts (other Airbnb listings, NYPD reports, restaurants, parks, museums, 311 residential noise complaints, and bus stops). Both checks retain nine PCs and four clusters, and use the same observations, K-means seed, and silhouette sample. They retain numeric activity and host measures such as reviews and open days. Comparing ARI on the same listings directly shows how the assignments change. Variance explained and silhouette describe the input and PC space of each fit.

| PCA inputs | Number of inputs | Variance explained by nine PCs | Silhouette in each fit | ARI vs. reference |
|---|---:|---:|---:|---:|
| Published full model | 20 | 82.69% | 0.193 | 1.000 |
| Omit museum count | 19 | 83.30% | 0.173 | 0.832 |
| Omit seven neighborhood counts | 13 | 91.12% | 0.158 | 0.331 |

Omitting museum count gives ARI **0.832** against the original labels, while omitting all seven neighborhood counts gives **0.331**. In both checks the group with the highest median estimated booking activity still has a one-night median minimum and 255 median estimated nights, with 3,064 and 3,327 listings, respectively. Those groups share a large part of their membership with the original short-stay group, with intersection-over-union of 89.0% and 72.0%. The wider count omission changes the overall partition substantially. Neighborhood counts contain relevant location information, and the four reference profiles are conditional on the selected feature set.

We retain the published specification as a **reference** for the four detailed peer profiles because it includes neighborhood density central to our research question. The sensitivity results limit how broadly we interpret the memberships and local price ranges. The short-stay pattern is evidence of a recurring contrast within these specifications. It does not establish a unique partition. [Sensitivity results](Projects/Project3/tables/pca_count_sensitivity.csv) · [Original-unit profiles for each check](Projects/Project3/tables/pca_count_sensitivity_profiles.csv)

## 4. Cluster Profiles

| Measure | Booked Short-Stay | Manhattan Core Monthly | Dense Residential Monthly | Outer-Borough Low-Density |
|---|---:|---:|---:|---:|
| Listings | 2,819 | 6,287 | 7,391 | 2,909 |
| Share of priced listings | 14.5% | 32.4% | 38.1% | 15.0% |
| Median nightly price | USD 287.00 | USD 316.53 | USD 112.40 | USD 127.53 |
| Median minimum nights | 1 | 30 | 30 | 30 |
| Share with 30+ night minimum¹ | 8.6% | 73.4% | 96.4% | 78.5% |
| Median open days, next 30 | 6 | 9 | 11 | 22 |
| Median reviews, past year | 29 | 0 | 0 | 0 |
| Estimated booked nights, past year (median / mean) | 255 / 233.6 | 0 / 44.5 | 0 / 41.9 | 0 / 64.2 |
| Median museums within 1 km | 1 | 4 | 0 | 0 |
| Median restaurants within 500 m | 77 | 326 | 56 | 10 |
| Median distance to subway | 0.30 km | 0.25 km | 0.33 km | 1.45 km |
| Median 311 noise complaints within 1 km | 1,954 | 1,490 | 2,220 | 493 |
| Median tract gross monthly rent | USD 2,141 | USD 3,090 | USD 1,930 | USD 1,927 |
| Median host listing count | 2 | 13 | 2 | 1 |
| Leading borough(s) | Brooklyn 45%, Manhattan 42% | Manhattan 96% | Brooklyn 59% | Queens 63% |

¹ Among listings with a recorded minimum. The notebook also shows 365-day availability, guest capacity, room-type shares, and license-text categories.

- **Booked Short-Stay.** The group combines a one-night median minimum with high estimated booking activity. Its USD 287 median nightly price is within about USD 30 of Manhattan Core even though its median tract rent is about USD 950 lower. Some 48.5% report an OSE number and 36.4% report an exemption in their listing text.
- **Manhattan Core Monthly.** Central amenities and higher prices characterize this group. About 70% are entire homes or apartments, and the median host portfolio is 13 listings. The typical minimum is 30 nights, and 26.6% of listings with a recorded minimum accept shorter stays.
- **Dense Residential Monthly.** The largest and lowest-priced group combines short subway distances with fewer museums and restaurants than Manhattan Core. It has the highest median count of nearby 311 residential noise complaints and the largest share of 30+ night minimums.
- **Outer-Borough Low-Density.** Mostly in Queens, this group has the fewest nearby restaurants, more distant subway service, and the most open calendar days. Its mean estimated booked nights are higher than in the other two 30-night-median profiles, although the median is zero in all three.

The heatmap shows departures from the priced-sample average. The location plot shows how the short-stay group overlaps with other rental profiles in the city. [Original-unit box plots](Projects/Project3/figures/cluster_boxplots.png)

![Mean standardized original variables by cluster](Projects/Project3/figures/cluster_profile_heatmap.png)

![Spatial distribution of the four clusters across New York City](Projects/Project3/figures/cluster_map.png)

## 5. Random Forest Classification

Following CDS 303 Demo 03, we used K-means labels as the prediction target. A Random Forest can capture nonlinear relationships, such as short minimum stays occurring together with many reviews. We used 20 original measurements behind PCA, plus borough, room type, host listing count, and the reported license category. We one-hot encoded categories and fit median imputation on the training rows. We excluded IDs, coordinates, tract IDs, PCA scores, and fields derived from membership.

We used a 70/30 stratified split (13,584 training and 5,822 test listings), seed 42, 100 trees, square-root feature subsampling, and a minimum of five training listings per leaf. We compared the main model with the majority baseline and an otherwise identical forest that uses only the four supplementary fields.

**What the metrics measure.** Accuracy counts the share of all matching labels. Recall is the share of listings in a given profile correctly assigned to it. Balanced accuracy averages the four recalls with equal weight because group sizes differ. Always guessing the largest group gets every example in that group right and none of the other three, producing 25.0% balanced accuracy. Precision asks what share of a label's predictions were right. F1 combines precision and recall, and macro F1 averages the four per-profile scores equally.

| Model | Test accuracy | Balanced accuracy |
|---|---:|---:|
| Majority class | 38.1% | 25.0% |
| Supplementary fields only | 76.2% | 74.2% |
| **Main Random Forest** | **95.6%** | **94.5%** |

| Profile | Precision | Recall | F1 | Test listings |
|---|---:|---:|---:|---:|
| Booked Short-Stay | 0.961 | 0.902 | 0.930 | 846 |
| Manhattan Core Monthly | 0.971 | 0.962 | 0.966 | 1,886 |
| Dense Residential Monthly | 0.942 | 0.981 | 0.961 | 2,217 |
| Outer-Borough Low-Density | 0.961 | 0.935 | 0.948 | 873 |
| Macro average | 0.959 | 0.945 | 0.951 | 5,822 |

The two most common errors were Manhattan Core listings predicted as Dense Residential (52 cases) and Outer-Borough listings predicted as Dense Residential (49). Booked Short-Stay had the lowest recall. Because PCA and clustering used the full sample and the forest includes many of the same measurements, these scores measure reconstruction of this snapshot's labels.

![Test-set confusion matrix for the main Random Forest](Projects/Project3/figures/confusion_matrix.png)

### Train-only fit check

As a separate check, we split the listings before estimating caps and imputation medians or fitting the scaler, PCA, K-means centers, and forest. We assigned test listings to the nearest fixed training centers and compared those labels with the test predictions. The settings of nine PCs and four clusters were already set in the exploratory work.

The train-only replay reaches **95.9% accuracy** and **95.1% balanced accuracy** on 5,822 test listings. Its largest-training-group baseline is 37.1% accuracy and 25.0% balanced accuracy. This uses a different split and labels, so the check addresses a different evaluation question from the main forest. Both scores concern labels constructed by K-means on one snapshot. The main forest is used for SHAP because it explains the reference profiles. [Train-only results](Projects/Project3/tables/train_only_holdout.csv)

## 6. SHAP Analysis

TreeExplainer used a fixed sample of 1,000 test listings. We checked that baseline probabilities plus class-specific SHAP contributions reconstruct the forest's predicted probabilities. The global chart adds mean absolute contributions across the four classes. Museums within 1 km (0.203), reviews in the past year (0.197), restaurants within 500 m (0.170), surrounding building floors (0.134), and nearby Airbnbs (0.114) lead the ranking. These represent the central-location and booking-activity patterns from PCA.

![Global SHAP importance stacked by class](Projects/Project3/figures/shap_global_bar.png)

### Booked Short-Stay

High review counts, more estimated booked nights, and shorter minimum stays increase the model's probability for the group. Reported license fields contribute a smaller signal. Inside Airbnb uses reviews to estimate booked nights, so the top two measurements convey related information.

![SHAP beeswarm for Booked Short-Stay](Projects/Project3/figures/shap_booked_short_stay.png)

### Manhattan Core Monthly

More museums and restaurants and taller surrounding buildings raise predicted membership. The Manhattan borough indicator also contributes even though borough was held out of PCA. High review counts tend to lower the model's probability for this profile, consistent with some highly reviewed Manhattan listings falling in the short-stay group.

![SHAP beeswarm for Manhattan Core Monthly](Projects/Project3/figures/shap_manhattan_core_monthly.png)

### Dense Residential Monthly

Low museum, restaurant, and review counts favor the group, as do lower prices. Both monthly profiles rank museums first, with opposite directional patterns. This helps explain how the model distinguishes dense residential areas with subway access from the areas with more central amenities.

![SHAP beeswarm for Dense Residential Monthly](Projects/Project3/figures/shap_dense_residential_monthly.png)

### Outer-Borough Low-Density

Longer subway distance is the strongest contribution for this group. Fewer restaurants, nearby Airbnbs, NYPD reports, and 311 noise complaints also tend to favor it. These patterns align with its longer median subway distance and lower counts of nearby establishments and recorded events.

![SHAP beeswarm for Outer-Borough Low-Density](Projects/Project3/figures/shap_outer_borough_low_density.png)

The profile table shows differences in posted prices. Location and reviews have higher overall attribution in the reference forest. Museum count is both a reference clustering input and a forest predictor, so its SHAP rank describes the model rather than independently verifying the clusters. The count-omission analysis checks membership separately. Attribution explains how the forest reproduces memberships. Correlated measurements can share attribution, so individual ranks do not measure independent effects.

### A closer look at museum counts in the two monthly profiles

Manhattan Core has a median of four museums nearby and Dense Residential has a median of zero. Within the same SHAP sample of 1,000 test listings, we compared the average contribution of the museum feature for the zero-museum and four-or-more groups. The table includes listings from all four profiles and reports changes in the model’s predicted probabilities relative to the class baselines.

| Museums within 1 km | Listings | Manhattan Core (percentage points) | Dense Residential (percentage points) |
|---|---:|---:|---:|
| 0 museums | 486 | -9.3 | +7.3 |
| 4+ museums | 214 | +13.7 | -10.8 |

For listings with at least four museums nearby, the museum feature contributes **+13.7 percentage points** on average for Manhattan Core and **−10.8 points** for Dense Residential. With zero museums, the directions reverse (−9.3 and +7.3 points). The medians describe the groups, and these signs show how the same measurement helps the forest distinguish the groups. The averages compare listings observed in different settings, so they do not estimate an effect of changing the museum count.

## 7. Findings and Implications for Hosts

1. **Booking activity and minimum stay identify a profile that crosses boroughs.** The highest-activity profile includes listings in both Brooklyn and Manhattan and has a one-night median minimum. Its typical price is close to Manhattan Core despite different tract rents.
2. **Surroundings distinguish three other profiles with different prices and transit access.** Manhattan Core, Dense Residential, and Outer-Borough Low-Density have median nightly prices of USD 316.53, USD 112.40, and USD 127.53, respectively.
3. **Calendar availability and estimated bookings each add context.** Outer-Borough has the most open dates and a higher mean estimate of past bookings than the other 30-night-median groups. Its zero median shows that the higher mean is concentrated in part of the group.

### Research question and practical use

The study describes how surroundings, host settings, and booking activity estimates occur together within the priced NYC snapshot. The short-stay group contains Brooklyn and Manhattan listings. Its combination of a short minimum stay and higher estimated activity appears across the count specifications. The larger changes after removing neighborhood counts show that the location profiles depend more broadly on the neighborhood information available to the model.

A host can use the reference profiles as a starting point and then compare a narrower set of listings that share room type, borough, stay rule, and transit access. Read the resulting price range as a snapshot of posted prices. The analysis measures associations. Evaluating whether a change to a policy or price increases a host's bookings requires data over time and a design that accounts for other changes.

### Worked example: choosing peers for a Queens private room

Consider a Queens host offering a private room with a 30-night minimum at a location at least 1 km from the subway. We first looked at the full Outer-Borough Low-Density profile, then retained Queens private rooms within that profile with a minimum stay of at least 30 nights and the same subway-distance threshold.

| Comparison set | Listings | 25th percentile (USD) | Median (USD) | 75th percentile (USD) |
|---|---:|---:|---:|---:|
| All Outer-Borough Low-Density | 2,909 | 81.20 | 127.53 | 195.83 |
| Comparable Queens private rooms | 450 | 56.14 | 75.25 | 114.00 |

The 450 comparable listings have a median posted nightly price of **USD 75.25** and a middle 50% of **USD 56.14–114.00**. Even the peer group’s 75th percentile is below the full profile’s median of USD 127.53. The profile helps choose a starting group, and matching room type, stay rules, and location makes the price comparison more relevant. The range describes posted prices in this snapshot.

A Brooklyn host can follow the same procedure in the Dense Residential profile and compare availability and prices among listings with similar room type and capacity. These comparisons answer which characteristics occur together. Estimating the effect of changing a price or stay rule would require observing changes over time.

## 8. Limitations and Future Work

- **Coverage and measures.** Price is missing for 35.1% of listings. Booked nights are review-based estimates and may undercount longer stays. Calendar blocks and bookings both reduce recorded availability. Supplementary records cover different periods, listing locations are approximate, and 311 and NYPD counts represent reported events. Estimated booked nights are also capped: 255 is the highest value in the data, and 14.1% of priced listings have exactly 255, so the Booked Short-Stay median (255) marks the ceiling of the estimate rather than an exact count.
- **PCA and clustering.** Standardization and logs do not remove shared zeros or correlations. Silhouette indicates overlap. The broader count-omission check substantially changes membership across the reference profiles, so their group sizes and price summaries are conditional on the chosen measurements.
- **Classification and SHAP.** The main forest uses measurements related to the original clustering and learns labels constructed before the split. The train-only check freezes all fitted components before predicting test labels, and both checks describe agreement with algorithmic labels in one snapshot. The SHAP plots explain the reference forest, and correlated inputs can share attribution.
- **Next steps.** Track listing IDs across snapshots to see whether price ranges and profile sizes persist by season and borough. Use observed bookings or host calendar records where available to separate booked dates from blocked dates. Freeze the original preprocessing and centers before assigning listings from a later snapshot.

## References

- CDS 303 course materials. Week 4 ensemble methods, Week 11 dimensionality reduction, Week 13 cluster analysis, Demo 03 (Random Forest), Demo 06 (PCA), and Demo 07 (cluster analysis).
- Alvarez-Garcia, M., Ibar-Alonso, R., & Arenas-Parra, M. (2024). A comprehensive framework for explainable cluster analysis. *Information Sciences*, 663, 120282. [Article](https://doi.org/10.1016/j.ins.2024.120282)
- Alvarez-Garcia, M., Arenas-Parra, M., & Ibar-Alonso, R. (2024). Uncovering student profiles. An explainable cluster analysis approach to PISA 2022. *Computers & Education*, 223, 105166. [Article](https://doi.org/10.1016/j.compedu.2024.105166)
- Inside Airbnb. New York City listings and calendar data. [Data access](https://insideairbnb.com/get-the-data/)

## Generative AI Use Statement

OpenAI ChatGPT/Codex assisted with drafting and revising notebook code, designing and running the PCA sensitivity and train-only checks, verifying outputs, and editing the report, data documentation, and README. This disclosure covers the original AI-assisted drafting and the feedback revision. The team is responsible for the final analysis, interpretation, and submission.
