# 📊 Data Science Statistical Case Studies

A collection of end-to-end data science projects covering NLP, big data analysis, and statistical modeling. Each notebook is self-contained and walks through the full pipeline — from raw data to insights.

---

## 📁 Notebooks

### 1. 🎬 Sentiment Analysis of IMDb Reviews
**File:** `notebooks/nlp-text-analysis.ipynb`

Classifies movie reviews as positive or negative using two approaches:
- **TF-IDF + Logistic Regression** — fast, interpretable baseline
- **LSTM Neural Network** with GloVe (100d) pre-trained embeddings

**Key results:** ~87.7% test accuracy with the LSTM model

**Tech stack:** Python, TensorFlow/Keras, scikit-learn, pandas, seaborn

**Datasets required:**
- `IMDB Dataset.csv` → [Kaggle: IMDb Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- `glove.6B.100d.txt` → [Stanford NLP: GloVe Embeddings](https://nlp.stanford.edu/projects/glove/) (extract from `glove.6B.zip`)

---

### 2. 🥃 Iowa Liquor Sales Analysis (PySpark)
**File:** `notebooks/liquor-sales-spark-analysis.ipynb`

Large-scale analysis of Iowa state liquor sales (2012–2022) using distributed computing.

**Key findings:**
- Overall upward trend in liquor consumption over the decade
- Consistent seasonal peaks every December

**Tech stack:** Python, PySpark, Plotly, pandas

**Dataset required:**
- Pulled automatically via the Kaggle API → [Iowa Liquor Sales](https://www.kaggle.com/datasets/residentmario/iowa-liquor-sales)
- Requires a `kaggle.json` API key (see notebook instructions)

---

### 3. 🌍 Life Expectancy Statistical Analysis (WHO)
**File:** `notebooks/life-expectancy-statistical-analysis.ipynb`

Statistical exploration of global life expectancy factors using WHO data (193 countries, 2000–2015).

**Key findings:**
- Developing countries have significantly lower life expectancy than developed ones (confirmed via t-test)
- Schooling and Income composition of resources are the strongest positive predictors of life expectancy
- HIV/AIDS and Adult Mortality are the strongest negative predictors
- Polynomial Regression outperformed Linear Regression in capturing non-linear relationships

**Covers:**
- Exploratory Data Analysis & missing value handling
- Hypothesis testing (t-tests), Box-Cox transformation
- Correlation analysis, Linear & Polynomial Regression

**Tech stack:** Python, pandas, numpy, scipy, scikit-learn, seaborn, Plotly

**Dataset required:**
- `Life Expectancy Data.csv` → [Kaggle: Life Expectancy (WHO)](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who)

---

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/data-science-statistical-case-studies.git
   cd data-science-statistical-case-studies
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn plotly scipy tensorflow pyspark
   ```

3. Download the required datasets for each notebook (links above) and place it inside the notebooks/ folder, or upload them to your Colab session.

4. Open the notebook of your choice:
   ```bash
   jupyter notebook
   ```
   Or open directly in [Google Colab](https://colab.research.google.com/) by uploading the `.ipynb` file.

---

## 📌 Notes

- All notebooks were originally developed in **Google Colab**
- Each notebook contains a **⚠️ setup cell at the top** with exact instructions for downloading the required files
- For the Liquor Sales notebook, a **Kaggle API key** (`kaggle.json`) is required to fetch the dataset automatically
    or download it from kaggle directly