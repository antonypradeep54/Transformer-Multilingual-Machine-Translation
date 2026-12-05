# Transformer Multilingual Machine Translation

## Project Overview
An educational implementation of a multilingual Encoder–Decoder Transformer from scratch, inspired by [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017). A single model translates English into French or Hindi using target-language control tokens, without pretrained model weights.

**Project Status:** Completed – Experimental Implementation

## Objectives
- Implement the fundamental Transformer components in PyTorch.
- Train a shared multilingual Byte Pair Encoding (BPE) tokenizer.
- Explore multilingual translation and evaluate its quality and limitations.

## Dataset
WMT14 parallel translation data, after cleaning and before sequence-length filtering:

| Language pair | Training | Validation | Test |
|---|---:|---:|---:|
| English–French | 193,153 | 3,000 | 3,003 |
| English–Hindi | 32,508 | 520 | 2,507 |
| Total | 225,661 | 3,520 | 5,510 |

Preprocessing includes Unicode and whitespace normalization, control-character removal, duplicate identification, sequence preparation and attention masks. The shared BPE tokenizer has 16,000 tokens and is trained on training data.

## Architecture
A scaled-down encoder–decoder Transformer with token embeddings, positional encoding, multi-head self-attention, masked decoder self-attention, cross-attention, feed-forward networks, residual connections, layer normalization and output projection. No pretrained weights are used.

## Technology Stack
Python, PyTorch, Hugging Face Datasets and Tokenizers, NumPy, Pandas, Matplotlib, Seaborn, SacreBLEU and Google Colab.

## Training and Evaluation
The model was trained for five epochs on an NVIDIA Tesla T4 GPU, with random seed 42. Evaluation uses BLEU and qualitative translation examples. The notebook contains the detailed configuration, recorded metrics and execution outputs.

English–French translation showed measurable improvement, while English–Hindi translation remained largely unsuccessful. Results may vary between training runs.

## Limitations
- Approximately 6:1 imbalance in French and Hindi training pairs before sequence-length filtering.
- Limited training duration and model capacity.
- Incorrect, incomplete or repetitive translations and possible target-language confusion.
- Greedy decoding limitations.
- Evaluation on 500 test samples per language pair.

This is an educational experiment, not a production-grade translation system.

## Getting Started
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/antonypradeep54/Transformer-Multilingual-Machine-Translation/blob/main/Transformer_Multilingual_Machine_Translation.ipynb)

1. Open the notebook in Google Colab.
2. Select Runtime → Change runtime type → GPU (preferably Tesla T4).
3. Execute using Run All.
4. Review the training, evaluation and translation examples.

The notebook includes a GPU availability check. Interactive translation is disabled by default for uninterrupted execution. Saved outputs can be reviewed without retraining.

## Conclusion
The project demonstrates the machine learning lifecycle from data acquisition and tokenization to Transformer implementation, training, evaluation and inference. The difference in translation quality highlights the challenges of multilingual training with limited and imbalanced data.

## Reference
Vaswani, A., et al. (2017). [Attention Is All You Need](https://arxiv.org/abs/1706.03762). NeurIPS.

## License
Source code is licensed under the MIT License. Third-party datasets and assets remain subject to their respective licenses.
