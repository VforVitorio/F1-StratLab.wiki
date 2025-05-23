# Lap Time Prediction

[VforVitorio/F1\_Strat\_Manager](https://github.com/VforVitorio/F1_Strat_Manager)

[powered by](https://devin.ai)

[Devin](https://devin.ai)

- [Overview](VforVitorio/F1_Strat_Manager/1-overview.md)
- [System Architecture](VforVitorio/F1_Strat_Manager/1.1-system-architecture.md)
- [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md)
- [Streamlit Dashboard](VforVitorio/F1_Strat_Manager/2-streamlit-dashboard.md)
- [Strategy Recommendations View](VforVitorio/F1_Strat_Manager/2.1-strategy-recommendations-view.md)
- [Gap Analysis View](VforVitorio/F1_Strat_Manager/2.2-gap-analysis-view.md)
- [Radio Analysis View](VforVitorio/F1_Strat_Manager/2.3-radio-analysis-view.md)
- [Time Predictions View](VforVitorio/F1_Strat_Manager/2.4-time-predictions-view.md)
- [Strategy Chat Interface](VforVitorio/F1_Strat_Manager/2.5-strategy-chat-interface.md)
- [Machine Learning Models](VforVitorio/F1_Strat_Manager/3-machine-learning-models.md)
- [Lap Time Prediction](VforVitorio/F1_Strat_Manager/3.1-lap-time-prediction.md)
- [Tire Degradation Modeling](VforVitorio/F1_Strat_Manager/3.2-tire-degradation-modeling.md)
- [Vision-based Gap Calculation](VforVitorio/F1_Strat_Manager/3.3-vision-based-gap-calculation.md)
- [NLP Pipeline](VforVitorio/F1_Strat_Manager/4-nlp-pipeline.md)
- [Radio Transcription](VforVitorio/F1_Strat_Manager/4.1-radio-transcription.md)
- [Sentiment and Intent Analysis](VforVitorio/F1_Strat_Manager/4.2-sentiment-and-intent-analysis.md)
- [Named Entity Recognition](VforVitorio/F1_Strat_Manager/4.3-named-entity-recognition.md)
- [Expert System](VforVitorio/F1_Strat_Manager/5-expert-system.md)
- [Degradation Rules](VforVitorio/F1_Strat_Manager/5.1-degradation-rules.md)
- [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md)
- [Radio Message Rules](VforVitorio/F1_Strat_Manager/5.3-radio-message-rules.md)
- [Integrated Rule Engine](VforVitorio/F1_Strat_Manager/5.4-integrated-rule-engine.md)
- [Developer Guide](VforVitorio/F1_Strat_Manager/6-developer-guide.md)
- [API Reference](VforVitorio/F1_Strat_Manager/6.1-api-reference.md)
- [Integration Guide](VforVitorio/F1_Strat_Manager/6.2-integration-guide.md)

```mermaid
flowchart TB
    A[Race Data Input] --> B{Analyze Conditions}
    B --> C[Tire Degradation Rules]
    B --> D[Gap Analysis Rules]
    B --> E[Radio Message Rules]
    
    C --> F[Degradation Assessment]
    D --> G[Position Analysis]
    E --> H[Communication Insights]
    
    F --> I[Strategy Engine]
    G --> I
    H --> I
    
    I --> J[Final Recommendations]
```

```mermaid
graph TD
    A[Raw Telemetry] --> B[Data Preprocessing]
    B --> C[Feature Engineering]
    C --> D[Model Training]
    D --> E[Model Validation]
    E --> F[Prediction Engine]
    
    G[XGBoost Model] --> F
    H[TCN Model] --> F
    I[Vision Model] --> F
    
    F --> J[Strategy Recommendations]
```

# Lap Time Prediction

- [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py)
- [scripts/ML\_tyre\_pred/N00\_model\_lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N00_model_lap_prediction.ipynb)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py)
- [scripts/lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/lap_prediction.ipynb)

## Purpose and Scope

The Lap Time Prediction system is a core component of the F1 Strategy Manager that estimates future lap times for drivers based on historical telemetry data, tire conditions, and other race factors. These predictions enable strategic decision-making, particularly for pit stop timing and race pace management.

For related prediction systems, see [Tire Degradation Modeling](VforVitorio/F1_Strat_Manager/3.2-tire-degradation-modeling.md) which focuses specifically on tire performance decline over time.

## System Overview

The lap time prediction system uses an XGBoost machine learning model trained on historical race data to predict lap times with high accuracy (Mean Absolute Error of approximately 0.09 seconds). The system processes telemetry data from FastF1 API, enriches it with sequential features, and generates predictions that feed into the F1 Strategy Engine's decision-making process.

```
```

## Data Pipeline

```mermaid
graph TD
    A[Raw Telemetry] --> B[Data Preprocessing]
    B --> C[Feature Engineering]
    C --> D[Model Training]
    D --> E[Model Validation]
    E --> F[Prediction Engine]
    
    G[XGBoost Model] --> F
    H[TCN Model] --> F
    I[Vision Model] --> F
    
    F --> J[Strategy Recommendations]
```

### Data Sources

The prediction system relies on multiple data sources to build a comprehensive view of race conditions:

| Data Source | Description                  | Key Fields                                      |
| ----------- | ---------------------------- | ----------------------------------------------- |
| Laps        | Individual lap telemetry     | LapTime, Compound, TyreLife, Speed measurements |
| Weather     | Environmental conditions     | AirTemp, TrackTemp, Humidity, WindSpeed         |
| Intervals   | Gap information between cars | gap\_to\_leader, interval\_in\_seconds          |
| Pitstops    | Pit stop information         | PitInTime, PitOutTime, Compound change          |

The system primarily focuses on lap-specific data including tire compounds, tire age, sector times, and speed measurements at various points on the track.

### Data Validation and Processing

Before prediction can occur, the system validates input data through the following steps:

1. **Input Validation**: Checks for required columns and correct data types
2. **Data Type Conversion**: Ensures numerical values are properly formatted
3. **Missing Value Handling**: Adds placeholders or calculates values for missing data points
4. **Sequential Feature Creation**: Generates features that capture time-series relationships

```
```

## Model Architecture

### XGBoost Model

The lap time prediction system utilizes an XGBoost regression model, which was selected for its:

- High accuracy on time-series data
- Robustness to outliers
- Ability to capture non-linear relationships
- Fast prediction speed for real-time strategy decisions

The model is trained on historical race data and achieves a Mean Absolute Error (MAE) of approximately 0.09 seconds, making it reliable for strategic decision-making.

### Feature Importance

The model relies on several key feature types:

1. **Current State Features**:

   - Tire compound (SOFT, MEDIUM, HARD, etc.)
   - Tire age (number of laps)
   - Current position in race
   - Speed measurements (SpeedI1, SpeedI2, SpeedFL, SpeedST)

2. **Sequential Features**:

   - Previous lap time
   - Speed deltas between consecutive laps
   - Lap time trends

3. **External Factors**:

   - Track status
   - Team/driver identifier

## Prediction Process

### Step 1: Model Loading

The prediction process begins by loading the pre-trained XGBoost model:

```
```

### Step 2: Prediction Pipeline

The complete prediction pipeline consists of the following steps:

1. **Load model** - Retrieves the trained XGBoost model
2. **Validate data** - Ensures input data meets requirements
3. **Add sequential features** - Creates time-series based features
4. **Prepare features** - Aligns input with model expectations
5. **Make predictions** - Generates lap time estimates
6. **Format results** - Structures output for consumption by other systems

```
```

### Step 3: Next Lap Prediction

A key feature of the system is its ability to predict the next lap time based on the current state:

1. The system identifies the last lap for each driver
2. Creates a synthetic next lap entry with incremented tire age
3. Predicts the lap time for this future state

This next lap prediction is crucial for real-time strategy decisions during a race.

## Integration with Strategy Engine

The lap time predictions are a critical input to the F1 Strategy Engine, which uses them to evaluate potential strategy options:

```
```

The predictions flow into the expert system as facts, where they are processed by rule-based components to generate strategic recommendations.

```mermaid
flowchart LR
    subgraph "Data Layer"
        A[Telemetry Data]
        B[Radio Data]
        C[Video Data]
    end
    
    subgraph "Processing Layer"
        D[Data Processing]
        E[Feature Engineering]
    end
    
    subgraph "Analysis Layer"
        F[ML Models]
        G[Computer Vision]
        H[NLP Pipeline]
    end
    
    subgraph "Strategy Layer"
        I[Expert System]
        J[Rule Engine]
    end
    
    subgraph "UI Layer"
        K[Streamlit Dashboard]
    end
    
    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    F --> I
    G --> I
    H --> I
    I --> J
    J --> K
```

## Usage in Application

### Streamlit Dashboard Integration

The lap time predictions are visualized in the Streamlit dashboard's Time Predictions View, allowing race engineers to observe:

1. Historical lap time performance
2. Current predicted lap times
3. Forecasted next lap times
4. Comparative analysis between drivers

This visualization helps race strategists understand the current race pace and make informed decisions.

### Prediction Function API

The system exposes a primary function for generating predictions:

```
```

This function accepts telemetry data as input and returns structured predictions that can be used by other system components.

## Performance and Limitations

### Model Accuracy

The XGBoost model achieves strong performance metrics:

- Mean Absolute Error (MAE): 0.09 seconds
- Handles various tire compounds and track conditions reliably

### Limitations

- Requires at least two previous laps to generate sequential features
- Performance may degrade in highly unusual race conditions
- Dependent on the quality and completeness of telemetry data

### On this page

- [Lap Time Prediction](#lap-time-prediction.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [System Overview](#system-overview.md)
- [Data Pipeline](#data-pipeline.md)
- [Data Sources](#data-sources.md)
- [Data Validation and Processing](#data-validation-and-processing.md)
- [Model Architecture](#model-architecture.md)
- [XGBoost Model](#xgboost-model.md)
- [Feature Importance](#feature-importance.md)
- [Prediction Process](#prediction-process.md)
- [Step 1: Model Loading](#step-1-model-loading.md)
- [Step 2: Prediction Pipeline](#step-2-prediction-pipeline.md)
- [Step 3: Next Lap Prediction](#step-3-next-lap-prediction.md)
- [Integration with Strategy Engine](#integration-with-strategy-engine.md)
- [Usage in Application](#usage-in-application.md)
- [Streamlit Dashboard Integration](#streamlit-dashboard-integration.md)
- [Prediction Function API](#prediction-function-api.md)
- [Performance and Limitations](#performance-and-limitations.md)
- [Model Accuracy](#model-accuracy.md)
- [Limitations](#limitations.md)