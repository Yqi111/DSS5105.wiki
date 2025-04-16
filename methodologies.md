# 1. Methodologies
## 1.1 Car Performance Scoring

This framework evaluates vehicles using specifications from UltimateSpecs.

### 1.1.1 Input Data

- Horsepower  
- Acceleration (0-100 km/h)  
- Energy Consumption (kWh/100km or L/100km)  
- Powertrain Type

### 1.1.2 Derived Metrics

- **GHG Emissions (per 10,000 km):**
  - EV: 0.408 × Consumption × 100  
  - Fuel: 2.31 × Consumption × 100

- **Energy Cost:**
  - EV: 0.3 SGD/kWh  
  - Fuel: 2.6 SGD/L

### 1.1.3 Scoring Formula
$$
\text{Score} = \left( \frac{\text{Horsepower}}{\text{Acceleration}} \right)^{\beta} \times \left( \text{GHG}_{10k} \right)^{-\gamma} \times \left( \text{Price} \right)^{-\sigma}
$$


- **$\beta$, $\gamma$, $\sigma$** are user-defined weights.
- Performance Factor = $\dfrac{\text{Horsepower}}{\text{Acceleration}}$


### 1.1.4 Output

The final dataset includes:

- Technical specifications  
- Estimated GHG emissions and energy cost  
- Four calculated scores based on consumer priorities  
- Saved to `car_data_scored.csv`


## 1.2 ESG Sentiment Analysis

### 1.2.1 Data Collection

- **Period:** 2019–2023  
- **Sources:** ESG reports from 10 automakers  
- **Text Extraction:**
  - Digital PDFs: `PyPDF2`  
  - Scanned PDFs: `PyMuPDF` + Tesseract 

### 1.2.2 Text Processing

- Format normalization  
- UTF-8 encoding  
- Regex-based integrity checks

### 1.2.3 Classification

Based on GRI Standards, includes:

- Environmental (48 keywords)  
- Social (35 keywords)  
- Governance (29 keywords)

### 1.2.4 Sentiment Model

- **Model:** DistilBERT fine-tuned on FinBERT  
- **Sentiment Scores:** [-1, +1]  
  - Positive: > 0.1  
  - Neutral: [-0.1, 0.1]  
  - Negative: < -0.1  

### 1.2.5 Aggregation

Final Score = 0.4×E + 0.35×S + 0.25×G


- Weights reflect ESG materiality  
- Sentence-level mean scores

### 1.2.6 Validation

- Manual checks (5%) → α = 0.81  
- Sensitivity test (Δ < ±0.05)  
- Cross-year consistency

## 1.3 ESG Performance Scoring

### 1.3.1 Indicators and Scoring Rules

| Dimension         | Metric                           | Type      | Weight | Scoring Methodology                                                                 | Data Source                |
|------------------|----------------------------------|-----------|--------|--------------------------------------------------------------------------------------|----------------------------|
| Environmental (50%) | Water Consumption/Vehicle        | Continuous | 25%    | Score = 25 × (1 - (actual - median)/median) if > median; Full score if ≤ median (Min: 15) | ESG Reports + Production Data |
|                  | GHG Emissions/Vehicle (Scope 1&2) | Continuous | 25%    | Same as water consumption method                                                    | CDP Reports                |
| Social (25%)     | Labor Practices Compliance        | Binary     | 12.5%  | 1 (Compliant) = Full score; 0 = 0                                                   | SA8000 Certification       |
|                  | Workforce Gender Diversity        | Percentage | 12.5%  | Score = 12.5 × (actual / max_industry)                                              | CSR Reports                |
| Governance (25%) | Disclosure Transparency           | Binary     | 12.5%  | 1 (Full disclosure) = Full score; 0 = 0                                             | Audit Reports              |
|                  | Leadership Gender Diversity       | Percentage | 12.5%  | Same as workforce diversity method                                                  | Board Diversity Reports    |

### 1.3.2 Key Parameters

- **Period:** 2019–2023  
- **Sample:** 10 major automakers (Tesla, BYD, Toyota, etc.)  
- **Minimum Scores:**
  - Environmental: 60% of max (15/25)
  - Diversity: 60% of max (7.5/12.5)
- **Normalization:** All environmental metrics divided by annual production volume

### 1.3.3 Calculation Example

**2022 Water Consumption (Median = 4,000m³/vehicle):**

- Company A: 3,500 → 25 (≤ median)  
- Company B: 5,000 → 25 × (1 - (5000 - 4000)/4000) = 18.75  
- Company C: 7,000 → 15 (minimum score)



### 1.3.4 Predictive Modelling

Forecasts future vehicle production volume based on historical trends.

- **Data Range**: 2019–2023 actual production volume  
- **Model**: Linear Regression (best-fit line)  
- **Forecast Horizon**: 2024–2029  
- **Objective**: Support ESG trend analysis and assess projected industry growth

> While advanced models (e.g., Moving Average, Exponential Smoothing, Polynomial Regression, GRU) were explored, they suffered from overfitting due to the limited data points per brand. Linear regression was selected for its balance between interpretability and generalization.



## 1.4 Stock Price Analysis

We connect to the Yahoo Finance API to automatically fetch real-time and historical stock data based on selected companies.

**Tools:**  
`yahoo-finance2`, `fetch`, `Recharts`




## 1.5 Chat-GPT System

**Tools & API:**  
- DeepSeek API

**Process:** 
1. **Input Handling**  
   - Extracts the user’s question and current dashboard context (selected brand, stock info, performance metrics, sentiment data).
2. **Validation**  
   - Filters out unrelated questions (non-automotive/ESG) using keyword relevance check.
3. **System Prompt Construction**  
   - Builds a detailed prompt for DeepSeek with embedded brand data, stock prices, performance, and ESG metrics.
4. **Response Generation**  
   - Sends the request to DeepSeek API with a tailored prompt.
   - Receives an answer containing:
     - Company-level recommendations
     - ESG insights
     - Stock trends
     - Performance summary
     - Sentiment interpretation
5. **Output Display**  
   - Returns and displays the response in the dashboard with GPT-style expert suggestions.
