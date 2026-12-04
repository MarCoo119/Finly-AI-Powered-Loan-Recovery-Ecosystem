# Finly-credit-assistant
# Finly – AI-Powered Loan Recovery Ecosystem

An end-to-end, closed-loop loan recovery ecosystem designed to shift Non-Banking Financial Company (NBFC) debt collection from a reactive, one-size-fits-all process into a proactive, customer-centric operation.

 
> **Project Report:** See the full project report for a detailed breakdown of the exploratory data analysis, predictive modeling, and financial projections.

---

## Core Pillars of the Solution

### 1. High-Accuracy Default Prediction
* **Optimized Random Forest Pipeline:** Strips out **37% of structural data noise** to isolate high-risk accounts for real-time inference without computational bloat.
* **Performance:** Predicts payment defaults with **94.0% accuracy** (`risk_model.pkl`).

### 2. Behavioral Feature Engineering & Customer Segmentation
* **`Customer_Friction_Index`:** Goes beyond binary default flags by engineering a behavioral friction metric that captures *why* a borrower is at risk of default and resolves the **"Positive Sentiment Paradox."**
* **Borrower Personas:** Segments accounts into actionable behavioral personas (such as *"Tough Youth"* and *"Cooperative Adult"*) to guide outreach strategy.

### 3. Intelligent Automation (`Gemini 2.5 Flash`)
Predictive risk scores and borrower personas feed directly into **Finly**, a state-aware generative AI assistant powered by **Gemini 2.5 Flash** inside Streamlit (`app.py`):
* **Persona-Adaptive Negotiation:** Dynamically adjusts conversational tone and negotiation framing to match the borrower's specific persona.
* **Real-Time Restructuring:** Calculates customized split-payment options and calendar dates on the fly.
* **Banking & Conversational Guardrails:** Enforces strict compliance boundaries, including an **Anti-Loop Guard** and **User Initiative Override** to seamlessly pivot strategies when borrower intent changes.

---

## Projected Business Impact

The integrated recovery workflow is projected to deliver:
* **~250% ROI** with an estimated **~6-month payback window**
* **~₹50 Crore** in projected annual benefit
* **~30% lift** in debt recovery rates through targeted, persona-driven outreach
* **Lower operational overhead** by automating routine collection agent workflows
* **Higher customer retention** by replacing repetitive collection pressure with empathetic, structured support

---
├── requirements.txt               # Python dependencies
└── README.md
