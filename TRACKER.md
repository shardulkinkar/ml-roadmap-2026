# 60-Day Remote ML Job Sprint Tracker (Dec 10 – Feb 7)

## Daily 8-Hour Time Slot Template (Dec 11 – Feb 7)
- **Slot 1 (Hours 1–3 | 3 hrs):** Core Theory, Videos & Documentation Reading
- **Slot 2 (Hours 4–6 | 3 hrs):** Hands-On Implementation & Coding in Google Colab / Browser
- **Slot 3 (Hours 7–8 | 2 hrs):** Exercises, Practice Problems, Debugging & Pushing Notes/Code to GitHub

---

## Phase 1: Browser-Only Core & Cloud GPU Sprint (Days 1–53)

### Block 1: Python, Pandas, NumPy & SQL (Days 1–6)

#### Day 1 (Dec 10 — ~3.5 hrs)
- [x] Slot 1 (2 hrs): Complete all 7 lessons of **Kaggle Learn: Python**
- [ ] Slot 2 (1.5 hrs): Complete Lessons 1–2 of **Kaggle Learn: Pandas** (Creating, Reading, Indexing)

#### Day 2 (Dec 11 — 8 hrs)
- [ ] Slot 1 (3 hrs): Complete Lessons 3–6 of **Kaggle Learn: Pandas** (Summary Functions, Grouping, Sorting, Data Types, Missing Values, Renaming)
- [ ] Slot 2 (3 hrs): Load a real CSV dataset in **Google Colab** and practice filtering, `groupby`, `merge`, and `.apply()` without looking at docs
- [ ] Slot 3 (2 hrs): Complete the **Kaggle Pandas** final exercises and push your Colab practice notebook to GitHub

#### Day 3 (Dec 12 — 8 hrs)
- [ ] Slot 1 (3 hrs): Study the first half of **Sebastian Raschka’s NumPy Tutorial** (array creation, indexing, slicing, data types, memory layout)
- [ ] Slot 2 (3 hrs): Code every array manipulation and slicing example from scratch in **Google Colab**
- [ ] Slot 3 (2 hrs): Solve 15–20 NumPy array indexing/slicing drills in Colab and commit to GitHub

#### Day 4 (Dec 13 — 8 hrs)
- [ ] Slot 1 (3 hrs): Study the second half of **Sebastian Raschka’s NumPy Tutorial** (broadcasting rules, vectorization, linear algebra `np.dot`/`@`, random sampling)
- [ ] Slot 2 (3 hrs): Benchmark nested Python loops vs. vectorized NumPy operations in **Google Colab** (e.g., pairwise Euclidean distance matrix)
- [ ] Slot 3 (2 hrs): Write a cheat sheet notebook of top 25 NumPy operations for ML and push to GitHub

#### Day 5 (Dec 14 — 8 hrs)
- [ ] Slot 1 (3 hrs): Complete **SQLBolt Lessons 1–12** (`SELECT`, `WHERE`, `JOIN`s, `NULL`s, expressions)
- [ ] Slot 2 (3 hrs): Complete **SQLBolt Lessons 13–18** (Aggregations, `GROUP BY`, `HAVING`, subqueries, schema design)
- [ ] Slot 3 (2 hrs): Solve 10 Easy/Medium SQL questions on **DataLemur** in your browser

#### Day 6 (Dec 15 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read PostgreSQL/DataLemur guides on **Window Functions** (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`) and CTEs (`WITH`)
- [ ] Slot 2 (3 hrs): Solve 10–15 Medium/Hard SQL interview questions on **DataLemur** focusing on window functions and self-joins
- [ ] Slot 3 (2 hrs): Document key SQL patterns in a `sql-notes.md` file on GitHub

---

### Block 2: Math & Classical ML from Scratch + Boosting (Days 7–19)

#### Day 7 (Dec 16 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **3Blue1Brown: Essence of Linear Algebra** (Chapters 1–7: Vectors, Span, Linear Transformations, Matrix Multiplication, Determinants)
- [ ] Slot 2 (3 hrs): Implement 2D/3D matrix transformations, dot products, and determinants in **Google Colab** using NumPy
- [ ] Slot 3 (2 hrs): Summarize geometric intuitions in markdown notes on GitHub

#### Day 8 (Dec 17 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **3Blue1Brown: Essence of Linear Algebra** (Chapters 8–15: Inverse Matrices, Column Space, Dot Products, Cross Products, Eigenvalues & Eigenvectors)
- [ ] Slot 2 (3 hrs): Compute eigenvalues, eigenvectors, and SVD decomposition in **Google Colab** using `np.linalg` and verify $Av = \lambda v$
- [ ] Slot 3 (2 hrs): Write self-test derivations for matrix dimensions in forward/backward passes

#### Day 9 (Dec 18 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **3Blue1Brown: Essence of Calculus** (Chapters 1–12: Derivatives, Chain Rule, Product Rule, Limits, Integration)
- [ ] Slot 2 (3 hrs): Code numerical vs. analytical gradients and multi-variable partial derivatives in **Google Colab**
- [ ] Slot 3 (2 hrs): Derive the chain rule gradient by hand/markdown for a 3-layer composite function

#### Day 10 (Dec 19 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **AssemblyAI: ML from Scratch** — *KNN* and *Linear Regression* videos
- [ ] Slot 2 (3 hrs): Code KNN and Linear Regression (with Gradient Descent & MSE loss) from scratch using pure NumPy in **Google Colab**
- [ ] Slot 3 (2 hrs): Test both models on synthetic datasets in Colab, plot loss curves, and push to GitHub

#### Day 11 (Dec 20 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **AssemblyAI: ML from Scratch** — *Logistic Regression* video + review Cross-Entropy loss & Sigmoid math
- [ ] Slot 2 (3 hrs): Code Logistic Regression from scratch in **Google Colab** using pure NumPy
- [ ] Slot 3 (2 hrs): Evaluate on Scikit-Learn's Breast Cancer dataset (Accuracy, Precision, Recall, F1) and push to GitHub

#### Day 12 (Dec 21 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **AssemblyAI: ML from Scratch** — *Naive Bayes* and *Perceptron* videos
- [ ] Slot 2 (3 hrs): Code Gaussian Naive Bayes and Perceptron from scratch in **Google Colab**
- [ ] Slot 3 (2 hrs): Compare decision boundaries and edge cases in Colab

#### Day 13 (Dec 22 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **AssemblyAI: ML from Scratch** — *Support Vector Machines (SVM)* video + Hinge Loss & regularization math
- [ ] Slot 2 (3 hrs): Code Linear SVM from scratch in **Google Colab** using NumPy
- [ ] Slot 3 (2 hrs): Experiment with different learning rates and regularization strengths (`lambda`) in Colab

#### Day 14 (Dec 23 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **AssemblyAI: ML from Scratch** — *Decision Trees* video (Information Gain, Entropy, Gini Impurity)
- [ ] Slot 2 (3 hrs): Code a recursive Decision Tree classifier from scratch in **Google Colab**
- [ ] Slot 3 (2 hrs): Debug tree depth limits and overfitting on noisy synthetic data

#### Day 15 (Dec 24 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **AssemblyAI: ML from Scratch** — *Random Forest* video (Bootstrapping, Bagging, Feature Subsampling)
- [ ] Slot 2 (3 hrs): Code Random Forest from scratch in **Google Colab** on top of your Day 14 Decision Tree class
- [ ] Slot 3 (2 hrs): Benchmark single Decision Tree vs. Random Forest accuracy and variance

#### Day 16 (Dec 25 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **AssemblyAI: ML from Scratch** — *K-Means Clustering* and *PCA (Principal Component Analysis)* videos
- [ ] Slot 2 (3 hrs): Code K-Means and PCA (using covariance matrix & eigenvectors) from scratch in **Google Colab**
- [ ] Slot 3 (2 hrs): Organize all 10 from-scratch NumPy algorithms into a clean folder on GitHub

#### Day 17 (Dec 26 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **StatQuest with Josh Starmer: Gradient Boost** (Parts 1–4) and **XGBoost** (Parts 1–4) on YouTube
- [ ] Slot 2 (3 hrs): Complete Lessons 1–4 of **Kaggle Learn: Intermediate Machine Learning** (Missing Values, Categorical Variables, Pipelines, Cross-Validation)
- [ ] Slot 3 (2 hrs): Write markdown notes explaining residuals, similarity scores, and tree pruning in XGBoost

#### Day 18 (Dec 27 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **StatQuest: LightGBM** and **CatBoost** intuition videos (GOSS, EFB, leaf-wise vs. level-wise growth)
- [ ] Slot 2 (3 hrs): Complete Lessons 5–7 of **Kaggle Learn: Intermediate Machine Learning** (XGBoost, Data Leakage) in your browser
- [ ] Slot 3 (2 hrs): Build a full Scikit-Learn `Pipeline` + `XGBClassifier` notebook in Colab without data leakage

#### Day 19 (Dec 28 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **XGBoost & LightGBM hyperparameter tuning guides** (learning rate, `max_depth`, `subsample`, `colsample_bytree`, early stopping)
- [ ] Slot 2 (3 hrs): Enter a beginner **Kaggle Tabular Playground** competition in your browser and train LightGBM + XGBoost baselines
- [ ] Slot 3 (2 hrs): Submit predictions to Kaggle to get a leaderboard score and push your notebook to GitHub

---

### Block 3: PyTorch & Andrej Karpathy's Zero to Hero — Part 1 (Days 20–28)

#### Day 20 (Dec 29 — 8 hrs)
- [ ] Slot 1 (3 hrs): Open the official **PyTorch 60-Minute Blitz** in Google Colab and work through *Tensors* and *A Gentle Introduction to `torch.autograd`*
- [ ] Slot 2 (3 hrs): Complete *Neural Networks* and *Training a Classifier* in the PyTorch Blitz, rewriting every cell yourself
- [ ] Slot 3 (2 hrs): Practice tensor reshaping (`view`, `permute`, `squeeze`, `unsqueeze`, broadcasting) drills in Colab

#### Day 21 (Dec 30 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **PyTorch `Dataset`, `DataLoader`, and `nn.Module` documentation**
- [ ] Slot 2 (3 hrs): Write a custom PyTorch training loop from scratch in **Google Colab** (`zero_grad`, forward, loss, backward, `optimizer.step`, eval mode with `torch.no_grad()`)
- [ ] Slot 3 (2 hrs): Save and load model weights (`state_dict`) and push your clean PyTorch template to GitHub

#### Day 22 (Dec 31 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Building micrograd** (First half: `Value` object, computational graph, local gradients)
- [ ] Slot 2 (3 hrs): Code the scalar autograd engine (`Value` class + topological sort backprop) from scratch in **Google Colab**
- [ ] Slot 3 (2 hrs): Verify your custom gradients against PyTorch's `autograd` on complex expressions

#### Day 23 (Jan 1 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Building micrograd** (Second half: `Neuron`, `Layer`, `MLP` classes, loss function, gradient descent loop)
- [ ] Slot 2 (3 hrs): Code the full MLP library on top of `micrograd` in **Google Colab** and train it on a binary classification dataset
- [ ] Slot 3 (2 hrs): Push your completed `micrograd` notebook with comments to GitHub

#### Day 24 (Jan 2 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Building makemore Part 1** (Bigram language model, counting vs. neural net approach, negative log-likelihood)
- [ ] Slot 2 (3 hrs): Code both the bigram lookup table and the single-layer neural bigram model in **Google Colab**
- [ ] Slot 3 (2 hrs): Sample generated names from your model and verify loss parity between both approaches
      
#### Day 25 (Jan 3 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Building makemore Part 2** (MLP language model following Bengio et al. 2003, embeddings, train/val/test splits)
- [ ] Slot 2 (3 hrs): Code the character-level embedding MLP in **Google Colab** with mini-batching and learning rate decay
- [ ] Slot 3 (2 hrs): Visualize 2D character embeddings in Colab and push to GitHub

#### Day 26 (Jan 4 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Building makemore Part 3** (First half: Activation distributions, saturating `tanh`, Kaiming initialization)
- [ ] Slot 2 (3 hrs): Reproduce dead neuron and saturated activation diagnostics in **Google Colab**
- [ ] Slot 3 (2 hrs): Fix initialization scaling and verify healthy activation histograms across layers

#### Day 27 (Jan 5 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Building makemore Part 3** (Second half: Batch Normalization internals, running mean/variance, diagnostic tools)
- [ ] Slot 2 (3 hrs): Implement custom `Linear`, `BatchNorm1d`, and `Tanh` layers from scratch in **Google Colab** (mimicking PyTorch's API)
- [ ] Slot 3 (2 hrs): Plot activation, gradient, and update-to-data ratios and push to GitHub

#### Day 28 (Jan 6 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Building makemore Part 4 (Backprop Ninja)** (First half: Manual backpropagation through cross-entropy, BatchNorm, and Linear layers)
- [ ] Slot 2 (3 hrs): Derive and code manual backward passes tensor-by-tensor in **Google Colab** without calling `.backward()`
- [ ] Slot 3 (2 hrs): Compare every manual gradient tensor against PyTorch autograd (`torch.allclose`)

---

### Block 4: GPT Transformer & ResNet from Scratch (Days 29–33)

#### Day 29 (Jan 7 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Building makemore Part 5 (WaveNet)** (Hierarchical dilated causal convolutions, residual/skip connections, `torch.nn` container modules)
- [ ] Slot 2 (3 hrs): Code the WaveNet tree-structured architecture from scratch in **Google Colab**
- [ ] Slot 3 (2 hrs): Train on T4 GPU in Colab, tune hidden dimensions, and push to GitHub

#### Day 30 (Jan 8 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Let's build GPT: from scratch, in code, spelled out** (First half: Tokenization, bigram baseline, self-attention math Q, K, V, causal masking)
- [ ] Slot 2 (3 hrs): Switch Colab to **T4 GPU** and code single-head and multi-head causal self-attention from scratch
- [ ] Slot 3 (2 hrs): Write markdown notes explaining scaled dot-product attention and lower-triangular masking

#### Day 31 (Jan 9 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Andrej Karpathy: Let's build GPT** (Second half: Feed-forward blocks, Residual connections, LayerNorm, Dropout, scaling up)
- [ ] Slot 2 (3 hrs): Assemble the complete Transformer decoder block and full GPT model in **Google Colab** and train it on Tiny Shakespeare
- [ ] Slot 3 (2 hrs): Generate Shakespearean text from your trained checkpoint and push the standalone script/notebook to GitHub

#### Day 32 (Jan 10 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **The Illustrated Transformer (Jay Alammar)** + **Attention Is All You Need** paper (Encoder-Decoder vs. Decoder-only, Positional Embeddings, KV Cache concept)
- [ ] Slot 2 (3 hrs): Refactor your Day 31 GPT code in Colab to add KV-caching during inference generation and measure speedup
- [ ] Slot 3 (2 hrs): Commit your KV-cached GPT implementation to GitHub

#### Day 33 (Jan 11 — 8 hrs)
- [ ] Slot 1 (3 hrs): Watch **Aladdin Persson: PyTorch ResNet from Scratch** on YouTube + skim the original ResNet paper (skip connections, bottleneck blocks)
- [ ] Slot 2 (3 hrs): Code ResNet-18 and ResNet-50 from scratch in **Google Colab** (T4 GPU) and verify output tensor shapes
- [ ] Slot 3 (2 hrs): Run a quick transfer learning fine-tune using `torchvision.models` on CIFAR-10 and push to GitHub

---

### Block 5: QLoRA LLM Fine-Tuning + Hybrid RAG + Evaluation (Days 34–45)

#### Day 34 (Jan 12 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **Maxime Labonne’s LLM Course** chapters on Supervised Fine-Tuning (SFT), LoRA, and QLoRA (rank `r`, alpha, 4-bit `NF4`, double quantization)
- [ ] Slot 2 (3 hrs): Open Maxime Labonne’s **QLoRA / Unsloth Colab notebook** (T4 GPU), load a 7B/8B base model (Llama-3-8B or Mistral-7B), and inspect trainable vs. frozen parameters
- [ ] Slot 3 (2 hrs): Format a custom instruction dataset (ChatML / Alpaca template) in Colab

#### Day 35 (Jan 13 — 8 hrs)
- [ ] Slot 1 (3 hrs): Study **Hugging Face `peft`, `bitsandbytes`, and `trl` (`SFTTrainer`) documentation**
- [ ] Slot 2 (3 hrs): Run a full QLoRA fine-tuning job on your dataset in **Google Colab** (T4 GPU), monitoring training/validation loss
- [ ] Slot 3 (2 hrs): Merge LoRA adapter weights with the base model and push the adapter to Hugging Face Hub / GitHub

#### Day 36 (Jan 14 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **Maxime Labonne’s LLM Course** chapter on Preference Alignment (**DPO — Direct Preference Optimization** vs. RLHF)
- [ ] Slot 2 (3 hrs): Run a DPO alignment notebook in **Google Colab** (T4 GPU) using `DPOTrainer` on a preference dataset (`chosen` vs. `rejected`)
- [ ] Slot 3 (2 hrs): Compare responses before SFT, after SFT, and after DPO on 10 prompt test cases

#### Day 37 (Jan 15 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **LLM Evaluation benchmarks & LLM-as-a-Judge** guides (Eugene Yan's *LLM-Evaluators* post + MT-Bench concepts)
- [ ] Slot 2 (3 hrs): Build an automated evaluation script in **Google Colab** comparing your fine-tuned model vs. the base model on held-out prompts
- [ ] Slot 3 (2 hrs): Document your fine-tuning hyperparameters, loss curves, and eval results in a README on GitHub

#### Day 38 (Jan 16 — 8 hrs)
- [ ] Slot 1 (3 hrs): Take **DeepLearning.AI Short Course: LangChain for LLM Application Development** (browser)
- [ ] Slot 2 (3 hrs): Build a basic chunking + dense vector retrieval RAG pipeline in **Google Colab** using open-source embeddings (`BAAI/bge-small-en-v1.5`) and FAISS/Chroma
- [ ] Slot 3 (2 hrs): Test failure modes of naive chunking (lost context, wrong top-k) and log examples

#### Day 39 (Jan 17 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **Qdrant / LlamaIndex Hybrid Search documentation** (Dense Vector Search + Sparse Keyword Search `BM25` + Reciprocal Rank Fusion `RRF`)
- [ ] Slot 2 (3 hrs): Implement a Hybrid Retriever (Dense + BM25 combined via RRF) in **Google Colab** over a multi-document technical corpus
- [ ] Slot 3 (2 hrs): Compare retrieval recall between Dense-only, BM25-only, and Hybrid RRF on 20 tricky keyword/semantic queries

#### Day 40 (Jan 18 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **Bi-Encoders vs. Cross-Encoders** documentation (Sentence-Transformers / Cohere Rerank concepts)
- [ ] Slot 2 (3 hrs): Add a two-stage retrieval pipeline in **Google Colab**: retrieve top-25 via Hybrid Search, then rerank down to top-5 using a Cross-Encoder (`BAAI/bge-reranker-base`)
- [ ] Slot 3 (2 hrs): Measure latency vs. relevance gains and push the retrieval pipeline to GitHub

#### Day 41 (Jan 19 — 8 hrs)
- [ ] Slot 1 (3 hrs): Take **DeepLearning.AI Short Course: Building and Evaluating Advanced RAG Applications** (browser — Sentence-Window retrieval, Auto-merging retrieval, TruLens)
- [ ] Slot 2 (3 hrs): Implement Sentence-Window retrieval in **Google Colab** and test it against standard fixed-size chunking
- [ ] Slot 3 (2 hrs): Write notes on chunking trade-offs (chunk size, overlap, parent-child retrieval)

#### Day 42 (Jan 20 — 8 hrs)
- [ ] Slot 1 (3 hrs): Study **RAGAS Evaluation Framework documentation** (Context Precision, Context Recall, Faithfulness, Answer Relevance)
- [ ] Slot 2 (3 hrs): Generate a synthetic Q&A ground-truth dataset (25 pairs) from your documents and run **RAGAS** metrics in **Google Colab**
- [ ] Slot 3 (2 hrs): Log baseline RAGAS scores in a markdown comparison table

#### Day 43 (Jan 21 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **Query Transformation techniques** (HyDE — Hypothetical Document Embeddings, Multi-Query expansion, Metadata filtering)
- [ ] Slot 2 (3 hrs): Add query expansion and metadata filtering to your Colab RAG pipeline and re-run **RAGAS** evaluation
- [ ] Slot 3 (2 hrs): Compare baseline vs. optimized RAGAS scores (before/after table)

#### Day 44 (Jan 22 — 8 hrs)
- [ ] Slot 1 (3 hrs): Study **Guardrails, Citation Grounding, and Hallucination mitigation** in production RAG systems
- [ ] Slot 2 (3 hrs): Add strict prompt grounding, inline `[doc_id]` citations, and fallback refusal ("I don't have enough context") to your Colab RAG pipeline
- [ ] Slot 3 (2 hrs): Test adversarial/out-of-domain questions to verify zero hallucinations

#### Day 45 (Jan 23 — 8 hrs)
- [ ] Slot 1 (3 hrs): Review end-to-end RAG architecture patterns (ingestion, indexing, retrieval, reranking, generation, evals)
- [ ] Slot 2 (3 hrs): Clean up your Hybrid RAG + Reranker + RAGAS notebook into modular Python cells in **Google Colab**
- [ ] Slot 3 (2 hrs): Push the complete RAG project + benchmark table to GitHub

---

### Block 6: Quantization Theory, ML System Design & 10 Blueprints (Days 46–53)

#### Day 46 (Jan 24 — 8 hrs)
- [ ] Slot 1 (3 hrs): Take **DeepLearning.AI Short Course: Quantization Fundamentals with Hugging Face** (browser — FP32, FP16, BF16, INT8, linear quantization math)
- [ ] Slot 2 (3 hrs): Run the course notebooks/Colab experiments comparing model VRAM footprint and inference output across FP32, FP16, and INT8
- [ ] Slot 3 (2 hrs): Write a memory calculation cheat sheet (Parameters × Bytes per param + KV Cache + Activations)

#### Day 47 (Jan 25 — 8 hrs)
- [ ] Slot 1 (3 hrs): Take **DeepLearning.AI Short Course: Quantization in Depth** (browser — symmetric vs. asymmetric quantization, per-channel vs. per-tensor, calibration, GPTQ, AWQ, GGUF)
- [ ] Slot 2 (3 hrs): Quantize a small open-source model in **Google Colab** using `bitsandbytes` / `AutoGPTQ` or `llama.cpp` (compiled in Colab's Linux VM) and measure perplexity/speed
- [ ] Slot 3 (2 hrs): Summarize when to use AWQ vs. GPTQ vs. GGUF vs. `bitsandbytes` in markdown notes

#### Day 48 (Jan 26 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **Chip Huyen: Designing Machine Learning Systems** — Chapters 1 & 2 (Overview of ML Systems, Introduction to ML Systems Design, Iterative Process)
- [ ] Slot 2 (3 hrs): Read **Chip Huyen** — Chapter 4 (Training Data: sampling, labeling, class imbalance, data augmentation)
- [ ] Slot 3 (2 hrs): Write structured notes on data leakage, sampling bias, and handling imbalanced datasets

#### Day 49 (Jan 27 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **Chip Huyen** — Chapter 5 (Feature Engineering: handling missing values, scaling, encoding, feature stores, data leakage)
- [ ] Slot 2 (3 hrs): Read **Chip Huyen** — Chapter 7 (Model Deployment & Prediction Service: batch vs. online prediction, edge vs. cloud, model compression)
- [ ] Slot 3 (2 hrs): Write notes comparing batch vs. streaming inference architectures

#### Day 50 (Jan 28 — 8 hrs)
- [ ] Slot 1 (3 hrs): Read **Chip Huyen** — Chapter 8 (Data Distribution Shifts & Monitoring: covariate shift, label shift, concept drift, alerting)
- [ ] Slot 2 (3 hrs): Read **Eugene Yan’s System Design Case Studies** on `eugeneyan.com` (*System Design for Discovery*, *Patterns for Personalization*, *Improving RecSys & Search with LLMs*)
- [ ] Slot 3 (2 hrs): Extract Eugene Yan’s recurring architectural patterns (Candidate Generation → Filtering → Ranking → Re-ranking) into a reference template

#### Day 51 (Jan 29 — 8 hrs)
- [ ] Slot 1 (3 hrs): Study **Alex Xu’s ML System Design Interview** framework (Clarifying requirements → Framing as ML task → Data prep → Model dev → Evaluation → Deployment & Serving)
- [ ] Slot 2 (3 hrs): Write **Blueprints 1, 2, and 3** directly in GitHub web editor (`system-design-blueprints/`): Visual Search System, Google Street View Blurring System, YouTube Video Search
- [ ] Slot 3 (2 hrs): Add ASCII architecture diagrams, offline/online metrics, and failure-mode mitigations to Blueprints 1–3

#### Day 52 (Jan 30 — 8 hrs)
- [ ] Slot 1 (3 hrs): Review RecSys & Ads architectures (Two-Tower retrieval models, DeepFM, cold-start strategies, exploration vs. exploitation)
- [ ] Slot 2 (3 hrs): Write **Blueprints 4, 5, 6, and 7** in GitHub web editor: Harmful Content Detection, Video Recommendation System (YouTube), Event Recommendation System, Ad Click Prediction on Social Platforms
- [ ] Slot 3 (2 hrs): Review and refine metrics (NDCG, MAP, MRR, CTR, calibration) across Blueprints 4–7

#### Day 53 (Jan 31 — 8 hrs)
- [ ] Slot 1 (3 hrs): Review LLM & Search production architectures (Semantic caching, Guardrails, Embedding drift, Multi-stage ranking)
- [ ] Slot 2 (3 hrs): Write **Blueprints 8, 9, and 10** in GitHub web editor: Similar Listings on Vacation Rental Platforms (Airbnb), Personalized News Feed System, Enterprise Hybrid RAG & LLM Assistant System
- [ ] Slot 3 (2 hrs): Create a clean `README.md` index linking all 10 ML System Design Blueprints on GitHub

---

## Phase 2: New Laptop Hardware Sprint — Packaging, APIs & Docker (Days 54–60)
*(Execute these final 7 days as soon as your new laptop arrives)*

#### Day 54 (Feb 1 — 8 hrs): Local Dev Environment & Local Quantized Inference
- [ ] Slot 1 (3 hrs): Install **VS Code, Git, Python (Miniconda/uv), and Docker Desktop** on your new laptop; clone your `ml-roadmap-2026` repo
- [ ] Slot 2 (3 hrs): Clone and build **`llama.cpp`** locally; download a GGUF quantized model (e.g., `Q4_K_M`) and run local CLI & server inference
- [ ] Slot 3 (2 hrs): Benchmark tokens/sec across `Q4_K_M`, `Q8_0`, and `FP16` on your new hardware

#### Day 55 (Feb 2 — 8 hrs): FastAPI Production Serving
- [ ] Slot 1 (3 hrs): Read the official **FastAPI User Guide** (path/query params, Pydantic request/response schemas, async endpoints, lifespan model loading)
- [ ] Slot 2 (3 hrs): Wrap your Hybrid RAG + Reranker pipeline (or fine-tuned model) inside a clean, async **FastAPI** application (`app/main.py`, `app/schemas.py`, `app/model.py`)
- [ ] Slot 3 (2 hrs): Test all endpoints via Swagger UI (`/docs`) and write `pytest` unit tests for request validation

#### Day 56 (Feb 3 — 8 hrs): Docker & Containerization
- [ ] Slot 1 (3 hrs): Watch **TechWorld with Nana: Docker Crash Course** (images, containers, layers, volumes, port mapping, `.dockerignore`)
- [ ] Slot 2 (3 hrs): Watch **Patrick Loeber: Deploy ML Models with FastAPI and Docker** and write a multi-stage `Dockerfile` for your FastAPI ML service
- [ ] Slot 3 (2 hrs): Build the Docker image, run the container locally, and verify end-to-end API requests against the containerized service

#### Day 57 (Feb 4 — 8 hrs): Repo 1 Polish — Production Hybrid RAG + Reranker Service
- [ ] Slot 1 (3 hrs): Study **Goku Mohandas’s Made With ML** repository layout (modular `src/` structure, config files, logging, testing)
- [ ] Slot 2 (3 hrs): Refactor your Hybrid RAG + FastAPI + Docker project into a standalone, production-grade repository with clean modular scripts and `requirements.txt`
- [ ] Slot 3 (2 hrs): Write a comprehensive `README.md` with an architecture diagram, RAGAS benchmark table, setup commands, and `curl` examples

#### Day 58 (Feb 5 — 8 hrs): Repo 2 Polish — Fine-Tuned & Quantized LLM Pipeline
- [ ] Slot 1 (3 hrs): Convert your Day 35 QLoRA/DPO fine-tuned model into standalone training + evaluation + quantization scripts (`train.py`, `eval.py`, `quantize.py`)
- [ ] Slot 2 (3 hrs): Add a `Dockerfile` and inference server script serving the quantized model
- [ ] Slot 3 (2 hrs): Write a detailed `README.md` showcasing before/after evaluation metrics, VRAM usage, and inference latency benchmarks

#### Day 59 (Feb 6 — 8 hrs): Repo 3 Polish — GPT & Classical ML Implemented from Scratch
- [ ] Slot 1 (3 hrs): Organize your Karpathy GPT (with KV-cache), `micrograd`, and AssemblyAI NumPy algorithms into clean, well-documented `.py` modules alongside your Colab notebooks
- [ ] Slot 2 (3 hrs): Add unit tests (`pytest`) verifying gradient checks and tensor shapes across your from-scratch implementations
- [ ] Slot 3 (2 hrs): Write a clear `README.md` explaining the math and architecture of each from-scratch implementation

#### Day 60 (Feb 7 — 8 hrs): Final Portfolio Audit, Resume & Remote Job Launch
- [ ] Slot 1 (3 hrs): Audit your GitHub profile: pin your top 3 repositories + your 10 ML System Design Blueprints repo, check all links, and verify every `Dockerfile` and `README.md`
- [ ] Slot 2 (3 hrs): Update your resume and LinkedIn to highlight your production ML projects (quantifiable RAGAS/latency metrics, QLoRA/DPO fine-tuning, FastAPI/Docker deployment, and from-scratch Transformer implementation)
- [ ] Slot 3 (2 hrs): Submit your first batch of targeted applications for Remote ML Engineer / Applied AI Engineer roles

