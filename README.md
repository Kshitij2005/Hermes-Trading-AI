# Hermes — Multi-Agent Quantitative Trading & Evaluation Platform

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C?style=for-the-badge)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)

**Hermes** is an adaptive multi-agent quantitative signal generation, backtesting, and LLM-as-a-Judge evaluation platform. Built with **LangGraph**, **LangChain**, **FastAPI**, **ChromaDB**, **VectorBT**, and a **React** analytics dashboard, it orchestrates specialized financial agents to analyze equities (`AAPL`, `MSFT`, `GOOGL`, `META`, `NVDA`) and benchmark decision quality against ground-truth market data.

---

## Multi-Agent Architecture

* **Fundamental Analyst (`fundamental_analyst.py`):** Evaluates valuation ratios, balance-sheet health, and company fundamentals via `yfinance`.
* **Technical Analyst (`technical_analyst.py`):** Computes momentum, trend, and volatility indicators using `pandas-ta` and historical OHLCV data.
* **News & Sentiment Analyst (`news_analysis.py`):** Retrieves and embeds financial news headlines in **ChromaDB** for semantic context and sentiment scoring.
* **Simulated Trading Analyst (`sim_trading_analyst.py`):** Synthesizes technical, fundamental, and sentiment signals into actionable trade proposals.
* **Risk Analyst (`risk_analyst.py`):** Evaluates position sizing, downside exposure, and volatility constraints before execution.
* **Portfolio Manager (`manager.py`):** Aggregates agent outputs through a stateful **LangGraph** workflow to issue final `BUY` / `SELL` / `HOLD` decisions.
* **LLM Judge & Novelty Evaluator (`judge_agent.py`):** Audits agent reasoning against ground-truth market outcomes and computes weighted novelty and accuracy metrics.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Agent Orchestration & LLMs** | LangGraph, LangChain, Google Gemini (`langchain-google-genai`), ChromaDB |
| **Quant & Data Engineering** | Python, Pandas, NumPy, `pandas-ta`, VectorBT, `yfinance`, Finnhub, NewsAPI |
| **Backend API** | FastAPI, Uvicorn, Python-dotenv |
| **Frontend Dashboard** | React 19, Recharts, Axios |

---

## Project Structure

```text
├── hermes/
│   ├── agents/          # LangGraph pipeline & specialized analyst/judge agents
│   ├── api/             # FastAPI REST endpoints (main.py)
│   ├── data/            # Ingestion scripts, tickers, and stored market/signal CSVs
│   ├── evaluation/      # Backtest, forward-test, and novelty evaluation scripts
│   ├── memory/          # ChromaDB vector store & persistent market/strategy memory
│   ├── simulation/      # VectorBT backtesting engine
│   ├── requirements.txt
│   └── .env.example
└── frontend/            # React + Recharts interactive analytics dashboard

```

---

## Local Setup & Execution

```bash
# 1. Clone the repository
git clone https://github.com/Kshitij2005/Hermes-Trading-AI.git
cd Hermes-Trading-AI

# 2. Setup & start the FastAPI backend
python3 -m venv venv
source venv/bin/activate
pip install -r hermes/requirements.txt

cp hermes/.env.example hermes/.env   # Add your GEMINI_API_KEY
cd hermes && uvicorn api.main:app --reload --port 8000

# 3. Start the React frontend (in a new terminal)
cd frontend
npm install
npm start
```
