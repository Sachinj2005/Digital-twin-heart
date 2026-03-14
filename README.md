# ❤️ Cardio-Fitness Digital Twin

**AI-powered cardiovascular performance optimizer for heart health and training strategy**

---

## 🚀 Quick Start

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Run the dashboard
```bash
streamlit run app.py
```

The dashboard opens at `http://localhost:8501`

---

## 📁 Project Structure

```
cardio_digital_twin/
├── app.py                          # Streamlit dashboard (5 tabs)
├── requirements.txt
├── backend/
│   ├── apple_health_parser.py      # Apple Health XML parser
│   ├── data_loader.py              # Unified data loading
│   ├── preprocessing.py            # Data cleaning & validation
│   ├── feature_engineering.py      # Physiological feature extraction
│   ├── cardiac_model.py            # Digital twin heart model
│   ├── optimizer_ai.py             # AI strategy optimizer
│   ├── prediction_engine.py        # 30-day CES forecasting
│   └── risk_detection.py           # Overtraining risk assessment
├── simulation/
│   ├── workout_simulator.py        # Activity profile generator
│   └── fatigue_model.py            # Banister fatigue + recovery models
├── scoring/
│   └── ces_score.py                # Cardiac Enhancement Score
├── data/
│   └── sample_health_data.csv      # Demo dataset
└── docs/
    ├── system_architecture.md
    └── model_description.md
```

---

## 📊 Dashboard Tabs

| Tab | Description |
|-----|-------------|
| 📊 Dashboard | CES score, HR time series, zone distribution, radar chart |
| 🫀 Digital Twin | Live heart simulation for any strategy |
| 🤖 AI Optimizer | Compares all strategies, picks the best |
| 📈 Predictions | 30-day CES improvement forecast |
| 🚨 Risk Monitor | Overtraining risk gauge and recovery protocol |

---

## 🍎 Using Apple Health Data

1. On iPhone: **Health app → your profile photo → Export All Health Data**
2. Unzip `export.zip`
3. In the dashboard sidebar: select **"Upload XML"** and upload `export.xml`

Or use the CSV format with columns:
```
timestamp, heart_rate, hrv_sdnn, steps, activity_type, duration_minutes
```

---

## 🧠 Core Models

- **Digital Twin**: Discrete-time ODE-like cardiac dynamics model
- **Fatigue**: Banister Impulse-Response model (τ = 15 days)
- **CES**: Weighted composite of 5 cardiovascular markers
- **Prediction**: Sigmoid adaptation curve with fatigue penalty
- **Risk**: Multi-marker threshold scoring system

See `docs/model_description.md` for full equations.

---

## 🔧 Extending the System

### Add a new workout strategy
```python
# simulation/workout_simulator.py
@staticmethod
def my_strategy(duration_min: int = 45) -> List[float]:
    # Return normalized activity profile [0, 1] per minute
    return [0.6] * duration_min

# Add to STRATEGIES list and dispatch dict
```

### Add a new CES component
```python
# scoring/ces_score.py
def _score_my_metric(self, features: dict) -> float:
    value = features.get("my_metric", default)
    return self._normalize(value, good=..., poor=...)

# Add to score() with appropriate weight
```

---

## 📦 Tech Stack

- **Python 3.10+**
- **Streamlit** — interactive dashboard
- **Plotly** — charts and gauges
- **Pandas / NumPy** — data processing
- **Scikit-learn** — normalization utilities
- **Space Mono + DM Sans** — custom typography
