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
