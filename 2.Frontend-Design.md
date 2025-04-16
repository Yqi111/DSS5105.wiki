# 2. Frontend Design
## 2.1 Framework & Tech Stack

- **Framework**: [Next.js](https://nextjs.org/) with Node.js 
- **Styling**: Tailwind CSS  
- **Charting**: Recharts 
- **UI Library**: shadcn/ui  
- **State Management**: useState, useEffect (React Hooks)  
- **Data Fetching**: 
  - **FastAPI Backend**: fetch() calls to FastAPI backend
  - **Next.js API Routes**: server-side fetch via Next.js API routes


## 2.2 Page Flow

The interface is structured into a GPT assistant and 4 main tabs:

| Car Performance | Sentiment Analysis | ESG Performance | Stock Performance | 
|----------------|--------------------|------------------|-------------------|


Each tab displays a combination of raw metrics and visualizations.


## 2.3 Interaction Logic

### 2.3.1 Brand & Model Selection

- **Step 1**: User selects a car brand from dropdown (e.g., Tesla, BYD)
- **Step 2**: Based on brand, model dropdown updates dynamically
- **Step 3**: After selection, all tabs update with relevant data

### 2.3.2 Upload ESG Sentiment Report

Users can upload a PDF-format ESG report directly through the interface. Once uploaded, the system automatically performs sentiment analysis using a fine-tuned DistilBERT model.

The analysis extracts relevant content from the report, classifies it into Environmental, Social, and Governance categories, and calculates sentiment polarity scores for each. The final sentiment results are displayed under the **Sentiment Analysis** tab, where users can view:

- Overall sentiment polarity (positive / neutral / negative)
- Individual E/S/G sentiment scores
- A summary bar showing sentiment distribution



## 2.4 Tab Details

### 2.4.1 Car Performance Tab

- **Vehicle Type**: Displays powertrain (electricity/hybrid/gasoline)
- **Specs Shown**:
  - Horsepower
  - 0–100 km/h acceleration
  - Energy consumption (kWh or L/100km)
- **Scoring**:
  - Overall car performance score
  - Performance score based on horsepower & acceleration
  - Emission score using GHG per 10k km
  - Price & energy cost score



###  2.4.2 Sentiment Analysis Tab

- **Scoring**:
  - ESG sentiment polarity scores
  - ESG sentiment polarity breakdown (E/S/G)
  - ESG sentiment data table
- **Visualization**:
  - Sentiment Classification: A bar chart showing the distribution of positive, neutral, and negative statements within the ESG report.
  - ESG Polarity Radar Analysis: A radar chart visualizing the sentiment scores across the Environmental, Social, and Governance dimensions.



### 2.4.3 ESG Performance Tab

- **Total ESG Score**: 
  - Displayed as a radar chart visualizing the scores across the Environmental, Social, and Governance dimensions.
- **Charts**:
  - Time series for number of cars produced



### 2.4.4 Stock Performance Tab

- **Data Source**: `yfinance` data fetched from backend
- **Views**:
  - Stock ticker
  - Real-time price
  - Price change
  - Market capitalization
- **Charts**: Line chart showing real-time trends for selected automaker

## 2.5 Chatbox Design

The chatbox enables real-time interaction with the system. It allows users to ask questions, request insights, and receive instant responses based on the data.

- **Key Features**:
  - Real-time Interaction: Instant responses from the system.
  - User Input: Simple text input for user queries.
  - AI Integration: Responds with ESG analysis, sentiment insights, etc.
  - Minimalist UI: Non-intrusive design that integrates smoothly with the dashboard.
  - Error Handling: Displays clear error messages if issues arise.


## 2.6 Routing & State Management

The application is structured around a modular and responsive routing and state management system. Each tab dynamically fetches and renders its data as needed.

- **Key Logic**:

  - Dynamic Data Fetching: Each tab (e.g., Car Performance) uses `useEffect` to fetch relevant data from the backend asynchronously via endpoints like `/api/performance`.
  - Loading State: While data is being fetched, a loading spinner is shown to enhance user experience.
  - Conditional Rendering: Once data is loaded, it is filtered based on the user's brand and model selections before being rendered into grids or visualizations.
  - Tab Management: Tabs are rendered using `<TabsContent value="...">` components from `shadcn/ui`, each containing its own logic and layout.
  - State-Driven Selections:
    - Brand and model selections are tracked using React state.
    - Filtering logic ensures only relevant data is displayed based on current selections.
  - No Full Routing: The entire interface lives inside `page.tsx`. There is no full-page routing; all transitions happen within tabs and controlled components.
  - API Optimization: Cached state prevents redundant fetching when switching tabs unless forced.



## 2.7 Testing & Responsiveness

- **Responsive Layout**: Grid-based with Tailwind breakpoints
- **Tested Browsers**: Chrome, Safari, Edge
- **Mobile Support**: UI adapts to screen size, tabs become stackable


## 2.8 Future Improvements

- Add loading spinners during data fetch
- Allow user-defined weights for technical scoring
- Add download/export options for ESG score reports

