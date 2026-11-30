<div align="center">

# 🧠 AI Model Decision Explainer

**An Explainable AI (XAI) Web Application that makes Machine Learning model predictions transparent, interpretable, and actionable.**

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react)](https://reactjs.org/)
[![Gemini](https://img.shields.io/badge/AI-Gemini%20API-4285F4?style=for-the-badge&logo=google)](https://ai.google.dev/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python)](https://python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

[Explore the Docs](#-api-endpoints) · [Report Bug](../../issues) · [Request Feature](../../issues)

</div>

---

## 📖 Table of Contents

1. [About The Project](#-about-the-project)
2. [The 4 Pillars of XAI](#-the-4-pillars-of-xai)
3. [Tech Stack](#-tech-stack)
4. [Project Architecture](#-project-architecture)
5. [Database Schema](#-database-schema)
6. [Folder Structure](#-folder-structure)
7. [Getting Started](#-getting-started)
   - [Prerequisites](#prerequisites)
   - [Backend Setup](#backend-setup)
   - [Frontend Setup](#frontend-setup)
   - [Environment Variables](#environment-variables)
8. [API Endpoints](#-api-endpoints)
9. [Screenshots](#-screenshots)
10. [Future Scope](#-future-scope)
11. [Contributing](#-contributing)
12. [License](#-license)
13. [Contact](#-contact)

---

## 🎯 About The Project

In the modern era of Artificial Intelligence, Machine Learning models are often considered **"Black Boxes"**. They give us a prediction, but they don't tell us *why* they made that prediction. 

**AI Model Decision Explainer** solves this problem. It is an Explainable AI (XAI) tool that takes a model's prediction and generates human-readable explanations using 4 different techniques. 

Whether you are a Data Scientist trying to debug a model, or a business user trying to understand a loan rejection, this tool provides transparency.

### ✨ Key Features
- 🔄 **Counterfactual Explanations:** "What-if" scenarios.
- 📊 **Feature Attribution:** SHAP-style contribution of each feature.
- 🔗 **Causal Analysis:** Understand the cause-and-effect relationships.
- 🎲 **Alternative Outcomes:** Explore other possible predictions.
- 📝 **History Logging:** Automatically saves all explanations in SQLite DB.
- 🎨 **Modern UI:** Built with React, Tailwind CSS, and Recharts.

---

## 🏛️ The 4 Pillars of XAI

This project focuses on explaining predictions through four distinct lenses:

| Pillar | Question it Answers | Example |
| :--- | :--- | :--- |
| **1. Counterfactuals** | *What if feature X changed?* | "If income was ₹80k instead of ₹50k, loan would be approved." |
| **2. Feature Attribution** | *Which feature mattered most?* | "Age contributed 30%, Income contributed 60% to the prediction." |
| **3. Causal Analysis** | *What is the cause?* | "Increasing income causes loan approval. Correlation != Causation." |
| **4. Alternative Outcomes**| *What else could happen?* | "Under different market conditions, the probability shifts." |

---

## 🛠️ Tech Stack

### Backend
*   **Language:** Python 3.10+
*   **Framework:** FastAPI
*   **Database ORM:** SQLAlchemy
*   **Database:** SQLite (for practice/development)
*   **AI Engine:** Google Gemini API (`gemini-1.5-flash`)
*   **Validation:** Pydantic

### Frontend
*   **Framework:** React (Vite)
*   **Styling:** Tailwind CSS + DaisyUI
*   **Charts:** Recharts
*   **Icons:** Lucide React
*   **Animations:** Framer Motion
*   **HTTP Client:** Axios

---

## 🏗️ Project Architecture

```text
┌─────────────────┐       HTTP/REST       ┌──────────────────┐
│                 │ ────────────────────> │                  │
│  React Frontend │                       │ FastAPI Backend  │
│  (Vite + Axios) │ <──────────────────── │ (Python)         │
│                 │       JSON Data       │                  │
└─────────────────┘                       └────────┬─────────┘
                                                   │
                                         ┌─────────┴─────────┐
                                         │                   │
                                  ┌──────▼──────┐     ┌──────▼──────┐
                                  │ Gemini API  │     │ SQLite DB   │
                                  │ (LLM Explain│     │ (History)   │
                                  └─────────────┘     
                                  
                                  └─────────────┘

                                  xai-decision-explainer/
│
├── README.md
├── .gitignore
│
├── backend/
│   ├── .env
│   ├── requirements.txt
│   ├── config.py
│   ├── database.py
│   ├── models.py
│   ├── main.py
│   ├── app.db (auto-generated)
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes/
│   │       ├── prediction_routes.py
│   │       ├── explanation_routes.py
│   │       └── history_routes.py
│   │
│   ├── services/
│   │   ├── gemini_service.py
│   │   ├── prompt_templates.py
│   │   └── model_logic.py
│   │
│   └── schemas/
│       └── prediction_schema.py
│
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── tailwind.config.js
    ├── index.html
    │
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── index.css
        ├── api/
        │   └── axiosClient.js
        ├── components/
        │   ├── Navbar.jsx
        │   ├── PredictionForm.jsx
        │   ├── CounterfactualCard.jsx
        │   ├── AttributionChart.jsx
        │   ├── CausalGraph.jsx
        │   └── AlternativeTable.jsx
        └── pages/
            ├── Home.jsx
            ├── Dashboard.jsx
            └── History.jsx


            # Clone the repository
git clone https://github.com/vishakha2121/xai-decision-explainer.git
cd xai-decision-explainer/backend

# Create a virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the FastAPI server
uvicorn main:app --reload


cd xai-decision-explainer/frontend

# Install dependencies
npm install

# Start the Vite development server
npm run dev