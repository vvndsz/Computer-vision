# Advanced Computer Vision with Multimodal Foundation Models

This project demonstrates the use of powerful **multimodal foundation models** in performing core computer vision tasks using Python and Jupyter Notebooks. Leveraging cutting-edge models like **CLIP** and **Qwen-VL 2.5**, this project showcases the versatility and strength of modern vision-language models in areas such as:

- **Image Embedding Extraction**
- **Zero-Shot Image Classification**
- **Image Captioning**
- **Object Detection**

> All notebooks are modular, well-commented, and designed to work independently.

---

## Motivation

The goal of this project is to explore **AI models that understand both images and text**, without the need for large domain-specific training datasets. This approach is especially useful when:

- You want to **classify or describe images without retraining**.
- You need **vision + language tasks** like captioning or detection using **pretrained models**.
- You’re exploring **zero-shot** or **few-shot learning** approaches.

By utilizing **CLIP** and **Qwen-VL**, we can bypass traditional training pipelines and instead rely on the deep contextual knowledge of these foundation models.

---

## Technologies & Frameworks

- `Python 3.x`
- `Jupyter Notebooks`
- [`CLIP`](https://github.com/openai/CLIP) by OpenAI
- [`Qwen-VL`](https://huggingface.co/Qwen/Qwen-VL) by Alibaba
- `Transformers` (Hugging Face)
- `Torch / PyTorch`
- `PIL` (Pillow)
- `Matplotlib` & `Seaborn` for visualization

---

## Notebooks Overview

### 1️ 1_Embeddings.ipynb
- Uses **CLIP** to generate **image embeddings**.
- Helps in performing downstream tasks like similarity search, clustering, etc.
- Embeddings can be stored and reused for semantic search engines or recommendation systems.

### 2️ 2_Zero_Shot_Classification_CLIP.ipynb
- Applies **zero-shot classification** using CLIP.
- Uses **text prompts** to describe image categories.
- Calculates cosine similarity between image and text embeddings to classify without training.

### 3️ 3_Image_Captioning.ipynb
- Takes images as input and returns **natural language captions**.
- Uses a **pretrained captioning model** to generate context-aware, semantically rich descriptions.
- Ideal for accessibility use cases, search indexing, or social media automation.

### 4️ 4_Object_Detection_Using_Qwen_2_5VL.ipynb
- Leverages **Qwen-VL 2.5** for **object detection**.
- Returns labels and bounding boxes of detected objects.
- Results are plotted on top of the original images using `matplotlib`.

---


## File Structure

```bash
📁 computer-vision-foundation-models/
├── 1_Embeddings.ipynb
├── 2_Zero_Shot_Classification_CLIP.ipynb
├── 3_Image_Captioning.ipynb
├── 4_Object_Detection_Using_Qwen_2_5VL.ipynb
├── images/ (optional - store test samples)
└── README.md

