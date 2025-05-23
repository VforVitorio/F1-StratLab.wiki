# /VforVitorio/F1_Strat_Manager/3.2-tire-degradation-modeling

# /VforVitorio/F1_Strat_Manager/3.2-tire-degradation-modeling

Tire Degradation Modeling | VforVitorio/F1\_Strat\_Manager | 
[Powered by Devin](https://devin.ai)

[
[
[VforVitorio/F1\_Strat\_Manager](https://github.com/VforVitorio/F1_Strat_Manager)

[powered by](https://devin.ai)

[Devin](https://devin.ai)

Share

Last indexed: 18 May 2025 ([8615a9](https://github.com/VforVitorio/F1_Strat_Manager/commits/8615a97d))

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

Menu

# Tire Degradation Modeling

Relevant source files

- [scripts/ML\_tyre\_pred/ML\_utils/N01\_tire\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py)
- [scripts/ML\_tyre\_pred/ML\_utils/N02\_model\_tire\_predictions.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N02_model_tire_predictions.py)
- [scripts/ML\_tyre\_pred/ML\_utils/pitstops\_bar.jpg](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/pitstops_bar.jpg)
- [scripts/ML\_tyre\_pred/N01\_tire\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N01_tire_prediction.ipynb)
- [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.ipynb)

## Purpose and Scope

This document details the tire degradation modeling subsystem of the F1 Strategy Manager. The system uses machine learning to predict how tire performance deteriorates over successive laps in a Formula 1 race, which is critical for optimal pit stop strategy planning. This module provides accurate predictions of future tire performance that feed directly into the expert system's rule engine.

For information about how these predictions are used in strategy decisions, see [Degradation Rules](VforVitorio/F1_Strat_Manager/5.1-degradation-rules.md).

Sources: [scripts/ML\_tyre\_pred/N01\_tire\_prediction.ipynb7-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N01_tire_prediction.ipynb#L7-L42)

## Core Concepts

### Tire Degradation in Formula 1

Tire degradation in Formula 1 racing refers to the progressive loss of tire performance over the course of a stint. This degradation is reflected in increasing lap times as tires wear out. The degradation pattern is not strictly linear and depends on multiple factors:

- **Tire compound** (Soft, Medium, Hard)
- **Track conditions** (temperature, surface)
- **Driving style**
- **Fuel load**

Our system models this complex relationship using sequence-based machine learning techniques that can capture non-linear patterns in the data.

The tire life cycle follows three distinct phases:

1. **Initial Phase**: First few laps where performance is stable

2. **Critical Monitoring Phase**: When meaningful degradation patterns emerge

   - Soft Compounds: \~6 laps
   - Medium Compounds: \~12 laps
   - Hard Compounds: \~25 laps

3. **End-of-Life Phase**: Severe performance drop-off ("cliff")

Our modeling focuses particularly on the Critical Monitoring Phase, as this is when strategic decisions become most relevant.

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.ipynb396-428](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.ipynb#L396-L428)

### Fuel Effect Adjustment

A key aspect of accurate tire degradation modeling is isolating the tire effect from the fuel effect. As cars burn fuel during a race, they become lighter and therefore faster, which can mask the true tire degradation.

Our system uses a constant value of **0.055 seconds per lap** as the empirical improvement due to fuel burn. This value is added back to the lap times to create "fuel-adjusted" metrics that more accurately reflect the pure tire degradation.

```
FuelAdjustedLapTime = ActualLapTime + (LapsFromBaseline * 0.055)
```

Sources: [scripts/ML\_tyre\_pred/ML\_utils/N01\_tire\_prediction.py21-97](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py#L21-L97)

## Data Processing Pipeline

The tire degradation modeling system follows a sophisticated data processing pipeline that transforms raw telemetry data into prediction-ready inputs.

### Data Pipeline Diagram

```
```

Sources:

- [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py119-233](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L119-L233)
- [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py258-367](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L258-L367)
- [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py432-501](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L432-L501)

### Required Input Data

The tire degradation model requires specific telemetry data for each lap:

| Column Name               | Description                              | Purpose                           |
| ------------------------- | ---------------------------------------- | --------------------------------- |
| LapTime                   | Time taken to complete the lap           | Primary performance metric        |
| CompoundID                | Tire compound (1=Soft, 2=Medium, 3=Hard) | Determines degradation pattern    |
| TyreAge                   | Number of laps tire has completed        | Primary predictor of degradation  |
| Stint                     | Current stint number                     | Tracks tire changes               |
| SpeedI1, SpeedI2, SpeedFL | Speed at various track points            | Additional performance indicators |
| FuelLoad                  | Estimated fuel load in kg                | Used in fuel adjustment           |
| Position                  | Current race position                    | Race context                      |
| DriverNumber              | Driver's race number                     | Identifies the driver             |

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py142-153](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L142-L153)

### Degradation Metrics Calculation

The system calculates several key metrics to quantify tire degradation:

1. **FuelAdjustedLapTime**: Actual lap time with fuel effect added back
2. **FuelAdjustedDegPercent**: Percentage degradation compared to baseline (first lap on a new set)
3. **DegradationRate**: Rate of change in lap time from one lap to the next

```
```

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py198-314](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L198-L314)

### Sequence Creation

The system treats tire degradation as a sequential problem, using a window of consecutive laps to predict future degradation. Sequences are created based on compound-specific starting laps:

```
```

These thresholds focus the model on the most strategically relevant phases of tire life.

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py432-501](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L432-L501)

## Model Architecture

### Temporal Convolutional Network (TCN)

The tire degradation prediction system uses an enhanced Temporal Convolutional Network (TCN) architecture, which is well-suited for capturing both short and long-term patterns in sequential data.

```
```

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py39-109](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L39-L109)

### Key Model Components

1. **Multi-scale Dilated Convolutions**: Captures patterns at different time scales

   - Dilation rates: 1, 2, 4, 8
   - Each block includes BatchNorm and ReLU activation
   - Residual connections to help with gradient flow

2. **Temporal Attention Mechanism**: Focuses the model on the most relevant time steps

   - Implemented as a learnable weighted sum over the time dimension
   - Helps extract key information from the input sequence

3. **Fully Connected Layers**: Transform convolutional features into predictions

   - Dropout (0.3) for regularization
   - Output is the predicted degradation for the next 3 laps

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py39-109](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L39-L109)

### Ensemble Prediction Approach

The system employs an ensemble approach that combines:

1. **Global Model**: Trained on data from all tire compounds
2. **Specialized Models**: Separate models trained specifically for each compound

Predictions are combined using a weighted average based on model performance:

```
ensemble_prediction = (global_weight * global_prediction + 
                      specialized_weight * specialized_prediction)
```

Weights are derived from the inverse of each model's RMSE (Root Mean Square Error):

| Model          | RMSE     | Use Case                                 |
| -------------- | -------- | ---------------------------------------- |
| Global         | 0.355017 | General predictions across all compounds |
| Soft (ID: 1)   | 0.334325 | Specialized predictions for soft tires   |
| Medium (ID: 2) | 0.392661 | Specialized predictions for medium tires |
| Hard (ID: 3)   | 0.295417 | Specialized predictions for hard tires   |

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py643-745](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L643-L745)

## Prediction Process

### Model Loading and Preparation

The system loads pre-trained models from disk, including both the global model and any available compound-specific models:

```
```

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py508-597](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L508-L597)

### Making Predictions

The prediction process involves several steps:

1. **Sequence Preparation**: Convert sequences of laps into tensors
2. **Global Model Prediction**: Get predictions from the global model
3. **Specialized Model Prediction**: For applicable compounds, get predictions from specialized models
4. **Ensemble Weighting**: Combine predictions with appropriate weighting
5. **Formatting Results**: Structure predictions in an easy-to-use format

```
```

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py643-826](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L643-L826)

### Output Format

The final output of the tire degradation prediction system is a structured DataFrame containing:

| Column                   | Description                                       |
| ------------------------ | ------------------------------------------------- |
| DriverNumber             | Driver identifier                                 |
| Stint                    | Current stint number                              |
| CompoundID               | Numeric compound ID                               |
| CompoundName             | Human-readable compound name (Soft, Medium, Hard) |
| CurrentTyreAge           | Current age of tires in laps                      |
| CurrentLapTime           | Most recent lap time                              |
| FutureLap                | Future lap number (TyreAge)                       |
| LapsAheadPred            | How many laps ahead of current (1-3)              |
| PredictedDegradationRate | Predicted degradation rate in seconds             |

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py752-826](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L752-L826)

## Integration with Strategy Engine

The tire degradation predictions are integrated into the F1 Strategy Engine through degradation facts and rules.

### System Integration Diagram

```
```

Sources: [scripts/ML\_tyre\_pred/N01\_tire\_prediction.ipynb7-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N01_tire_prediction.ipynb#L7-L42)

### Integration with Expert System

The tire degradation predictions feed into the expert system to trigger rules like:

1. **High Degradation Pit Stop**: When degradation exceeds thresholds
2. **Performance Cliff Detection**: Detecting imminent severe performance drops
3. **Comparative Strategy Evaluation**: Assessing different compound choices

The output of the tire degradation model serves as input facts for the `F1DegradationRules` component in the expert system.

### Real-time Prediction for Strategy Decisions

The system supports real-time prediction during a race, with monitoring starting at compound-specific lap thresholds:

```
```

This approach focuses computational resources on strategically relevant predictions while aligning with how F1 teams monitor tires during races.

Sources: [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py884-1057](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L884-L1057)

## Conclusion

The tire degradation modeling subsystem provides crucial strategic intelligence for F1 race strategy. By accurately predicting how tire performance will evolve over future laps, it enables more informed pit stop decisions and compound selections.

Key strengths of the system include:

1. **Fuel-adjusted metrics** that isolate true tire degradation
2. **Compound-specific modeling** that accounts for different degradation patterns
3. **Ensemble approach** that combines general and specialized knowledge
4. **Integration with expert system** for actionable strategy recommendations

This module represents a critical component in the F1 Strategy Manager's ability to provide data-driven strategy recommendations.

Auto-refresh not enabled yet

Try 
### On this page

- [Tire Degradation Modeling](#tire-degradation-modeling.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [Core Concepts](#core-concepts.md)
- [Tire Degradation in Formula 1](#tire-degradation-in-formula-1.md)
- [Fuel Effect Adjustment](#fuel-effect-adjustment.md)
- [Data Processing Pipeline](#data-processing-pipeline.md)
- [Data Pipeline Diagram](#data-pipeline-diagram.md)
- [Required Input Data](#required-input-data.md)
- [Degradation Metrics Calculation](#degradation-metrics-calculation.md)
- [Sequence Creation](#sequence-creation.md)
- [Model Architecture](#model-architecture.md)
- [Temporal Convolutional Network (TCN)](#temporal-convolutional-network-tcn.md)
- [Key Model Components](#key-model-components.md)
- [Ensemble Prediction Approach](#ensemble-prediction-approach.md)
- [Prediction Process](#prediction-process.md)
- [Model Loading and Preparation](#model-loading-and-preparation.md)
- [Making Predictions](#making-predictions.md)
- [Output Format](#output-format.md)
- [Integration with Strategy Engine](#integration-with-strategy-engine.md)
- [System Integration Diagram](#system-integration-diagram.md)
- [Integration with Expert System](#integration-with-expert-system.md)
- [Real-time Prediction for Strategy Decisions](#real-time-prediction-for-strategy-decisions.md)
- [Conclusion](#conclusion.md)