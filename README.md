# Financial Tweets Sentiment and Text Analysis

This project provides a comprehensive exploratory data analysis (EDA), visualization, and text preprocessing pipeline for financial tweets. Utilizing a dataset of over 28,000 tweets associated with popular stock tickers, the analysis uncovers top-mentioned companies, tweet frequency patterns over time, source analysis, and key vocabulary using Natural Language Processing (NLP) techniques.

## Key Features
- **Comprehensive EDA:** Analyzes company coverage, tweet distribution per stock symbol, and temporal patterns.
- **Data Cleaning Pipeline:** Handles missing values, removes redundant/noisy columns, and formats timestamps.
- **Advanced Text Preprocessing:** Custom stopword expansion, regex-based URL and punctuation removal, lemmatization using NLTK.
- **Advanced Visualization:** High-quality plots using `matplotlib` and `seaborn`, including Word Clouds and N-gram frequency charts.

## Dataset Information
The project uses the `financial-tweets` dataset from Kaggle, containing information such as:
- **`text`**: The main content of the tweet.
- **`timestamp`**: Time of posting (converted to UTC datetime).
- **`source`**: App/platform used to tweet.
- **`symbols` & `company_names`**: The stock tickers (e.g., `$AAPL`, `$BTC`) and associated companies mapped to the tweet.
- **`verified`**: True/False indicating whether the user profile was verified.

## Analysis Insights
- **Data Collection Limits:** Many of the top-10 companies sit at exactly 100 tweets. This indicates systematic rate limits or data capping per ticker during the scraping process rather than actual organic popularity.
- **Timeline Anomalies:** A major cliff is observed on July 19, 2018 (dropping to just 8 tweets), which represents the closure of the data collection window rather than sudden market inactivity.
- **Word Cloud Correction:** The word cloud generation was corrected to represent the full dataset corpus rather than evaluating only the last tweet in the iteration loop.

## Installation and Setup
To run this notebook locally or on Google Colab, you need the following dependencies:

```bash
pip install pandas matplotlib seaborn nltk wordnet wordcloud scikit-learn
```

Additionally, download the necessary NLTK corpora inside your Python environment:
```python
import nltk
nltk.download('omw-1.4')
nltk.download('stopwords')
nltk.download('wordnet')
```

## NLP Pipeline Summary
1. **URL & Handle Removal:** Eliminates URLs (`http/www`) and structural web tags.
2. **Punctuation & Digit Filtering:** Keeps only alphabetical characters.
3. **Stop Words Expansion:** Enhances standard NLTK stopwords with high-frequency noise words and non-informative tokens (e.g., `'rt'`, `'amp'`).
4. **Lemmatization:** Standardizes words to their base form using NLTK's `WordNetLemmatizer`.
5. **Feature Extraction:** Prepares text for models with `CountVectorizer` (up to trigrams).

## Visualizations Included
- **Top 10 Most Mentioned Companies**
- **Total Tweets on Financial Stock Market Timeline**
- **Top 10 Active Verified/Unverified Sources**
- **Most Frequently Appearing Words (Barplot)**
- **Global Text Corpus Word Cloud**
