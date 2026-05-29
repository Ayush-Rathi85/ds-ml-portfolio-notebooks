# Data Science & Machine Learning Portfolio — 26 Executed Notebooks

A comprehensive collection of **26 executed Jupyter Notebooks** spanning supervised machine learning, unsupervised clustering, NLP, recommender systems, time-series forecasting, relational SQL analytics, applied statistics, algorithmic benchmarking, and domain-specific exploratory data analysis (EDA).

Every notebook follows a structured end-to-end analytical workflow—data ingestion, quality & cardinality auditing, univariate/bivariate/multivariate EDA, modeling or statistical evaluation, and actionable business recommendations—paired with **282 interactive Plotly visualizations** under a unified **Dark Charcoal & Forest-Teal** theme and **dedicated data-backed findings immediately after every chart**.

- **Author:** **Ayush Rathi** (M.Sc. Data Science, Manipal Academy of Higher Education)
- **GitHub:** [@Ayush-Rathi85](https://github.com/Ayush-Rathi85) · **LinkedIn:** [ayush-rathi04](https://www.linkedin.com/in/ayush-rathi04) · **Kaggle:** [ayushrathi47](https://www.kaggle.com/ayushrathi47)

---

## Highlights

- **26 End-to-End Projects** across Insurance, FinTech, E-Commerce, Aviation, Manufacturing, Hospitality, Supply Chain, Streaming Media, Public Policy, and Computer Science.
- **282 Interactive Plotly Charts** (histograms, box/violin plots, ECDFs, correlation heatmaps, 3D cluster projections, ROC curves, confusion matrices, and power/benchmark curves).
- **Chart-Level Findings:** Every visualization is followed by a structured **Chart Findings** block summarizing exact sample statistics, distribution shape, correlations, and analytical implications.
- **Reproducible & Cloud-Ready:** Deterministic random seeds (`SEED`) and automated Google Drive / Google Sheets dataset loaders for **Google Colab**, **Kaggle**, and local Jupyter environments.

---

## Project Catalog

### 1. Supervised ML — Classification & Risk Modeling

| # | Notebook | Domain | Dataset Shape | Charts | Summary |
| :--- | :--- | :--- | :---: | :---: | :--- |
| 01 | [01_max_life_cross_sell.ipynb](01_max_life_cross_sell.ipynb) | Insurance · Imbalanced Classification | 381,109 × 11 | 12 | Predict vehicle insurance cross-sell propensity among existing health policyholders; compares ROC curves, confusion matrices, and Gradient Boosting feature importances. |
| 10 | [10_tata_steel_machine_failure.ipynb](10_tata_steel_machine_failure.ipynb) | Manufacturing · Predictive Maintenance | 136,429 × 7 | 12 | Predict industrial machine failures from temperature, rotational speed, torque, and tool wear telemetry. |
| 11 | [11_indigo_passenger_referral.ipynb](11_indigo_passenger_referral.ipynb) | Aviation · Customer Experience ML | 64,440 × 9 | 12 | Predict passenger referral likelihood from airline service ratings, cabin class, and traveller type. |
| 12 | [12_flipkart_csat_satisfaction.ipynb](12_flipkart_csat_satisfaction.ipynb) | E-Commerce · Support Analytics | 85,907 × 8 | 12 | Classify high customer satisfaction (`CSAT >= 4`) across support channels, issue categories, and agent tenure. |
| 13 | [13_inspiredirect_email_campaign.ipynb](13_inspiredirect_email_campaign.ipynb) | MarTech · Campaign Response ML | 68,353 × 11 | 12 | Predict email campaign engagement from subject hotness score, word count, links, and prior communications. |
| 18 | [18_paisabazaar_credit_risk.ipynb](18_paisabazaar_credit_risk.ipynb) | FinTech · Credit Scoring | 25,000 × 13 | 12 | Classify individual credit risk tiers using income, credit utilization, delayed payments, and debt load. |

### 2. Supervised ML — Regression & Time-Series Forecasting

| # | Notebook | Domain | Dataset Shape | Charts | Summary |
| :--- | :--- | :--- | :---: | :---: | :--- |
| 03 | [03_glassdoor_salary_prediction.ipynb](03_glassdoor_salary_prediction.ipynb) | HR Analytics · Regression | 731 × 7 | 12 | Predict average tech salaries from Glassdoor postings using company rating, ownership, sector, and description length. |
| 07 | [07_fbi_crime_time_series_forecasting.ipynb](07_fbi_crime_time_series_forecasting.ipynb) | Time Series · Public Safety | 474,565 × 13 | 10 | Analyze spatiotemporal incident logs and forecast monthly crime volume using lag features and Gradient Boosting. |
| 08 | [08_yulu_bike_demand.ipynb](08_yulu_bike_demand.ipynb) | Urban Mobility · Regression | 8,760 × 13 | 12 | Forecast hourly bike rental demand from weather conditions, temperature, humidity, and seasonal patterns. |
| 09 | [09_rossmann_retail_sales.ipynb](09_rossmann_retail_sales.ipynb) | Retail · Sales Forecasting | 25,000 × 15 | 12 | Forecast daily store sales across 1,115 Rossmann stores using promotions, competition distance, and store format. |
| 14 | [14_yes_bank_stock_prediction.ipynb](14_yes_bank_stock_prediction.ipynb) | FinTech · Financial Regression | 185 × 5 | 12 | Model monthly Yes Bank closing stock prices from Open, High, Low, and intraday spread features. |

### 3. Unsupervised ML, NLP & Recommender Systems

| # | Notebook | Domain | Dataset Shape | Charts | Summary |
| :--- | :--- | :--- | :---: | :---: | :--- |
| 02 | [02_zomato_restaurant_clustering.ipynb](02_zomato_restaurant_clustering.ipynb) | FoodTech · Clustering & NLP | 100 × 10 | 11 | Cluster Zomato restaurants by pricing, ratings, and review volume while analyzing customer review sentiment. |
| 04 | [04_netflix_content_clustering.ipynb](04_netflix_content_clustering.ipynb) | Streaming Media · TF-IDF & Clustering | 7,787 × 12 | 11 | Analyze Netflix catalog evolution and cluster titles using TF-IDF embeddings over descriptions and genres. |
| 05 | [05_myntra_retail_segmentation.ipynb](05_myntra_retail_segmentation.ipynb) | E-Commerce · RFM Clustering | 4,294 × 4 | 10 | Segment online retail customers using Recency, Frequency, and Monetary (RFM) analysis and 3D K-Means clustering. |
| 06 | [06_kindle_book_recommendation_system.ipynb](06_kindle_book_recommendation_system.ipynb) | Recommender Systems · Collaborative Filtering | 8,934 × 7 | 10 | Build a collaborative-filtering book recommender using truncated SVD over Book-Crossing ratings data. |

### 4. Exploratory Data Analysis (EDA) & Business Intelligence

| # | Notebook | Domain | Dataset Shape | Charts | Summary |
| :--- | :--- | :--- | :---: | :---: | :--- |
| 16 | [16_executive_plotly_dashboards.ipynb](16_executive_plotly_dashboards.ipynb) | Data Visualization · BI Storytelling | 35,000 × 33 | 10 | Build an interactive 10-chart executive BI suite over Booking.com hospitality data. |
| 19 | [19_amazon_prime_content_eda.ipynb](19_amazon_prime_content_eda.ipynb) | Streaming Media · Catalog EDA | 9,871 × 15 | 10 | Explore 9,800+ Amazon Prime Video titles across release years, age certifications, genres, and IMDb/TMDB scores. |
| 20 | [20_fedex_logistics_eda.ipynb](20_fedex_logistics_eda.ipynb) | Supply Chain · Operations Analytics | 10,324 × 8 | 10 | Analyze shipment modes, vendor INCO terms, freight costs, and weight relationships across global supply lanes. |
| 21 | [21_booking_hotel_eda.ipynb](21_booking_hotel_eda.ipynb) | Hospitality · Revenue Analytics | 119,390 × 32 | 10 | Examine booking lead times, average daily rate (ADR), and cancellation behavior across City and Resort hotels. |
| 22 | [22_world_bank_education_eda.ipynb](22_world_bank_education_eda.ipynb) | Public Policy · Global EdStats | 28,375 × 8 | 10 | Analyze international education expenditure, literacy, and enrollment indicators across World Bank regions. |
| 23 | [23_un_global_terrorism_eda.ipynb](23_un_global_terrorism_eda.ipynb) | Geopolitics · Historical Event EDA | 181,691 × 8 | 10 | Examine multi-decade incident trends (1970–2017), regional hotspots, and attack modalities across 181k+ records. |
| 24 | [24_airbnb_bookings_eda.ipynb](24_airbnb_bookings_eda.ipynb) | Hospitality · Marketplace EDA | 48,025 × 16 | 10 | Analyze how NYC borough, room type, minimum nights, and review activity drive listing prices. |
| 25 | [25_play_store_app_review_eda.ipynb](25_play_store_app_review_eda.ipynb) | Mobile Apps · Product & Sentiment EDA | 9,366 × 13 | 10 | Analyze app ratings, install tiers, and user review sentiment polarity across Android categories. |

### 5. Applied Statistics, SQL Analytics & Algorithms

| # | Notebook | Domain | Dataset / Scope | Charts | Summary |
| :--- | :--- | :--- | :---: | :---: | :--- |
| 15 | [15_applied_statistics_simulation.ipynb](15_applied_statistics_simulation.ipynb) | Applied Statistics · Quantitative Inference | Monte Carlo & Simulation | 10 | Explore Central Limit Theorem convergence, 95% CI coverage, A/B test power curves, Student-t/Chi-Square tails, and Bayesian posteriors. |
| 17 | [17_product_dissection_sql_analytics.ipynb](17_product_dissection_sql_analytics.ipynb) | Relational Databases · SQLite3 | 19,498 × 9 | 10 | Model normalized relational tables in SQLite3 over e-commerce transactions and run analytical SQL aggregations. |
| 26 | [26_algorithmic_complexity_benchmarks.ipynb](26_algorithmic_complexity_benchmarks.ipynb) | Algorithms · Performance Engineering | Empirical Benchmarks | 10 | Benchmark linear vs. binary search, sorting algorithms, hash-set vs. list lookups, and asymptotic growth across input scales. |

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ayush-Rathi85/ds-ml-portfolio-notebooks.git
   cd ds-ml-portfolio-notebooks
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Open any notebook:**
   Launch JupyterLab / VS Code, or open directly in **Google Colab** or **Kaggle**—each notebook includes an automated dataset fetcher so cells run end-to-end without manual file downloads.

---

## Core Stack

`Python` · `Pandas` · `NumPy` · `SciPy` · `Scikit-Learn` · `Plotly` · `SQLite3` · `OpenPyXL`
