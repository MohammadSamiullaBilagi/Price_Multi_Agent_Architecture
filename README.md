# 🧠 PRICE – Multi-Agent Deal Intelligence System

PRICE is a multi-agent AI system that detects online deals, estimates the true value of products, and sends push notifications when it finds high-discount opportunities.

It combines:
- A QLoRA fine-tuned open-source LLM (Llama-3.2-3B)
- A frontier RAG-based GPT model
- An ensemble reasoning agent
- A real-time deal scanning and orchestration system

---

# 🚀 System Architecture

RSS Feeds → Scanner Agent → Frontier Ranking (GPT-5)
                                      ↓
                             Ensemble Agent
                       ↙ Specialist     Frontier (RAG)
                    (Fine-tuned Llama)     (GPT-5)
                                      ↓
                              Messaging Agent
                                      ↓
                               Push Notification

Total: 29 LLM calls per full pipeline run

---

# 🏗 Core Components

## 1️⃣ Specialist Model (Fine-Tuned Llama-3.2-3B)

Base Model:
- Meta Llama-3.2-3B

Fine-Tuning Method:
- QLoRA (4-bit quantization via bitsandbytes)
- LoRA rank (r): 32
- Alpha: 2r
- Dropout: 10%
- PEFT (HuggingFace)
- Optimizer: Adam

Memory Optimization:

| Stage | Memory |
|-------|--------|
| Base 16/32-bit | 12.9 GB |
| 4-bit Quantized | 2.20 GB |
| + LoRA | 2.27 GB |

Final MAE: **$39.85**

---

## 📊 Model Progression (MAE Comparison)

| Model | MAE ($) |
|-------|---------|
| Random Baseline | 382 |
| Mean Predictor | 106 |
| Linear Regression | 101 |
| CountVectorizer + LR | 76 |
| Random Forest | 72 |
| XGBoost | 68 |
| Vanilla Neural Network | 63.97 |
| GPT-5 | 44.74 |
| Fine-Tuned Llama (QLoRA) | **39.85** |

---

# 📦 Dataset

Source:
- Amazon Reviews 2023 (McAuley Lab)

Sizes:
- 20K (Lite Mode)
- 800K (Full Mode)

Preprocessing:
- Pydantic schema validation
- Text cleaning & normalization
- Duplicate removal
- Weighted sampling (reduce cheap-item bias)
- Category balancing
- Weight normalization (lbs)
- Max 110 token cutoff
- Structured prompt/completion formatting

Training prompt format:

What does this cost to nearest dollar?

<product text>

Price is $<rounded_value>

---

# 🧠 Frontier Agent (RAG-Based)

- GPT-5 reasoning
- Embeddings via MiniLM
- ChromaDB vector database
- Similar product retrieval at inference time
- Structured JSON outputs via Pydantic

This improves contextual reasoning and numeric accuracy.

---

# ⚖ Ensemble Agent

Weighted combination:

Final Price =
0.8 * Frontier (RAG GPT-5)
+
0.2 * Specialist (Fine-Tuned Llama)

Input preprocessing handled by GPT-4o-mini:
- Title
- Category
- Product Summary

---

# 🔍 Scanner Agent

- Scrapes 3 RSS feeds
- Extracts 30 deals
- GPT-5 ranks top 5 promising deals

---

# 🧭 Planning Agent

Coordinates:
- Scanner
- Ensemble
- Messaging
- Memory (surfaces last 2 deals)

---

# 📲 Messaging Agent

- Push notifications via Pusher
- Alert triggered when:
  Estimated Price - Deal Price > Threshold

---

# ☁ Deployment

Platform: Modal

- Class-based deployment
- Persistent volume for model weight caching
- Fast cold start after initial load

---

# 🧪 Training Pipeline

Raw Data
↓
Parser + Cleaning
↓
Schema Validation (Pydantic)
↓
Sampling & Balancing
↓
Prompt/Completion Formatting
↓
QLoRA Fine-Tuning
↓
Checkpointing + Validation Monitoring

Monitoring:
- Weights & Biases
- Validation loss every 100 steps
- Model snapshot saved every 100 steps

---

# 📊 UI Features

- Deal Table:
  - Deal price
  - Estimated price
  - Discount %
- Agent activity log
- t-SNE visualization of embedding space (ChromaDB)

---

# 🛠 Tech Stack

- HuggingFace Transformers
- PEFT (LoRA)
- bitsandbytes
- ChromaDB
- Pydantic
- Modal
- Weights & Biases
- GPT-5
- GPT-4o-mini
- MiniLM

---

# 🎯 Key Learnings

- QLoRA reduces memory from 12.9GB → 2.27GB with minimal performance loss.
- Frontier supervised fine-tuning is not ideal for numeric regression.
- RAG + structured outputs significantly improve reasoning.
- Validation loss is critical to detect overfitting.
- Ensemble reasoning improves robustness.

---

# 📌 Future Work

- Train on full 800K dataset
- Dynamic ensemble weight learning
- Real-time price history tracking
- Reinforcement learning for deal ranking
- Advanced analytics dashboard

---

# ⭐ Summary

PRICE demonstrates:

- Parameter-efficient fine-tuning
- Quantized LLM deployment
- Multi-agent orchestration
- RAG-enhanced inference
- Production-grade model serving

If you found this interesting, consider starring the repo.