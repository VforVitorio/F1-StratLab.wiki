# Installation and Setup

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

# Installation and Setup

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/app/components/\_\_init\_\_.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/__init__.py)
- [scripts/app/utils/\_\_init\_\_.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/__init__.py)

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

This page provides comprehensive instructions for installing the F1 Strategy Manager system, setting up the required environment, and running the application. For information about the overall system architecture, see [System Architecture](VforVitorio/F1_Strat_Manager/1.1-system-architecture.md).

## System Requirements

Before installing the F1 Strategy Manager, ensure your system meets the following requirements:

| Component | Requirement                                                   |
| --------- | ------------------------------------------------------------- |
| Python    | 3.10 or higher                                                |
| GPU       | CUDA-compatible (for local training and video inference)      |
| Storage   | At least 5GB of free space for code, dependencies, and models |
| Memory    | Minimum 8GB RAM (16GB recommended)                            |
| OS        | Windows, Linux, or macOS                                      |

## Environment Setup

The F1 Strategy Manager uses Python virtual environments to manage dependencies. The following diagram illustrates the environment setup process:

```
```

### Creating a Virtual Environment

1. Clone the repository:

```
```

2. Create and activate a virtual environment:

```
```

## Installing Dependencies

The project requires numerous Python libraries for data processing, machine learning, visualization, and the user interface. All dependencies are listed in the requirements.txt file.

### Core Dependencies

```
```

To install all dependencies:

```
```

The requirements.txt file contains all necessary packages, including version specifications for compatibility.

### Critical Dependencies

The following dependencies are critical for specific subsystems:

| Dependency            | Purpose                  | Subsystem                    |
| --------------------- | ------------------------ | ---------------------------- |
| fastf1, openf1        | Formula 1 data access    | Data Extraction              |
| torch, xgboost        | Machine learning models  | Predictive Models            |
| ultralytics           | YOLOv8 object detection  | Vision-based Gap Calculation |
| transformers, whisper | NLP processing           | Radio Analysis Pipeline      |
| streamlit             | Web interface            | User Interface               |
| experta               | Rule-based expert system | Strategy Engine              |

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

## Running the Application

After installation, you can run the F1 Strategy Manager using Streamlit:

```
```

The application will start and open in your default web browser. If it doesn't open automatically, access it at `http://localhost:8501`.

## Application Structure

The following diagram shows the key components of the installed system and how they interact:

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

```
```

## Data and Model Management

The F1 Strategy Manager uses several data sources and pre-trained models. Some files are excluded from version control as specified in the gitignore file:

```
data/           # Raw and processed data
models/         # Trained models
outputs/        # Generated outputs
f1_cache/       # FastF1 cache
yolo-files      # YOLOv8 model files
```

You may need to download these files separately or generate them by running the training scripts.

## Configuration (Optional)

The system doesn't require explicit configuration after installation, but you may want to customize certain aspects:

1. **FastF1 cache location**: The system uses FastF1's built-in caching, which defaults to a directory in the project. You can customize this by setting the appropriate environment variables.

2. **GPU settings**: If you have multiple GPUs, you might want to specify which one to use by setting the `CUDA_VISIBLE_DEVICES` environment variable.

## Troubleshooting

### Common Issues

| Issue                | Solution                                            |
| -------------------- | --------------------------------------------------- |
| Missing dependencies | Run `pip install -r requirements.txt` again         |
| CUDA/GPU errors      | Ensure you have compatible NVIDIA drivers installed |
| Model file missing   | Download required model files or check paths        |
| Memory errors        | Reduce batch sizes or use a machine with more RAM   |

### Checking Installation

To verify that all components are correctly installed, run:

```
```

If this command executes without errors, the core dependencies are correctly installed.

### On this page

- [Installation and Setup](#installation-and-setup.md)
- [System Requirements](#system-requirements.md)
- [Environment Setup](#environment-setup.md)
- [Creating a Virtual Environment](#creating-a-virtual-environment.md)
- [Installing Dependencies](#installing-dependencies.md)
- [Core Dependencies](#core-dependencies.md)
- [Critical Dependencies](#critical-dependencies.md)
- [Running the Application](#running-the-application.md)
- [Application Structure](#application-structure.md)
- [Data and Model Management](#data-and-model-management.md)
- [Configuration (Optional)](#configuration-optional.md)
- [Troubleshooting](#troubleshooting.md)
- [Common Issues](#common-issues.md)
- [Checking Installation](#checking-installation.md)