# Integrated Rule Engine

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

# Integrated Rule Engine

- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)
- [scripts/app/app\_modules/agent/N01\_agent\_setup.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N01_agent_setup.py)
- [scripts/app/app\_modules/agent/N02\_degradation\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N02_degradation_time_rules.py)
- [scripts/app/app\_modules/agent/N03\_lap\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N03_lap_time_rules.py)
- [scripts/app/app\_modules/agent/N04\_nlp\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N04_nlp_rules.py)
- [scripts/app/app\_modules/agent/N05\_gap\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N05_gap_rules.py)
- [scripts/app/app\_modules/agent/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py)
- [scripts/app/components/strategy\_overview.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/strategy_overview.py)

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

The Integrated Rule Engine is the central component of the F1 Strategy Manager that combines all specialized rule systems into a unified decision-making framework. It integrates separate rule engines for tire degradation, lap time prediction, gap analysis, and radio communication analysis, while providing sophisticated conflict resolution capabilities to ensure consistent and coherent strategy recommendations.

For information about specific rule systems, see [Degradation Rules](VforVitorio/F1_Strat_Manager/5.1-degradation-rules.md), [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md), and [Radio Message Rules](VforVitorio/F1_Strat_Manager/5.3-radio-message-rules.md).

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

## Architecture Overview

The Integrated Rule Engine follows a multiple inheritance pattern where the main `F1CompleteStrategyEngine` class inherits from all specialized rule engines. This allows the integrated engine to access and utilize rules from all domains while providing enhanced coordination and conflict resolution.

```
```

- [scripts/IS\_agent/N06\_rule\_merging.ipynb122-133](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L122-L133)
- [scripts/app/app\_modules/agent/N06\_rule\_merging.py78-89](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L78-L89)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb281-357](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L281-L357)

## Fact Types and Knowledge Representation

The rule engine operates on various fact types that represent different aspects of race strategy. These facts are created from raw data and serve as the input to the rule engine.

```
```

- [scripts/app/app\_modules/agent/N01\_agent\_setup.py14-102](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N01_agent_setup.py#L14-L102)
- [scripts/app/app\_modules/agent/N06\_rule\_merging.py238-431](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L238-L431)

## Core Components

### F1CompleteStrategyEngine Class

The `F1CompleteStrategyEngine` class is the central component that inherits from all specialized rule engines and adds conflict resolution capabilities.

Key features:

- **Multiple Inheritance**: Inherits all rules from specialized engines
- **Active Systems Tracking**: Monitors which rule systems have fired rules
- **Enhanced Recommendation Processing**: Adds conflict resolution to recommendations

```
```

- [scripts/app/app\_modules/agent/N06\_rule\_merging.py78-101](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L78-L101)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb129-144](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L129-L144)

### Active Systems Tracking

The integrated engine tracks which specialized rule systems have fired rules. This information is valuable for:

- Debugging which parts of the system are active
- Providing context for recommendations
- Understanding the basis for strategic decisions

```
```

- [scripts/app/app\_modules/agent/N06\_rule\_merging.py217-235](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L217-L235)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb264-283](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L264-L283)

## Conflict Resolution Mechanism

A key feature of the integrated engine is its ability to resolve conflicting recommendations. This is critical in F1 strategy where different data sources might suggest contradictory actions.

### Conflict Resolution Process

```
```

- [scripts/app/app\_modules/agent/N06\_rule\_merging.py102-144](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L102-L144)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb145-192](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L145-L192)

### Conflicting Action Pairs

The engine defines specific pairs of actions that are considered mutually exclusive:

| Action Pair                            | Conflict Reason                                      |
| -------------------------------------- | ---------------------------------------------------- |
| `extend_stint` + `pit_stop`            | Cannot extend stint and pit at the same time         |
| `extend_stint` + `prioritize_pit`      | Cannot extend stint and prioritize pitting           |
| `extend_stint` + `defensive_pit`       | Cannot extend stint and make a defensive pit         |
| `extend_stint` + `consider_pit`        | Cannot extend stint and consider pitting             |
| `prepare_pit` + `pit_stop`             | No need to prepare if immediate pit is recommended   |
| `prepare_pit` + `prioritize_pit`       | No need to prepare if prioritized pit is recommended |
| `perform_undercut` + `perform_overcut` | Cannot do undercut and overcut simultaneously        |

When conflicting recommendations are detected, the engine selects the one with higher priority and confidence.

- [scripts/app/app\_modules/agent/N06\_rule\_merging.py165-178](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L165-L178)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb214-228](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L214-L228)

## Fact Transformation Pipeline

The integrated engine requires properly formatted facts. The `transform_all_facts` function serves as a comprehensive pipeline for converting raw data into facts.

```
```

- [scripts/app/app\_modules/agent/N06\_rule\_merging.py238-431](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L238-L431)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb366-431](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L366-L431)

## Complete Strategy Analysis Pipeline

The `analyze_strategy` function provides an end-to-end pipeline for F1 strategy analysis. It integrates all components of the system:

1. **Data Loading**: Loads data from various sources
2. **Fact Transformation**: Converts data into facts for the rule engine
3. **Rule Execution**: Runs the integrated rule engine
4. **Recommendation Generation**: Produces prioritized strategy recommendations

```
```

- [scripts/app/app\_modules/agent/N06\_rule\_merging.py522-639](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L522-L639)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py522-639](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L522-L639)

## Example Usage

The Integrated Rule Engine can be used through the `analyze_strategy` function, which provides a complete pipeline from raw data to strategy recommendations:

```
```

The output is a list of prioritized strategy recommendations that have been processed through the conflict resolution mechanism:

```
Recommendation 1:
  Action: pit_stop
  Confidence: 0.85
  Priority: 3
  Explanation: Tire performance cliff detected. Model predicts 0.75s slowdown...

Recommendation 2:
  Action: defensive_pit
  Confidence: 0.80
  Priority: 2
  Explanation: Defensive pit stop strongly recommended in mid stint...
```

- [scripts/app/app\_modules/agent/N06\_rule\_merging.py522-639](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L522-L639)
- [scripts/app/components/strategy\_overview.py7-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/strategy_overview.py#L7-L42)

## Integration with UI

The Integrated Rule Engine is accessed from the Streamlit dashboard via components that call the `analyze_strategy` function or related utilities:

```
```

In the Streamlit dashboard, the "Run Strategy Analysis for All Drivers" button triggers the integrated rule engine for all drivers, generating comprehensive strategy recommendations that are displayed in the UI.

- [scripts/app/components/strategy\_overview.py7-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/strategy_overview.py#L7-L42)

## Best Practices for Extending the Rule Engine

1. **Maintaining Rule System Separation**: Keep specialized rules in their respective classes to maintain modularity.

2. **Naming Convention for Rules**: Use consistent prefixes for rule names (e.g., `high_degradation_*`) to ensure proper rule system tracking.

3. **Consistent Recommendation Structure**: All recommendations should include `action`, `confidence`, `explanation`, and `priority` for proper conflict resolution.

4. **Updating Conflict Pairs**: When adding new action types, update the `conflicting_pairs` list in `_resolve_conflicts` to define their relationships with existing actions.

5. **Fact Validation**: Always validate facts before declaring them to the engine to avoid schema validation errors.

- [scripts/app/app\_modules/agent/N06\_rule\_merging.py102-214](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L102-L214)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb147-264](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L147-L264)

## Conclusion

The Integrated Rule Engine is the cornerstone of the F1 Strategy Manager, providing a unified framework for evaluating diverse sources of race information and generating coherent strategy recommendations. By combining specialized rule systems with sophisticated conflict resolution, it enables comprehensive strategy analysis that considers tire degradation, lap times, gaps between cars, and radio communications. The modular architecture allows for easy extension with new rule systems while maintaining a consistent recommendation framework.

### On this page

- [Integrated Rule Engine](#integrated-rule-engine.md)
- [Architecture Overview](#architecture-overview.md)
- [Fact Types and Knowledge Representation](#fact-types-and-knowledge-representation.md)
- [Core Components](#core-components.md)
- [F1CompleteStrategyEngine Class](#f1completestrategyengine-class.md)
- [Active Systems Tracking](#active-systems-tracking.md)
- [Conflict Resolution Mechanism](#conflict-resolution-mechanism.md)
- [Conflict Resolution Process](#conflict-resolution-process.md)
- [Conflicting Action Pairs](#conflicting-action-pairs.md)
- [Fact Transformation Pipeline](#fact-transformation-pipeline.md)
- [Complete Strategy Analysis Pipeline](#complete-strategy-analysis-pipeline.md)
- [Example Usage](#example-usage.md)
- [Integration with UI](#integration-with-ui.md)
- [Best Practices for Extending the Rule Engine](#best-practices-for-extending-the-rule-engine.md)
- [Conclusion](#conclusion.md)