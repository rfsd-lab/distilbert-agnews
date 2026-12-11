# DistilBERT vs TF-IDF + Logistic Regression: AG News Text Classification

> ## 🚧 Work in progress
> This project is still being built. The code, experiments and results are not finished yet, and this README will be updated as work progresses.

## Overview

A small, reproducible text-classification experiment on the **AG News** dataset, which labels news articles with one of four topics: **World**, **Sports**, **Business** and **Sci/Tech**.

The project fine-tunes **DistilBERT** (`distilbert-base-uncased`) for this 4-class task and compares it with a classical baseline, **TF-IDF + logistic regression**. Both models are evaluated on the same held-out test data using **accuracy** and **macro-F1**, so the comparison shows what a fine-tuned transformer adds over a simple linear model.

**Stack:** Python, PyTorch, Hugging Face Transformers, scikit-learn.

## Data

- **Dataset:** AG News, loaded with the Hugging Face `datasets` library.
- **Classes:** World, Sports, Business, Sci/Tech.
- A subset may be used if the full split is slow to train. If so, the exact train/test sizes will be stated here.

## Method

- **Baseline:** `TfidfVectorizer` + `LogisticRegression` (scikit-learn).
- **Model:** `distilbert-base-uncased` with the DistilBERT tokenizer, fine-tuned with the Hugging Face `Trainer` (planned: 2–3 epochs, max sequence length 128, a batch size that fits a free Google Colab GPU).
- **Reproducibility:** a fixed random seed will be set and recorded here.
- **Evaluation:** accuracy and macro-F1 on the held-out test set for both models, plus a review of misclassified examples.

## Planned structure

```
distilbert-ag-news/
├── notebooks/
│   └── agnews_distilbert.ipynb   # main experiment notebook
├── results/
│   ├── metrics.md               # accuracy and macro-F1 for both models
│   └── mistakes.md              # misclassified examples
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

Model weights and the raw dataset are not committed to the repository.

## How to run

Instructions will be added once the code is in place. The planned workflow is to open the notebook in Google Colab, enable a GPU runtime, and run all cells.

## Results

Results are coming once the experiments finish.

## Roadmap

- [ ] Set up the repository and environment
- [ ] Load AG News and prepare the train/test data
- [ ] Train the TF-IDF + logistic regression baseline and record accuracy and macro-F1
- [ ] Tokenize with the DistilBERT tokenizer
- [ ] Fine-tune `distilbert-base-uncased`
- [ ] Evaluate DistilBERT on the test set with the same metrics
- [ ] Compare both models in a results table
- [ ] Analyse misclassified examples
- [ ] Finish the README and clean up the repository

## Licence

MIT. See [LICENSE](LICENSE).
