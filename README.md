# 🧠 Domain Adaptation of GPT-2: Baseline, Fine-Tuning, and PEFT Evaluation  
### SIT789 – Advanced Language Model Adaptation Project

This repository contains the implementation and analysis for the **P-Level, C-Level, and D-Level tasks** of the SIT789 project.  
The goal is to evaluate how a pretrained GPT-style model behaves on a specialized writing domain and how fine-tuning and PEFT (parameter-efficient fine-tuning) methods improve its performance.

The chosen domain for this project is **Edgar Allan Poe’s literary style**, using short text excerpts as domain samples.

---

## 📌 Project Overview

### 🧩 **P-Level Tasks (~60%)**  
**Goal:** Evaluate pretrained GPT-2 Small model as a baseline.

Tasks included:
- Selecting **GPT-2 small** as the model and **Poe's text** as the target domain.
- Preparing a dataset of short paragraphs (5–10 samples).
- Generating baseline continuations using a fixed prompt.
- Tokenization + prompting pipeline.
- Evaluating pretrained performance using:
  - **Perplexity (PPL)**
  - **BLEU**
  - **ROUGE**
- Qualitative style comparison.

---

### 🚀 **C-Level Tasks (~30%)**  
**Goal:** Full fine-tuning on domain samples.

Tasks included:
- Fully fine-tuning GPT-2 small on the Poe dataset.
- Selecting reasonable hyperparameters (epochs, LR, block size).
- Re-generating text from the same prompt.
- Recomputing PPL, BLEU, ROUGE.
- Tracking computational resources (trainable parameters, GPU time, inference time).
- Running a **custom modification** (hyperparameter change / sampling strategy / model variant).
- Comparing performance vs. cost.

---

### ⚙️ **D-Level Tasks (~10%)**  
**Goal:** Apply a PEFT method (LoRA).

Tasks included:
- Applying **LoRA** adapters on GPT-2.
- Training using only a small number of additional parameters.
- Regenerating text using the same prompt.
- Re-evaluating style and metrics.
- Comparing resource cost vs. full fine-tuning.
- Discussing trade-offs.

---

## 📂 Repository Structure

