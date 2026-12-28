<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:4338CA,100:06B6D4&height=220&section=header&text=AI%20Practice%20Lab&fontSize=55&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn&desc=Learn.%20Build.%20Experiment.%20Repeat.&descSize=18&descAlignY=60" alt="AI Practice Lab banner" width="100%" />

# 🧠 AI Practice Lab

**A hands-on coding lab for building real-world AI engineering skills.**

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2800&pause=1000&color=818CF8&center=true&vCenter=true&width=620&lines=Retrieval-Augmented+Generation;Agentic+AI+and+Tool+Calling;Prompt+Engineering;Learn+by+Building+Real+AI+Systems" alt="AI learning tracks" />

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
![AI Engineering](https://img.shields.io/badge/AI%20Engineering-6366F1?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Development-22C55E?style=for-the-badge)

[![Stars](https://img.shields.io/github/stars/gothicdream/AI-practice-lab?style=flat-square&color=FACC15)](https://github.com/gothicdream/AI-practice-lab/stargazers)
[![Forks](https://img.shields.io/github/forks/gothicdream/AI-practice-lab?style=flat-square&color=38BDF8)](https://github.com/gothicdream/AI-practice-lab/forks)
[![Issues](https://img.shields.io/github/issues/gothicdream/AI-practice-lab?style=flat-square&color=818CF8)](https://github.com/gothicdream/AI-practice-lab/issues)
[![Last Commit](https://img.shields.io/github/last-commit/gothicdream/AI-practice-lab?style=flat-square)](https://github.com/gothicdream/AI-practice-lab/commits/main/)

[Explore Challenges](#-practice-tracks) · [Getting Started](#-getting-started) · [Roadmap](#-roadmap) · [Contribute](#-contributing)

</div>

---

## 🎯 About the Project

AI Practice Lab is a growing collection of coding challenges, experiments and practical implementations for learning modern AI engineering. Inspired by LeetCode-style problem solving, the lab focuses on implementing AI concepts, testing assumptions and solving realistic problems instead of only reading tutorials.

The goal is to build the skills needed to design, debug, evaluate and improve AI-powered applications — one challenge at a time.

## 🧪 Practice Tracks

| Track | What you will explore | Status |
| :--- | :--- | :--- |
| 🔎 **Retrieval-Augmented Generation (RAG)** | Document retrieval, chunking, embeddings, ranking and evaluation | 🟢 Available |
| 🤖 **Agentic AI** | Tool calling, planning, memory and multi-agent workflows | 🟡 Planned |
| 💬 **Prompt Engineering** | Structured outputs, few-shot prompting, context design and evaluation | 🟡 Planned |

*Track topics describe the intended learning scope, not a verified inventory of individual notebook exercises.*

## 🔎 RAG — 30 Coding Challenges

The first practice notebook is designed around 30 challenges across three difficulty levels. Start with fundamentals, move toward practical retrieval pipelines, and then tackle more complex system-design problems.

<div align="center">

| 🟢 Easy | 🟠 Medium | 🔴 Hard | Total |
| :---: | :---: | :---: | :---: |
| 10 challenges | 10 challenges | 10 challenges | **30 challenges** |

[![Open Notebook](https://img.shields.io/badge/Open%20Notebook-GitHub-181717?style=for-the-badge&logo=github)](./RAG-30-Challenges%281%29.ipynb)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gothicdream/AI-practice-lab/blob/main/RAG-30-Challenges%281%29.ipynb)

</div>

| Difficulty | Learning goal |
| :--- | :--- |
| 🟢 **Easy** | Understand core concepts and implement foundational components. |
| 🟠 **Medium** | Combine components and solve realistic retrieval problems. |
| 🔴 **Hard** | Design robust systems, investigate failures and optimize performance. |

### Suggested real-world applications

- Enterprise knowledge-base assistants and document question answering.
- Customer-support copilots that retrieve relevant policies and answers.
- Semantic search engines and contextual recommendation systems.
- AI assistants that produce grounded, verifiable responses.

## 📂 Repository Structure

```text
AI-practice-lab/
├── RAG-30-Challenges(1).ipynb   # RAG practice notebook
└── README.md                   # Project documentation (this file)
```

## 🚀 Getting Started

### Option 1 — Run locally

Clone the repository and navigate to the project directory:

```bash
git clone https://github.com/gothicdream/AI-practice-lab.git
cd AI-practice-lab
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate it on **Windows (PowerShell)**:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on **macOS / Linux**:

```bash
source .venv/bin/activate
```

Install JupyterLab and open the notebook:

```bash
python -m pip install jupyterlab
jupyter lab
```

Open `RAG-30-Challenges(1).ipynb` in the JupyterLab file browser. Install any additional dependencies required by the individual exercises in your environment.

### Option 2 — Google Colab

Open the [RAG challenge notebook in Google Colab](https://colab.research.google.com/github/gothicdream/AI-practice-lab/blob/main/RAG-30-Challenges%281%29.ipynb). Save a copy to your own Drive if you want to preserve your solutions.

## ⚙️ AI Engineering Toolkit

Suggested tools for exploring the exercises and building future projects. Not all are required by the current notebook.

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-2563EB?style=for-the-badge)
![Vector Databases](https://img.shields.io/badge/Vector%20Databases-7C3AED?style=for-the-badge)

</div>

## 🧩 How to Practice

```mermaid
flowchart LR
    A[Read the challenge] --> B[Design an approach]
    B --> C[Implement in Python]
    C --> D[Test and evaluate]
    D --> E{Meets requirements?}
    E -->|No| F[Debug and improve]
    F --> C
    E -->|Yes| G[Document your solution]
    G --> H[Next challenge]
```

1. Understand the problem, constraints and expected behavior.
2. Attempt your own implementation before using hints.
3. Test normal inputs, edge cases and failure scenarios.
4. Measure quality, latency or cost when relevant.
5. Document the approach and what you learned before moving on.

## 📊 Roadmap

- [x] Add the initial RAG challenge notebook.
- [ ] Expand RAG exercises and evaluation benchmarks.
- [ ] Add Agentic AI challenges — tools, planning and memory.
- [ ] Add Prompt Engineering challenges and evaluation tasks.
- [ ] Add automated tests and reference solutions.
- [ ] Build end-to-end AI engineering capstone projects.

## 🤝 Contributing

New challenge ideas, improvements, bug reports and alternative implementations are welcome. To propose a contribution:

1. Open an [issue](https://github.com/gothicdream/AI-practice-lab/issues/new) or fork the repository.
2. Create a branch: `git checkout -b feature/new-challenge`.
3. Add or improve an exercise with clear instructions and test cases.
4. Commit your changes and push your branch.
5. Submit a pull request explaining the improvement.

Please keep API keys, credentials and private datasets out of commits. Use environment variables for secrets.

---

<div align="center">

### ⭐ Support the Project

If this lab helps you learn something new, consider [starring the repository](https://github.com/gothicdream/AI-practice-lab).

**Don't just learn AI. Build it. Break it. Improve it.**

Created and maintained by **[gothicdream](https://github.com/gothicdream)**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:4338CA,100:06B6D4&height=120&section=footer" alt="AI Practice Lab footer" width="100%" />

</div>
