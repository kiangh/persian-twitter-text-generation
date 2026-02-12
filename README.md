# Persian Twitter Text Generation using RNN 🐦🧠

## Overview
This project implements a **Persian (Farsi) text generation model** trained on Twitter data using **Recurrent Neural Networks (RNN)**.
The goal is to learn language patterns from real Persian tweets and generate coherent, human‑like Persian text.

This project demonstrates end‑to‑end **NLP and Deep Learning skills**, from text preprocessing to sequence modeling and text generation.

---

## Project Structure

- `twitter_dataset.ipynb`  
  **Dataset preparation & preprocessing**
  - Loading raw Persian Twitter data
  - Cleaning and normalizing Persian text
  - Tokenization and vocabulary construction
  - Creating input sequences for sequence modeling
  - Saving tokenizer for inference

- `generate_text.ipynb`  
  **Model training & text generation**
  - Building RNN-based language model (LSTM/GRU)
  - Training on tokenized Persian text
  - Saving trained model
  - Generating new Persian text based on seed input

---

## Model Artifacts
- `model.h5` – trained RNN language model
- `tokenizer.pkl` – tokenizer used during training (required for inference)

---

## NLP & Deep Learning Techniques
- Persian text normalization
- Tokenization and sequence padding
- Word-level language modeling
- Recurrent Neural Networks (RNN)
- LSTM / GRU layers
- Text generation using probabilistic sampling

---

## Tools & Technologies
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Jupyter Notebook
- Pickle (model persistence)

---

## Example Use Case
- Generating Persian text similar to Twitter content
- Studying linguistic patterns in Persian social media
- Foundations for chatbot or conversational AI in Persian

---

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/your-username/persian-twitter-text-generation.git
```
2. Open Jupyter Notebook:
```
jupyter notebook
```
3. Run notebooks in order:
```
twitter_dataset.ipynb
generate_text.ipynb
```
