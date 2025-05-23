# /VforVitorio/F1_Strat_Manager/3-machine-learning-models

# /VforVitorio/F1_Strat_Manager/3-machine-learning-models

Machine Learning Models | VforVitorio/F1\_Strat\_Manager | 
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

# Machine Learning Models

Relevant source files

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py)
- [scripts/ML\_tyre\_pred/ML\_utils/N01\_tire\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py)
- [scripts/ML\_tyre\_pred/N00\_model\_lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N00_model_lap_prediction.ipynb)
- [scripts/ML\_tyre\_pred/N01\_tire\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N01_tire_prediction.ipynb)
- [scripts/lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/lap_prediction.ipynb)

This page documents the machine learning models implemented in the F1 Strategy Manager system. These models are critical components that provide predictive analytics and data processing capabilities across various aspects of Formula 1 racing strategy. For information about the natural language processing pipeline specifically, see [NLP Pipeline](VforVitorio/F1_Strat_Manager/4-nlp-pipeline.md).

## Overview of Machine Learning Components

The F1 Strategy Manager leverages multiple specialized machine learning models to handle different aspects of race strategy prediction:

1. **Lap Time Prediction (XGBoost)** - Forecasts expected lap times based on numerous race factors
2. **Tire Degradation Modeling (TCN)** - Predicts tire performance decline over race stints
3. **Vision-based Gap Calculation (YOLOv8)** - Uses computer vision to identify cars and calculate gaps

These models work together to feed the expert system with the predictions needed to generate optimal race strategies.

```
```

Sources: [lap\_prediction.ipynb1-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/lap_prediction.ipynb#L1-L42) [scripts/ML\_tyre\_pred/N01\_tire\_prediction.ipynb1-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N01_tire_prediction.ipynb#L1-L42) [README.md32-36](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md#L32-L36)

## Model Architecture and Data Flow

The machine learning subsystem follows a multi-stage pipeline pattern, where raw data is processed through feature engineering steps before being fed into specialized models. The outputs are then standardized for consumption by the expert system.

```
```

Sources: [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py49-107](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py#L49-L107) [scripts/ML\_tyre\_pred/ML\_utils/N01\_tire\_prediction.py25-136](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py#L25-L136)

## Lap Time Prediction Model

The lap time prediction component uses XGBoost to forecast lap times with high accuracy (MAE = 0.09s and RMSE = 0.15s). It takes into account multiple factors that influence lap performance including tire compound, tire age, fuel load, and track conditions.

### Model Features and Implementation

The XGBoost model processes a rich set of features derived from race telemetry:

| Feature Category | Examples                                         | Notes                                  |
| ---------------- | ------------------------------------------------ | -------------------------------------- |
| Driver/Team      | `DriverNumber`, `TeamID`                         | Captures team-specific performance     |
| Tire             | `CompoundID`, `TyreAge`                          | Critical for performance understanding |
| Speed            | `SpeedI1`, `SpeedI2`, `SpeedFL`, `SpeedST`       | Speed at different track sectors       |
| Sequential       | `Prev_LapTime`, `LapTime_Delta`, `LapTime_Trend` | Captures performance trends            |
| Race Context     | `Position`, `FuelLoad`, `DRSUsed`                | Situational race factors               |

The model handles sequential data by creating derived features that track changes between laps and performance trends:

```
```

Sources: [lap\_prediction.ipynb75-107](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/lap_prediction.ipynb#L75-L107) [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py150-228](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py#L150-L228)

### Usage and Integration

The lap time prediction model is exposed through a central `predict_lap_times()` function that handles the entire pipeline:

1. Loading the trained model
2. Validating input telemetry data
3. Engineering sequential features
4. Making predictions
5. Formatting results for downstream use

The function serves as the main interface between raw telemetry data and the expert system, providing both historical lap time analysis and future lap time forecasts.

Sources: [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py357-407](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py#L357-L407)

## Tire Degradation Model

The tire degradation component uses Temporal Convolutional Networks (TCN) to model how tire performance decreases over time. The model captures the non-linear nature of tire degradation for different compounds.

### Degradation Metrics and Analysis

The system calculates several key degradation metrics from raw lap time data:

| Metric                    | Description                          | Usage                       |
| ------------------------- | ------------------------------------ | --------------------------- |
| `TireDegAbsolute`         | Raw lap time increase from baseline  | Direct performance loss     |
| `TireDegPercent`          | Percentage lap time increase         | Relative performance change |
| `FuelAdjustedDegAbsolute` | Degradation with fuel effect removed | Isolates tire effects       |
| `DegradationRate`         | Lap-to-lap change in performance     | Rate of performance loss    |

These metrics are calculated using functions like `calculate_fuel_adjusted_metrics()` and `calculate_degradation_rate()`.

```
```

Sources: [scripts/ML\_tyre\_pred/ML\_utils/N01\_tire\_prediction.py25-136](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py#L25-L136)

### TCN Architecture and Implementation

The Temporal Convolutional Network is specifically designed to handle sequence modeling problems. For tire degradation, it:

1. Takes a window of previous lap performance data (typically 5 laps)
2. Processes through convolutional layers with dilated filters
3. Outputs predictions for future degradation (next 3-5 laps)

This approach captures how tire performance evolves over time, allowing for more accurate pit stop planning.

```
```

Sources: [scripts/ML\_tyre\_pred/N01\_tire\_prediction.ipynb14-41](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N01_tire_prediction.ipynb#L14-L41)

## Vision-based Gap Calculation

The YOLOv8 computer vision model is used to identify teams from race footage, enabling gap calculation when telemetry data is unavailable or needs confirmation.

### YOLOv8 Implementation

The system uses YOLOv8, a state-of-the-art object detection model that achieves over 90% mAP50 on team identification tasks. This model:

1. Takes video frames as input
2. Detects F1 cars in the frame
3. Identifies the team/driver through livery recognition
4. Calculates spatial relationships between detected cars

This provides an independent source of gap data that complements telemetry-based calculations.

Sources: [README.md34-35](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md#L34-L35)

## Integration with Expert System

The machine learning models are integrated with the expert system through a fact-based architecture. Each model outputs predictions that are converted into fact objects:

```
```

These facts trigger rules in the expert system, which then generates strategic recommendations based on the combined insights from all models.

Sources: [README.md38-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md#L38-L42)

## Performance and Accuracy Metrics

The machine learning models are evaluated on various metrics to ensure reliable strategy recommendations:

| Model                       | Key Metrics               | Performance               |
| --------------------------- | ------------------------- | ------------------------- |
| XGBoost Lap Time Prediction | MAE, RMSE                 | MAE = 0.09s, RMSE = 0.15s |
| TCN Tire Degradation        | Degradation Rate Accuracy | Within ±0.05s/lap         |
| YOLOv8 Team Detection       | mAP50                     | >90%                      |

These metrics guide ongoing model improvements and help users understand the confidence level of strategy recommendations.

Sources: [README.md33-35](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md#L33-L35) [lap\_prediction.ipynb108-116](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/lap_prediction.ipynb#L108-L116)

## Future Model Enhancements

The machine learning subsystem is designed for extensibility, with plans for:

1. Enhanced weather impact modeling
2. Driver-specific performance modeling
3. Circuit-specific optimization models
4. Expanded vision-based analytics

These enhancements will continue to improve the accuracy and scope of the strategy recommendations.

Sources: [scripts/ML\_tyre\_pred/N01\_tire\_prediction.ipynb38-41](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N01_tire_prediction.ipynb#L38-L41)

Auto-refresh not enabled yet

Try 
### On this page

- [Machine Learning Models](#machine-learning-models.md)
- [Overview of Machine Learning Components](#overview-of-machine-learning-components.md)
- [Model Architecture and Data Flow](#model-architecture-and-data-flow.md)
- [Lap Time Prediction Model](#lap-time-prediction-model.md)
- [Model Features and Implementation](#model-features-and-implementation.md)
- [Usage and Integration](#usage-and-integration.md)
- [Tire Degradation Model](#tire-degradation-model.md)
- [Degradation Metrics and Analysis](#degradation-metrics-and-analysis.md)
- [TCN Architecture and Implementation](#tcn-architecture-and-implementation.md)
- [Vision-based Gap Calculation](#vision-based-gap-calculation.md)
- [YOLOv8 Implementation](#yolov8-implementation.md)
- [Integration with Expert System](#integration-with-expert-system.md)
- [Performance and Accuracy Metrics](#performance-and-accuracy-metrics.md)
- [Future Model Enhancements](#future-model-enhancements.md)