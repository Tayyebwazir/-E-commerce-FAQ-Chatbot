# -E-commerce-FAQ-Chatbot
📌 Overview
The E-commerce FAQ Chatbot is a Streamlit-based web app that instantly answers customer questions using similarity matching.
It preprocesses both stored FAQs and user queries through tokenization, stopword removal, and punctuation cleaning, then applies TF-IDF Vectorization and cosine similarity to find the most relevant answer.

This chatbot is perfect for online stores to reduce customer service workload and provide quick, accurate responses.

✨ Features
Web-based interface powered by Streamlit.

Preprocessing pipeline:

Lowercasing

Tokenization

Stopword removal (NLTK)

Punctuation removal

TF-IDF + Cosine Similarity for matching user queries with FAQs.

Custom FAQ Dataset Support — easily add new Q&A pairs.

Fallback response when no close match is found.

No internet needed — works offline after setup.

🛠️ Tech Stack
Frontend & Backend: Streamlit

NLP Tools: NLTK (stopwords), string (punctuation removal)

Vectorization: Scikit-learn TfidfVectorizer

Similarity Matching: Cosine Similarity (Scikit-learn)
