# 🤖 Flutter FIM Qwen2.5 Coder 14B — QLoRA Adapter for Vibe Coding

A fine-tuned adapter based on **Qwen2.5-Coder-14B**, optimized for generating Flutter code in a vibe-coding workflow using **QLoRA** and supervised fine-tuning.

---

## 🧠 Overview

This project is a domain-specific fine-tuning effort on top of **Qwen/Qwen2.5-Coder-14B**, designed to improve code generation quality for **Flutter app development**.

The model was adapted to better understand and generate:
- Flutter UI code
- widget structures
- feature-based app flows
- developer-friendly scaffolding
- vibe-coded app prompts into usable Flutter code

The goal was to make the model more effective for **rapid Flutter prototyping and AI-assisted app generation**.

---

## 🔥 Problem

General-purpose code models often:
- generate inconsistent Flutter project structure
- lack strong understanding of reusable widget patterns
- produce weak architecture for scalable mobile apps
- require heavy manual cleanup after generation

This slows down developers who want to use AI for real Flutter product development.

---

## 💡 Solution

This project solves that by fine-tuning a strong coding model specifically for **Flutter generation workflows**.

The adapter improves the model’s ability to:
- follow Flutter-specific coding conventions
- generate cleaner UI and widget code
- support structured app-building prompts
- align better with production-oriented Flutter patterns

---

## ✨ Key Features

- 🧩 **Flutter-Specific Fine-Tuning**
  - Trained for better Flutter code generation
  - Improved understanding of widget composition and UI flows

- ⚡ **QLoRA-Based Adaptation**
  - Efficient fine-tuning of a 14B code model
  - Lower compute cost with strong downstream quality

- 🛠️ **FIM / Code Generation Focus**
  - Optimized for code completion and generation workflows
  - Useful for AI-assisted app building

- 📱 **Mobile App Development Use Case**
  - Designed for real-world Flutter product generation
  - Useful for prototyping and code acceleration

---

## 🏗️ Base Model

- **Base Model:** `Qwen/Qwen2.5-Coder-14B`
- **Fine-Tuning Method:** QLoRA / PEFT
- **Training Objective:** Supervised Fine-Tuning (SFT)

---

## 🛠️ Training Stack

- **PEFT:** 0.18.1  
- **TRL:** 0.27.1  
- **Transformers:** 5.0.0  
- **PyTorch:** 2.5.1+cu121  
- **Datasets:** 4.5.0  
- **Tokenizers:** 0.22.2  

---

## 🧪 Use Case

This model is intended for:
- Flutter code generation
- widget and UI scaffolding
- developer tooling
- AI-powered Flutter app builders
- vibe-coding workflows

---

## 🚀 Quick Start

```python
from transformers import pipeline

question = "Build a Flutter habit tracker app with streaks, reminders, and a clean home screen."
generator = pipeline("text-generation", model="YOUR_MODEL_PATH", device="cuda")

output = generator(
    [{"role": "user", "content": question}],
    max_new_tokens=256,
    return_full_text=False
)[0]

print(output["generated_text"])

🏗️ High-Level Workflow

Prompt → Fine-Tuned Model → Flutter Code Output

User gives a Flutter app prompt
Model interprets product intent
Generates Flutter-oriented code
Developer refines and integrates output
🎯 My Role

I built and fine-tuned this model end-to-end for Flutter code generation.

🤖 Model Fine-Tuning
Fine-tuned Qwen2.5-Coder-14B using QLoRA
Used supervised fine-tuning (SFT) for domain adaptation
Optimized the model for Flutter-specific generation tasks
📦 Training Pipeline
Set up training pipeline using TRL, PEFT, and Transformers
Configured efficient adapter-based fine-tuning workflow
Managed model packaging and export
📱 Domain Focus
Focused training around Flutter development patterns
Improved generation quality for app UI and code structure
Tailored outputs toward rapid product prototyping
🚀 Deployment Readiness
Prepared model adapter for inference usage
Structured for future integration into AI Flutter generation tools
📊 Why This Project Matters

This project demonstrates:

practical LLM fine-tuning skills
adapter-based training with modern OSS tooling
domain specialization for code generation
applied AI for developer productivity
🔐 Note

This repository contains the fine-tuned adapter and project metadata.
Training datasets, full pipelines, or private experimentation assets may not be publicly included.

🚀 Future Improvements
train on more structured Flutter architecture patterns
improve multi-screen app generation
support Riverpod / Bloc / Clean Architecture templates
integrate into a full AI Flutter code generation platform
benchmark against other coding models for Flutter tasks
📚 Citation

If referencing the training framework, please cite TRL:

@misc{vonwerra2022trl,
    title        = {{TRL: Transformer Reinforcement Learning}},
    author       = {Leandro von Werra and Younes Belkada and Lewis Tunstall and Edward Beeching and Tristan Thrush and Nathan Lambert and Shengyi Huang and Kashif Rasul and Quentin Gallou{\'e}dec},
    year         = 2020,
    journal      = {GitHub repository},
    publisher    = {GitHub},
    howpublished = {\url{https://github.com/huggingface/trl}}
}
📬 Contact

Madan R
📍 Bangalore, India
🔗 https://madanrajendra.online



### Better repo title
Use one of these:
- `flutter-fim-qwen25coder14b-qlora-adapter`
- `qwen25-flutter-codegen-adapter`
- `flutter-vibe-coder-qlora`
- `flutter-codegen-qwen14b-adapter`

### Short description
Use:
`Fine-tuned Qwen2.5-Coder-14B QLoRA adapter for Flutter code generation and vibe-coding workflows.`

### Topics
Use:
`flutter llm fine-tuning qlora peft trl transformers qwen code-generation coder-model ai mobile-development`

This is a very valuable project for your profile because it proves **AI engineering + model fi
