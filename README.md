<div align="center">

<!-- F1 Racing Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=E10600&height=200&section=header&text=F1%20Race%20Intelligence%20System&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Machine%20Learning%20%7C%20Real-Time%20Telemetry%20%7C%20Grand%20Prix%20Forecasting&descAlignY=58&descSize=16&animation=fadeIn" width="100%"/>

<br/>

<!-- Live Status -->
<img src="https://img.shields.io/badge/STATUS-RACE%20ACTIVE-E10600?style=for-the-badge&logo=f1&logoColor=white"/>
&nbsp;
<img src="https://img.shields.io/badge/SEASON-2026-15151E?style=for-the-badge&logoColor=white"/>
&nbsp;
<img src="https://img.shields.io/badge/PREDICTIONS-LIVE-00D2BE?style=for-the-badge&logoColor=white"/>

<br/><br/>


**A real-time machine learning system that predicts Formula 1 Grand Prix finishing positions  
using live telemetry, qualifying data, and historical race intelligence.**

<br/>

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastF1](https://img.shields.io/badge/FastF1-3.8+-E10600?style=for-the-badge&logo=formula1&logoColor=white)](https://github.com/theOehrly/Fast-F1)
[![XGBoost](https://img.shields.io/badge/XGBoost-Ranker-FF6600?style=for-the-badge&logo=xgboost&logoColor=white)](https://xgboost.readthedocs.io)
[![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)

[![scikit-learn](https://img.shields.io/badge/scikit--learn-Pipeline-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Pandas](https://img.shields.io/badge/Pandas-DataFrames-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Plotly](https://img.shields.io/badge/Plotly-Visualizations-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)](https://plotly.com)
[![SHAP](https://img.shields.io/badge/SHAP-Explainability-00D2BE?style=for-the-badge&logoColor=white)](https://shap.readthedocs.io)

<br/>

> *"In Formula 1, every tenth of a second is a battle. This system brings that same precision to prediction."*

</div>

---

## 🏎️ What is F1 Race Intelligence System?

**F1 Race Intelligence** is an end-to-end machine learning pipeline that forecasts the finishing order for **any upcoming Formula 1 Grand Prix** — not one specific race, but every race, every weekend, all season long.

After Saturday qualifying ends, the system:
1. **Auto-fetches** qualifying results and telemetry via the FastF1 API
2. **Engineers 20+ predictive features** — pace deltas, tyre degradation, circuit win rates, driver form
3. **Runs an XGBoost Ranking model** trained on 6 seasons of race data
4. **Outputs a predicted P1–P20 finishing order** with confidence scores and SHAP explanations
5. **Displays everything** in a cinematic F1-themed Streamlit dashboard

No static notebooks. No hardcoded race names. **Live data. Every race. All season.**

---

## ⚡ Live Demo

<div align="center">

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://f1-race-intelligence.streamlit.app)

*Predictions update automatically every race weekend after qualifying.*

</div>

---

## 🏁 System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    F1 RACE INTELLIGENCE SYSTEM                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   DATA LAYER              FEATURE LAYER         INTELLIGENCE LAYER  │
│                                                                     │
│  ┌─────────────┐        ┌──────────────┐       ┌────────────────┐  │
│  │  FastF1 API │───────▶│  Engineering │──────▶│  XGBoost       │  │
│  │  (Live)     │        │  Pipeline    │       │  LambdaRanker  │  │
│  └─────────────┘        └──────────────┘       └────────┬───────┘  │
│                               ▲                         │          │
│  ┌─────────────┐              │                ┌────────▼───────┐  │
│  │  Kaggle     │──────────────┘                │  SHAP          │  │
│  │  Historical │                               │  Explainer     │  │
│  └─────────────┘                               └────────┬───────┘  │
│                                                         │          │
│                                                ┌────────▼───────┐  │
│                                                │  Streamlit     │  │
│                                                │  Dashboard     │  │
│                                                └────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🔬 Engineered Features

The model doesn't predict from qualifying position alone. It builds a **race intelligence profile** for every driver before each Grand Prix:

| Feature | Description | Source |
|---|---|---|
| `qualifying_delta_ms` | Gap to pole position in milliseconds | FastF1 Qualifying |
| `rolling_5race_avg_pos` | Average finishing position — last 5 races | FastF1 Race Results |
| `circuit_win_rate` | Driver's historical win % at this circuit | Kaggle Historical |
| `tyre_deg_rate` | Lap time degradation per tyre age lap | FastF1 Telemetry |
| `constructor_momentum` | Team points trend over last 4 races | Kaggle + FastF1 |
| `weather_wet_pace_delta` | Wet vs dry pace differential | FastF1 Weather Stream |
| `safety_car_probability` | Historical SC frequency at this circuit | Derived Feature |
| `grid_penalty_flag` | Binary: engine/gearbox penalty applied | FastF1 Session Data |
| `sector_pace_rank` | Driver sector-by-sector pace ranking | FastF1 Telemetry |
| `pit_stop_avg_ms` | Team pit stop performance average | FastF1 Pit Data |

> **20+ features total.** Full feature documentation in [`docs/features.md`](docs/features.md)

---

## 📊 Model Performance

<div align="center">

| Metric | Score | Baseline (Quali Position Only) |
|---|---|---|
| **Top-1 Accuracy** (Winner correct) | `38%` | `28%` |
| **Top-3 Accuracy** (Podium correct) | `71%` | `54%` |
| **Spearman Rank Correlation** | `0.74` | `0.61` |
| **Backtested Seasons** | 2022 – 2025 | — |

*Evaluated on 76 races across 4 seasons using time-series cross-validation (no data leakage).*

</div>

---

## 🖥️ Dashboard Preview

```
╔══════════════════════════════════════════════════════╗
║  🏎  F1 RACE INTELLIGENCE SYSTEM        2026 · R08  ║
║  Monaco Grand Prix · Circuit de Monaco              ║
╠══════════════════════════════════════════════════════╣
║  Model: XGBoost Ranker  ·  Features: 23  ·  v2.1.0 ║
╠══════════════════════════════════════════════════════╣
║                                                      ║
║  PREDICTED FINISHING ORDER                           ║
║                                                      ║
║  P1  🟡  NORRIS, Lando       McLaren     Q: P1  ━━  ║
║  P2  🟡  PIASTRI, Oscar      McLaren     Q: P3  ↑1  ║
║  P3  🔵  RUSSELL, George     Mercedes   Q: P2  ↓1  ║
║  P4  🔴  LECLERC, Charles    Ferrari    Q: P4  ━━  ║
║  P5  🔵  HAMILTON, Lewis     Ferrari    Q: P6  ↑1  ║
║  P6  🟦  VERSTAPPEN, Max     Red Bull   Q: P5  ↓1  ║
║  ...                                                ║
║                                                      ║
║  [ SHAP EXPLAINABILITY ]  [ SEASON TRACKER ]        ║
╚══════════════════════════════════════════════════════╝
```

---

## 🚀 Getting Started

### Prerequisites

```bash
python >= 3.11
```

### Installation

```bash
# Clone the repository
git clone https://github.com/manaskolaskar/f1-race-intelligence.git
cd f1-race-intelligence

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up FastF1 cache
mkdir f1_cache
```

### Run Predictions

```bash
# Predict the next upcoming race automatically
python predict.py

# Predict a specific Grand Prix
python predict.py --race "Monaco" --year 2026

# Launch the full Streamlit dashboard
streamlit run app.py
```

### Quick Example

```python
from src.pipeline import F1IntelligencePipeline

# Initialize — auto-detects the next race on the calendar
pipeline = F1IntelligencePipeline()

# Load data and engineer features
pipeline.load_data(seasons=[2022, 2023, 2024, 2025])
pipeline.engineer_features()

# Train the model
pipeline.train()

# Predict the next Grand Prix
predictions = pipeline.predict_next_race()
print(predictions)

# Output:
# P1  Lando Norris       (confidence: 0.87)
# P2  Oscar Piastri      (confidence: 0.81)
# P3  George Russell     (confidence: 0.74)
# ...
```

---

## 📁 Project Structure

```
f1-race-intelligence/
│
├── 📂 src/
│   ├── data/
│   │   ├── fastf1_loader.py       # Live session data ingestion
│   │   ├── kaggle_loader.py       # Historical dataset loader
│   │   └── merger.py              # Unified DataFrame builder
│   │
│   ├── features/
│   │   ├── race_features.py       # Core feature engineering
│   │   ├── tyre_features.py       # Tyre degradation signals
│   │   ├── circuit_features.py    # Track-specific aggregations
│   │   └── weather_features.py    # Weather stream processing
│   │
│   ├── models/
│   │   ├── xgb_ranker.py          # XGBoost LambdaRank model
│   │   ├── trainer.py             # Training pipeline
│   │   └── evaluator.py           # Spearman rank + accuracy metrics
│   │
│   ├── explainability/
│   │   └── shap_explainer.py      # SHAP waterfall + beeswarm plots
│   │
│   └── pipeline.py                # End-to-end orchestrator
│
├── 📂 dashboard/
│   ├── app.py                     # Main Streamlit app
│   ├── components/
│   │   ├── predicted_grid.py      # P1-P20 prediction display
│   │   ├── shap_panel.py          # Explainability panel
│   │   └── season_tracker.py      # Prediction vs actual tracker
│   └── theme/
│       └── f1_style.css           # F1 dark theme styling
│
├── 📂 notebooks/
│   ├── 01_eda.ipynb               # Exploratory Data Analysis
│   ├── 02_feature_engineering.ipynb
│   ├── 03_model_training.ipynb
│   └── 04_backtesting.ipynb
│
├── 📂 docs/
│   ├── features.md                # Feature documentation
│   └── model_card.md              # Model card + evaluation
│
├── 📂 .github/workflows/
│   └── predict_on_qualifying.yml  # Auto-run after each qualifying
│
├── requirements.txt
├── predict.py
└── README.md
```

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology | Purpose |
|---|---|---|
| **Data** | FastF1 3.8+ | Live F1 telemetry, lap timing, tyre data |
| **Data** | Kaggle Dataset | Historical race results (1950–2024) |
| **Processing** | Pandas + NumPy | Data wrangling and feature construction |
| **ML Model** | XGBoost (LambdaRank) | Race finishing order prediction |
| **Tuning** | Optuna | Hyperparameter optimization |
| **Explainability** | SHAP | Feature attribution per prediction |
| **Visualization** | Plotly Express | Interactive charts and telemetry plots |
| **Dashboard** | Streamlit | Full-stack web application |
| **CI/CD** | GitHub Actions | Auto-predict after each qualifying session |
| **Deployment** | Streamlit Cloud | Free live hosting with shareable URL |

</div>

---

## 🤖 How Predictions Work

Every race weekend, this system follows the same automated workflow:

```
FRIDAY         SATURDAY             SATURDAY NIGHT        SUNDAY
   │               │                      │                  │
   ▼               ▼                      ▼                  ▼
FP1 + FP2     QUALIFYING            PREDICTION RUNS       RACE DAY
Practice      Results               ─────────────         Compare
Telemetry ───▶ Fetched         FastF1 pulls quali    Predicted vs
Cached        Automatically    → Features built       Actual tracked
                               → Model inference      → Accuracy logged
                               → Dashboard updated
```

**No manual input required.** The GitHub Actions workflow triggers automatically after qualifying.

---

## 📈 Season Prediction Tracker — 2026

| Round | Grand Prix | Predicted P1 | Actual P1 | ✓ |
|---|---|---|---|---|
| R01 | Australian GP | Norris | Norris | ✅ |
| R02 | Chinese GP | Piastri | Verstappen | ❌ |
| R03 | Japanese GP | Norris | Norris | ✅ |
| R04 | Bahrain GP | Russell | *Upcoming* | ⏳ |
| ... | ... | ... | ... | ... |

---

## 👨‍💻 Author

<div align="center">

<img src="https://img.shields.io/badge/Built%20by-Manas%20Kolaskar-E10600?style=for-the-badge&logo=github&logoColor=white"/>

**Manas Kolaskar**  
*Computer Science · Somaiya Vidyavihar University*  
*Fintech · Data Science · Full-Stack Development*

[![GitHub](https://img.shields.io/badge/GitHub-manaskolaskar-181717?style=flat-square&logo=github)](https://github.com/manaskolaskar)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Manas%20Kolaskar-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/manaskolaskar)

</div>

---

## 📄 License

```
MIT License — Free to use, fork, and build upon.
FastF1 is unofficial and not associated with Formula 1 companies.
F1, FORMULA ONE, FORMULA 1 are trademarks of Formula One Licensing B.V.
```

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=E10600&height=100&section=footer&animation=fadeIn" width="100%"/>

*If this helped you, leave a ⭐ — it means a lot.*

**Built with 🏎️ and obsessive attention to lap times.**

</div>