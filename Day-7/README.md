# Day 7 — Local VS Code Setup & Human-in-the-Loop (HITL) Order Approval

**Course:** Drive Ready – AI Agents | One Person Company (OPC) Initiative  
**Student ID:** `24P31A1201`  
**Department:** Department of Technical Training, Aditya University  
**Domains:** Sweet Crumbs Home Bakery (Primary) & BrightPage Stationery (Self-Practice)

---

## Overview

Day 7 transitions the project from Google Colab notebooks to a multi-file local Python project in VS Code (`tools.py`, `graph.py`, `app.py`) and introduces **Human-in-the-Loop (HITL)** approval gates using LangGraph `interrupt()` and `Command(resume=...)`. Instead of saving customer orders automatically, the LangGraph workflow pauses before committing to CSV storage so the business owner can review and approve or decline each order.

---

## Architecture & Workflow

    START --> sales (Structured Order Extraction) --> owner_approval [interrupt()]
                                                            |
                                            +---------------+---------------+
                                            v (yes)                         v (no)
                                       operations                        decline
                                     (save_order CSV)                 (Polite Refusal)
                                            |                               |
                                            +---------------+---------------+
                                                            v
                                                           END

---

## Folder Structure

    Day-7/
    ├── tools.py       # ChatGroq LLM client, menu pricing dictionary, and save_order() CSV writer
    ├── graph.py       # BakeryState, Pydantic Order schema, StateGraph nodes, and InMemorySaver()
    ├── app.py         # Interactive CLI runner with thread_id persistence and Command(resume=...)
    └── README.md      # Day 7 documentation and execution guide

---

## File Breakdown

- **`tools.py`**
  - Loads `GROQ_API_KEY` from the root `.env` file via `python-dotenv`.
  - Initializes `ChatGroq(model="openai/gpt-oss-20b", temperature=0)`.
  - Defines the `MENU` pricing dictionary (`plum cake`: Rs 500, `chocolate cake`: Rs 650, `cupcake`: Rs 80).
  - Implements `save_order(order)` to append confirmed orders into `Day-7/data/orders.csv`.

- **`graph.py`**
  - Defines `BakeryState` (`message`, `order`, `approved`, `reply`) and Pydantic `Order` validation (`name`, `item`, `qty`, `date`, `eggless`).
  - **`sales` node:** Uses `.with_structured_output(Order)` to parse customer messages and compute the order total.
  - **`owner_approval` node:** Calls `interrupt({"question": "Approve this order?", "order": state["order"]})` to pause execution until the owner responds.
  - **`operations` & `decline` nodes:** Saves approved orders to CSV and sends a confirmation message, or returns a polite refusal if declined.
  - Compiles the `StateGraph` with `checkpointer=InMemorySaver()` so state survives across the `interrupt()` pause.

- **`app.py`**
  - Runs an interactive terminal loop generating a unique `uuid4()` `thread_id` per customer message.
  - Detects `"__interrupt__"` in the graph result, prompts the owner (`yes / no`), and resumes execution with `graph.invoke(Command(resume=...), config)`.

---

## Setup & How to Run

1. Activate the root virtual environment and navigate to `Day-7`:

    cd D:\24P31A1201_DriveReady_OPC_2026
    .venv\Scripts\activate
    cd Day-7

2. Run the application:

    python app.py

3. Type `quit` at the `Customer (or 'quit'):` prompt to exit.

---

## Sample Test Cases

| Test Case | Customer Input | Owner Action | Expected Output |
| :--- | :--- | :--- | :--- |
| **1. Approve Order** | `I'm Ravi, 2 eggless plum cakes for 24 Dec` | `yes` | `Confirmed, Ravi! 2 x plum cake for 24 Dec, Rs 1000.` + row saved in `data/orders.csv` |
| **2. Decline Order** | `I'm Priya, 1 chocolate cake for Sunday` | `no` | `Sorry, we can't confirm this order right now. The owner will contact you shortly.` |
| **3. Validation Guard** | `3 donuts for Friday` | *(No interrupt)* | Caught by Pydantic `Literal` menu validation before interrupting the owner |

---

## Self-Practice Domain (`BrightPage Stationery`)

- Applied the same HITL `StateGraph` pattern for bulk stationery orders (`notebook`, `pen set`, `A4 ream`), pausing for store manager approval before logging confirmed orders to `stationery_orders.csv`.
