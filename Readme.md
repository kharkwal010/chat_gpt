# WIDS Assignment Week 3

This project introduces character-level language modeling using PyTorch. The notebook provides a guided walkthrough of dataset handling, character encoding, batching strategies, and the implementation of a simple neural network for text generation, with specific emphasis on the bigram language model.

## Contents

- **Data Preparation:**
  - Downloads the Tiny Shakespeare dataset and stores it as a continuous text sequence.
  - Identifies all unique characters and maps them to integer indices for numerical processing.

- **Batching:**
  - Separates the dataset into training and validation portions.
  - Defines batching utilities to efficiently generate input-output pairs for the model.

- **Bigram Language Model:**
  - Implements a basic neural network (Bigram Language Model) that predicts the next character using only the current character.
  - Uses an embedding layer to directly convert characters into logits representing next-character probabilities.

- **Training:**
  - Trains the network using the cross-entropy loss function and the AdamW optimizer.
  - After training, the model is able to generate text sequentially, one character at a time.

## Key Concepts

### Bigram Language Model
A bigram language model predicts the next element in a sequence by considering only the immediately preceding element. In this notebook, the model learns the probability distribution of characters that follow each character. Despite its simplicity, this method provides a crucial foundation for understanding more advanced language models.

### Transformers (General Concept)
Transformers are modern neural network architectures that have transformed natural language processing. Unlike bigram models, transformers analyze the entire input sequence simultaneously using self-attention mechanisms. This enables them to capture long-distance relationships within text and produce more coherent and context-aware outputs.

Although this notebook focuses on a simple bigram model, it helps build intuition for understanding transformer-based architectures.

### Building a Small ChatGPT-like Model
This project serves as an introductory step toward developing a simplified ChatGPT-like system. ChatGPT is built using transformer architectures and trained on extensive text and conversational data to generate human-like responses. The essential ideas involved include:
- **Tokenization:** Dividing text into smaller units such as characters, words, or subwords for model input.
- **Contextual Modeling:** Leveraging models like transformers to generate text based on surrounding context.
- **Dialogue Training:** Training on conversational datasets so the model learns appropriate response patterns.

Beginning with a bigram model helps establish the core principles of sequence modeling, which can later be expanded to transformers and dialogue-based systems.

## How to Run
1. Execute all cells in the notebook in sequence.
2. The notebook will automatically download the dataset, preprocess the data, train the model, and generate example text output.

## References
- [Tiny Shakespeare Dataset](https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt)
- [Andrej Karpathy's nanoGPT](https://github.com/karpathy/nanoGPT)
- [PyTorch Documentation](https://pytorch.org/)
- [Attention Is All You Need (Transformer Paper)](https://arxiv.org/abs/1706.03762)
- [OpenAI ChatGPT](https://openai.com/blog/chatgpt/)
