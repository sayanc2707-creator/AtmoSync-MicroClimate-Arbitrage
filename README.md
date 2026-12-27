# AtmoSync: Micro-Climate Arbitrage Analytics

## 1. Project Overview

AtmoSync is a Python-based supply-chain analytics and financial decision-support prototype that evaluates how environmental conditions during transportation may affect agricultural commodity quality, remaining shelf life and market value.

Using simulated container-level sensor data, the project estimates environmental stress and spoilage risk, evaluates alternative markets and identifies potentially profitable shipment rerouting opportunities.

## 2. Business Problem

Traditional supply-chain analytics often rely on standard transportation times and general weather information. These approaches may overlook environmental variations inside individual shipping containers.

AtmoSync explores how temperature, humidity and vibration deviations can influence estimated commodity shelf life and how alternative market allocation can potentially improve financial outcomes.

## 3. Project Objectives

- Simulate container-level environmental sensor data.
- Measure temperature, humidity and vibration stress.
- Estimate spoilage risk and remaining shelf life.
- Compare commodity prices across different markets.
- Calculate transportation costs and arbitrage gains.
- Identify feasible and profitable rerouting opportunities.
- Evaluate model sensitivity to transportation speed and cost changes.

## 4. Dataset Description

The project uses five simulated datasets:

- `sensor_data.csv` – Container-level temperature, humidity and vibration readings.
- `commodity_data.csv` – Commodity characteristics and shelf-life assumptions.
- `market_prices.csv` – Commodity prices across different markets.
- `transport_costs.csv` – Estimated transportation costs.
- `shipment_data.csv` – Shipment and container information.

The analysis covers 10 containers transporting avocados, mangoes and tomatoes across multiple markets.

## 5. Methodology

1. Data generation and preprocessing.
2. Environmental stress index calculation.
3. Container-level risk scoring and classification.
4. Remaining shelf-life estimation.
5. Current market valuation.
6. Alternative market valuation.
7. Transportation cost and arbitrage gain calculation.
8. Rerouting feasibility assessment.
9. Financial opportunity ranking.
10. Sensitivity analysis.
11. Final recommendations and visualizations.

## 6. Key Findings

Based on the simulated model outputs:

- 7 containers were classified as low risk and 3 as moderate risk.
- Average estimated remaining shelf life was 10.94 days.
- 5 profitable rerouting opportunities were identified.
- Combined expected arbitrage gain was approximately ₹2,79,830.
- Avocado shipments C003 and C010 generated the largest estimated opportunities.
- Increasing transportation costs reduced total arbitrage gains.

## 7. Technology Stack

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Plotly
- Dash

## 8. Repository Structure

```text
## 8. Repository Structure

```text
AtmoSync-MicroClimate-Arbitrage/
│
├── Dashboard/
│   └── atmosync_dashboard.html
│
├── Dataset/
│   ├── sensor_data.csv
│   ├── commodity_data.csv
│   ├── market_prices.csv
│   ├── transport_costs.csv
│   └── shipment_data.csv
│
├── Results/
│   ├── final_recommendations.csv
│   ├── best_arbitrage_opportunities.csv
│   ├── best_feasible_arbitrage.csv
│   ├── container_risk_analysis.csv
│   ├── shipment_analysis.csv
│   ├── financial_summary.csv
│   ├── profitable_containers.csv
│   ├── commodity_summary.csv
│   ├── decision_summary.csv
│   ├── speed_sensitivity.csv
│   ├── cost_sensitivity.csv
│   ├── arbitrage_gain.png
│   ├── commodity_stress.png
│   ├── correlation_matrix.png
│   ├── financial_opportunities.png
│   ├── remaining_shelf_life.png
│   ├── rerouting_decisions.png
│   ├── risk_distribution.png
│   ├── speed_sensitivity.png
│   └── spoilage_risk.png
│
├── Atmosync_Sayan_final.ipynb
├── README.md
└── requirements.txt
```
```

## 9. Model Assumptions and Limitations

- All datasets are simulated.
- Environmental stress weights and thresholds are illustrative.
- Shelf-life estimation uses a simplified heuristic rather than a scientifically validated spoilage model.
- Market prices are assumed to remain static.
- Transportation speed is assumed to be constant for rerouting feasibility.
- Additional operational expenses are not fully included.
- Results should not be interpreted as real-world financial or food-quality predictions.

## 10. Future Improvements

- Integration of real-time IoT sensor data.
- Commodity-specific scientifically validated shelf-life models.
- Dynamic market-price integration.
- More comprehensive transportation and operational cost modelling.
- Validation using real-world shipment data.

## 11. Author

Developed as a portfolio project exploring applied financial economics, Python-based analytics and supply-chain decision-making.
