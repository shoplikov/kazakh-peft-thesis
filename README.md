# Kazakh PEFT Instruction Tuning

Master's thesis project — fine-tuning Qwen3 for the Kazakh language using LoRA and QLoRA on a self-built instruction dataset.

**Astana IT University, 2026 | Shoplikov Alisher | Supervisor: Shomanov Adai**

---

## Description

An end-to-end pipeline for building a Kazakh instruction-following model on consumer hardware. Covers data scraping, synthetic augmentation via LLMs, PEFT fine-tuning, and LLM-as-a-Judge evaluation.

## Status

- [ ] Data collection & scraping
- [ ] Synthetic instruction pair generation
- [ ] Preprocessing pipeline
- [ ] LoRA / QLoRA training
- [ ] LLM evaluation
- [ ] Results & analysis

## Structure

```
data/          raw, processed, and synthetic datasets
src/           scraping, training, and evaluation code
notebooks/     exploration and analysis
configs/       hyperparameter YAML files
results/       VRAM logs, training times, judge scores
```

## Key dependencies

- `transformers`, `peft`, `bitsandbytes` — model training
- `datasets` — data loading
- `openai` — synthetic data generation and evaluation
- `beautifulsoup4`, `requests` — scraping

---

*Thesis topic: Efficient parameter fine-tuning methods using PEFT frameworks for low-resource Kazakh language AI models*