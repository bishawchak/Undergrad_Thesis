#  Detection of LLM (Large Language Model) Generated Text using LSTM (Long Short-Term Memory)

### 🎓 Undergraduate Thesis — Department of Electronics and Communication Engineering  
**Khulna University of Engineering & Technology (KUET), Bangladesh**  
**Author:** Bishaw Kirti Chakma (Roll: 1809061)  
**Supervisor:** Dr. Md. Foisal Hossain, Professor, Dept. of ECE, KUET  
**Date:** February 2024  

---

## 📘 Overview
Large Language Models (LLMs) like GPT-3 and GPT-4 have transformed natural language processing by generating human-like text.  
However, the misuse of these models for misinformation and fake content has become a growing concern.  

This research proposes a **Long Short-Term Memory (LSTM)** based detection system to distinguish between **LLM-generated text** and **human-written text** with high accuracy.

---

## 🎯 Objectives
- Develop an **LSTM-based classifier** to identify artificially generated text.  
- Use **custom feature extraction** to capture subtle language inconsistencies.  
- Compare the model with **DistilBERT** and **CNN** architectures.  
- Evaluate performance using metrics like **Accuracy, Precision, Recall, and F1 Score**.

---

## ⚙️ Methodology
The proposed pipeline includes:
1. **Data Collection:** Datasets from “LLM - Detect AI Generated Text” and “DAIGT-V2/V3”.  
2. **Preprocessing:** Tokenization, stopword removal, lemmatization, and embedding generation.  
3. **Model Design:**  
   - Text Vectorization  
   - Embedding Layer (64 dimensions)  
   - Two Bidirectional LSTM layers  
   - Dense layers for binary classification  
4. **Evaluation Metrics:** Accuracy (0.98), Precision (0.99), Recall (0.97), F1 Score (0.98).

---

## 🧩 Model Architecture
- Input → Embedding (64d) → Bi-LSTM (128) → Bi-LSTM (64) → Dense(16, ReLU) → Dense(1, Sigmoid)

---

## 📊 Results

| 🧠 Model | ⚙️ Architecture | 🎯 Accuracy | 💬 Precision | 🔁 Recall | 🏆 F1 Score |
|----------|----------------|-------------|---------------|-----------|-------------|
| **LSTM (Proposed)** | 2 Bi-LSTM + Dense | **0.98** | **0.99** | **0.97** | **0.98** |
| DistilBERT | Transformer | 0.94 | 0.96 | 0.92 | 0.94 |
| CNN | Conv1D + MaxPool | 0.93 | 0.95 | 0.90 | 0.92 |

✅ **Result:** LSTM achieved the best accuracy (98%) while maintaining faster training and lower resource usage.

---

## 🧩 Model Comparison

| Metric | LSTM | DistilBERT | CNN |
|--------|------|-------------|-----|
| Training Time | ⏱️ 15 min | ⏱️ 2 hr 37 min | ⏱️ 35 min |
| Parameters | 3.2M | 66M | 7.8M |
| GPU Memory | 🔋 2 GB | 🔋 8 GB | 🔋 3 GB |

---

## 💡 Future Works
- Extend experiments with multilingual and domain-specific datasets.  
- Explore transformer-based detectors like **RoBERTa, ALBERT, and T5**.  
- Incorporate **multimodal analysis** (text + metadata/images).  
- Develop a **real-time web application** for automated text authenticity detection.

---

