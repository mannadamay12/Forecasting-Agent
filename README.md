# Forecasting Agent

AI-powered financial decision-making suite with multi-agent investment analysis, credit risk prediction, and EPS forecasting.

## Overview

Forecasting Agent is a Streamlit-based platform that combines autonomous AI agents with machine learning models to deliver actionable financial insights across three modules:

- **MultiAgent Finance Consultant** — Enter a stock ticker to get a comprehensive investment analysis. A team of CrewAI agents (research analyst, financial analyst, investment advisor) collaborates to produce a strategic report with market intelligence, quantitative analysis, and actionable recommendations.

- **Predictive Credit Risk Engine** — Upload a spreadsheet of loan applicants to classify them into risk tiers (P1–P4) using a pre-trained ML model. Supports batch processing with downloadable results.

- **EPS Forecaster** — Predict Earnings Per Share for banks using eight financial indicators. Combines an XGBoost regression model with LLM-generated narrative analysis for a hybrid quantitative-qualitative view.

## Getting Started

### Prerequisites

- Python 3.12+
- API keys for [NVIDIA NIM](https://build.nvidia.com/), [Serper](https://serper.dev/), and [ScrapingAnt](https://scrapingant.com/)

### Installation

```sh
git clone https://github.com/mannadamay12/Forecasting-Agent.git
cd Forecasting-Agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
NVIDIA_API_KEY=<your_key>
SERPER_API_KEY=<your_key>
SCRAPINGANT_API_KEY=<your_key>
```

### Running

```sh
streamlit run FinAgents_Suite.py
```

Or with Docker:

```sh
docker compose up --build
```

## Project Structure

```
Forecasting-Agent/
├── FinAgents_Suite.py              # Main Streamlit entry point
├── agents.py                       # CrewAI agent definitions (research, financial, investment)
├── tasks.py                        # Sequential task pipeline for stock analysis
├── tools/
│   ├── browser_tools.py            # Web scraping via ScrapingAnt
│   ├── calculator_tools.py         # Math evaluation tool
│   └── search_tools.py             # Internet/news search via Serper API
├── pages/
│   ├── 1_MultiAgent_Finance_Consultant.py
│   ├── 2_Predictive_Credit_Risk.py
│   └── 3_EPS_Forecaster.py
├── eps_app/
│   ├── model.py                    # XGBoost EPS prediction
│   └── chat.py                     # NVIDIA LLM integration for narrative analysis
├── models/
│   ├── credit_risk.sav             # Pre-trained credit risk classifier
│   └── eps_xgboost.sav             # Pre-trained EPS regression model
├── docker-compose.yml
├── dockerfile
├── requirements.txt
└── pyproject.toml
```

## Future Directions

- Additional LLM providers (OpenAI, Anthropic) as alternatives to NVIDIA NIM
- Historical EPS trend visualization with interactive charts
- Portfolio-level risk aggregation across multiple loan batches
- Sector-specific credit risk model fine-tuning
- Real-time market data streaming for live agent analysis
- Automated report scheduling and email delivery

## License

[MIT](LICENSE)

## Author

Adamay Mann
