# 🐦 Twitter Sentiment Analysis & Text Visualization

## 📌 Project Overview

This project performs **sentiment analysis and text visualization** on Twitter data.
It explores how tweets are distributed across different sentiments and identifies the most common words used in each category.

---

## 🎯 Objectives

* Analyze sentiment distribution in tweets
* Generate **WordClouds** for each sentiment
* Clean and preprocess tweet text
* Extract and visualize **top frequent words**

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas
* Matplotlib
* Seaborn
* WordCloud
* Regex (re)
* Collections (Counter)

---

## 📂 Dataset

* File used: `twitter_training (1).csv`
* Columns:

  * `id`
  * `entity`
  * `sentiment`
  * `tweet`

---

## ⚙️ Data Preprocessing

* Assigned column names manually
* Converted tweets to string format
* Cleaned text by:

  * Removing URLs
  * Removing special characters
  * Converting text to lowercase

---

## 📊 Exploratory Data Analysis

### 🔹 Sentiment Distribution

* Count plot showing number of tweets per sentiment

### 🔹 WordCloud Visualization

* Generated WordCloud for:

  * Positive tweets
  * Negative tweets
  * Neutral tweets

### 🔹 Top Words Analysis

* Extracted most frequent words using `Counter`
* Visualized top 10 words per sentiment using bar plots

---

## 📈 Output

The project produces:

* Sentiment distribution chart
* WordClouds for each sentiment category
* Bar chart of most frequent words by sentiment

---

## 🚀 How to Run

### 1. Clone the repository

```bash id="t0k92m"
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install dependencies

```bash id="u6kq19"
pip install pandas matplotlib seaborn wordcloud
```

### 3. Run the script

```bash id="h1s8dw"
python your_script_name.py
```

---

## ⚠️ Notes

* Ensure dataset file is in the same directory
* WordCloud may take a few seconds depending on dataset size
* Stopwords are removed using built-in WordCloud STOPWORDS

---

## 💡 Future Improvements

* Apply advanced NLP techniques (stemming, lemmatization)
* Use machine learning models for sentiment prediction
* Add interactive dashboards (Plotly / Streamlit)
* Handle emojis and hashtags more effectively

---

## 📬 Contact

Feel free to connect for feedback or collaboration!

---

⭐ If you found this project useful, consider giving it a star!
