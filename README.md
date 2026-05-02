# Fine-Tuning Small LLMs with SFT and DPO

### Comparative Alignment of Instruction-Following Language Models

This project explores whether a small pretrained language model can be transformed into an instruction-following assistant using modern fine-tuning and alignment techniques.

Starting from a base LLM, we compare multiple training strategies and evaluate their impact on generation quality, coherence, style, and instruction-following ability.

---

## Project Objectives

* Fine-tune a base language model into an instruct model
* Compare supervised and preference-based alignment methods
* Evaluate response quality on different prompt categories
* Analyze strengths and limitations of small language models

---

## Models & Methods

### Base Models

* GPT-2
* GPT-Neo 125M

### Alignment Strategies

* **SFT** — Supervised Fine-Tuning
* **Alpaca-DPO** — Preference optimization using Alpaca-style pairs
* **Human-like-DPO** — Preference optimization using more natural responses

---

## Technologies Used

* Python
* PyTorch
* Hugging Face Transformers
* PEFT / LoRA
* Jupyter Notebook

---

## Evaluation Tasks

The models were tested on multiple prompt categories:

* Technical explanations
* Creative writing
* Health / lifestyle questions
* Scientific summarization
* General instruction following

---

## Key Findings

* **SFT** improved formatting and longer responses, but often generated repetition.
* **Alpaca-DPO** encouraged concise answers, but frequently harmed coherence.
* **Human-like-DPO** improved tone and fluency, but lacked factual precision.

### Main Insight

Alignment methods can improve style and instruction formatting, but **small language models remain limited in reasoning, consistency, and knowledge quality**.

---

## Future Improvements

* Use larger base models (1B+ parameters)
* Better preference datasets
* Reinforcement Learning from Human Feedback (RLHF)
* Automatic metrics (BLEU, ROUGE, GPT-eval)
* Stronger decoding strategies

---

## Repository Content

* `tp_final_tal_claire_assadi_amina_lahlah.ipynb` → Main notebook
* Training experiments
* Comparative generations
* Evaluation outputs

---

## Authors

* Claire Assadi
* Amina Lahlah

---

## Academic Context

Final project in Natural Language Processing / Large Language Models.
