# Smart Inventory Advisor 📦🤖
![Status](https://img.shields.io/badge/Status-Work_In_Progress-orange?style=for-the-badge&logo=git)

A data-driven tool designed to manage warehouse stocks using predictive analytics and an AI Agent to interact with SQL data in natural language.

### 🛠 Project Progress
- [x] Repository Setup & Architecture
- [>] **SQL Database Engine** (In progress...)
- [ ] Predictive Model (Scikit-Learn)
- [ ] Llama 3 Local Agent Integration
- [ ] Dashboard UI

## 📌 Overview
This is project show my skills for an internship this Summer.
The goal is to avoid spreedsheets with an AI Agent that can answser business questions about inventory for a non technical user by querying a dataBase.

## Tech Stack
- **Language:** Python 
- **Data & ML:** Pandas, NumPy, Scikit-Learn
- **Database:** SQLite
- **Visualization:** Plotly (Interactive dashboards), Seaborn
- **AI Layer:** LangChain / Local LLM(llama:8gb model) 

## Architecture
The project follows a modular structure to ensure clean code and scalability:

- `src/database.py`: Handles SQL connections and queries.
- `src/predictor.py`: Machine Learning logic for stock-out forecasting.
- `src/agent.py`: AI Agent implementation that converts natural language to SQL/Insights.
- `main.py`: Entry point of the application.

## Key Features
1. **Predictive Analysis:** Forecasts when a product will run out of stock based on historical sales trends.
2. **Interactive Agent:** You can ask the tool: *"Which products should I restock first?"* or *"Give me a summary of last month's performance."*
3. **Data Visualization:** Interactive Plotly dashboards to track stock levels in real-time.
