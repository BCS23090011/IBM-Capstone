# SpaceX Falcon 9 First-Stage Landing Prediction (IBM Data Science Capstone)

## 📌 Project Overview / 项目简介
This project predicts whether the SpaceX Falcon 9 first-stage booster will land successfully (`Class = 1`) or fail (`Class = 0`). Because reusing the first stage lowers launch costs from ~$165M to ~$62M, accurately predicting landing outcomes helps estimate launch pricing and competitive bidding margins.

本项目通过端到端的数据科学流程，预测 SpaceX 猎鹰 9 号（Falcon 9）一级火箭能否成功回收着陆，从而评估单次发射成本与商业竞标定价空间。

---

## 📂 Repository Structure / 仓库文件导览

1. **`jupyter-labs-spacex-data-collection-api-v2-completed.ipynb` (Module 1 - API 数据采集)**
   * **What it does**: Fetches historical launch JSON records via SpaceX API endpoints, filters out Falcon 1 (retaining **90 Falcon 9 launches**), and imputes missing `PayloadMass` values using the column mean (~6,123.55 kg).
2. **`jupyter-labs-webscraping-completed.ipynb` (Module 1 - 网页爬虫)**
   * **What it does**: Scrapes historical Falcon 9 launch tables from Wikipedia using `BeautifulSoup` and parses them into a structured Pandas DataFrame.
3. **`labs-jupyter-spacex-Data-wrangling-v2-completed.ipynb` (Module 1 - 数据清洗与标签构造)**
   * **What it does**: Performs initial EDA on launch sites and orbits, and encodes landing outcomes into binary supervised learning labels (`1` = Success, `0` = Failure; overall success rate: **66.7%**).
4. **`jupyter-labs-eda-sql-coursera_sqllite-completed.ipynb` (Module 2 - SQL 探索分析)**
   * **What it does**: Loads launch data into SQLite (`SPACEXTABLE`) and executes SQL queries to analyze site payload totals, NASA CRS missions, and landing outcome rankings.
5. **`jupyter-labs-eda-dataviz-v2-completed.ipynb` (Module 2 - 可视化分析与特征工程)**
   * **What it does**: Uses `Matplotlib` and `Seaborn` to analyze trends across flight numbers, payload mass, orbit types, and years; applies One-Hot Encoding (`pd.get_dummies`) to expand features into **80/83 columns**.
6. **`SpaceX-Machine-Learning-Prediction-Part-5-v1-completed.ipynb` (Module 4 - 机器学习预测)**
   * **What it does**: Standardizes features (`StandardScaler`), splits data (`72 train / 18 test`), and tunes 4 classifiers (**Logistic Regression, SVM, Decision Tree, KNN**) using 10-fold `GridSearchCV`.
7. **`SpaceX_Falcon9_Capstone_Presentation.pdf` (Final Report / 最终汇报 PPT)**
   * **What it does**: 15-slide executive & technical presentation summarizing all methodologies, visualizations, interactive dashboard insights, and model results.

---

## 📊 Key Findings & Model Results / 核心结论

* **Launch Sites**: `KSC LC-39A` achieved the highest individual landing success rate (**77.3%**), followed by `VAFB SLC-4E` (**76.9%**) and `CCAFS SLC-40` (**60.0%**).
* **Orbits & Payloads**: Medium payloads (**2,000–4,000 kg**) had the highest recovery rate, while high-volume **GTO** missions had the lowest (~**51.9%**).
* **Model Evaluation**: All four classifiers tied at **83.33% test accuracy** (15/18 correct, 3 False Positives, 0 False Negatives), with **Decision Tree** achieving the highest 10-fold cross-validation score (**87.7%**).
