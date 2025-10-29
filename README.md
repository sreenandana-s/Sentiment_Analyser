# 🎬 Movie Sentiment Analyzer

A simple **AI/ML project** that classifies movie reviews as **positive** or **negative** using **Natural Language Processing (NLP)** with the NLTK library.

---

## 🧠 Overview
This project uses a machine learning model trained on the **NLTK movie reviews dataset** to analyze sentiment from text input.  
It can predict whether a given sentence expresses a *positive* or *negative* emotion.

---

## ⚙️ Tech Stack
- Python 🐍  
- NLTK (Natural Language Toolkit)  
- Scikit-learn  
- Jupyter Notebook  

---

## 🚀 How It Works
1. Preprocess movie review data (tokenization, feature extraction).  
2. Train a **Naive Bayes Classifier** model using the dataset.  
3. Test and evaluate the model’s accuracy.  
4. Predict sentiment for new text inputs.

---

## 📊 Results
- **Model Accuracy:** ~80%  
- **Example Predictions:**
  - “The movie was absolutely wonderful and emotional.” → **Positive**
  - “I hated every minute of this boring movie.” → **Negative**

---

## 💻 Run Locally
Clone the repository and open the Jupyter Notebook:
```bash
git clone https://github.com/<your-username>/movie-sentiment-analyzer
cd movie-sentiment-analyzer
jupyter notebook sentiment_analysis.ipynb
