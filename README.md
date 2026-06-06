# Smart AI Text Summarizer

## Overview

Smart AI Text Summarizer is a Flask-based NLP application that summarizes long paragraphs into shorter meaningful text using Natural Language Processing (NLP), Scikit-learn, spaCy, and Fuzzy Matching algorithms.

The project provides a clean modern UI where users can enter any paragraph and generate summarized text instantly.

---

# Features

* AI-powered text summarization
* NLP preprocessing using spaCy
* TF-IDF sentence ranking
* Sentence extraction summarization
* Fuzzy similarity score calculation
* Modern responsive UI
* Flask backend integration
* Supports large paragraphs
* Real-time summary generation

---

# Technologies Used

* Python
* Flask
* HTML
* CSS
* spaCy
* NLTK
* Scikit-learn
* NumPy
* FuzzyWuzzy

---

# Project Structure

```plaintext
smart_summarizer/
│
├── app.py
├── summarizer.py
├── requirements.txt
│
├── templates/
│   └── index.html
│
└── static/
    └── style.css
```

---

# Installation

## Clone Project

```bash
git clone <repository-link>
```

---

# Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Download spaCy Model

```bash
python -m spacy download en_core_web_sm
```

---

# Download NLTK Packages

```bash
python -m nltk.downloader punkt
python -m nltk.downloader stopwords
```

---

# Run Project

```bash
python app.py
```

---

# Open Browser

```plaintext
http://127.0.0.1:5000
```

---

# How It Works

1. User enters paragraph text
2. NLP preprocessing is applied
3. Stopwords are removed
4. Lemmatization is performed
5. TF-IDF vectorization ranks sentences
6. Top-ranked sentences are selected
7. Summary is generated
8. Fuzzy similarity score is calculated

---
# Output
<img width="1600" height="850" alt="image" src="https://github.com/user-attachments/assets/0c561082-177b-47a9-86b7-a2e413abee06" />
<img width="1600" height="850" alt="image" src="https://github.com/user-attachments/assets/3411a0e3-deee-4c92-ace8-bfbd2c192732" />
# Example Input

```plaintext
Artificial Intelligence is transforming the world by enabling machines to perform tasks that usually require human intelligence.
```

---

# Example Output

```plaintext
Artificial Intelligence enables machines to perform human intelligence tasks.
```

---

# Fuzzy Similarity Score

The system calculates similarity between:

* Original text
* Summarized text

using:

* FuzzyWuzzy Algorithm
* Token Set Ratio
* Partial Ratio

---

# Future Enhancements

* Transformer-based summarization
* PDF summarization
* Voice summarization
* Multi-language support
* Export summary as PDF
* Database history
* User authentication
* REST API integration

---

# Author

Developed using Flask, NLP, and Scikit-learn for AI-based text summarization.
