# 💹 FinSight AI
### *Mutual Fund Intelligence That Doesn't Guess.*

[![Live App](https://img.shields.io/badge/Live%20App-Open%20Now-brightgreen?style=for-the-badge)](https://mutual-fund-advisor-6rjbwjswc8hvqxcqkwmoyw.streamlit.app/)
[![Streamlit](https://img.shields.io/badge/Built%20With-Streamlit-FF4B4B?style=for-the-badge)](https://streamlit.io)
[![Groq](https://img.shields.io/badge/AI-Groq%20LLaMA3-F54F29?style=for-the-badge)](https://groq.com)

---

> *Most financial tools show hardcoded "top funds" or let AI guess.*
> *FinSight AI does neither — every recommendation is backed by real math,*
> *every explanation is grounded in real data.*

---

## ✨ What is FinSight AI?

A **data-driven mutual fund advisor** built for Indian investors. It fetches real NAV data from AMFI, calculates financial metrics entirely through code, and uses AI **only to explain** — never to decide.

**The LLM is a translator, not a decision maker.**

---

## 🧠 How It Works

```
Fetch 3 years of NAV data from AMFI (1400+ funds)
        ↓
Calculate CAGR, Volatility & Sharpe Ratio — pure math, no AI
        ↓
Rank & pick Top 3 funds by Sharpe Ratio
        ↓
LLM explains the results in plain English
        ↓
Age-aware explanations personalised to the investor
```

---

## 📊 The Metrics

| Metric | What it means |
|--------|--------------|
| **CAGR** | How much the fund grew per year over 3 years |
| **Volatility** | How much the fund's value fluctuated |
| **Sharpe Ratio** | Return per unit of risk — the ranking metric |

> The fund with the highest Sharpe Ratio wins — not the one with the highest returns.

---

## 🚀 Features

- 📡 **Live AMFI Data** — 1,400+ active schemes, no hardcoded lists
- 📐 **Pure Math Scoring** — CAGR, Volatility, Sharpe Ratio calculated in code
- 🤖 **RAG-powered Q&A** — Answers strictly from SEBI official documents
- 🎯 **Risk-based Filtering** — Low / Medium / High risk fund categories
- 👤 **Age-aware Explanations** — Personalised context for every investor
- 🚫 **Zero Hallucination** — AI cannot change recommendations or invent data

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| UI | Python, Streamlit |
| Data & Math | Pandas, NumPy |
| AI | Groq (LLaMA 3.3 70B) |
| RAG Pipeline | LangChain, FAISS |
| Embeddings | HuggingFace |
| Data Source | AMFI, SEBI Official FAQ |

---

## ⚡ Run It Yourself

```bash
git clone https://github.com/anjaniballaa/finsight-ai.git
cd finsight-ai
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file with your free Groq API key from [console.groq.com](https://console.groq.com):
```
GROQ_API_KEY=your-key-here
```

Then launch:
```bash
python build_universe.py
streamlit run app.py
```

---

## ⚠️ Disclaimer

FinSight AI is an educational project. All metrics are calculated from historical NAV data. Past performance does not guarantee future returns. This is not a SEBI registered investment advisory. Please consult a qualified financial advisor before investing.

---

<div align="center">

*Built to prove that AI is most powerful when it knows its place.*

</div>