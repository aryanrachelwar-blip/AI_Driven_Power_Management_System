# AI-Driven Power Management System

An AI-based predictive Energy Management System (EMS) for an institutional hostel microgrid with rooftop solar PV and a battery energy storage system (BESS). The project compares a forecast-driven optimizer against a standard rule-based controller.

## Overview
Traditional rule-based controllers react only to the current solar output and load. This project instead forecasts hostel demand with machine learning and uses that forecast to schedule battery charging and discharging over a 24-hour horizon, using time-of-day electricity prices.

## Modules
1. **Load forecasting:** Random Forest Regressor using hour, day type, temperature, occupancy, solar power and previous load.
2. **Plant modelling:** Solar PV and battery model (20 kWh capacity, 5 kW power rating, SOC limits 20-95%, 90% charge/discharge efficiency).
3. **Tariff model:** Time-of-day grid prices (Rs 4-9/kWh) and a Rs 3/kWh export tariff.
4. **Rule-based baseline (Case 2):** Instantaneous charge on surplus solar, discharge on deficit.
5. **AI predictive EMS (Case 3):** Rolling 24-hour cost minimisation using linear programming (SciPy `linprog`) on the forecast load.
6. **Comparison:** Cost, grid import, solar self-consumption and battery cycling across all cases.

## Data
A synthetic dataset of 2,160 hourly records (50-room hostel, 90 days) with occupancy, temperature, appliance load and solar generation.

## Results (test period)
| Metric | No Battery | Rule-Based | AI Predictive |
|---|---|---|---|
| Total electricity cost (Rs) | 31,457 | 31,168 | **30,266** |
| Cost savings vs no battery | - | 0.92% | **3.79%** |
| Solar self-consumption | 89.9% | 95.5% | 95.2% |
| Battery equivalent cycles | 0 | 11.5 | 18.5 |

Forecast accuracy: MAE 0.24 kW, RMSE 0.77 kW, R² 0.997.

## Tech stack
Python, NumPy, pandas, scikit-learn, SciPy, Matplotlib, Seaborn

## How to run
Open `ai_based_power_management_system.ipynb` in Google Colab (or Jupyter) and choose **Runtime → Run all**.
