# /VforVitorio/F1_Strat_Manager/2.4-time-predictions-view

# /VforVitorio/F1_Strat_Manager/2.4-time-predictions-view

Time Predictions View | VforVitorio/F1\_Strat\_Manager | 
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

# Time Predictions View

Relevant source files

- [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py)
- [scripts/ML\_tyre\_pred/N00\_model\_lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N00_model_lap_prediction.ipynb)
- [scripts/app/components/competitive\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/competitive_analysis_view.py)
- [scripts/app/components/report\_export.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/report_export.py)
- [scripts/app/components/time\_predictions\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py)
- [scripts/lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/lap_prediction.ipynb)

The Time Predictions View is a component of the F1 Strategy Manager that visualizes the comparison between predicted and actual lap times for selected drivers. This documentation explains how the view is implemented, its visual components, and its integration with the underlying prediction models.

For information about the lap time prediction model implementation, see [Lap Time Prediction](VforVitorio/F1_Strat_Manager/3.1-lap-time-prediction.md).

## Purpose

This component allows race strategists to:

1. Visualize predicted vs. actual lap times for any driver
2. Evaluate prediction accuracy through error metrics
3. Identify laps with significant prediction errors
4. Understand performance trends to inform strategy decisions

## Component Architecture

The Time Predictions View connects the lap time prediction model with the Streamlit dashboard interface, transforming prediction data into actionable visualizations.

```
```

Sources: [scripts/app/components/time\_predictions\_view.py1-80](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py#L1-L80) [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py357-407](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py#L357-L407)

## Core Implementation

The component is implemented through the `render_time_predictions_view` function, which generates three main visualization elements:

```
```

Sources: [scripts/app/components/time\_predictions\_view.py6-80](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py#L6-L80)

## Visualization Components

The Time Predictions View generates three main visual elements:

### 1. Mean Absolute Error (MAE) Metric

A single numeric value that quantifies the overall prediction accuracy. Lower values indicate better prediction performance.

```
```

Sources: [scripts/app/components/time\_predictions\_view.py25-31](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py#L25-L31)

### 2. Top Errors Table

A tabular display showing the 5 laps with the largest prediction errors, helping identify specific problematic predictions.

| Lap | Real Lap Time | Predicted Lap Time | Absolute Error |
| --- | ------------- | ------------------ | -------------- |
| 24  | 84.234        | 85.012             | 0.778          |
| 42  | 85.121        | 84.452             | 0.669          |
| 18  | 83.998        | 84.567             | 0.569          |
| 36  | 85.765        | 85.254             | 0.511          |
| 11  | 84.321        | 84.789             | 0.468          |

Sources: [scripts/app/components/time\_predictions\_view.py33-41](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py#L33-L41)

### 3. Comparison Chart

An interactive Plotly line chart that shows real and predicted lap times across all laps, enabling visual analysis of trends and patterns.

```
```

Sources: [scripts/app/components/time\_predictions\_view.py44-78](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py#L44-L78)

## Data Requirements

For proper functioning, the Time Predictions View requires a DataFrame with the following columns:

| Column           | Description              | Type            |
| ---------------- | ------------------------ | --------------- |
| DriverNumber     | Car number of the driver | integer         |
| LapNumber        | Sequential lap number    | integer         |
| LapTime          | Actual recorded lap time | float (seconds) |
| PredictedLapTime | Model-predicted lap time | float (seconds) |

The view automatically calculates the `AbsError` column as the absolute difference between actual and predicted lap times.

Sources: [scripts/app/components/time\_predictions\_view.py8-9](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py#L8-L9) [scripts/app/components/time\_predictions\_view.py25-28](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py#L25-L28)

## Prediction Model Integration

The view displays predictions generated by the lap time prediction model. The prediction pipeline involves:

```
```

Key features used for prediction include:

- Tire compound and age
- Speed at various track segments
- Historical data from previous laps
- Sequential features capturing trends

Sources: [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py359-406](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py#L359-L406)

## Integration with Other Views

The Time Predictions View is part of the Streamlit dashboard and works alongside other components in the F1 Strategy Manager:

```
```

The prediction data can also be included in strategy reports via the report export functionality.

Sources: [scripts/app/components/report\_export.py394-406](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/report_export.py#L394-L406) [scripts/app/components/report\_export.py509-516](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/report_export.py#L509-L516)

## Practical Usage

When using the Time Predictions View:

1. Select a driver from the dashboard
2. The view automatically filters prediction data for that driver
3. Review the MAE to assess overall prediction quality
4. Examine the top errors table to identify specific problematic laps
5. Analyze the comparison chart to detect patterns or trends in performance
6. Use these insights to inform race strategy decisions

The view is particularly valuable for:

- Validating the prediction model's reliability
- Understanding how different race conditions affect performance
- Identifying unexpected performance changes that may require strategy adjustments
- Providing data-driven support for strategic decisions

Sources: [scripts/app/components/time\_predictions\_view.py6-80](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py#L6-L80)

Auto-refresh not enabled yet

Try 
### On this page

- [Time Predictions View](#time-predictions-view.md)
- [Purpose](#purpose.md)
- [Component Architecture](#component-architecture.md)
- [Core Implementation](#core-implementation.md)
- [Visualization Components](#visualization-components.md)
- [1. Mean Absolute Error (MAE) Metric](#1-mean-absolute-error-mae-metric.md)
- [2. Top Errors Table](#2-top-errors-table.md)
- [3. Comparison Chart](#3-comparison-chart.md)
- [Data Requirements](#data-requirements.md)
- [Prediction Model Integration](#prediction-model-integration.md)
- [Integration with Other Views](#integration-with-other-views.md)
- [Practical Usage](#practical-usage.md)