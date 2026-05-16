# Video–Text Scene Retrieval System

A deep learning-based multimodal retrieval system that retrieves relevant video scenes using natural language queries. The system learns semantic relationships between video and text by mapping both modalities into a shared embedding space for efficient similarity-based retrieval.

---

# Team Members

* Dhiksha Subash Sripriya
* Poorvajha G

---

# Project Overview

The Video–Text Scene Retrieval System enables users to retrieve relevant video clips using free-form natural language queries. The model captures spatiotemporal information from videos and semantic meaning from textual queries to perform accurate multimodal retrieval.

The system is designed with an optimized feature extraction and caching pipeline for scalable and efficient retrieval.

---

# Key Features

* Retrieve video clips using natural language queries
* Spatiotemporal video feature extraction
* Semantic understanding of textual queries
* Shared embedding space for video-text similarity matching
* Optimized feature extraction and caching pipeline
* Sliding-window based scene retrieval
* Scalable retrieval pipeline for large-scale datasets

---

# System Architecture

## Video Encoder

* Implemented using **R(2+1)D CNN**
* Extracts spatiotemporal features from video clips

## Text Encoder

* Implemented using **BiLSTM (Bidirectional LSTM)**
* Captures contextual and semantic information from textual queries

## Shared Embedding Space

* Maps video and text embeddings into a common latent space
* Enables cosine similarity-based retrieval

---

# Dataset

## Charades Dataset

The project uses the **Charades Dataset**, which contains:

* Annotated indoor activity videos
* Temporal action segments
* Corresponding textual descriptions

The dataset is used for training and evaluating multimodal retrieval performance.

---

# Methodology

1. Preprocess video and text data
2. Extract video features using the R(2+1)D CNN encoder
3. Generate textual embeddings using the BiLSTM encoder
4. Store video embeddings for efficient retrieval
5. Convert user query into embedding representation
6. Compute similarity between query and video embeddings
7. Retrieve top matching video scenes

---

# Technologies Used

* Python
* PyTorch
* OpenCV
* CUDA
* NumPy
* Pandas
* FFmpeg
* Gradio

---

# Model Components

| Component           | Description              |
| ------------------- | ------------------------ |
| Video Encoder       | R(2+1)D CNN              |
| Text Encoder        | BiLSTM                   |
| Embedding Dimension | 256                      |
| Loss Function       | InfoNCE Contrastive Loss |
| Retrieval Method    | Cosine Similarity        |
| Dataset             | Charades                 |

---

# Results

* Effective alignment between video and text modalities
* Improved retrieval accuracy using contrastive learning
* Optimized feature representation for efficient retrieval
* Scalable inference pipeline suitable for large datasets

---

# Example Query

```python
QUERY = "person riding a cycle"
```

The system retrieves the most semantically relevant video scenes based on similarity scores between video and text embeddings.

