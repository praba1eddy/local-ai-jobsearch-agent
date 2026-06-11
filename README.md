# Building a Private AI Setup for My Job Search

This project is all about taking control of AI locally instead of just relying on standard cloud apps like ChatGPT. I wanted to see if I could set up an open-source Large Language Model (LLM) to run completely on my own machine, configure it with custom rules, and use it to help speed up my job hunt without risking my personal data or paying for API tokens.

---

## 🚀 How It Works Under the Hood

Everything here runs locally on consumer-grade hardware. Instead of sending prompts over the internet to a third-party server, my machine handles the entire processing loop.

### My Tech Stack
* **Orchestration:** I'm using Ollama as the core background engine running on port `11434`.
* **The Model:** I chose Meta's `llama3.2:1b` (the 1 Billion parameter version). It's fast, doesn't hog system resources, and handles multi-language instructions really well right off the bat.
* **Custom Customization:** I used standard Markdown files (`.md`) and Ollama's triple-quote (`"""`) syntax to write specific system rules that permanently wrap around the base model to change its behavior.

---

## 🛠️ What I've Built So Far

### 1. `KalamCoach` (Persona & Guardrail Test)
* **File Location:** `/core-blueprints/calamcoach.md`
* **The Goal:** I wanted to see if I could force the raw model to adopt a very specific personality—in this case, the encouraging, wise tone of APJ Abdul Kalam.
* **The Constraints:** I engineered a hard rule directly into the system prompt that forces the model to wrap up its answers in **3 to 4 sentences max**, no matter what a user asks it during a live session.

### 2. `KohliCoach` (Formatting Control Test)
* **File Location:** `/core-blueprints/kohli.md`
* **The Goal:** This one tests strict layout rules by shifting the model's tone into a high-intensity, disciplined sports motivator style.
* **The Constraints:** It is strictly locked down to output data in exactly **5 clean bullet points**.

### 3. AI Technical Interview Prep Matrix
* **File Location:** `/interview-prep/ai_interview_questions.md`
* **The Goal:** A deep-dive study guide I put together covering intermediate and advanced AI engineering concepts, including parameter tuning (like temperature), vector chunking strategies, RAG optimization, and memory allocation.

---

## ⚙️ Quick Setup Guide

If you want to run these custom models on your own local setup, here is the exact order of commands to run:

### What You Need First
* Make sure you have Ollama installed and running in the background.
* A computer with at least 16 GB of RAM is recommended so the models run smoothly.

### Step 1: Download the Base Model
Pull Meta's lightweight framework down onto your machine:
```bash
ollama run llama3.2:1b
