<div align="center">

# 🎬 Netflix Data Analysis
### Exploratory Data Analysis (EDA) of Netflix's Movies & TV Shows Catalogue

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

**Turning raw streaming-catalogue data into clear, story-driven insights.**

[📓 View Notebook](https://nbviewer.org/github/pritammanik597-cpu/Netflix-Data-Analysis/blob/main/Mini_project_4_EDA2_Netflix.ipynb) •
[🚀 Open in Colab](https://colab.research.google.com/github/pritammanik597-cpu/Netflix-Data-Analysis/blob/main/Mini_project_4_EDA2_Netflix.ipynb) •
[📄 Read the Report](./MINI-4%20EDA-2%20Netflix%20Report.pdf) •
[📊 Browse Plots](./mini4_plots)

</div>


## 📌 Overview

Netflix hosts thousands of movies and TV shows across dozens of countries and genres. This project performs an end-to-end **Exploratory Data Analysis** on the Netflix catalogue to uncover **what content the platform offers, how its library has grown over time, and where its focus lies**.

The analysis covers data cleaning, feature engineering, univariate and multivariate exploration, and visual storytelling, all documented in a Jupyter Notebook with a written PDF report.

## 🎯 Objectives

- Clean and prepare raw catalogue data (missing values, duplicates, data types, dates)
- Compare **Movies vs TV Shows** in the catalogue
- Understand **content growth over time** (release year vs year added)
- Identify the **top countries, genres, ratings, and contributors**
- Present findings through clear, readable visualizations

## 🗂️ Dataset

| Item | Detail |
|---|---|
| File | [`NetFlix.csv`](./NetFlix.csv) |
| Domain | Streaming media / entertainment |
| Granularity | One row per title (movie or TV show) |
| Typical fields | Title, type, director, cast, country, date added, release year, rating, duration, genres, description |

## 🔬 Methodology

```mermaid
flowchart LR
    A[📥 Load Data] --> B[🧹 Clean & Preprocess]
    B --> C[🧪 Feature Engineering]
    C --> D[🔍 Explore & Analyze]
    D --> E[📊 Visualize]
    E --> F[📝 Insights & Report]
```

<details>
<summary><b>1️⃣ Data Cleaning</b> (click to expand)</summary>

- Inspected shape, data types, and missing values
- Handled nulls in columns such as director, cast, and country
- Removed duplicates and standardized text fields
- Converted date columns to proper `datetime` format

</details>

<details>
<summary><b>2️⃣ Feature Engineering</b> (click to expand)</summary>

- Extracted year and month from the date-added column
- Split multi-value columns (genres, countries, cast) for per-item analysis
- Separated movie duration (minutes) from TV show duration (seasons)

</details>

<details>
<summary><b>3️⃣ Exploratory Analysis</b> (click to expand)</summary>

- Distribution of content type, rating, and release year
- Country-wise and genre-wise content trends
- Growth of the catalogue over time
- Most frequent directors and actors

</details>

## 💡 Key Insights

| # | Question | Finding |
|---|---|---|
| 1 | Movies vs TV Shows split? | ✏️ e.g. "Movies make up ~X% of the catalogue" |
| 2 | Which year saw the most titles added? | ✏️ e.g. "Peak additions in 20XX" |
| 3 | Top content-producing countries? | ✏️ e.g. "US and India lead the catalogue" |
| 4 | Most common genres? | ✏️ e.g. "International Movies, Dramas, Comedies" |
| 5 | Dominant audience rating? | ✏️ e.g. "TV-MA is the most common rating" |
| 6 | Typical movie length? | ✏️ e.g. "Most movies run 90–120 minutes" |

## 📊 Visual Gallery

All charts are saved in the [`mini4_plots`](./mini4_plots) folder. Add your best 3–4 here so they show up directly on the README:
>

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Data manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |
| Reporting | PDF analysis report |

## 📁 Repository Structure

```
Netflix-Data-Analysis/
├── Mini_project_4_EDA2_Netflix.ipynb   # Full analysis notebook
├── NetFlix.csv                         # Dataset
├── MINI-4 EDA-2 Netflix Report.pdf     # Written report with findings
└── mini4_plots/                        # Exported visualizations
```

## 🚀 Run It Yourself

**Option 1: No setup (fastest)**
Click **[Open in Colab](https://colab.research.google.com/github/pritammanik597-cpu/Netflix-Data-Analysis/blob/main/Mini_project_4_EDA2_Netflix.ipynb)**, upload `NetFlix.csv` when prompted, and run all cells.

**Option 2: Locally**
```bash
# 1. Clone the repo
git clone https://github.com/pritammanik597-cpu/Netflix-Data-Analysis.git
cd Netflix-Data-Analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch the notebook
jupyter notebook Mini_project_4_EDA2_Netflix.ipynb
```
Then choose **Kernel → Restart & Run All**.


## 🗺️ Future Enhancements

- [ ] Interactive dashboard in Power BI or Streamlit
- [ ] Content-based recommendation engine (TF-IDF on descriptions)
- [ ] Sentiment / keyword analysis of descriptions
- [ ] Forecast catalogue growth with time-series modelling

## 👤 Author

**Pritam Manik**
🔗 GitHub: [@pritammanik597-cpu](https://github.com/pritammanik597-cpu)

---

<div align="center">

⭐ **If you found this project useful, please give it a star!** ⭐

</div>
