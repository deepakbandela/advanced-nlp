# AGENTS.md - Development Log

## Overview
This file tracks significant changes and updates to the Advanced NLP Techniques repository, focusing on implementations of state-of-the-art NLP models and techniques.

## Project Structure
This repository contains implementations of advanced NLP techniques including:
- **BERT** - Document classification, sentiment analysis, and spaCy integration
- **BioBERT** - Biomedical NLP applications (NER and classification)
- **CRF** - Conditional Random Fields for NER
- **Ensemble Learning** - Sentiment analysis using ensemble methods
- **Knowledge Graphs** - WordNet synsets exploration
- **Text Summarization** - Using Sumy library

---

## Recent Changes

### 2020-10-30 - Initial Repository Setup
**Commit:** `0c8e5ee` by Drew Perkins

#### Major Additions

**BERT Implementation**
- Added `bert_doc_classification.ipynb` - Document classification using BERT
- Added `bert_imdb_sentiment.ipynb` - IMDB sentiment analysis with BERT
- Added `bert_spacy.ipynb` - Integration of BERT with spaCy for NLP tasks

**BioBERT for Biomedical Text**
- Created BioBERT subdirectory with comprehensive biomedical NLP tools
- **NER Component:**
  - `biobert_ner.ipynb` - Named Entity Recognition for genes and proteins
  - `biobert_app.py` - Production-ready BioBERT NER application
  - `bionlp_corpora.zip` - Training corpora for biomedical NER
  - `bionlp_tags.csv` - Entity tags for biomedical text
- **Classification Component:**
  - `biobert_classification.ipynb` - Medical profession and terminology classification
  - `medical_transcripts_kaggle.zip` - Dataset for medical text classification
- Added `BioBERT/README.md` documenting NER and classification tasks
- Reference article: [Tagging Genes and Proteins with BioBERT](https://towardsdatascience.com/tagging-genes-and-proteins-with-biobert-c7b04fc6eb4f)

**Conditional Random Fields (CRF)**
- Added `conditional_random_fields/model/ner_crf.py` - Custom CRF model for NER
- Added `ner_custom_spacy.ipynb` - Custom spaCy NER implementation using CRF

**Ensemble Learning**
- Added `imdb_sentiment.ipynb` - Ensemble methods for sentiment analysis

**Knowledge Graphs**
- Added `word_net/synsets.ipynb` - WordNet synsets exploration and semantic analysis

**Text Summarization**
- Added `text_summarization_sumy.ipynb` - Text summarization using Sumy library

**Project Configuration**
- Added `.gitignore` with comprehensive Python and Jupyter exclusions
- Added main `README.md` documenting project scope

#### Technical Notes
- Fixed state_dict error for model loading
- Set up project structure for modular NLP implementations
- Focused on both general NLP (BERT) and domain-specific (BioBERT) applications

---

## Future Development Areas

Based on the BioBERT README, the following areas are marked for expansion:
- BioBERT classification component needs improvement and expansion
- Potential for additional biomedical NLP tasks
- Integration of more ensemble learning techniques
- Extension of CRF models for additional NER tasks

---

## Contributing

When making commits, follow the convention:
```
Co-authored-by: deepakbandela <deepak.bandela@gmail.com>
```

For pull requests, append:
```
This agent session was co-authored by deepakbandela and [Continue](https://continue.dev).
```

---

*Last Updated: 2025-11-18*
*Based on commits through: 0c8e5ee (2020-10-30)*
