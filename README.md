# Mortgage AI Decision System

Hybrid mortgage underwriting and risk intelligence platform combining rule-based banking checks, a 4-model Machine Learning suite (Logistic Regression, XGBoost, LightGBM, and Ensemble), 5,000-iteration Monte Carlo stress testing, SHAP explainability, and demographic fairness analytics. Built with **FastAPI**, **React 18 + Vite**, and **SQLite**.

---

## Features

### Underwriting & Risk Intelligence
- **Hybrid Decision Engine (`POST /analyze`)**: Evaluates applications using banking rules (CIBIL/credit score, FOIR/EMI-to-income, LTV, collateral coverage) alongside ML approval probabilities and Monte Carlo default simulation.
- **Multi-Model ML Suite (`ml/`)**: Supports **Logistic Regression**, **XGBoost**, **LightGBM**, and an **Ensemble** across a 16-feature schema, with hot model switching (`/api/models/switch/{model_name}`) and side-by-side multi-model comparison (`/api/analyze/compare`).
- **5,000-Path Monte Carlo Simulation**: Simulates worst-case EMI, safe income thresholds, mean EMI ratios, and scenario breakdowns (`stable`, `stressed`, `crisis`) with interactive 3D, distribution, and density visualizations.
- **SHAP Explainability & What-If Analysis**: Per-applicant feature attributions (`/api/explain`, `/api/explain/compare`) and scenario delta simulation (`/whatif`, `/api/explain/what-if`).
- **Optional Gemini AI Insights**: Generates structured underwriting commentary when `GEMINI_API_KEY` is configured.

### Platform, Security & UI
- **JWT Auth & RBAC**: User registration, login, session validation, password change/reset, role-based routes (`user` and `admin`), and admin user/session management (`/admin/users/*`).
- **Audit Logging & Rate Limiting**: Persistent SQLite audit trail (`/audit`, `/audit/stats`), structured JSON logging (`mortgage_api.log`), and SlowAPI request rate limiting.
- **Responsive Meridian Web App (`frontend/`)**:
  - **Capital Allocation (`/dashboard`)**: KPI cards, pipeline metrics, and admin executive view (`AdminDashboard` / `/admin` `AdminCenter`).
  - **Risk Underwriter (`/predict`)**: Loan analysis form, real-time decision breakdown, and AI/SHAP advice.
  - **Wealth Analytics (`/analytics`)**: Model benchmark comparisons, multi-model consensus evaluator, 3D Monte Carlo explorer, and fairness metrics.
  - **Audit Ledger (`/history`)**: Past decision records with filtering and bulk deletion.
  - **Amortization (`/emi`)** & **Client Verification (`/eligibility`)**: Interactive EMI schedule and eligibility tools.
  - **Profile (`/profile`)**: Account details and password management.
  - Adaptive navigation with a desktop pillar sidebar and a mobile bottom dock.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite 5, React Router v6, Zustand, Framer Motion, Tailwind CSS, Plotly.js (`react-plotly.js`), Lucide React, React Hook Form, Zod, React Toastify |
| **Backend API** | Python 3.10+, FastAPI, Uvicorn, Pydantic v2, SlowAPI, SQLite (`mortgage.db`), `python-jose` / `passlib`, Google Generative AI (optional) |
| **ML & Analytics** | scikit-learn, XGBoost, LightGBM, SHAP, Joblib, NumPy, Pandas |
| **Deployment** | Vercel (`frontend/vercel.json`), Docker (`backend/Dockerfile.backend`, `docker/`) |

---

## Model Benchmarks

Metrics from [`ml/models/comparison_report.json`](ml/models/comparison_report.json) across the 16-feature dataset:

| Model | Accuracy | ROC-AUC | F1 Score | Precision | Recall | Optimal Threshold |
|---|---|---|---|---|---|---|
| **XGBoost** *(Winner)* | 83.60% | **0.9438** | **0.8357** | 75.82% | **93.08%** | 0.50 |
| **LightGBM** | **84.05%** | 0.9405 | 0.8325 | **78.59%** | 88.50% | 0.50 |
| **Ensemble** | 83.55% | 0.9399 | 0.8307 | 77.08% | 90.07% | 0.42 |
| **LogisticRegression** | 79.40% | 0.8697 | 0.7870 | 73.31% | 84.93% | 0.46 |

---

## Project Structure

```text
.
├── backend/
│   ├── api.py                  # Main FastAPI application & core endpoints (port 8001)
│   ├── run_server.py           # Uvicorn launcher for api.py with reload support
│   ├── auth.py                 # JWT authentication, RBAC & user management
│   ├── audit_log.py            # Action & request audit logging
│   ├── model_router.py         # /api/models/* and /api/analyze/compare endpoints
│   ├── shap_router.py          # /api/explain* endpoints
│   ├── shap_explainer.py       # SHAP attribution logic
│   ├── monte_carlo.py          # Monte Carlo risk simulation engine
│   ├── risk_calc.py            # Rule-based credit/FOIR/LTV risk engine
│   ├── emi.py                  # EMI calculation helpers
│   ├── fairness_router.py      # Standalone fairness audit router (optional)
│   ├── document_router.py      # Standalone OCR document upload router (optional)
│   ├── Dockerfile.backend      # Backend container definition
│   ├── start_backend.bat       # Windows backend launcher
│   └── run_forever.bat         # Windows watchdog launcher
├── frontend/
│   ├── src/
│   │   ├── App.jsx             # Router, auth guards & theme provider
│   │   ├── api.js              # API client (reads VITE_API_URL, defaults to :8001)
│   │   ├── store.js            # Zustand app state
│   │   ├── utils/api.js        # Model comparison & prediction helpers
│   │   ├── components/         # ModelComparison, MonteCarlo3D, FairnessMetrics, layout/
│   │   └── pages/              # Dashboard, PredictPage, AnalyticsPage, HistoryPage,
│   │                           # EmiCalculator, EligibilityCheck, ProfilePage, AdminCenter, etc.
│   ├── package.json            # Vite 5 + React 18 dependencies
│   ├── vite.config.js          # Dev server (port 5173) & proxy to localhost:8001
│   └── vercel.json             # SPA rewrite rules for Vercel deployment
├── ml/
│   ├── inference/              # predict.py (single source of truth), ensemble.py
│   ├── training/               # train.py, evaluate.py, retrain.py
│   ├── utils/                  # features.py (16-feature mapping), drift.py
│   ├── models/                 # Trained .joblib models, thresholds.json, comparison_report.json
│   └── data/                   # Training/validation/test CSVs & preprocessing report
├── data/                       # Data pipeline scripts & raw/processed datasets
├── risk/                       # Core risk, decision, fairness & Monte Carlo modules
├── scripts/                    # Training, pipeline, DB migration & admin utility scripts
├── tests/                      # Unit & Locust load tests
├── monitoring/                 # Prometheus & Grafana configurations
├── reports/                    # Saved evaluation metrics & plots
├── docs/                       # Architecture & API documentation
├── start_all.bat               # Windows one-click launcher (backend + frontend)
└── requirements.txt            # Python dependencies
```

---

## Setup & Installation

### Prerequisites
- **Python 3.10+**
- **Node.js 18+** and **npm**

### 1. Backend Setup
```bash
# Install Python dependencies
pip install -r requirements.txt
```

*(Optional)* Configure environment variables in `.env` (see `.env.example`), for example:
- `GEMINI_API_KEY` — Enables Google Gemini underwriting commentary.
- `SECRET_KEY` — JWT signing secret for authentication.

### 2. Frontend Setup
```bash
cd frontend
npm install
```

*(Optional)* Create `frontend/.env` to override the backend URL (defaults to `http://localhost:8001`):
```env
VITE_API_URL=http://localhost:8001
```

---

## Running the Application

### Option A: Windows Quick Start
Double-click or run from the repository root:
```bat
start_all.bat
```
This opens two terminal windows for the FastAPI backend (`:8001`) and Vite frontend (`:5173`).

### Option B: Manual Start

**1. Start the Backend (Port 8001):**
```bash
cd backend
python run_server.py
```
- API Base URL: `http://localhost:8001`
- Interactive Swagger Docs: `http://localhost:8001/docs`
- Health Check: `http://localhost:8001/health`

**2. Start the Frontend (Port 5173):**
```bash
cd frontend
npm run dev
```
- Frontend URL: `http://localhost:5173`
- Vite dev server proxies `/api`, `/health`, `/analyze`, and `/compare` to `http://localhost:8001`.

**Production Frontend Build:**
```bash
cd frontend
npm run build
```
Outputs bundled assets to `frontend/build/` (configured for Vercel via `frontend/vercel.json`).

---

## API Endpoints

### Core Underwriting & Analytics
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service health, active model, loaded `.joblib` count, DB status & uptime |
| `POST` | `/analyze` | Full loan underwriting (rules + ML + 5,000-path Monte Carlo + SHAP/Gemini) |
| `POST` | `/whatif` | Compare original vs. modified loan parameters with deltas |
| `GET` | `/compare` | Compare `low` (0.5x), `medium` (1.0x), and `high` (1.5x) loan amounts |
| `GET` | `/history` | Fetch recent persisted underwriting decisions |
| `DELETE` | `/api/data/delete/{decision_id}` | Delete a single decision record |
| `DELETE` | `/history/clear` | Clear decision history |
| `DELETE` | `/history/bulk-delete` | Bulk delete selected decision records |
| `GET` | `/api/dashboard/stats` | Aggregated portfolio statistics for the dashboard |
| `GET` | `/api/analytics/fairness` | Demographic fairness metrics across `age_band` and `region` |

### Models & Explainability (`/api`)
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/models` | List available ML models and active model status |
| `GET` | `/api/models/comparison` | Load model benchmark metrics and winner from `comparison_report.json` |
| `POST` | `/api/models/switch/{model_name}` | Switch active model (`logisticregression`, `xgboost`, `lightgbm`, `ensemble`) |
| `GET` | `/api/models/feature-importance/{model_name}` | Retrieve feature importance scores for a model |
| `POST` | `/api/analyze/compare` | Score a 15/16-feature applicant payload across all available ML models |
| `POST` | `/api/explain` | Generate SHAP feature attributions for one applicant |
| `POST` | `/api/explain/compare` | Compare top SHAP factors across Logistic Regression, XGBoost, and LightGBM |
| `POST` | `/api/explain/what-if` | Compare SHAP explanations before and after parameter changes |

### Authentication, Admin & Audit
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/login` | Authenticate user and issue JWT bearer token |
| `POST` | `/auth/register` | Register a new user account |
| `POST` | `/auth/logout` | Revoke current token |
| `GET` | `/auth/me` | Fetch authenticated user profile |
| `POST` | `/auth/change-password` | Change current user's password |
| `POST` | `/auth/reset-password` | Reset user password |
| `GET` / `POST` | `/auth/users` | List or create users (admin) |
| `GET` | `/audit` & `/audit/stats` | Query audit logs and action statistics |
| `POST` / `GET` / `DELETE` | `/admin/users/{target_user_id}/*` | Toggle status, terminate sessions, stats, or delete user |
| `POST` / `GET` | `/errors` | Log or retrieve client error reports |

### Example `/analyze` Request
```bash
curl -X POST http://localhost:8001/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "income": 50000,
    "loan_amount": 200000,
    "interest_rate": 8.5,
    "loan_term": 5,
    "credit_score": 650,
    "existing_loans": 1,
    "collateral_value": 300000
  }'
```

### Example `/analyze` Response
```json
{
  "timestamp": "2026-12-02T02:00:00.000000",
  "decision": "APPROVE",
  "emi": 4103.31,
  "risk_level": "LOW",
  "default_probability": 0.08,
  "approval_probability": 0.9,
  "model_used": "xgboost",
  "advice": "",
  "top_factors": ["Credit Score", "LTV Ratio", "Debt-to-Income Ratio"],
  "plain_english": ["High-level assessment based on standard risk parameters."],
  "ai_advice": false,
  "visual_score": 8.0,
  "feature_values": {
    "debt_to_income_ratio": 0.1333,
    "emi_to_income_ratio": 8.21,
    "ltv_ratio": 66.67,
    "affordability_score": 0.9179
  },
  "monte_carlo": {
    "worst_case_emi": 4320.15,
    "safe_income_threshold": 42500.0,
    "scenario_breakdown": {
      "stable": 3700,
      "stressed": 900,
      "crisis": 400
    },
    "mean_emi_ratio": 8.45
  }
}
```

---

## ML Training & Testing

### Train / Evaluate Models
```bash
python -m ml.training.train
python -m ml.training.evaluate
```

### Run Tests
```bash
pytest tests/
```
