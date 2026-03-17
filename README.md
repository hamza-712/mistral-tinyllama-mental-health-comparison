# LLM Comparison — Mistral vs TinyLlama (Mental Health)

**File:** `Mental health chat mistral_llama_evaluation comparison final .ipynb`

## Overview
Comprehensive comparison of four LLM configurations for mental health conversation generation, evaluating both base and fine-tuned versions of Mistral-7B and TinyLlama.

## Models Compared
| Model | Type |
|-------|------|
| Mistral-7B | Base |
| Mistral-7B | LoRA Fine-tuned |
| TinyLlama-1.1B | Base |
| TinyLlama-1.1B | LoRA Fine-tuned |

## Evaluation Metrics
- **Perplexity** — language fluency measure
- **ROUGE-1, ROUGE-2, ROUGE-L** — n-gram overlap with references
- **Cosine Similarity** — semantic similarity to ground-truth responses

## Key Results
| Model | Perplexity |
|-------|-----------|
| Mistral-7B (base) | **9.13** (best fluency) |

## Output
Bar chart visualizations comparing all four models across each metric.
