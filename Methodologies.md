# Methodologies

This section outlines the core methodologies adopted in the Green Cars ESG system, which integrates technical performance and ESG intelligence.

---

## 1. Company ESG Scoring

### Indicators and Scoring Rules

| Dimension         | Metric                           | Type      | Weight | Scoring Methodology                                                                 | Data Source                |
|------------------|----------------------------------|-----------|--------|--------------------------------------------------------------------------------------|----------------------------|
| Environmental (50%) | Water Consumption/Vehicle        | Continuous | 25%    | Score = 25 × (1 - (actual - median)/median) if > median; Full score if ≤ median (Min: 15) | ESG Reports + Production Data |
|                  | GHG Emissions/Vehicle (Scope 1&2) | Continuous | 25%    | Same as water consumption method                                                    | CDP Reports                |
| Social (25%)     | Labor Practices Compliance        | Binary     | 12.5%  | 1 (Compliant) = Full score; 0 = 0                                                   | SA8000 Certification       |
|                  | Workforce Gender Diversity        | Percentage | 12.5%  | Score = 12.5 × (actual / max_industry)                                              | CSR Reports                |
| Governance (25%) | Disclosure Transparency           | Binary     | 12.5%  | 1 (Full disclosure) = Full score; 0 = 0                                             | Audit Reports              |
|                  | Leadership Gender Diversity       | Percentage | 12.5%  | Same as workforce diversity method                                                  | Board Diversity Reports    |

### Key Parameters

- **Period:** 2019–2023  
- **Sample:** 10 major automakers (Tesla, BYD, Toyota, etc.)  
- **Minimum Scores:**
  - Environmental: 60% of max (15/25)
  - Diversity: 60% of max (7.5/12.5)
- **Normalization:** All environmental metrics divided by annual production volume

### Calculation Example

**2022 Water Consumption (Median = 4,000m³/vehicle):**

- Company A: 3,500 → 25 (≤ median)  
- Company B: 5,000 → 25 × (1 - (5000 - 4000)/4000) = 18.75  
- Company C: 7,000 → 15 (minimum score)

---

## 2. Car Technical Scoring

This framework evaluates vehicles using specifications from UltimateSpecs.

### Input Data

- Horsepower  
- Acceleration (0-100 km/h)  
- Energy Consumption (kWh/100km or L/100km)  
- Powertrain Type

### Derived Metrics

- **GHG Emissions (per 10,000 km):**
  - EV: 0.408 × Consumption × 100  
  - Fuel: 2.31 × Consumption × 100

- **Energy Cost:**
  - EV: 0.3 SGD/kWh  
  - Fuel: 2.6 SGD/L

### Scoring Formula
Score = (Horsepower / Acceleration)^β × (GHG_10k)^(-γ) × (Price)^(-σ)


- β, γ, σ are user-defined weights  
- (Horsepower / Acceleration) = Performance Factor  

### Output

The final dataset includes:

- Technical specifications  
- Estimated GHG emissions and energy cost  
- Four calculated scores based on consumer priorities  
- Saved to `car_data_scored.csv`

---

## 3. ESG Sentiment Analysis

### Data Collection

- **Period:** 2019–2023  
- **Sources:** ESG reports from 10 automakers  
- **Text Extraction:**
  - Digital PDFs: `PyPDF2`  
  - Scanned PDFs: `PyMuPDF` + Tesseract (96.2% OCR accuracy)

### Text Processing

- Format normalization  
- UTF-8 encoding  
- Regex-based integrity checks

### Classification

Based on GRI Standards, includes:

- Environmental (48 keywords)  
- Social (35 keywords)  
- Governance (29 keywords)

### Sentiment Model

- **Model:** DistilBERT fine-tuned on FinBERT  
- **F1-score:** 0.88  
- **Sentiment Scores:** [-1, +1]  
  - Positive: > 0.1  
  - Neutral: [-0.1, 0.1]  
  - Negative: < -0.1  

### Aggregation

Final Score = 0.4×E + 0.35×S + 0.25×G


- Weights reflect ESG materiality  
- Sentence-level mean scores

### Validation

- Manual checks (5%) → α = 0.81  
- Sensitivity test (Δ < ±0.05)  
- Cross-year consistency

---

## 4. Predictive Modelling

Forecasts vehicle production volume based on past data.

### Method

- Data: 2019–2023 production volume  
- Model: Linear Regression  
- Forecast Horizon: 2024–2029  
- Purpose: ESG trend projection + industry growth insight

---

## 5. Stock Price Analysis

Monitors EV-related stocks to support ESG-financial alignment.

### Tools

- `yfinance`  
- Tesla, BYD, Toyota, NIO, etc.

### Output

- Daily, weekly, and monthly performance charts  
- Time-series CSV logs  
- Volatility insights

---

## 6. Chat-GPT System

### Role

Provides intelligent recommendations based on user ESG and performance preferences.

### Process

1. User inputs preference:  
   - Performance-oriented  
   - Sustainability-oriented  
   - Balanced

2. GPT integrates:  
   - Technical score  
   - ESG metric score  
   - Sentiment score

3. Output:  
   - Recommended EVs  
   - Explanation and dashboard integration

