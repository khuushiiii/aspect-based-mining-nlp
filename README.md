# Explainable Aspect-Based Opinion Mining

An NLP system that performs Aspect-Based Sentiment Analysis (ABSA) on e-commerce reviews using a BERT transformer model — identifying individual product aspects within a review and predicting sentiment for each one, rather than scoring the review as a single positive/negative whole.

![Python](https://img.shields.io/badge/Python-3.8+-blue) ![PyTorch](https://img.shields.io/badge/PyTorch-BERT-red) ![Streamlit](https://img.shields.io/badge/Interface-Streamlit%2FGradio-orange)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Example](#example)
- [Tech Stack](#tech-stack)
- [Performance](#performance)
- [Getting Started](#getting-started)
- [Authors](#authors)
- [License](#license)

## Overview

Traditional sentiment analysis treats a review as a single opinion — positive, negative, or neutral. But most real reviews are mixed: delivery was slow, the product itself was great. This project identifies specific aspects within a review (delivery, quality, price, etc.) and predicts sentiment for each one independently, using a fine-tuned BERT model. It also detects likely fake reviews, summarizes feedback at scale, and explains its predictions through an interactive dashboard rather than acting as a black box.

## Features

- Aspect-Based Sentiment Analysis (ABSA) — sentiment scored per aspect, not per review
- BERT-based contextual sentiment classification
- Automatic aspect extraction using NLP and POS tagging
- Fake review detection
- Review summarization
- Explainable, aspect-wise predictions with confidence scores
- Mixed-sentiment handling within a single review
- Confidence score visualization
- Trend analysis and word cloud generation
- Meta-learning feedback loop for continuous improvement
- Interactive Streamlit/Gradio interface

## Example

Input:
```
Delivery was late but product quality is excellent.
```

Output:
```
Delivery  → Negative
Quality   → Positive
```

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| NLP | NLTK, spaCy |
| Classical ML | scikit-learn, TF-IDF |
| Deep Learning | BERT-base-uncased, PyTorch, HuggingFace Transformers |
| Interface | Streamlit / Gradio |

## Performance

| Model | Accuracy |
|---|---|
| Naive Bayes | 72% |
| SVM | 76% |
| LSTM | 82% |
| BERT (Proposed Model) | 86% |

## Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
git clone https://github.com/khuushiiii/aspect_based_opinion_mining.git
cd aspect_based_opinion_mining
pip install -r requirements.txt
```

### Run

```bash
python app.py
```

## Authors

- Khushi Sharma — 23BCE0164
- Vihan Wadhawan — 23BCE0023

Course: Natural Language Processing

## License

This project is open source and available under the [MIT License](LICENSE).
