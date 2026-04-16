# 🧠 NLP Text Preprocessing for Movie Genre Classification

## 📌 Overview

This project focuses on **text preprocessing for NLP tasks**, specifically preparing movie descriptions for a multi-label genre classification problem.

The goal is to clean and transform raw text data into a structured format suitable for machine learning models.

---

## 📊 Dataset

* Source: TMDB (The Movie Database)
* Features used:

  * `moviename`
  * `description` (raw text)
  * `genres`

---

## 🧹 Preprocessing Steps

The following NLP preprocessing techniques were applied:

### 🔹 1. Lowercasing

All text converted to lowercase to ensure uniformity.

### 🔹 2. Removing Special Characters

Removed punctuation, numbers, and symbols using regex.

### 🔹 3. Tokenization

Split text into individual words (tokens).

### 🔹 4. Stopwords Removal

Common words like *the, is, and* were removed using NLTK.

### 🔹 5. Lemmatization

Words were reduced to their base form (e.g., *running → run*).

---

## ⚙️ Example

**Original Text:**

> A boy is playing in the garden!

**Processed Text:**

> boy play garden

---

## 🛠️ Tools & Libraries

* Python
* NLTK
* Regular Expressions (re)

---

## 🎯 Outcome

* Reduced noise from text data
* Improved text consistency
* Prepared data for feature extraction (TF-IDF / ML models)

---

## 🚀 Future Work

* Apply TF-IDF vectorization
* Train multi-label classification model
* Deploy using Streamlit

---

## 👨‍💻 Author

Kaushal Kumar
