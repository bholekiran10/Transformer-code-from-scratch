# PyTorch Transformer from Scratch: German-to-English Translation

This repository contains a lightweight, sequence-to-sequence (Seq2Seq) Transformer model implemented entirely from scratch using PyTorch. The model includes custom implementations of Positional Encoding, Multi-Head Attention, Position-wise Feed-Forward networks, and Encoder/Decoder layers, matching the core architectural principles of the original *Attention Is All You Need* paper. 

It is designed as an educational blueprint to demonstrate how machine translation works on a small dataset (Multi30k German-English image captions) without relying on pre-trained language model weights.

---

## ⚡ Accelerated Execution (Recommended)

Because training neural networks is computationally expensive, **it is highly recommended to run this script/notebook on Google Colab** using a free GPU accelerator (such as a T4 GPU). 
* Running on a CPU locally can take a significant amount of time per epoch.
* Running on Google Colab with a GPU will drastically reduce training times to just a few minutes.

---

## 📂 Project Structure & Data Setup

The script expects a specific data directory structure to load the dataset. By default, the script looks for files in the `/content/data/` directory (the standard layout when working in Google Colab).

Before running the script, ensure you have a `data` folder containing the compressed Multi30k dataset files:

```text
📁 your-project-directory (or Google Colab /content/)
└── 📁 data
    ├── train.de.gz
    ├── train.en.gz
    ├── val.de.gz
    ├── val.en.gz
    ├── test_2016_flickr.de.gz
    └── test_2016_flickr.en.gz
└── transformer.py