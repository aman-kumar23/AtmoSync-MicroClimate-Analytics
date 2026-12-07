# AtmoSync: Micro-Climate Arbitrage Analytics

## Project Overview
An advanced data analytics project focused on evaluating IoT sensor telemetry data alongside commodity pricing to identify micro-climate arbitrage opportunities and supply chain impacts.

## Deliverables & Scope
* IoT Sensor Telemetry Analysis: Tracking container conditions (temperature, humidity, vibration) during transit across primary and secondary corridors.
* Commodity Price Impact: Assessing price fluctuations and spoilage risks for agricultural commodities (Avocados, Berries, Bananas, Mangoes).
* Automation & Scripting: Python-based simulation iot_simulator.py generating telemetry logs.

## Pipeline & Key Metrics
* Data Cleaning (data_cleaning.py): Checks for missing values, parses timestamps, checks duplicate telemetry rows, and      validates temperature ranges across 5000 telemetry rows and 4 pricing rows.
* Feature Engineering (feature_engineering.py): Merges telemetry and pricing data, calculates spoilage_risk_score and arbitrage_margin_per_kg , groups spoilage_risk_tier (Low, Medium, High), and saves processed_atmosync_data.csv.
* Analytics Summary (data_analysis.py): Prints dataset info along with top high-risk containers and commodity-wise spoilage and arbitrage summaries.
* Power BI Dashboard (Atmosync-microclimate-dashboard.pbix): Visualizes container micro-climate trends, risk tiers, and market arbitrage opportunities.

## Repository Structure & Execution Flow
1. iot_simulator.py: Simulates raw micro-climate sensor telemetry (temperature_c, humidity_percent, vibration_g) across containers in transit.
2. data_cleaning.py: Handles missing values, parses timestamps, removes duplicate telemetry records, and validates temperature ranges.
3. feature_engineering.py : Calculates spoilage_risk_score, spoilage_risk_tier, and arbitrage_margin_per_kg, and exports processed_atmosync_data.csv.
4. data_analysis.py : Generates analytical summaries by container ID and agricultural commodity to support decision-making.

## Project Report & Dashboard Update:
Completed the AtmoSync project report and Power BI dashboard covering spoilage risk tiers, container telemetry, and commodity arbitrage margin analysis.

## Presentation Deck Added:
Uploaded the 10-slide AtmoSync presentation covering pipeline steps, spoilage risk tiers, commodity comparison, Power BI visuals, and recommendations.

## Commodity Thresholds & Risk Methodology:
Documented commodity-specific temperature thresholds (Berries 4 °C, Avocados 10 °C, Bananas 14 °C) and risk scoring tiers (Low < 0.40, Medium 0.40–0.75, High >= 0.75).

## Key Analytical Findings:
Analysis across 5,000 telemetry readings shows 20.8% High-risk events, with Berries averaging a 0.868 spoilage risk score compared to 0.105 for Bananas.

## Container & Corridor Insights:
All three transit containers operate around 14–15 °C on average, making commodity temperature sensitivity the primary driver of spoilage risk across corridors.

## Market Arbitrage Margin Insights:
Secondary market pricing runs 28–36% lower than primary market rates across commodities, highlighting the need to protect higher-value primary corridor shipments.

## Power BI Dashboard Highlights:
The interactive Power BI report tracks container KPIs, spoilage risk distributions, commodity-wise price margins, and origin-level filtering for operational review.

## Operational Recommendations:
Prioritize strict cold-chain cooling near 4 °C for Berries, configure commodity-specific temperature alerts, and maintain routine monitoring for Avocados and Bananas.

## Limitations & Future Scope:
Current results use simulated telemetry with static timestamps; future iterations can integrate live IoT sensor feeds and cumulative time-series spoilage modeling.





