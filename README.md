# NLB Shakespeare - NLP Analysis of Hamlet
<img width="691" height="683" alt="Screenshot 2025-08-26 162747" src="https://github.com/user-attachments/assets/55b68484-af3e-4044-bf64-02aa707c116b" />

This project applies **Natural Language Processing (NLP)** techniques to William Shakespeare’s *Hamlet*.  
It explores the text through tokenization, word frequency, word clouds, sentiment analysis, topic modeling, embeddings, and character networks.

---

## Features
- Text preprocessing (tokenization, stopwords, lemmatization, stemming)
- Word frequency and n-gram analysis
- Word cloud visualization
- Part-of-speech tagging and Named Entity Recognition
- Sentiment analysis using VADER
- Topic modeling with LDA
- Word embeddings with Word2Vec
- Character co-occurrence network graph

---

## Project Structure
NLB-Shakespeare/
│── analysis.ipynb # Main notebook with all steps
│── data/hamlet.txt # Text of Hamlet
│── README.md # Project documentation
│── requirements.txt # Python dependencies

yaml
Copy
Edit

---

## Installation
1. Clone the repository:
```bash
git clone https://github.com/Mrez2/NLB-Shakespeare
cd NLB-Shakespeare
Install dependencies:

bash
Copy
Edit
pip install -r requirements.txt
Download necessary NLTK resources:

python
Copy
Edit
import nltk
nltk.download("punkt")
nltk.download("stopwords")
nltk.download("vader_lexicon")
(Optional) Install spaCy model:

bash
Copy
Edit
python -m spacy download en_core_web_sm
Usage
Open the Jupyter Notebook and run step by step:

bash
Copy
Edit
jupyter notebook analysis.ipynb
Example Analyses
Sentiment: Detects tone of famous lines (“To be, or not to be…” → neutral/tragic)

Topics: Reveals central themes (family, politics, revenge, death)

Word2Vec: Finds semantic similarity between words (e.g., “king” ↔ “queen”)

Networks: Graph of character co-occurrence to visualize interactions

Requirements
Python 3.8+

nltk, spacy, gensim, scikit-learn, matplotlib, pandas, wordcloud, networkx
