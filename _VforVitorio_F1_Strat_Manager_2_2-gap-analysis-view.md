# /VforVitorio/F1_Strat_Manager/2.2-gap-analysis-view

# /VforVitorio/F1_Strat_Manager/2.2-gap-analysis-view

Gap Analysis View | VforVitorio/F1\_Strat\_Manager | 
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

# Gap Analysis View

Relevant source files

- [scripts/app/components/competitive\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/competitive_analysis_view.py)
- [scripts/app/components/gap\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py)
- [scripts/app/components/overview\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/overview_view.py)
- [scripts/app/components/report\_export.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/report_export.py)
- [scripts/app/components/team\_radio\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py)
- [scripts/app/components/time\_predictions\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py)

## Purpose and Scope

The Gap Analysis View is a critical component of the F1 Strategy Manager dashboard that provides comprehensive visualization and analysis of the gaps between cars throughout a race. This view enables strategists to identify potential undercut and overcut opportunities, analyze gap consistency, and detect strategic windows for pit stops. For information about strategy recommendations derived from gap analysis, see [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md).

Sources: [scripts/app/components/gap\_analysis\_view.py15-25](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L15-L25)

## System Architecture

The Gap Analysis View integrates with the overall F1 Strategy Manager system as a component of the Streamlit dashboard. It processes gap data collected through telemetry and vision-based gap calculation to provide strategic insights.

### Integration with F1 Strategy Manager

```
```

Sources: [scripts/app/components/gap\_analysis\_view.py1-13](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L1-L13)

### Data Flow Process

```
```

Sources: [scripts/app/components/gap\_analysis\_view.py15-139](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L15-L139)

## Core Components

### 1. Gap Evolution Visualization

The Gap Evolution visualization shows how the gaps to cars ahead and behind changed throughout the race. This helps identify critical phases where relative performance shifted and potential passing opportunities arose.

```
```

Sources: [scripts/app/components/gap\_analysis\_view.py49-61](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L49-L61)

### 2. Undercut Opportunities Detection

The Undercut Opportunities visualization identifies specific windows in the race where undercut or overcut strategies were possible based on gap profiles and tire performance.

```
```

Sources: [scripts/app/components/gap\_analysis\_view.py63-76](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L63-L76)

### 3. Gap Consistency Analysis

The Gap Consistency Analysis measures how consistently gaps were maintained over multiple laps, which indicates driver performance and tire management capabilities.

```
```

Sources: [scripts/app/components/gap\_analysis\_view.py78-90](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L78-L90)

### 4. Strategic Insights Dashboard

The Strategic Insights dashboard provides a summary of identified opportunities based on the gap analysis, including counts of undercut, overcut, and defensive windows.

```
```

Sources: [scripts/app/components/gap\_analysis\_view.py92-139](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L92-L139)

## User Interface Structure

The Gap Analysis View is organized into four tabs that provide different perspectives on the gap data:

1. **Gap Evolution**: Visualizes how gaps to cars ahead and behind evolved throughout the race
2. **Undercut Opportunities**: Shows windows where undercut or overcut strategies were possible
3. **Gap Consistency**: Analyzes how consistently gaps were maintained over multiple laps
4. **Strategic Insights**: Provides a summary of strategic opportunities identified from gap analysis

### Tab Structure Implementation

```
```

Sources: [scripts/app/components/gap\_analysis\_view.py46-139](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L46-L139)

## Strategic Windows Calculation

The Gap Analysis View relies on the `calculate_strategic_windows` function to identify potential strategic opportunities based on gap data. This function processes raw gap data and adds the following derived fields:

- `consistent_gap_ahead_laps`: Number of consecutive laps with a consistent gap to the car ahead
- `consistent_gap_behind_laps`: Number of consecutive laps with a consistent gap to the car behind
- `undercut_opportunity`: Boolean flag indicating a potential undercut opportunity
- `overcut_opportunity`: Boolean flag indicating a potential overcut opportunity
- `defensive_needed`: Boolean flag indicating a need for defensive strategy

### Strategic Window Data Structure

| Field                         | Type  | Description                                 |
| ----------------------------- | ----- | ------------------------------------------- |
| LapNumber                     | int   | Lap number in the race                      |
| GapToCarAhead                 | float | Gap to car ahead in seconds                 |
| GapToCarBehind                | float | Gap to car behind in seconds                |
| consistent\_gap\_ahead\_laps  | int   | Consecutive laps with consistent gap ahead  |
| consistent\_gap\_behind\_laps | int   | Consecutive laps with consistent gap behind |
| undercut\_opportunity         | bool  | Potential undercut opportunity exists       |
| overcut\_opportunity          | bool  | Potential overcut opportunity exists        |
| defensive\_needed             | bool  | Defensive strategy needed                   |

Sources: [scripts/app/components/gap\_analysis\_view.py38-43](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L38-L43) [scripts/app/components/gap\_analysis\_view.py96-136](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L96-L136)

## Integration with Export Functionality

The Gap Analysis View integrates with the report export functionality, allowing users to include gap analysis visualizations in exported strategy reports.

```
```

Sources: [scripts/app/components/report\_export.py164-239](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/report_export.py#L164-L239) [scripts/app/components/report\_export.py294-297](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/report_export.py#L294-L297)

## Performance Considerations

The Gap Analysis View is designed to handle potentially large datasets efficiently by:

1. Limiting displayed laps to a valid range (1-66)
2. Using efficient Plotly visualizations for interactive charts
3. Error handling to gracefully manage missing or incomplete data
4. Conditional rendering of components based on data availability

Sources: [scripts/app/components/gap\_analysis\_view.py32-36](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L32-L36) [scripts/app/components/gap\_analysis\_view.py55-61](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L55-L61) [scripts/app/components/gap\_analysis\_view.py70-76](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L70-L76) [scripts/app/components/gap\_analysis\_view.py84-90](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L84-L90)

## Practical Application

The Gap Analysis View is particularly useful for:

1. **Race Strategists**: To identify optimal pit stop windows and passing opportunities
2. **Performance Engineers**: To analyze consistent gap maintenance as a driver performance metric
3. **Team Principals**: To understand race dynamics and strategic decision points
4. **Post-Race Analysis**: To evaluate if all strategic opportunities were correctly identified and executed

Sources: [scripts/app/components/gap\_analysis\_view.py25-26](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L25-L26) [scripts/app/components/gap\_analysis\_view.py51-52](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L51-L52) [scripts/app/components/gap\_analysis\_view.py65-66](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L65-L66) [scripts/app/components/gap\_analysis\_view.py80-81](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L80-L81) [scripts/app/components/gap\_analysis\_view.py93-94](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L93-L94)

Auto-refresh not enabled yet

Try 
### On this page

- [Gap Analysis View](#gap-analysis-view.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [System Architecture](#system-architecture.md)
- [Integration with F1 Strategy Manager](#integration-with-f1-strategy-manager.md)
- [Data Flow Process](#data-flow-process.md)
- [Core Components](#core-components.md)
- [1. Gap Evolution Visualization](#1-gap-evolution-visualization.md)
- [2. Undercut Opportunities Detection](#2-undercut-opportunities-detection.md)
- [3. Gap Consistency Analysis](#3-gap-consistency-analysis.md)
- [4. Strategic Insights Dashboard](#4-strategic-insights-dashboard.md)
- [User Interface Structure](#user-interface-structure.md)
- [Tab Structure Implementation](#tab-structure-implementation.md)
- [Strategic Windows Calculation](#strategic-windows-calculation.md)
- [Strategic Window Data Structure](#strategic-window-data-structure.md)
- [Integration with Export Functionality](#integration-with-export-functionality.md)
- [Performance Considerations](#performance-considerations.md)
- [Practical Application](#practical-application.md)