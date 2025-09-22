PUBG App Reviews Text Analysis
📌 Project Overview

This project performs text analysis on PUBG mobile app reviews. The goal is to understand customer feedback, extract insights, and uncover hidden patterns in user sentiment.

The workflow includes:

Data Cleaning & Preprocessing

Tokenization & Stopword Removal

Sentiment Analysis (Positive, Negative, Neutral)

Visualization (Pie chart distribution, bar charts, word clouds)

Topic Modeling using NMF (Non-negative Matrix Factorization)

🛠️ Technologies Used

Python 3

Pandas – Data handling

NLTK – Tokenization, stopwords

TextBlob – Sentiment analysis

Matplotlib – Visualization

Scikit-learn – TF-IDF, NMF topic modeling

WordCloud – Topic representation

📊 Analysis Workflow
1. Data Preprocessing

Removed missing values

Converted text to lowercase

Removed special characters

Tokenized reviews

Removed stopwords

2. Sentiment Analysis

TextBlob used for sentiment polarity scoring

Classified reviews as Positive, Negative, or Neutral

Exported results to sentiment_analysis_results.xlsx

3. Visualization

Pie chart for sentiment distribution

Bar charts for top words in each topic

Word clouds for topic representation

4. Topic Modeling

Used TF-IDF vectorization to highlight important terms

Applied NMF (Non-negative Matrix Factorization) to extract topics

Displayed top words for each topic

📂 Project Structure
PUBG-Reviews-Analysis/
│── data/
│   └── PUBGI_21.xlsx               # Raw dataset (app reviews)
│── processed_data.xlsx             # Preprocessed data
│── sentiment_analysis_results.xlsx # Final sentiment output
│── analysis.py                     # Main Python script (all steps)
│── requirements.txt                # Dependencies
│── README.md                       # Project documentation
