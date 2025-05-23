# System Architecture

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

# System Architecture

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)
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

This document provides a comprehensive overview of the F1 Strategy Manager's system architecture, explaining how different components interact to deliver strategic recommendations for Formula 1 racing. The architecture combines data acquisition, machine learning models, natural language processing, expert systems, and visualization components into a cohesive application.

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

For information about installing and setting up the system, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md).

## 1. High-Level Architecture Overview

The F1 Strategy Manager follows a layered architecture where data flows from external sources through processing pipelines to an expert system that generates recommendations, which are then presented through a Streamlit dashboard.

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

### System Components Diagram

```
```

### Data Flow Architecture

```
```

## 2. Data Sources and Processing Pipeline

The system integrates multiple data sources that are processed through specialized pipelines before being transformed into facts for the expert system.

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

### Data Sources

The F1 Strategy Manager relies on three primary data sources:

1. **FastF1 API**: Provides official F1 telemetry data including lap times, tire usage, and driver position
2. **OpenF1 API**: Provides team radio communications between drivers and engineers
3. **Race Video Footage**: Used for visual gap calculation between cars

### Processing Components

```
```

### Fact Transformation Pipeline

A critical aspect of the architecture is the transformation of raw data into facts that can be processed by the expert system rule engine:

```
```

## 3. Expert System Architecture

The expert system is the core decision-making component that evaluates facts, applies domain-specific rules, and generates strategy recommendations.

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

### Class Hierarchy

```
```

### Fact Classes Structure

```
```

### Rule Conflict Resolution Process

```
```

## 4. Streamlit Dashboard Architecture

The user interface is built with Streamlit and organized into multiple views for different aspects of strategy analysis.

### Dashboard Component Structure

```
```

### Data Processing Flow Within Dashboard

```
```

## 5. Integration Points

The system uses several integration mechanisms to connect components across different layers.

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

### Session State Management

Streamlit's session state is used to manage application state and data caching:

```
```

### Fact Transformation and Rule Execution

The integration between data processing and the expert system is managed through fact transformation:

```
```

## 6. Technologies and Dependencies

The system relies on a wide range of technologies and libraries to deliver its functionality:

| Component       | Technologies                   | Purpose                               |
| --------------- | ------------------------------ | ------------------------------------- |
| Data Sources    | FastF1, OpenF1, OpenCV         | Retrieve race data and process video  |
| ML Models       | XGBoost, PyTorch (TCN), YOLOv8 | Prediction and computer vision        |
| NLP Pipeline    | Whisper, BERT, RoBERTa         | Audio transcription and text analysis |
| Expert System   | Experta (Python rule engine)   | Rule-based strategy generation        |
| Dashboard       | Streamlit, Plotly              | Interactive visualization             |
| Data Processing | Pandas, NumPy                  | Data manipulation and analysis        |

## 7. System Initialization Sequence

The startup sequence of the application is managed through app.py, which initializes all the necessary components:

```
```

## Summary

The F1 Strategy Manager's architecture integrates multiple data sources and processing pipelines through a modular design centered around an expert system. The system:

1. Collects data from FastF1, OpenF1, and race video
2. Processes this data through specialized pipelines for gap calculation, radio analysis, lap time prediction, and tire degradation modeling
3. Transforms processed data into facts for the rule engine
4. Applies domain-specific rules through the F1CompleteStrategyEngine
5. Resolves conflicts between competing strategy recommendations
6. Presents the results through an interactive Streamlit dashboard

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

This architecture enables the system to provide comprehensive strategy recommendations that take into account all aspects of Formula 1 racing, from tire wear to gap dynamics and team communications.

### On this page

- [System Architecture](#system-architecture.md)
- [1. High-Level Architecture Overview](#1-high-level-architecture-overview.md)
- [System Components Diagram](#system-components-diagram.md)
- [Data Flow Architecture](#data-flow-architecture.md)
- [2. Data Sources and Processing Pipeline](#2-data-sources-and-processing-pipeline.md)
- [Data Sources](#data-sources.md)
- [Processing Components](#processing-components.md)
- [Fact Transformation Pipeline](#fact-transformation-pipeline.md)
- [3. Expert System Architecture](#3-expert-system-architecture.md)
- [Class Hierarchy](#class-hierarchy.md)
- [Fact Classes Structure](#fact-classes-structure.md)
- [Rule Conflict Resolution Process](#rule-conflict-resolution-process.md)
- [4. Streamlit Dashboard Architecture](#4-streamlit-dashboard-architecture.md)
- [Dashboard Component Structure](#dashboard-component-structure.md)
- [Data Processing Flow Within Dashboard](#data-processing-flow-within-dashboard.md)
- [5. Integration Points](#5-integration-points.md)
- [Session State Management](#session-state-management.md)
- [Fact Transformation and Rule Execution](#fact-transformation-and-rule-execution.md)
- [6. Technologies and Dependencies](#6-technologies-and-dependencies.md)
- [7. System Initialization Sequence](#7-system-initialization-sequence.md)
- [Summary](#summary.md)