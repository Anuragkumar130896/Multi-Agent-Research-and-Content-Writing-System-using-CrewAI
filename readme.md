# Multi-Agent Research and Content Writing System using CrewAI

This repository contains a **multi-agent content generation system** built using the [CrewAI](https://github.com/joaomdmoura/crewAI) framework.  

It is based on the *"Multi AI Agent Systems with CrewAI"* reference taken from **DeepLearning.AI**, and extended/implemented by me for learning and portfolio purposes.

The system uses three collaborating agents — **Planner**, **Writer**, and **Editor** — to research a topic, plan an article, write it, and then edit it into a polished blog post in Markdown format.

---

## 🚀 Project Overview

Given a topic (for example, `Artificial Intelligence` or `Indian Constitution`), the workflow is:

1. **Content Planner Agent**
   - Researches the topic.
   - Identifies trends, key players, and important news.
   - Defines the target audience and their pain points.
   - Produces a detailed content outline with sections and SEO keywords.

2. **Content Writer Agent**
   - Takes the planner’s outline and context.
   - Writes a full blog article with an engaging introduction, body, and conclusion.
   - Naturally incorporates relevant SEO keywords.
   - Ensures each section/subtitle is well structured.

3. **Editor Agent**
   - Reviews the draft blog post.
   - Fixes grammar and improves clarity.
   - Ensures alignment with a consistent editorial style.
   - Produces a final article ready for publication in Markdown format.

All of this is orchestrated through **CrewAI**, which manages the agents and tasks in a single crew.

---

## 🧠 Tech Stack

- **Language:** Python
- **Environment:** Jupyter Notebook
- **LLM Orchestration:** [CrewAI](https://github.com/joaomdmoura/crewAI)
- **LLM Backends:**
  - OpenAI `gpt-3.5-turbo` (default in this notebook)
  - Example configs for:
    - Hugging Face Hub (e.g. `HuggingFaceH4/zephyr-7b-beta`)
    - Mistral API (`mistral-small`)
- **Other Libraries:**
  - `crewai`
  - `crewai_tools`
  - `langchain_community`
  - `IPython.display` (for rendering Markdown output)
  - Standard Python libraries like `os` and `warnings`

> **Note:** You need valid API keys for any LLM provider like use (OpenAI, Hugging Face, Mistral, etc.).

---

## 📁 Repository Structure

```text
.
├── Multi_Agent_Research_and_Content_Writing_System_using_(CrewAi).ipynb
└── README.md
