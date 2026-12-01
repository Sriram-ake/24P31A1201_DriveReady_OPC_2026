# Day 8 — Multi-Agent Supervisor Workforce (Sales, Marketing & Operations)

**Course:** Drive Ready – AI Agents | One Person Company (OPC) Initiative  
**Student ID:** `24P31A1201`  
**Department:** Department of Technical Training, Aditya University  
**Domains:** Sweet Crumbs Home Bakery (Primary) & BrightPage Stationery (Self-Practice)

---

## Overview

Day 8 builds a complete **Hub-and-Spoke Multi-Agent AI Workforce** coordinated by a hybrid **Supervisor** in LangGraph. Customer inquiries, order placements, and owner marketing requests are dynamically routed across specialized worker agents (`sales`, `marketing`, `owner_approval`, `operations`, `decline`) with persistent ChromaDB RAG, structured order verification, Human-in-the-Loop approval gates, loop safeguards (`recursion_limit=15`), and full audit logging in `team.log`.

---

## Architecture & Workflow

                            +----------------------+
                            |      supervisor      |<---------------+
                            |  (Rules + LLM Router)|                |
                            +----------+-----------+                |
                   +-------------------+-------------------+        |
                   v                   v                   v        |
            +-------------+     +-------------+     +-------------+ |
            |    sales    |     |  marketing  |     |owner_approval| |
            | (RAG+Tools) |     |(Promo Draft)|     |[interrupt()]| |
            +------+------+     +------+------+     +------+------+ |
                   |                   |            +------+------+ |
                   |                   |            v (yes)       v (no)
                   |                   |     +------------+ +-----------+
                   |                   |     | operations | |  decline  |
                   |                   |     |(CSV+Invoice| | (Refusal) |
                   |                   |     +------+-----+ +-----+-----+
                   +-------------------+------------+-------------+

---

## Folder Structure

    Day-8/
    ├── tools.py       # ChatGroq client, persistent ChromaDB RAG, menu/hours @tools, CSV writer
    ├── agents.py      # Worker nodes: sales, marketing, owner_approval, operations, decline
    ├── team.py        # TeamState contract, hybrid Supervisor router, compiled StateGraph
    ├── app.py         # CLI runner with recursion_limit=15, HITL resume, and team.log auditing
    └── README.md      # Day 8 documentation and execution guide

---

## File Breakdown

- **`tools.py`**
  - Loads `GROQ_API_KEY` from the root `.env` file and initializes `ChatGroq(model="openai/gpt-oss-20b", temperature=0)`.
  - Initializes a persistent `chromadb.PersistentClient` (`Day-8/data/chroma`) seeded with bakery policies (delivery radius/charges, eggless options, advance notice, FSSAI registration).
  - Exposes `@tool` functions (`get_price`, `is_open`, `search_faq`) and `save_order(order)` for `Day-8/data/orders.csv`.

- **`agents.py`**
  - **`sales` node:** Runs a ReAct agent (`create_agent`) equipped with `get_price`, `is_open`, and `search_faq`, plus a structured `OrderCheck` extractor that populates `state["order"]` only when `name`, `item`, `qty`, and `date` are all confirmed.
  - **`marketing` node:** Drafts concise promotional Instagram captions (under 40 words) for `Owner:` requests without inventing prices.
  - **`owner_approval` node:** Pauses graph execution via `interrupt()` so the owner can approve or decline verified orders.
  - **`operations` & `decline` nodes:** Saves approved orders to CSV and generates an itemized invoice, or sends a polite refusal when declined.

- **`team.py`**
  - Defines `TeamState` (`message`, `done`, `order`, `approved`, `invoice`, `post`, `reply`) and structured `Decision` routing (`next`, `reason`).
  - Implements a **hybrid `supervisor` node** combining deterministic fast-path rules (routing directly to `operations` once `state["order"]` is ready, and finishing after `operations` or `marketing`) with LLM routing for ambiguous first-turn messages.
  - Wires the hub-and-spoke `StateGraph` with `InMemorySaver()`.

- **`app.py`**
  - Runs the interactive CLI with `recursion_limit=15` to prevent infinite routing loops.
  - Handles `"__interrupt__"` prompts for owner approval (`yes / no`) via `Command(resume=...)`.
  - Records every supervisor decision, routing reason, and worker action to both the console and `Day-8/team.log`.

---

## Setup & How to Run

1. Activate the root virtual environment and navigate to `Day-8`:

    cd D:\24P31A1201_DriveReady_OPC_2026
    .venv\Scripts\activate
    cd Day-8

2. Run the multi-agent workforce:

    python app.py

3. Type `quit` at the `>` prompt to exit.

---

## Sample Test Cases

| Test Case | Input Prompt | Routing Path | Expected Output |
| :--- | :--- | :--- | :--- |
| **1. Policy FAQ** | `Do you deliver?` | `supervisor` -> `sales` -> `FINISH` | Answers delivery radius (5 km), Rs 50 fee, and free delivery above Rs 1,000 from ChromaDB |
| **2. Approved Order** | `I'm Ravi, 2 eggless plum cakes for 24 Dec` (`yes`) | `supervisor` -> `sales` -> `operations` -> `owner_approval` -> `operations` -> `FINISH` | Generates itemized invoice (`Rs 1000`) and saves row to `data/orders.csv` |
| **3. Declined Order** | `I'm Priya, 1 chocolate cake for Sunday` (`no`) | `supervisor` -> `sales` -> `operations` -> `owner_approval` -> `decline` -> `FINISH` | Sends polite refusal message without saving to CSV |
| **4. Owner Marketing** | `Owner: write a Diwali post for our plum cakes` | `supervisor` -> `marketing` -> `FINISH` | Drafts a promotional Instagram caption for owner review |

---

## Self-Practice Domain (`BrightPage Stationery`)

- Built a parallel 3-agent Supervisor workforce (`sales`, `marketing`, `operations`) for **BrightPage Stationery** supporting campus delivery FAQs, bulk notebook/pen order approvals, itemized receipts, and promotional posts.
