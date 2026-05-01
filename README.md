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

# Comparative Results

## Prompt:

**Explain what is machine learning**

### SFT Output

> Machine learning is the science of learning...

**Observation:** More coherent structure, but verbose and repetitive.

### Alpaca-DPO Output

> Create a dataset, store it in a vector...

**Observation:** Concise format, but weak semantic relevance.

### Human-like-DPO Output

> You need to learn the language...

**Observation:** Natural tone, but unclear reasoning.

---

## Prompt:

**Write a short poem about the ocean**

### SFT Output

> Write a short poem about the ocean... (repetition loop)

**Observation:** Severe repetition issue.

### Alpaca-DPO Output

> I don't know how to write it...

**Observation:** Failed generation with repeated sentence.

### Human-like-DPO Output

> It's a beautiful little book...

**Observation:** More fluid style, but off-topic.

---

## Prompt:

**What are the benefits of exercise?**

### SFT Output

> I'm a big fan of exercising...

**Observation:** Human-like response, but lacks precision.

### Alpaca-DPO Output

> Exercise is a physical activity...

**Observation:** Strong repetition problem.

### Human-like-DPO Output

> It's about getting out of the house...

**Observation:** Conversational but vague.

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
