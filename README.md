# Hybrid BPSO-IGA Hindi Summarization

A hybrid extractive-abstractive system for **semantic summarization of Hindi documents**, combining **Binary Particle Swarm Optimization (BPSO)** and an **Improved Genetic Algorithm (IGA)**.

---

## 📝 Project Overview

Automatic summarization of Hindi text is challenging due to its rich morphology and limited NLP resources. This project generates **concise, semantically rich, and diverse summaries**.

- **Extractive Summarization:** BPSO + IGA selects important and non-redundant sentences.
- **Sentence Representation:** Uses **Sentence Transformers (distiluse-base-multilingual-cased-v2)** for high-quality embeddings.
- **Optional Abstractive Enhancement:** Summaries can be refined using **mT5 multilingual model**.

Works well on **news articles, reports, and multi-document inputs**.

---

## 📚 Dataset

The primary dataset used is the [**BBC Hindi News Articles Dataset - Detailed**](https://www.kaggle.com/datasets/aadisrivastava/bbc-hindi-news-articles-dataset-detailed) from Kaggle. It includes:

- **Headline:** News title  
- **Content:** Full article text  
- **Category:** Article category  

Place the CSV file in the `data/` folder.

---

## ⚙️ Features

- Extracts **semantically important sentences**  
- Minimizes redundancy using **hybrid optimization**  
- Supports **cross-lingual sentence embeddings** for Hindi  
- Optional **abstractive refinement** using mT5  
- Scalable for **large Hindi datasets**

---

## 🛠️ Technologies Used

- **Python**  
- **Libraries:** `numpy`, `pandas`, `sentence-transformers`, `transformers`, `torch`  
- **Algorithms:** BPSO, Improved Genetic Algorithm (IGA)  

---

## 📂 Project Structure

