# Transformer Multilingual Machine Translation

## Project overview
An educational implementation of a multilingual Encoder-Decoder Transformer from scratch, inspired by the 2017 paper [Attention Is All You Need](https://arxiv.org/abs/1706.03762).

**Status:** Planned / initial setup. No trained model or evaluation results are available yet.

## Objectives
- Implement a scaled-down Transformer in PyTorch without pretrained model weights or recurrent layers.
- Train a shared subword tokenizer on training data only.
- Support English-to-French and English-to-Hindi translation using target-language tokens.
- Evaluate translation quality and document limitations.

## Architecture
The planned model includes token embeddings, positional encoding, multi-head self-attention, masked decoder self-attention, encoder-decoder cross-attention, feed-forward networks, residual connections and layer normalization.

## Data
English–French and English–Hindi parallel corpora will be assessed for availability, licensing, quality and size before selection. Training, validation and test splits will be kept separate.

## Roadmap
1. Dataset exploration and preparation
2. Shared tokenizer development
3. Transformer implementation
4. English-to-French baseline training
5. Multilingual training
6. Evaluation (BLEU, chrF and qualitative examples)
7. Documentation and reproducibility
8. Optional translation application

## License
Source code is licensed under the MIT License. Third-party datasets and other assets remain subject to their own licenses.
