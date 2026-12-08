# book-code
Code examples and notebooks for the book AI Engineering Interviews.

The printed book keeps its code short so the explanations can breathe. This repository is where the ideas run. Each notebook follows one chapter, uses the chapter's own running examples where it can (the KV cache notebook starts from "The cat sat on", just like Chapter 13), and checks its claims with assertions: hand-written attention matches PyTorch's fused kernel, cached generation matches uncached generation, speculative decoding reproduces the target model's distribution, and so on. The notebooks don't re-teach the chapters; read the chapter first, then open the notebook to see the concepts run.

The PyTorch series builds one small model from scratch and is organized like a coding interview. The chapter notebooks are organized by book chapter and check each chapter's claims and arithmetic.

The repository has two folders:

- [`notebooks/`](notebooks/): one notebook per book chapter, listed below.
- [`pytorch-series/`](pytorch-series/): the six notebooks of the companion site's PyTorch series, described after the chapter table.

## Notebooks

| Chapter | Notebook | What it demonstrates |
|---|---|---|
| 2 Pretrained Models | [`ch02_pretrained_models.ipynb`](notebooks/ch02_pretrained_models.ipynb) | Training-compute arithmetic with C ≈ 6ND, Chinchilla's ~20 tokens per parameter, deliberate overtraining, Mixtral's 46.7B total / 12.9B active parameters computed from its config, and a toy top-2 mixture-of-experts layer |
| 3 Prompt Engineering | [`ch03_prompt_engineering.ipynb`](notebooks/ch03_prompt_engineering.ipynb) | Context-window assembly under a token budget, temperature, zero- and few-shot templates, dynamic example selection, self-consistency voting, JSON validation with retry, and prompt-injection delimiting |
| 4 RAG and Agents | [`ch04_rag_and_agents.ipynb`](notebooks/ch04_rag_and_agents.ipynb) | Chunking (including small-to-big), BM25 from scratch, a dense retriever stand-in, hybrid retrieval with reciprocal rank fusion, reranking, recall@k/MRR/NDCG, and a mock tool-calling agent loop built on the `github.search_issues` schema |
| 5 Evaluation | [`ch05_evaluation.ipynb`](notebooks/ch05_evaluation.ipynb) | Perplexity, BLEU, ROUGE, exact match and F1, the unbiased pass@k estimator (checked by simulation), ECE with a reliability diagram, Elo ratings, LLM-judge position bias, and n-gram contamination checks |
| 6 Machine Learning Foundation | [`ch06_ml_foundations.ipynb`](notebooks/ch06_ml_foundations.ipynb) | The chapter's cross-entropy example with its gradient, the chain rule, momentum, Adam and AdamW written by hand and matched against `torch.optim`, warmup plus cosine schedules, gradient clipping, initialization, and KL divergence |
| 7 Transformer Architecture | [`ch07_transformer_architecture.ipynb`](notebooks/ch07_transformer_architecture.ipynb) | Self-attention in five steps (matched against PyTorch's fused kernel), the √d_k scaling, multi-head attention and GQA, SwiGLU, RMSNorm, pre-norm vs. post-norm, sinusoidal encoding, RoPE and ALiBi, and an exact LLaMA-7B parameter count |
| 8 Data Preparation | [`ch08_data_preparation.ipynb`](notebooks/ch08_data_preparation.ipynb) | Cleaning and PII redaction, exact and MinHash/LSH deduplication, temperature-based mixture sampling, perplexity filtering, BPE trained on the chapter's "low lower lowest" example, WordPiece, and tokenizer fertility |
| 9 Training of Generative AI Models | [`ch09_training.ipynb`](notebooks/ch09_training.ipynb) | Packing, the data collator and label masking, FP16 underflow and loss scaling, BF16, activation checkpointing, gradient accumulation (checked against the full batch), memory per parameter, MoE load balancing, and knowledge distillation |
| 10 Fine-Tuning | [`ch10_fine_tuning.ipynb`](notebooks/ch10_fine_tuning.ipynb) | LoRA from scratch (ΔW = BA, merge equivalence, rank sweep), adapters, prompt tuning, SFT loss masking, a small pretrain-then-LoRA run, and the QLoRA idea simulated on CPU |
| 11 Alignment | [`ch11_alignment.ipynb`](notebooks/ch11_alignment.ipynb) | A Bradley-Terry reward model, DPO on a tiny language model (loss = log 2 at initialization), PPO's clipped objective, the KL penalty, and a Goodhart's-law reward-hacking demo |
| 12 Reasoning Models | [`ch12_reasoning_models.ipynb`](notebooks/ch12_reasoning_models.ipynb) | A verifiable accuracy-plus-format reward, GRPO advantages and the zero-variance case, RLOO and Dr. GRPO, a toy GRPO training run, ORM vs. PRM, and inference-time scaling with majority vote and best-of-N |
| 13 LLM Inference | [`ch13_llm_inference.ipynb`](notebooks/ch13_llm_inference.ipynb) | Prefill vs. decode cost, decoding strategies on "The cat sat on", a KV cache checked against uncached generation, KV memory arithmetic, PagedAttention, INT8/INT4 quantization, SmoothQuant, 2:4 pruning, speculative decoding (checked against the target distribution), and continuous batching |
| 14 Long Context Modeling | [`ch14_long_context.ipynb`](notebooks/ch14_long_context.ipynb) | Measured O(n²) attention cost, sparse attention masks, low-rank and linear attention, state space model scans, FlashAttention-style tiling and ring attention (both exact), RoPE extension (positional interpolation, NTK scaling, YaRN-style), and a needle-in-a-haystack harness |

Chapter 1 (Hello, AI Engineering!) is conceptual and has no notebook.

## PyTorch series

The companion site's PyTorch series builds `MiniGPT`, a small Llama-style model, from a blank file. Each step answers a practical interview question in code, such as "How do you add a KV cache to a generation loop?" Each part has a notebook with the page's code in the same order; the page explains each step, and the notebook runs it. The notebooks for Parts 4–6 open with a "Setup: MiniGPT from Part 3" section that holds all of Part 3's code, so each one runs on its own.

| Part | Site page | Notebook |
|---|---|---|
| 1 Fundamentals | [PyTorch Part 1](https://aiengineeringinterviews.github.io/prerequisites/pytorch-tutorial.html) | [`part1_fundamentals.ipynb`](pytorch-series/part1_fundamentals.ipynb) |
| 2 The Math of LLMs in Code | [PyTorch Part 2](https://aiengineeringinterviews.github.io/prerequisites/pytorch-math.html) | [`part2_math.ipynb`](pytorch-series/part2_math.ipynb) |
| 3 The Transformer in PyTorch | [PyTorch Part 3](https://aiengineeringinterviews.github.io/prerequisites/pytorch-transformer.html) | [`part3_transformer.ipynb`](pytorch-series/part3_transformer.ipynb) |
| 4 Data and Training Loops | [PyTorch Part 4](https://aiengineeringinterviews.github.io/prerequisites/pytorch-training.html) | [`part4_training.ipynb`](pytorch-series/part4_training.ipynb) |
| 5 Fine-Tuning and Inference | [PyTorch Part 5](https://aiengineeringinterviews.github.io/prerequisites/pytorch-finetuning-inference.html) | [`part5_finetuning_inference.ipynb`](pytorch-series/part5_finetuning_inference.ipynb) |
| 6 Alignment, RAG, and Evaluation | [PyTorch Part 6](https://aiengineeringinterviews.github.io/prerequisites/pytorch-alignment-rag-eval.html) | [`part6_alignment_rag_eval.ipynb`](pytorch-series/part6_alignment_rag_eval.ipynb) |

The series notebooks are generated from the site pages, so the page is the source of truth: if a notebook and its page ever disagree, the page wins.

## Setup

```bash
git clone https://github.com/AIEngineeringInterviews/book-code.git
cd book-code
pip install -r requirements.txt
jupyter notebook   # then open notebooks/ or pytorch-series/
```

To run a notebook in Google Colab without installing anything, open `https://colab.research.google.com/github/AIEngineeringInterviews/book-code/blob/main/<folder>/<notebook>.ipynb`, replacing `<folder>` with `notebooks` or `pytorch-series` and `<notebook>` with a file name from the tables above. At the time of writing, Colab comes with PyTorch, NumPy, and Matplotlib already installed.

> **Note:** All service details in this README and the notebooks (such as Colab, GitHub, or LLM APIs) are examples from the time of writing (late 2026). Prices, features, and availability change often; always check current pricing and availability with the vendor or company before making decisions.

## Everything runs on a CPU

No GPU, API key, model download, or dataset download is needed. Every notebook runs top to bottom on a laptop CPU in under two minutes, with fixed random seeds, using only PyTorch, NumPy, and Matplotlib. Where a technique only makes sense on a GPU (mixed precision with CUDA, distributed data parallel, QLoRA with bitsandbytes), the code appears in a markdown cell or in a cell guarded by `if torch.cuda.is_available():`, and it is labeled GPU-only. Cells that show where a real LLM API call would go are marked optional and do nothing unless you enable them.

The saved outputs were produced with Python 3.9, PyTorch 2.8.0, NumPy 2.0.2, and Matplotlib 3.9.4. Timings printed in the notebooks depend on your machine; the conclusions drawn from them do not.

## Using the code

This code accompanies *AI Engineering Interviews* by Mina Ghashami and Ali Torkamani (O'Reilly). The following terms come from the book's "Using Code Examples" section.

This book is here to help you get your job done. In general, if example code is offered with this book, you may use it in your programs and documentation. You do not need to contact us for permission unless you're reproducing a significant portion of the code. For example, writing a program that uses several chunks of code from this book does not require permission. Selling or distributing examples from O'Reilly books does require permission. Answering a question by citing this book and quoting example code does not require permission. Incorporating a significant amount of example code from this book into your product's documentation does require permission.

We appreciate, but generally do not require, attribution. An attribution usually includes the title, author, publisher, and ISBN. For example: "*AI Engineering Interviews* by Mina Ghashami and Ali Torkamani (O'Reilly). Copyright 2026 O'Reilly Media, 979-8-341-62353-8."

If you feel your use of code examples falls outside fair use or the permission given above, feel free to contact O'Reilly at [permissions@oreilly.com](mailto:permissions@oreilly.com). If you have a technical question or a problem using the code examples, please email [support@oreilly.com](mailto:support@oreilly.com).
