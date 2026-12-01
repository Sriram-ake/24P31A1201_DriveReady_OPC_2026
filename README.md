# 24P31A1201_DriveReady_OPC_2026

**Drive Ready – AI Agents | One Person Company (OPC) Initiative**  
Department of Technical Training, Aditya University (23 Nov – 5 Dec 2026)  
GitHub Repository: https://github.com/Sriram-ake/24P31A1201_DriveReady_OPC_2026

## Repository Structure

    24P31A1201_DriveReady_OPC_2026/
    ├── Day-1/
    │   ├── .env.example
    │   ├── Day-01.ipynb
    │   ├── task.py
    │   └── README.md
    ├── Day-2/
    │   ├── .env.example
    │   ├── Day-02.ipynb
    │   ├── task.py
    │   └── README.md
    ├── Day-3/
    │   ├── .env.example
    │   ├── Day-03.ipynb
    │   ├── tests.csv
    │   ├── task.py
    │   └── README.md
    ├── Day-4/
    │   ├── .env.example
    │   ├── Day-04.ipynb
    │   ├── task.py
    │   └── README.md
    ├── Day-5/
    │   ├── .env.example
    │   ├── Day-05.ipynb
    │   ├── task.py
    │   └── README.md
    ├── Day-6/
    │   ├── .env.example
    │   ├── Day-06.ipynb
    │   ├── task.py
    │   └── README.md
    ├── Day-7/
    │   ├── tools.py
    │   ├── graph.py
    │   ├── app.py
    │   └── README.md
    ├── Day-8/
    │   ├── tools.py
    │   ├── agents.py
    │   ├── team.py
    │   ├── app.py
    │   └── README.md
    ├── .gitignore
    └── README.md

## Setup

1. Clone the repository:

    git clone https://github.com/Sriram-ake/24P31A1201_DriveReady_OPC_2026.git
    cd 24P31A1201_DriveReady_OPC_2026

2. **Google Colab (Days 1–6):** Add `GROQ_API_KEY` to **Colab Secrets** and enable **Notebook access**.  
   **Local VS Code (Days 7–12):** Create a virtual environment and add `GROQ_API_KEY` to a root `.env` file (`.env` and `.venv/` are gitignored):

    py -m venv .venv
    .venv\Scripts\activate
    pip install langchain langchain-groq langgraph chromadb python-dotenv pydantic

## Daily Progress

- [Day 1 — How LLMs Work & First API Call](./Day-1/README.md)
- [Day 2 — Prompts, Memory & Python Basics](./Day-2/README.md)
- [Day 3 — Your First AI Agent & LangChain](./Day-3/README.md)
- [Day 4 — Tool-Calling Agents, Structured Outputs & Google Sheets Logging](./Day-4/README.md)
- [Day 5 — Conversation Memory & RAG (ChromaDB & PDF Retrieval)](./Day-5/README.md)
- [Day 6 — Workflows, Planning & LangGraph (Multi-Agent Router)](./Day-6/README.md)
- [Day 7 — Local VS Code Setup & Human-in-the-Loop (HITL) Order Approval](./Day-7/README.md)
- [Day 8 — Multi-Agent Supervisor Workforce (Sales, Marketing & Operations)](./Day-8/README.md)
