## setup

- Dataset used is "fancyzhx/ag_news", which has 4 classes: World, Sports, Business, Sci/Tech
- Split: 8,000 shuffled training rows, reduced in order to speed up training time, full 7,600 balanced test rows (1,900 per class)
- Baseline: TF-IDF Vectorizer + Logistic Regression (max_iter=1000)
- Fine-tuned model: distilbert-base-uncased, running on T4 colab GPU
- Training parameters  and details for model fine-tuning: 3 epochs, max_length = 128, lr = 2e-5, batch_size = 16, weight_decay = 0.01, seed = 2026, runtime = 270.4s, final train loss = 0.2567

## Overall Results

- TF-IDF + Logistic Regression: 88.26% accuracy, 88.21% macro-F1
- distilBERT: 91.51% accuracy, 91.49% macro-F1
Gain: +3.25% accuracy, +3.28% macro-F1


## Per-class f1

- World: 0.89 -> 0.92 (+0.03)
- Sports: 0.94 -> 0.97 (+0.03)
- Business: 0.85 -> 0.88 (+0.03)
- Sci/Tech: 0.85 -> 0.89 (+0.04)