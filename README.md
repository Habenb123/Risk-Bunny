# 🐰 Risk-Bunny
### UPI Transaction Analytics, Fraud Monitoring & Merchant Chargeback Intelligence

Risk-Bunny is an interactive transaction analytics platform designed to explore UPI transaction data, monitor suspicious transaction patterns, identify potential fraud rings, and analyze merchant chargeback trends.

Built using Python, Streamlit, DuckDB, and Plotly, the platform combines analytical dashboards with an AI-powered copilot that allows users to explore transaction data using natural language.

## 🚀 Key Features

- **Transaction Analytics:** Explore UPI transaction records and analyze transaction patterns.
- **Fraud Monitoring:** Investigate suspicious transaction activity and potential fraud patterns.
- **Fraud Ring Analysis:** Explore relationships and patterns involving customers, merchants, and transactions.
- **Merchant Chargeback Analytics:** Analyze chargeback trends and merchant-level transaction performance.
- **Interactive Dashboards:** Visualize transaction insights through interactive charts and dashboards.
- **AI-Powered Copilot:** Ask questions about transaction data using natural language.
- **SQL Query Generation:** Convert natural-language questions into DuckDB SQL queries.
- **Offline Fallback:** Includes a rule-based fallback mechanism when the Gemini AI service is unavailable.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| Streamlit | Interactive web application |
| DuckDB | In-memory analytical database |
| Pandas | Data manipulation and analysis |
| Plotly | Interactive visualizations |
| PyArrow | Data processing |
| Gemini API | AI-powered analytical copilot |
| python-dotenv | Environment configuration |

## 📊 Data Architecture

The project uses a star-schema-style data structure to organize transaction and related information.

**Dimension Tables**
- `dim_customers.csv` – Customer information.
- `dim_merchants.csv` – Merchant information.

**Fact Tables**
- `fact_transactions.csv` – UPI transaction records.
- `fact_chargebacks.csv` – Merchant chargeback records.

The processed datasets are loaded into DuckDB to support analytical queries and dashboard operations.

## 🧠 AI Copilot

Risk-Bunny includes an AI-powered analytical assistant that helps users interact with transaction data without manually writing SQL queries.

**Workflow:**

1. User submits a natural-language question.
2. The AI component interprets the question.
3. A corresponding DuckDB SQL query is generated.
4. The query is executed against the analytical database.
5. Results are returned for exploration.

When Gemini is unavailable, the system uses a rule-based fallback mechanism.

## 📁 Project Structure

```text
Risk-Bunny/
│
├── DATA/
│   ├── raw/
│   └── processed/
│       ├── dim_customers.csv
│       ├── dim_merchants.csv
│       ├── fact_transactions.csv
│       └── fact_chargebacks.csv
│
├── agent/
│   └── ...
│
├── dashboard/
│   └── app.py
│
├── eda/
│   └── ...
│
├── .env.example
├── requirements.txt
├── run_dashboard.bat
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Risk-Bunny.git

cd Risk-Bunny
```

### 2. Create a virtual environment (Optional)

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root and add your Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
```

AI-powered functionality requires a valid API key. The rule-based fallback can be used when the AI service is unavailable.

### 5. Run the application

```bash
python -m streamlit run dashboard/app.py
```

The application will open in your browser.

## 🎯 Project Objectives

- Improve visibility into UPI transaction patterns.
- Support the investigation of potentially suspicious transaction activity.
- Understand customer and merchant transaction relationships.
- Analyze merchant chargeback behaviour.
- Make transaction analytics more accessible through natural-language interaction.

## 🔮 Future Improvements

- Advanced graph-based fraud-ring detection.
- Machine learning-based fraud prediction.
- Real-time transaction monitoring.
- Advanced anomaly detection.
- Improved AI-generated analytical insights.
- Automated fraud investigation reports.

## 👨‍💻 Project Information

**Project:** Risk-Bunny  
**Domain:** Data Science, Financial Analytics & AI  
**Primary Technologies:** Python, DuckDB, Streamlit, Plotly

---

*Risk-Bunny — Making transaction intelligence easier to explore.*
