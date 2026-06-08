# Super Bowl Ad Sentiment Analysis

## Overview

This project investigates the relationship between **emotional resonance in viewer responses** and the **quantitative success of Super Bowl commercials**, measured using USA Today’s Ad Meter scores.

By analyzing YouTube comments using advanced Natural Language Processing (NLP) techniques, the study bridges the gap between **qualitative audience sentiment** and **quantitative performance metrics**, providing insights into what makes advertisements effective.

---

## Motivation & Significance

Super Bowl commercials represent one of the most influential advertising platforms, with costs rising significantly over time (over $7 million for a 30-second slot in 2024).

Understanding how viewers emotionally respond to these ads is critical because:

* Viewer sentiment provides **real-time feedback**
* Emotional engagement influences **brand perception and loyalty**
* Advertisers can optimize content based on **data-driven insights**

---

## Dataset

* Source: YouTube Data API v3
* 20 commercials:

  * Top 10 (highest Ad Meter scores)
  * Bottom 10 (lowest Ad Meter scores)
* 100 comments per video

### Features:

* Video metadata (views, likes, dislikes)
* Viewer comments
* Ad Meter scores

---

## Methodology

### Data Collection

* Extracted video statistics and comments using YouTube API
* Combined with Ad Meter rankings for performance comparison

---

### Data Preprocessing

* Removed URLs, punctuation, and non-ASCII characters
* Converted text to lowercase
* Tokenized comments for analysis

---

### 1. Sentiment Analysis

* Model: **BERT (transformers)**
* Classified comments as **positive or negative**

#### Key Observation:

* Top-performing ads showed **higher positive sentiment**
* Bottom ads showed **more negative and mixed responses**

---

### 2. Emotion Analysis

* Tool: **NRC Emotion Lexicon**
* Extracted emotions such as:

  * Joy
  * Trust
  * Sadness
  * Disgust

#### Insight:

* Top ads had stronger **joy and trust signals**
* Bottom ads showed **higher negative emotional variation**

---

### 3. Topic Modeling

* Technique: **Latent Dirichlet Allocation (LDA)**
* Vectorization: CountVectorizer

#### Key Topics Identified:

* Positive appreciation of commercials
* Religious and emotional themes
* Gender representation in sports
* Personal engagement and reactions

---

### 4. Semantic Similarity & Clustering

* Model: **Sentence-BERT (all-MiniLM-L6-v2)**

#### Identified Clusters:

* General appreciation
* Critical feedback
* Celebrity recognition
* Gender-related discussions
* Emotional engagement

---

### 5. Correlation Analysis

* Ad Meter vs Views → weak negative correlation
* Ad Meter vs Likes → moderate positive correlation

#### Insight:

* Likes are a **better indicator of ad success than views**
* High engagement reflects stronger audience approval

---

### 6. Celebrity Impact Analysis

* Used **Named Entity Recognition (NER)** to extract names
* Compared ads with vs without celebrity presence

#### Insight:

* Celebrity presence slightly improves perceived ad quality
* Does not guarantee higher engagement

---

## Key Insights

* Emotional resonance is a **strong predictor of ad success**
* Positive sentiment and engagement correlate with higher Ad Meter scores
* Viewer engagement (likes, reactions) is more meaningful than view count
* Ads that align with audience values perform better

---

## Business Recommendations

* **Focus on storytelling** to create emotional impact
* Use **targeted emotional appeals** (joy, trust, relatability)
* Ensure ads are **authentic and relatable**
* Leverage celebrity endorsements strategically
* Align messaging with audience expectations and values

---

## Research Extensions

* Expand dataset size beyond 20 commercials
* Incorporate data from other platforms (Instagram, TikTok)
* Use advanced models (e.g., RoBERTa) for prediction
* Analyze demographic-based sentiment differences

---

## Data Availability

The dataset was collected using the YouTube Data API and publicly available sources.
Raw comment data is not included due to API and usage limitations.

---

## Project Structure

* `INFO617_Monika_Saradha.pptx` – presentation
* `TA.docx` – dataset references and sources
* `README.md` – project overview


