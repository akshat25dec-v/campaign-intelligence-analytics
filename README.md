# Campaign Intelligence & Customer Analytics

End-to-end marketing intelligence pipeline combining **PostgreSQL 16**, **SQL**, **Power BI**, and **local Agentic AI (n8n + Ollama)** to analyze customer purchasing behavior, segment revenue drivers, and synthesize automated executive campaign recommendations.

## Dashboard Preview
![Campaign Intelligence Dashboard](assets/dashboard_preview.png)

## Architecture
![Pipeline Architecture](assets/architecture_diagram.png)

1. **Data Layer (`PostgreSQL 16` + `SQL`):** Ingests and structures `customer_shopping_behavior.csv` into normalized analytical views for revenue, order volume, average order value (AOV), review ratings, subscription status, age bands, and seasonal category performance.
2. **BI & Visualization (`Power BI`):** Interactive executive dashboard (`output/Campaign_Intelligence_v2.pbix`) with dynamic cross-filtering across **Gender**, **Category**, and **Season**.
3. **Local AI Synthesis (`n8n` + `Ollama`):** Air-gapped local LLM workflow generating `output/Executive_Deck.md`, `output/Actionable_Tasks.csv`, and `output/Next_Cycle_Campaign.csv` without external API data exposure.

## Repository Structure
02_Marketing_Analytics/
├── assets/
│   ├── architecture_diagram.png
│   └── dashboard_preview.png
├── data/
│   └── customer_shopping_behavior.csv
├── output/
│   ├── Actionable_Tasks.csv
│   ├── Campaign_Intelligence_v2.pbix
│   ├── Campaign_Intelligence_v2.pdf
│   ├── Executive_Deck.md
│   └── Next_Cycle_Campaign.csv
├── sql/
└── README.md
