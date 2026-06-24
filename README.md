# 🆎 Natural Language Processing Practice

| ![Reasoning Models Architecture](HF-LLM-Course-Notes/12\)%20Building%20Reasoning%20Models/img/1.png) |
|:--:|
| *Figure: Building Reasoning Models – conceptual overview* |

<p align="center">
  <a href="#-introduction"><img src="https://img.shields.io/badge/Introduction-📘-blue?style=for-the-badge"></a>
  <a href="#-table-of-contents"><img src="https://img.shields.io/badge/Table%20of%20Contents-📑-green?style=for-the-badge"></a>
  <a href="#%EF%B8%8F-technical-stack"><img src="https://img.shields.io/badge/Tech%20Stack-⚙️-orange?style=for-the-badge"></a>
  <a href="#-repository-structure"><img src="https://img.shields.io/badge/Structure-🏗️-purple?style=for-the-badge"></a>
  <a href="#-setup"><img src="https://img.shields.io/badge/Setup-🚀-red?style=for-the-badge"></a>
  <a href="#-course-chapters"><img src="https://img.shields.io/badge/Chapters-📖-yellow?style=for-the-badge"></a>
</p>

---

## 📘 Introduction

Welcome to **Natural Language Processing Practice** – a hands‑on repository covering the entire spectrum of NLP, from classical algorithms to cutting‑edge large language models (LLMs). This repo is structured around the **Hugging Face LLM Course**, supplemented with extensive practical notebooks on foundational NLP libraries and advanced fine‑tuning techniques.

You'll find:
- 🧪 **12 comprehensive chapters** with both code (notebooks) and detailed notes.
- 📚 **Classical NLP algorithms** implemented using NLTK, spaCy, Gensim, scikit‑learn, and fastText.
- 🔧 **LLM fine‑tuning** with quantization and Unsloth for efficient training.
- 🗂️ **Inputs & Outputs** folders containing datasets and results used throughout the projects.
- 🖼️ **Demo images** for each chapter to visualize key concepts.

Whether you're new to NLP or looking to master Hugging Face libraries, this repository provides a structured, practical learning path.

---

## 📑 Table of Contents

- [🧠 Natural Language Processing Practice](#-natural-language-processing-practice)
  - [📘 Introduction](#-introduction)
  - [📑 Table of Contents](#-table-of-contents)
  - [⚙️ Technical Stack](#️-technical-stack)
  - [🏗️ Repository Structure](#️-repository-structure)
  - [🚀 Setup](#-setup)
  - [📖 Course Chapters](#-course-chapters)
    - [Chapter 1: NLP and LLM Introduction](#chapter-1-nlp-and-llm-introduction)
    - [Chapter 2: 🤗 Transformers Library](#chapter-2--transformers-library)
    - [Chapter 3: Fine‑Tuning Pretrained Models](#chapter-3-finetuning-pretrained-models)
    - [Chapter 4: Sharing and Using Pretrained Models](#chapter-4-sharing-and-using-pretrained-models)
    - [Chapter 5: 🤗 Datasets Library](#chapter-5--datasets-library)
    - [Chapter 6: 🤗 Tokenizers Library](#chapter-6--tokenizers-library)
    - [Chapter 7: Classical NLP Tasks](#chapter-7-classical-nlp-tasks)
    - [Chapter 8: Forum Management](#chapter-8-forum-management)
    - [Chapter 9: 🤗 Gradio Library](#chapter-9--gradio-library)
    - [Chapter 10: 🤗 Argilla Library](#chapter-10--argilla-library)
    - [Chapter 11: Fine‑Tuning LLMs](#chapter-11-finetuning-llms)
    - [Chapter 12: Building Reasoning Models](#chapter-12-building-reasoning-models)
  - [🧬 Classical NLP Algorithms](#-classical-nlp-algorithms)
  - [🔧 LLM Fine‑Tuning](#-llm-finetuning)
  - [🗂️ Inputs & Outputs](#️-inputs--outputs)
  - [🎓 Certification](#️-certification)
  - [📜 License](#-license)

---

## ⚙️ Technical Stack

The repository leverages a Rich Ecosystem of NLP and LLM libraries.

**Core Libraries:**

| Category | Technologies |
|----------|--------------|
| **Deep Learning** | PyTorch, TensorFlow |
| **Hugging Face Ecosystem** | Transformers, Datasets, Tokenizers, Gradio, Argilla, PEFT, TRL, SFT Trainer, Unsloth |
| **Classical NLP** | NLTK, spaCy, Gensim, scikit‑learn, fastText, Word2Vec |
| **Fine‑Tuning & Quantization** | bitsandbytes, GPTQ, AWQ, Unsloth |
| **Utilities** | Jupyter, NumPy, Pandas, Matplotlib, Seaborn |

---

## 🏗️ Repository Structure

```plaintext
Natural-Language-Processing-Practice/
│
├── HF-LLM-Course-Notebooks/          # Code notebooks for each chapter
│   ├── 1) NLP and LLM Introduction/
│   ├── 2) Transformers Library/
│   ├── 3) FineTuning PreTrained Models/
│   ├── 4) Sharing and Using PreTrained Models/
│   ├── 5) Datasets Library/
│   ├── 6) Tokenizers Library/
│   ├── 7) Classical NLP Tasks/
│   ├── 8) Forum Management/
│   ├── 9) Gradio Library/
│   ├── 10) Argilla Library/
│   ├── 11) FineTuning LLMs/
│   └── 12) Building Reasoning Models/
│
├── HF-LLM-Course-Notes/              # Detailed notes and explanations
│   ├── 1) NLP and LLM Introduction/
│   ├── 2) Transformers Library/
│   ├── ...
│   └── 12) Building Reasoning Models/
│
├── LLM_FineTuning/                   # Additional fine‑tuning experiments
│   ├── 1)_Different_Quantization.ipynb
│   └── 2)_FineTuning_via_Unsloth/
│
├── Natural Language Processing (Algorithms and Libraries)/
│   ├── 1)_Token_Operations_(Spacy).ipynb
│   ├── 2)_Stemming_and_Lemmatization_(NLTK, Spacy).ipynb
│   ├── 3)_Language_Processing_Pipeline_(Spacy).ipynb
│   ├── 4)_Bag_of_Words_(SkLearn).ipynb
│   ├── 5)_Stop_Words_(Spacy).ipynb
│   ├── 6)_TF_IDF_and_BOW[n_grams]_(SkLearn, Spacy).ipynb
│   ├── 7)_Word_Vector_and_Embedding_(Spacy).ipynb
│   ├── 8)_News_Classification_(Spacy).ipynb
│   ├── 9)_Word_Vectors_Operations_(Gensim).ipynb
│   ├── 10)_News_Classification_(Gensim).ipynb
│   ├── 11)_Custom_Model_(fastText).ipynb
│   └── 12)_Text_Classification_(fastText).ipynb
│
├── Inputs/                           # Input datasets for notebooks
├── Outputs/                          # Generated outputs
├── Demo/                             # Chapter‑wise demo images
│   ├── chp1.png
│   ├── chp2.png
│   ├── ...
│   └── chp12.png
│
├── .gitignore
├── environment.yml                   # Conda environment
├── requirements.txt                  # pip dependencies
└── README.md                         # This File
```

---

## 🚀 Setup

Follow these steps to get started:

1. **Clone the repository**  
   ```bash
   git clone https://github.com/KraTUZen/Natural-Language-Processing-Practice.git
   cd Natural-Language-Processing-Practice
   ```

2. **Create a virtual environment** (recommended)  
   - Using Conda:  
     ```bash
     conda env create -f environment.yml
     conda activate nlp-practice
     ```
   - Using pip:  
     ```bash
     python -m venv venv
     source venv/bin/activate   # On Windows: venv\Scripts\activate
     pip install -r requirements.txt
     ```

3. **Verify installation**  
   ```bash
   python -c "import transformers; print('Transformers version:', transformers.__version__)"
   ```

4. **Launch Jupyter**  
   ```bash
   jupyter notebook
   ```
   Then navigate to any chapter folder to run the notebooks.

> **Note:** Some notebooks require additional data downloads (e.g., models, datasets). The `Inputs/` folder contains pre‑downloaded data where applicable. API keys may be needed for certain sections (e.g., using Hugging Face Hub, Argilla). Create a `.env` file in the root with your keys if required.

---

## 📖 Course Chapters

Each chapter is split into **Notebooks** (code) and **Notes** (theory/diagrams). Below are visual summaries using the demo images from the `Demo/` folder.

| Chapter | Title | Demo |
|:-------:|-------|:----:|
| **1** | NLP and LLM Introduction | ![Ch1](Demo/chp1.png) |
| **2** | 🤗 Transformers Library | ![Ch2](Demo/chp2.png) |
| **3** | Fine‑Tuning Pretrained Models | ![Ch3](Demo/chp3.png) |
| **4** | Sharing and Using Pretrained Models | ![Ch4](Demo/chp4.png) |
| **5** | 🤗 Datasets Library | ![Ch5](Demo/chp5.jpeg) |
| **6** | 🤗 Tokenizers Library | ![Ch6](Demo/chp6.jpeg) |
| **7** | Classical NLP Tasks | ![Ch7](Demo/chp7.jpeg) |
| **8** | Forum Management | ![Ch8](Demo/chp8.png) |
| **9** | 🤗 Gradio Library | ![Ch9](Demo/chp9.jpeg) |
| **10** | 🤗 Argilla Library | ![Ch10](Demo/chp10.png) |
| **11** | Fine‑Tuning LLMs | ![Ch11](Demo/chp11.jpeg) |
| **12** | Building Reasoning Models | ![Ch12](Demo/chp12.jpg) |

### Chapter 1: NLP and LLM Introduction
Foundational concepts: what is NLP, evolution from rule‑based to LLMs, overview of the Hugging Face ecosystem.

### Chapter 2: 🤗 Transformers Library
Introduction to the `transformers` library – pipelines, model hubs, and using pretrained models for inference.

### Chapter 3: Fine‑Tuning Pretrained Models
How to adapt a pretrained model to your own data using the `Trainer` API and custom training loops.

### Chapter 4: Sharing and Using Pretrained Models
Pushing models to the Hugging Face Hub, versioning, and using models from the community.

### Chapter 5: 🤗 Datasets Library
Efficient data loading, preprocessing, and streaming with `datasets`. Covers map, filter, and interleaving.

### Chapter 6: 🤗 Tokenizers Library
Deep dive into tokenization – building a tokenizer from scratch, training on custom data, and integration with models.

### Chapter 7: Classical NLP Tasks
Revisiting classic problems (NER, POS tagging, text classification) using both traditional and transformer‑based approaches.

### Chapter 8: Forum Management
Practical project: building a system to manage forum posts – spam detection, topic modeling, and user engagement.

### Chapter 9: 🤗 Gradio Library
Creating interactive demos for NLP models with Gradio, deploying as web apps.

### Chapter 10: 🤗 Argilla Library
Data annotation and curation with Argilla – building high‑quality datasets for training.

### Chapter 11: Fine‑Tuning LLMs
Advanced fine‑tuning of large language models using PEFT (LoRA, QLoRA) and the `trl` library.

### Chapter 12: Building Reasoning Models
Techniques for enabling models to reason, including chain‑of‑thought prompting, tool use, and multi‑step inference.

---

## 🧬 Classical NLP Algorithms

The `Natural Language Processing (Algorithms and Libraries)` folder contains 12 standalone notebooks that cover fundamental NLP concepts using popular libraries:

| # | Topic | Libraries |
|---|-------|-----------|
| 1 | Token Operations | spaCy |
| 2 | Stemming & Lemmatization | NLTK, spaCy |
| 3 | Language Processing Pipeline | spaCy |
| 4 | Bag of Words | scikit‑learn |
| 5 | Stop Words | spaCy |
| 6 | TF‑IDF & n‑grams | scikit‑learn, spaCy |
| 7 | Word Vectors & Embeddings | spaCy |
| 8 | News Classification | spaCy |
| 9 | Word Vector Operations | Gensim |
| 10 | News Classification | Gensim |
| 11 | Custom Model | fastText |
| 12 | Text Classification | fastText |

These notebooks use data from the `Inputs/` folder and produce results that can be saved to `Outputs/`.

---

## 🔧 LLM Fine‑Tuning

The `LLM_FineTuning` folder provides additional resources for training LLMs efficiently:

- **`1)_Different_Quantization.ipynb`** – Demonstrates various quantization techniques (bitsandbytes, GPTQ, AWQ) to reduce memory usage.
- **`2)_FineTuning_via_Unsloth`** – Uses the Unsloth library for fast and memory‑efficient fine‑tuning on consumer GPUs.

These notebooks leverage the `Inputs/` folder for datasets and store fine‑tuned models (or checkpoints) in `Outputs/`.

---

## 🗂️ Inputs & Outputs

- **`Inputs/`**: Contains all datasets, example texts, and raw data used across the notebooks (e.g., CSV files, text corpora, pre‑tokenized data).  
- **`Outputs/`**: Holds generated outputs such as fine‑tuned model checkpoints, predictions, logs, and visualizations.

When running notebooks, ensure that the paths to `Inputs/` and `Outputs/` are correctly set. Most notebooks are configured to use relative paths.

---
## 🎓 Certification

<p align="center">
  <img 
    src="https://certificates.simplicdn.net/share/9827116_7393693_1770727278249.png" 
    alt="NLP and Text Mining Tutorial Certificate" 
    width="600"
    style="border: 2px solid #ddd; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.2);"
  />
</p>

<p align="center"><i>NLP and Text Mining Tutorial Certificate</i></p>


---
## 📜 License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

---

<div align="center">
  
**⭐ If you find this repository helpful, please consider giving it a star!**

*Mastering NLP, one chapter at a time.*

[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-KraTUZen-FFD21E?style=for-the-badge)](https://huggingface.co/KraTUZen)

</div>
