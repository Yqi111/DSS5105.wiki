# Framework & Tech Stack

- **Framework**: [Next.js](https://nextjs.org/)  
- **Styling**: Tailwind CSS  
- **Charting**: Plotly.js & React-Plotly  
- **UI Library**: shadcn/ui  
- **State Management**: useState, useEffect (React Hooks)  
- **Data Fetching**: `fetch()` calls to FastAPI backend (`http://127.0.0.1:8000`)

---

# Page Flow

The interface is structured into 4 main tabs:

```
+----------------------------------------------------------------------------+
| Car Performance | Sentiment Analysis | ESG Performance | Stock Performance |
+----------------------------------------------------------------------------+
```

Each tab displays a combination of raw metrics and visualizations.

---

# Interaction Logic

## 1. Brand & Model Selection

- **Step 1**: User selects a car brand from dropdown (e.g., Tesla, BYD)
- **Step 2**: Based on brand, model dropdown updates dynamically
- **Step 3**: After selection, all tabs update with relevant data

---

# Tab Details

## Technical Tab

- **Vehicle Type**: Displays powertrain (electric/hybrid/fuel)
- **Specs Shown**:
  - Horsepower
  - 0–100 km/h acceleration
  - Energy consumption (kWh or L/100km)
- **Scoring**:
  - Performance score based on horsepower & acceleration
  - Emission score using GHG per 10k km
  - Price & energy cost score
- **Display**: Score breakdown using numeric values and Plotly bar charts

---

##  ESG Sentiment Tab

- **ESG Reports**: Texts processed and classified (E/S/G)
- **Visualization**:
  - Overall sentiment bar (green=positive, red=negative, gray=neutral)
  - Individual E/S/G sentiment scores with color-coded blocks
- **Source**: Analyzed from ESG reports using DistilBERT

---

## ESG Score Tab

- **Total ESG Score**: Displayed as a circle with percentage
- **Subcomponents**:
  - Water consumption per vehicle
  - GHG emissions per vehicle
  - Car production forecast
- **Charts**:
  - Time series for each submetric (Plotly line graphs)

---

## Stock Tab

- **Data Source**: `yfinance` data fetched from backend
- **Views**:
  - Daily
  - Weekly
  - Monthly
- **Charts**: Line chart showing real-time trends for selected automaker

---

# Routing & State Management

- All logic is handled within a single `page.tsx` page
- Tabs are controlled using state (`selectedTab`)
- Brand & model selections update the central data object
- API responses are cached to avoid refetching on tab switch

---

# Testing & Responsiveness

- **Responsive Layout**: Grid-based with Tailwind breakpoints
- **Tested Browsers**: Chrome, Safari, Edge
- **Mobile Support**: UI adapts to screen size, tabs become stackable

---

# Future Improvements

- Add loading spinners during data fetch
- Allow user-defined weights for technical scoring
- Add download/export options for ESG score reports

---

