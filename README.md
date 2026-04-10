---
title: AI-VECINNA
emoji: 🩻
colorFrom: blue
colorTo: green
sdk: gradio
sdk_version: 5.31.0
app_file: app.py
pinned: false
python_version: "3.10"
---

# AI-VECINNA: Dual-Model Medical Auditing Sandbox

A local-first medical imaging educational platform powered by **MedGemma** and **torchxrayvision**.

## Features
- **Chest X-Ray CNN Analysis** using DenseNet (torchxrayvision)
- **GradCAM Heatmaps** for explainability and spatial audit
- **MediVance Socratic Auditor** powered by `google/medgemma-1.5-4b-it` (4-bit quantized)
- **Human-in-the-Loop** safety audit workflow

## Deployment
This Space runs on an **NVIDIA T4 GPU (Persistent)** with 4-bit quantization via `bitsandbytes`.

## Environment Variables
- `HF_TOKEN`: Required for accessing the gated MedGemma model.
# 🩻 AI-VECINNA: Medical AI Auditing Sandbox

**AI-VECINNA** is a dual-model, local-first medical imaging educational platform designed explicitly to train clinicians, students, and researchers in **AI Auditing** and **Human-in-the-Loop** safety practices. Instead of providing automated diagnosis as an oracle, AI-VECINNA acts as a *Socratic auditor*, forcing the user to critically evaluate the AI's logic to prevent automation bias.

---

## 🛠 Architecture & Tech Stack

Our platform leverages a localized, dual-stage pipeline that marries discriminative Computer Vision with generative Large Language Models:

1. **Pathology Detection (CNN):** `torchxrayvision` (DenseNet121-res224-all)
2. **Explainability (XAI):** `pytorch-grad-cam` (Generates heatmaps to map model focus)
3. **Socratic Auditor (LLM):** `google/medgemma-1.5-4b-it` (Loaded locally via Hugging Face [transformers](cci:7://file:///home/ilyas/Desktop/ai-vecinna/venv/bin/transformers:0:0-0:0) in 4-bit precision to fit on an NVIDIA T4 GPU)
4. **User Interface:** Built entirely in Python using [gradio](cci:7://file:///home/ilyas/Desktop/ai-vecinna/venv/bin/gradio:0:0-0:0) for rapid prototyping and deployment on Hugging Face Spaces.

---

## ⚖️ The Ethical Standard: Enforcing Safe Medical AI

The greatest risk in adopting Medical AI is **"Automation Bias"**—the phenomenon where clinicians blindly trust an AI prediction without interrogating its visual evidence or logic. AI-VECINNA tackles this through structural guardrails:

### 1. The Pre-Reveal Socratic Block
When an X-Ray is submitted, the raw diagnosis is *initially hidden* from the clinician. Instead, the MedGemma LLM receives the backend AI inferences and constructs a blind Socratic scenario. It prompts the user to examine specific anatomical landmarks and defend their own human hypothesis *before* the AI's diagnosis is revealed. **This forces active clinical reasoning.**

### 2. Guarding against "Spatial Mismatch" (Hallucinations)
Deep learning models can make the right guess for the wrong reason (e.g., diagnosing COVID-19 by looking at the portable X-Ray machine markers instead of the lungs). By providing a **GradCAM Heatmap**, AI-VECINNA forces the user to verify that the AI was looking at the appropriate pathology.

### 3. The Human-in-the-Loop Audit Protocol
The UI enforces a final workflow step: the clinician must explicitly define the status of the AI's output. They evaluate whether the Heatmap and Confidence logically align, or manually flag it for **Spatial Mismatch** or **Low Confidence**. This audit-trail model trains students in the most vital skill of 21st-century medicine: algorithmic verification.
