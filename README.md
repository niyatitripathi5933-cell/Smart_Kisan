# SMART KISAN

SMART KISAN is a Streamlit-based multi-page web application that helps farmers and agriculture students make better crop decisions using machine learning, crop advisory data, yield prediction, profit estimation, and market price information.

The project focuses on Indian agriculture and provides an easy dashboard-style interface for crop recommendation, crop guidance, yield estimation, and farm profit planning.

## Project Title and Brief Description

**Project Title:** SMART KISAN - Smart Agriculture AI System

**Brief Description:**  
SMART KISAN is an AI-powered agriculture assistant built with Python and Streamlit. It recommends suitable crops based on soil, climate, season, irrigation, and state-level inputs. It also provides crop advisory information, estimates crop yield, calculates expected profit, and displays agricultural market price data.

## Technology Stack and Tools Used

- **Programming Language:** Python
- **Web Framework:** Streamlit
- **Machine Learning:** scikit-learn, XGBoost
- **Data Processing:** Pandas, NumPy
- **Model Storage:** Joblib, pickle model files
- **Visualization:** Plotly, Matplotlib, Seaborn
- **Image Handling:** Pillow
- **External Data/API Support:** Requests
- **Report Generation:** ReportLab
- **Data Sources:** Local crop data files, CSV datasets, AGMARKNET-based market price data
- **Development Tools:** pip, virtual environment, Git/GitHub

## Features and Functionalities Implemented

- **Crop Recommendation:** Suggests suitable crops using ML models and inputs such as state, soil type, season, irrigation, temperature, rainfall, humidity, pH, and NPK values.
- **Crop Advisory:** Provides crop-specific details including cultivation practices, growing conditions, pests, diseases, weeds, and management suggestions.
- **Yield Estimator:** Predicts expected crop yield using trained machine learning models and farm condition inputs.
- **Profit Calculator:** Calculates estimated profit by combining yield, crop price, cultivation cost, and land area.
- **Market Prices:** Displays agricultural commodity market price information for different crops and locations.
- **State-Based Agriculture Data:** Supports state-specific crop and agriculture-related information.
- **Visual Crop Assets:** Includes crop, pest, disease, and weed images for better advisory presentation.
- **Multi-Page Navigation:** Uses Streamlit pages for a simple dashboard-style user experience.
- **Trained ML Models:** Includes saved crop recommendation and yield prediction models in the `ml/models/` directory.

## Installation/Execution Steps to Run the Project

### Prerequisites

- Python 3.8 or higher
- pip
- Git

### Steps

1. Clone the repository:

```bash
git clone <repository-url>
cd smart_agriculture_ai
```

2. Create and activate a virtual environment:

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the Streamlit application:

```bash
streamlit run app.py
```

5. Open the application in your browser:

```text
http://localhost:8501
```

## Project Structure

```text
smart_agriculture_ai/
|-- app.py
|-- requirements.txt
|-- README.md
|-- assets/
|   `-- background.jpg
|-- data/
|   |-- crop_database.py
|   |-- crop_loader.py
|   |-- crop_schema.py
|   |-- market_price.py
|   |-- state_data.py
|   `-- crops/
|-- ml/
|   |-- models/
|   |-- ml_predictor.py
|   |-- train_crop.py
|   |-- train_crop_enhanced.py
|   |-- train_yield.py
|   `-- train_yield_enhanced.py
|-- pages/
|   |-- crop_recommendation.py
|   |-- 1_Crop_Advisory.py
|   |-- 2_Yield_Estimator.py
|   |-- 3_Profit_Calculator.py
|   `-- 4_Market_Prices.py
|-- static/
|   `-- images/
|       |-- crops/
|       |-- diseases/
|       |-- pests/
|       `-- weeds/
`-- utils/
    |-- constants.py
    |-- enhanced_soil_estimator.py
    |-- soil_estimator.py
    |-- ui_components.py
    `-- water_classifier.py
```

## Team Members and Project Screenshots/Output



### Project Screenshots

1. Home Page: "\static\images\page images\Home Page.png"
2. Crop Recommendation Page: "\static\images\page images\Crop_recommendation.png"
3. Crop Advisory Page: "\static/images/page images/Crop Advisory.png"
4. Yield Estimator Page: "\static/images/page images/Yield Estimator.png"
5. Profit Calculator Page: "\static/images/page images/Profit calculator.png"
6. Market Prices Page: "\static/images/page images/Market_Price.png
```

### Project Output

The application provides outputs such as:

- Recommended crop list based on soil and environmental conditions
- Crop advisory details with pests, diseases, weeds, and cultivation guidance
- Estimated crop yield for selected crop and field inputs
- Expected revenue, cost, and profit calculation
- Market price details for agricultural commodities

## Usage

1. Open the home page and choose a module from the navigation buttons or sidebar.
2. Use **Crop Recommendation** to enter soil, weather, and location details.
3. Use **Crop Advisory** to view detailed crop information and farming guidance.
4. Use **Yield Estimator** to predict expected production.
5. Use **Profit Calculator** to estimate farm profitability.
6. Use **Market Prices** to check crop price information.

## Data Sources

- Local crop database files in `data/crops/`
- Agricultural datasets in the `ml/` directory
- AGMARKNET-based market price data
- Static image assets in `static/images/`


