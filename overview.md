# Overview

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

# Overview

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)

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

The F1 Strategy Manager is an integrated AI-powered system for Formula 1 race strategy analysis and decision support. This document provides a technical overview of the system architecture, key components, and data flow, serving as the entry point to understand how the system works.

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

For detailed setup instructions, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md). For information on the Streamlit interface, see [Streamlit Dashboard](VforVitorio/F1_Strat_Manager/2-streamlit-dashboard.md).

## Purpose and Scope

The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:

1. Analyze real-time race data from multiple sources
2. Predict lap times and tire degradation using machine learning models
3. Interpret team radio communications
4. Calculate optimal race strategies based on complex variables
5. Provide actionable recommendations via an interactive dashboard

It targets technical race strategists who need data-driven decision support for critical race situations.

## System Architecture

The F1 Strategy Manager is structured as a multi-layered system with specialized components for data acquisition, processing, analysis, and visualization:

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

```
```

## Key Components

### Data Sources and Processing

The system ingests and processes data from three primary sources:

1. **Race Telemetry (FastF1)**: Lap times, sector data, tire information
2. **Team Radio (OpenF1)**: Audio transcripts from driver-team communications
3. **Video Footage**: Raw race footage for gap calculation and position tracking

Data processing is managed through the `utils/processing.py` module, which contains functions for transforming raw data into analysis-ready formats:

| Function                          | Purpose                                                                 | Source File   |
| --------------------------------- | ----------------------------------------------------------------------- | ------------- |
| `get_processed_race_data()`       | Transforms race telemetry with fuel adjustments and degradation metrics | processing.py |
| `get_processed_gap_data()`        | Calculates gap consistency between cars                                 | processing.py |
| `get_processed_recommendations()` | Loads and filters strategic recommendations                             | processing.py |
| `calculate_gap_consistency()`     | Determines consecutive laps with similar gap windows                    | processing.py |

### Machine Learning Models

The system employs several machine learning models for predictive analytics:

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Streamlit UI
    participant P as Processing
    participant ML as ML Models
    participant ES as Expert System
    participant D as Data Sources
    
    U->>UI: Request Analysis
    UI->>P: Process Data Request
    P->>D: Fetch Raw Data
    D-->>P: Return Data
    P->>ML: Run Predictions
    ML-->>P: Return Predictions
    P->>ES: Apply Rules
    ES-->>P: Return Recommendations
    P-->>UI: Processed Results
    UI-->>U: Display Analysis
```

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

1. **XGBoost Model**: Predicts lap times with MAE of 0.09s
2. **TCN (Temporal Convolutional Network)**: Models tire degradation over time
3. **YOLOv8**: Computer vision model for team identification and gap calculation
4. **NLP Pipeline**: Uses Whisper, RoBERTa, and BERT models for radio analysis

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

These models process telemetry data to generate predictions that feed into the expert system for strategic decision-making.

### Expert System

At the core of the strategy recommendation engine is a rule-based expert system built on the Experta framework. It consists of several specialized rule sets that analyze different aspects of race data:

```
```

The `F1CompleteStrategyEngine` integrates multiple rule sets and resolves conflicts to generate coherent strategy recommendations. For more details on the expert system, see [Expert System](VforVitorio/F1_Strat_Manager/5-expert-system.md).

### Streamlit Interface

The user interface is built with Streamlit and provides multiple specialized views:

1. **Strategy Recommendations View**: Displays AI-powered recommendations
2. **Gap Analysis View**: Visualizes gaps between cars and identifies strategic opportunities
3. **Radio Analysis View**: Shows insights from team radio communications
4. **Time Predictions View**: Displays lap time predictions
5. **Tire Degradation View**: Analyzes tire wear patterns and performance impacts

The UI components are organized in the `components` directory, with each view implemented as a separate module.

## Data Flow

The following diagram illustrates how data flows through the system from input sources to the user interface:

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Streamlit UI
    participant P as Processing
    participant ML as ML Models
    participant ES as Expert System
    participant D as Data Sources
    
    U->>UI: Request Analysis
    UI->>P: Process Data Request
    P->>D: Fetch Raw Data
    D-->>P: Return Data
    P->>ML: Run Predictions
    ML-->>P: Return Predictions
    P->>ES: Apply Rules
    ES-->>P: Return Recommendations
    P-->>UI: Processed Results
    UI-->>U: Display Analysis
```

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

```
```

Key steps in the data flow:

1. **Data Acquisition**: Raw data is collected from multiple sources
2. **Processing**: The `processing.py` module transforms raw data into standardized formats
3. **Analysis**: Machine learning models generate predictions and insights
4. **Rule Evaluation**: The expert system applies rules to generate recommendations
5. **Visualization**: The UI components render the processed data and recommendations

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

## Dependencies and Requirements

The system has several key dependencies:

- **Python 3.10+**: Base programming language
- **Data Analysis**: pandas, numpy, matplotlib
- **Machine Learning**: torch, xgboost, transformers, ultralytics
- **API Clients**: fastf1, openf1
- **UI Framework**: streamlit, plotly
- **Expert System**: experta

For a complete list of dependencies, see the requirements.txt file.

## Getting Started

To run the F1 Strategy Manager:

1. Clone the repository
2. Install the required dependencies
3. Run the Streamlit application using `streamlit run scripts/app/app.py`

For detailed setup instructions, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md).

### On this page

- [Overview](#overview.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [System Architecture](#system-architecture.md)
- [Key Components](#key-components.md)
- [Data Sources and Processing](#data-sources-and-processing.md)
- [Machine Learning Models](#machine-learning-models.md)
- [Expert System](#expert-system.md)
- [Streamlit Interface](#streamlit-interface.md)
- [Data Flow](#data-flow.md)
- [Dependencies and Requirements](#dependencies-and-requirements.md)
- [Getting Started](#getting-started.md)