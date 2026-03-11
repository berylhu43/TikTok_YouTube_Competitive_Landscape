[README.md](https://github.com/user-attachments/files/25887032/README.md)
# Short-Video Performance Analytics: TikTok vs YouTube Shorts

> *Data Science for Algorithmic Marketing — Final Project*
> Allen Wu · Yuxuan Hu

---

## Overview

A data science analysis of **48,079 short-form videos** across TikTok and YouTube Shorts, spanning 30 countries (Jan–Aug 2025). This project benchmarks platform performance, discovers audience archetypes through clustering, and tests whether content features can predict engagement.

**Research Questions**
1. How do TikTok and YouTube Shorts differ across key engagement KPIs?
2. What distinct audience segments exist on each platform — and how should marketers reach them?
3. Do content features (duration, timing, genre) predict engagement, or is performance driven by platform algorithm?

---

## Dataset

- **Source:** [Kaggle — YouTube/TikTok Trends Dataset](https://www.kaggle.com/)
- **Size:** 48,079 rows × 58 columns
- **Coverage:** 30 countries, Jan–Aug 2025
- **Features:** Content attributes (genre, upload timing, video duration) + engagement metrics (views, likes, shares, completion rate, etc.)
- **Note:** This is a curated and simulated dataset designed to reflect realistic short-form video trends. The synthetic nature explains the near-zero predictive model performance (see Limitations).


---

## Methods

### 1. Exploratory Data Analysis
- Platform and geographic distribution (60% TikTok / 40% YouTube, 30 countries)
- KDE analysis of engagement metrics across platforms
- Genre distribution and upload timing pattern analysis

### 2. Competitive Benchmarking
- Head-to-head comparison across 8 KPIs (Mann-Whitney U, p < 0.001)
- Traffic source breakdown (ForYou vs Home/Search)
- Creator performance scatter analysis

### 3. Market Segmentation (K-Means Clustering)
- Clustered independently per platform to avoid cross-platform confounding
- **Features:** `completion_rate`, `share_rate`, `comment_ratio`, `save_rate`, `log_velocity`, `like_dislike_ratio`
- **Excluded:** `engagement_rate` and `like_rate` (r = 0.99 with ER — data leakage)
- **Scaling:** StandardScaler per platform
- **K selection:** Elbow + Silhouette analysis → K=5 chosen for marketing interpretability
- **Validation:** PCA 2D projection confirms meaningful cluster separation

### 4. Predictive Modelling
- **Models:** OLS, Random Forest, XGBoost
- **Target:** `log(engagement_rate)`
- **Feature set:** 12 pre-upload features only (duration, emoji, title length, timing, genre/region categoricals)
- **Excluded:** `like_rate`, `share_rate`, `comment_ratio`, `save_rate` (direct components of target — leakage)
- **Split:** 80/20 train-test, per platform

---

## Key Findings

| Finding | Detail |
|---|---|
| **TikTok outperforms on engagement** | ER 9.2% vs 5.1% (+80%); completion rate 67.6% vs 57.4%. Median views are statistically tied (~60K). |
| **YouTube leads on watch time** | 23.5s vs 20.4s; content has longer trend shelf-life. |
| **Discovery models are structurally different** | TikTok: 61% ForYou (algorithm-led). YouTube: Home + Search (intent-driven). |
| **10 audience archetypes identified** | 5 per platform — each requires a distinct content and distribution strategy. |
| **Content features cannot predict engagement** | Test R²≈0 across all models and platforms. Platform algorithm dominates. |

### TikTok Archetypes
| Cluster | Name | Share | Key Trait |
|---|---|---|---|
| C0 | Loyal Fan Base | 11.3% | Highest like/dislike ratio; following feed |
| C1 | Passive Scroller | 28.6% | Lowest completion; hook-critical |
| C2 | High-Engagement Viral | 18.3% | Highest ER (12.23%); algorithm sweet spot |
| C3 | Silent Binge-Watcher | 29.1% | Highest completion; low interaction |
| C4 | Save-Worthy Content | 12.7% | Highest save rate (~2× avg); tutorial content |

### YouTube Archetypes
| Cluster | Name | Share | Key Trait |
|---|---|---|---|
| C0 | Trending Niche Enthusiast | 11.8% | Highest save + share rate; Home/Search driven |
| C1 | Social Sharer | 18.9% | Highest share + comment; viral potential |
| C2 | Lean-Back Viewer | 28.4% | Highest completion; low interaction |
| C3 | Highly Satisfied Discoverer | 12.4% | Highest like/dislike ratio; Suggested feed |
| C4 | Browse-and-Leave | 28.4% | Lowest completion; needs stronger hook |

---

## Simpson's Paradox Finding

Pooled correlations show `duration_sec` (|r|=0.23) and `completion_rate` (|r|=0.33) apparently predicting engagement rate. **Within each platform individually, all correlations fall below 0.05.** The pooled signal is entirely a Simpson's Paradox artefact — TikTok's shorter videos and higher baseline ER masquerade as a duration effect when platforms are combined. Always stratify by platform before computing correlations.

---

## Limitations

- **Synthetic data ceiling:** Engagement was generated independently of features — Test R²≈0 is expected and not a modelling failure.
- **Simpson's Paradox:** Pooled correlations are confounded by platform baseline. All analysis stratified by platform.
- **MDI bias:** Random Forest feature importance is biased toward high-cardinality features. SHAP or permutation importance recommended in practice.
- **Correlational only:** No causal inference is possible. A/B testing is required to establish that any content change drives engagement.

---

## Tech Stack

- **Python:** pandas, numpy, scikit-learn, statsmodels, XGBoost, matplotlib, seaborn, plotly
- **Models:** OLS (statsmodels), Random Forest, XGBoost (sklearn API)
- **Clustering:** KMeans + PCA (sklearn)

---

## Authors

**Allen Wu · Yuxuan Hu**
Data Science for Algorithmic Marketing, 2025
