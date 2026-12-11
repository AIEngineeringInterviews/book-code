# AI Engineering Interviews — Companion Code
Welcome to the official companion code repository for **AI Engineering Interviews**.

This repository complements the book with executable Jupyter notebooks, practical implementations, and hands-on coding exercises. It is designed to help readers deepen their technical understanding through implementation, and prepare for AI engineering interviews.

### Repository Structure 

- [`notebooks/`](notebooks/): Chapter-specific Jupyter notebooks that provide detailed implementations, numerical experiments, and programmatic validation of key concepts
  covered in the book.
- [`pytorch-series/`](pytorch-series/): A six-part, hands-on PyTorch series designed to strengthen implementation skills and prepare readers for technical coding interviews.

### How to Use This Repository

For the best learning experience, we recommend reading the corresponding chapter in the book before exploring its companion notebook. Readers are encouraged to execute the code, experiment with different configurations, and extend the implementations to further develop their understanding.

## Chapter Notebooks
The following notebooks accompany the corresponding chapters in the book. Each notebook provides hands-on implementations, numerical experiments, and practical demonstrations of key technical concepts.

| Chapter | Notebook | Topics covered |
|---|---|---|
| 2. Pretrained Models | [`View Notebook`](notebooks/ch02_pretrained_models.ipynb) | Scaling laws, training compute, Chinchilla-optimal training, overtraining, mixture-of-experts (MoE), and model parameter estimation |
| 3. Prompt Engineering | [`View Notebook`](notebooks/ch03_prompt_engineering.ipynb) | Context-window assembly under a token budget, temperature, zero- and few-shot templates, dynamic example selection, self-consistency voting, JSON validation with retry, and prompt-injection delimiting |
| 4. RAG and Agents | [`View Notebook`](notebooks/ch04_rag_and_agents.ipynb) | Chunking strategies, sparse and dense retrieval, BM25, hybrid retrieval, reciprocal rank fusion, reranking, retrieval metrics, and tool-calling agents |
| 5. Evaluation | [`View Notebook`](notebooks/ch05_evaluation.ipynb) | Perplexity, BLEU, ROUGE, exact match, F1, pass@k, Elo ratings, LLM-as-a-judge, position bias, and n-gram contamination checks |
| 6. Machine Learning Foundation | [`View Notebook`](notebooks/ch06_ml_foundations.ipynb) | Cross-entropy, backpropagation, momentum, Adam and AdamW, learning rate scheduling, gradient clipping, weight initialization, and KL divergence |
| 7. Transformer Architecture | [`View Notebook`](notebooks/ch07_transformer_architecture.ipynb) | Self-attention, multi-head and grouped query attention, SwiGLU, RMSNorm, normalization strategies, positional encoding (RoPE, ALiBi) , and parameter estimation |
| 8. Data Preparation | [`View Notebook`](notebooks/ch08_data_preparation.ipynb) | Cleaning and PII redaction, exact and MinHash/LSH deduplication, temperature-based mixture sampling, perplexity filtering, BPE, WordPiece, and tokenizer fertility |
| 9. Training of Generative AI Models | [`View Notebook`](notebooks/ch09_training.ipynb) | Sequence packing, data collator and label masking, mixed precision training, activation checkpointing, gradient accumulation, memory estimation, MoE load balancing, and knowledge distillation |
| 10. Fine-Tuning | [`View Notebook`](notebooks/ch10_fine_tuning.ipynb) | LoRA, adapters, prompt tuning, supervised fine-tuning, and QLoRA simulation on CPU |
| 11. Alignment | [`View Notebook`](notebooks/ch11_alignment.ipynb) | A Bradley-Terry reward model, DPO, PPO's clipped objective, KL divergence, and a Goodhart's-law reward-hacking |
| 12. Reasoning Models | [`View Notebook`](notebooks/ch12_reasoning_models.ipynb) | Verifiable rewards, GRPO advantages and the zero-variance case, RLOO and Dr. GRPO, a toy GRPO training run, ORM vs. PRM, and inference-time scaling with majority vote and best-of-N |
| 13. LLM Inference | [`View Notebook`](notebooks/ch13_llm_inference.ipynb) | Prefill and decoding, decoding strategies, KV caching, PagedAttention, INT8/INT4 quantization, SmoothQuant, 2:4 pruning, speculative decoding, and continuous batching |
| 14. Long Context Modeling | [`View Notebook`](notebooks/ch14_long_context.ipynb) | Attention complexity, sparse and linear attention, state space models, FlashAttention, ring attention, RoPE extension (positional interpolation, NTK scaling, YaRN-style), and a needle-in-a-haystack harness |

Chapter 1 (Hello, AI Engineering!) introduces foundational concepts and does not have an accompanying notebook.

## PyTorch series

The PyTorch series is a six-part series designed to strengthen practical PyTorch skills. Throughout the series, readers progressively build MiniGPT, a small Llama-style language model, from scratch while exploring core concepts in model architecture, training, fine-tuning, inference, alignment, retrieval-augmented generation, and evaluation.

Each part includes a detailed tutorial and an executable Jupyter notebook. Notebooks for Parts 4–6 include the necessary model implementation from Part 3, allowing them to be executed independently.

| Part | Tutorial | Notebook |
|---|---|---|
| 1 Fundamentals | [PyTorch Part 1](https://aiengineeringinterviews.github.io/prerequisites/pytorch-tutorial.html) | [`View Notebook`](pytorch-series/part1_fundamentals.ipynb) |
| 2 The Math of LLMs in Code | [PyTorch Part 2](https://aiengineeringinterviews.github.io/prerequisites/pytorch-math.html) | [`View Notebook`](pytorch-series/part2_math.ipynb) |
| 3 The Transformer in PyTorch | [PyTorch Part 3](https://aiengineeringinterviews.github.io/prerequisites/pytorch-transformer.html) | [`View Notebook`](pytorch-series/part3_transformer.ipynb) |
| 4 Data and Training Loops | [PyTorch Part 4](https://aiengineeringinterviews.github.io/prerequisites/pytorch-training.html) | [`View Notebook`](pytorch-series/part4_training.ipynb) |
| 5 Fine-Tuning and Inference | [PyTorch Part 5](https://aiengineeringinterviews.github.io/prerequisites/pytorch-finetuning-inference.html) | [`View Notebook`](pytorch-series/part5_finetuning_inference.ipynb) |
| 6 Alignment, RAG, and Evaluation | [PyTorch Part 6](https://aiengineeringinterviews.github.io/prerequisites/pytorch-alignment-rag-eval.html) | [`View Notebook`](pytorch-series/part6_alignment_rag_eval.ipynb) |

Note: The PyTorch notebooks are generated from the corresponding tutorials on the companion website. The online tutorials serve as the authoritative reference for the series.

## Setup
The notebooks can be executed locally or directly in Google Colab.

### Option 1: Local Installation

```bash
git clone https://github.com/AIEngineeringInterviews/book-code.git
cd book-code
pip install -r requirements.txt
```

Launch Jupyter Notebook:
```bash
jupyter notebook   # then open notebooks/ or pytorch-series/
```
Navigate to the notebooks/ or pytorch-series/ directory and open the desired notebook.

### Option 2: Google Colab
The notebooks can also be executed in Google Colab without local installation.

To open a notebook directly in Colab, use the following URL format:

`https://colab.research.google.com/github/AIEngineeringInterviews/book-code/blob/main/<folder>/<notebook>.ipynb` 

Replace <folder> with notebooks or pytorch-series and <filename> with the corresponding notebook filename, including the .ipynb extension.

**Note:** All service details in this README and the notebooks (such as Colab, GitHub, or LLM APIs) are examples from the time of writing (late 2026). Prices, features, and availability change often; always check current pricing and availability with the vendor or company before making decisions.

## Everything runs on a CPU

No GPU, API key, model download, or dataset download is needed. Every notebook runs top to bottom on a laptop CPU in under two minutes, with fixed random seeds, using only PyTorch, NumPy, and Matplotlib. Where a technique only makes sense on a GPU (mixed precision with CUDA, distributed data parallel, QLoRA with bitsandbytes), the code appears in a markdown cell or in a cell guarded by `if torch.cuda.is_available():`, and it is labeled GPU-only. Cells that show where a real LLM API call would go are marked optional and do nothing unless you enable them.

The saved outputs were produced with Python 3.9, PyTorch 2.8.0, NumPy 2.0.2, and Matplotlib 3.9.4. Timings printed in the notebooks depend on your machine; the conclusions drawn from them do not.

## Using the code

This code accompanies *AI Engineering Interviews* by Mina Ghashami and Ali Torkamani (O'Reilly). The following terms come from the book's "Using Code Examples" section.

This book is here to help you get your job done. In general, if example code is offered with this book, you may use it in your programs and documentation. You do not need to contact us for permission unless you're reproducing a significant portion of the code. For example, writing a program that uses several chunks of code from this book does not require permission. Selling or distributing examples from O'Reilly books does require permission. Answering a question by citing this book and quoting example code does not require permission. Incorporating a significant amount of example code from this book into your product's documentation does require permission.

We appreciate, but generally do not require, attribution. An attribution usually includes the title, author, publisher, and ISBN. For example: "*AI Engineering Interviews* by Mina Ghashami and Ali Torkamani (O'Reilly). Copyright 2027 madlabs.ai and medicure.ai, 979-8-341-62353-8."

If you feel your use of code examples falls outside fair use or the permission given above, feel free to contact O'Reilly at [permissions@oreilly.com](mailto:permissions@oreilly.com). If you have a technical question or a problem using the code examples, please email [support@oreilly.com](mailto:support@oreilly.com).
