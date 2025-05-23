# /VforVitorio/F1_Strat_Manager/5.1-degradation-rules

# /VforVitorio/F1_Strat_Manager/5.1-degradation-rules

Degradation Rules | VforVitorio/F1\_Strat\_Manager | 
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

# Degradation Rules

Relevant source files

- [scripts/IS\_agent/N02\_degradation\_time\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N02_degradation_time_rules.ipynb)
- [scripts/IS\_agent/N05\_gap\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N05_gap_rules.ipynb)
- [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py)
- [scripts/IS\_agent/utils/N05\_gap\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N05_gap_rules.py)

This document details the tire degradation rule subsystem within the F1 Strategy Manager's expert system. The component evaluates tire performance metrics to generate strategic pit stop recommendations. For related gap-based strategy rules, see [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md).

## Overview

Tire degradation is a critical factor in Formula 1 race strategy. As tires wear, their performance deteriorates, affecting lap times and potentially race position. The `F1DegradationRules` engine continuously monitors tire performance metrics and issues strategic recommendations based on predefined thresholds.

```
```

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py253-412](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L253-L412)

## Core Rule Definitions

The degradation rule system implements four primary rules that evaluate different aspects of tire performance:

| Rule                        | Condition                                                          | Action          | Confidence | Priority |
| --------------------------- | ------------------------------------------------------------------ | --------------- | ---------- | -------- |
| High Degradation Pit Stop   | `DegradationRate > 0.3 AND TyreAge > 10`                           | "pit\_stop"     | 0.8        | 2        |
| Stint Extension             | `DegradationRate < 0.15 AND PredictedRate < 0.20 AND TyreAge > 12` | "extend\_stint" | 0.75       | 1        |
| Early Warning               | `DegradationRate increase > 0.03 over 3 laps`                      | "prepare\_pit"  | 0.7        | 1        |
| Predicted Degradation Alert | `PredictedRate > 0.2 AND TyreAge > 8`                              | "consider\_pit" | 0.8        | 2        |

Sources: [scripts/IS\_agent/N02\_degradation\_time\_rules.ipynb13-29](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N02_degradation_time_rules.ipynb#L13-L29) [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py259-412](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L259-L412)

## Fact Objects and Data Flow

The rule engine processes three types of facts:

```
```

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py3-18](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L3-L18)

## Detailed Rule Implementation

### 1. High Degradation Pit Stop Rule

Triggers when tire degradation exceeds critical thresholds, indicating significant performance loss that requires immediate attention.

```
```

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py259-293](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L259-L293)

### 2. Stint Extension Recommendation Rule

Identifies opportunities to extend the current tire stint when degradation remains low despite tire age, potentially gaining track position.

```
```

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py295-338](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L295-L338)

### 3. Early Degradation Warning Rule

Monitors for rapid increases in degradation rate over consecutive laps, providing advance notice of potential pit stop needs.

```
```

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py340-373](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L340-L373)

### 4. Predicted High Degradation Alert Rule

Uses machine learning predictions to anticipate future degradation, allowing proactive strategy adjustments before performance deteriorates.

```
```

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py375-412](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L375-L412)

## Threshold Determination

The rule thresholds were established through statistical analysis of historical race data.

```
```

The degradation thresholds were derived from quartile analysis:

- **High Degradation (0.3 s/lap)** - Approximates the 75th percentile of observed degradation rates
- **Low Degradation (0.15 s/lap)** - Approximates the 25th percentile
- **Warning Threshold (0.03 s/lap increase)** - Based on empirical analysis of critical performance changes

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py145-190](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L145-L190) [scripts/IS\_agent/N02\_degradation\_time\_rules.ipynb108-124](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N02_degradation_time_rules.ipynb#L108-L124)

## Integration with Strategy Engine

The degradation rules are implemented as an extension of the base `F1StrategyEngine` class through inheritance. Each degradation rule generates `StrategyRecommendation` objects that include:

- **Action** - The recommended strategy action (e.g., "pit\_stop", "extend\_stint")
- **Confidence** - A numeric value (0.0-1.0) indicating recommendation confidence
- **Explanation** - A human-readable justification for the recommendation
- **Priority** - Numeric priority level (higher values indicate greater urgency)
- **Lap Issued** - The lap number when the recommendation was generated

These recommendations flow into the complete strategy engine for final decision-making, where they may be combined with recommendations from other rule systems.

```
```

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py1-13](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L1-L13)

## Testing Functions

The module provides several utility functions for testing the rule engine:

### Single Driver Test

`test_with_real_data(race_data_path, models_path)`: Tests the rule engine with a single driver's data.

### Multi-Driver Test

`test_multiple_drivers(race_data_path, models_path, driver_numbers=None)`: Evaluates rules across multiple drivers.

### Visualization Tools

- `analyze_degradation_rate(degradation_data)`: Analyzes distribution of degradation rates
- `plot_driver_degradation_profile(degradation_data, driver_number)`: Visualizes a specific driver's degradation pattern

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py421-769](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L421-L769)

## Example Output

When the degradation rules engine generates a recommendation, it includes a detailed explanation for the strategy team:

```
Recommendation:
Action: pit_stop
Confidence: 0.8
Explanation: High tire degradation rate detected (0.32 > 0.3) with significant tire age (15 laps)
Priority: 2
Lap issued: 18
```

Sources: [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py282-292](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py#L282-L292)

## Relationship to Other Systems

The degradation rules work in conjunction with other rule systems, particularly:

1. **Gap Rules**: While degradation rules focus on absolute tire performance, gap rules consider relative positions between cars
2. **Lap Time Rules**: Analyze overall performance trends that may be influenced by, but not limited to, tire degradation
3. **Radio Rules**: Process team radio communications that might mention tire conditions

The complete strategy engine reconciles potentially conflicting recommendations from these systems using confidence scores and priority levels.

Sources: [scripts/IS\_agent/N05\_gap\_rules.ipynb10-37](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N05_gap_rules.ipynb#L10-L37)

Auto-refresh not enabled yet

Try 
### On this page

- [Degradation Rules](#degradation-rules.md)
- [Overview](#overview.md)
- [Core Rule Definitions](#core-rule-definitions.md)
- [Fact Objects and Data Flow](#fact-objects-and-data-flow.md)
- [Detailed Rule Implementation](#detailed-rule-implementation.md)
- [1. High Degradation Pit Stop Rule](#1-high-degradation-pit-stop-rule.md)
- [2. Stint Extension Recommendation Rule](#2-stint-extension-recommendation-rule.md)
- [3. Early Degradation Warning Rule](#3-early-degradation-warning-rule.md)
- [4. Predicted High Degradation Alert Rule](#4-predicted-high-degradation-alert-rule.md)
- [Threshold Determination](#threshold-determination.md)
- [Integration with Strategy Engine](#integration-with-strategy-engine.md)
- [Testing Functions](#testing-functions.md)
- [Single Driver Test](#single-driver-test.md)
- [Multi-Driver Test](#multi-driver-test.md)
- [Visualization Tools](#visualization-tools.md)
- [Example Output](#example-output.md)
- [Relationship to Other Systems](#relationship-to-other-systems.md)