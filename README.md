# Twitter Sentiment Analysis 🐦🔍

This project performs **Sentiment Analysis on Twitter data** using the **Sentiment140 dataset**.  
It applies **text preprocessing**, **tokenization**, **feature extraction (TF-IDF)**, and trains a **Naive Bayes classifier**.  
Finally, it generates **visualizations** and a **word cloud** to show insights from tweets.

---

## 📂 Dataset
We use the [Sentiment140 dataset](https://www.kaggle.com/datasets/kazanova/sentiment140) which contains **1.6M tweets** labeled as:
- `0` → Negative sentiment  
- `4` → Positive sentiment  

---

## ⚙️ Features
- Data preprocessing (cleaning, stopword removal, tokenization)  
- Feature extraction using **TF-IDF**  
- Model training with **Naive Bayes**  
- Performance evaluation (accuracy, confusion matrix, classification report)  
- Data visualization with **matplotlib** & **seaborn**  
- Word cloud of positive and negative tweets  

---

## 📦 Installation
Clone this repository and install dependencies:

```bash
git clone https://github.com/RobbiAbd/twitter-sentiment-analysis
cd twitter-sentiment-analysis

# Create environment (optional)
conda create -n sentiment python=3.9
conda activate sentiment

# Install required packages
pip install -r requirements.txt
