# Expert System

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

# Expert System

- [scripts/IS\_agent/N01\_agent\_setup.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N01\_agent\_setup.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N01_agent_setup.py)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)

The F1 Strategy Manager's Expert System is a rule-based decision-making component that evaluates race telemetry, prediction model outputs, and team radio communications to generate strategic recommendations for Formula 1 racing. This page documents the architecture, components, and operation of the Expert System, which serves as the analytical core of the strategy platform.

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

For information on the machine learning models that feed into this system, see [Machine Learning Models](VforVitorio/F1_Strat_Manager/3-machine-learning-models.md). For details on the specific rule types implemented, see [Degradation Rules](VforVitorio/F1_Strat_Manager/5.1-degradation-rules.md), [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md), [Radio Message Rules](VforVitorio/F1_Strat_Manager/5.3-radio-message-rules.md), and [Integrated Rule Engine](VforVitorio/F1_Strat_Manager/5.4-integrated-rule-engine.md).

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

## Expert System Architecture

The Expert System is built on the Experta library, which implements the RETE algorithm for efficient rule matching. The system follows a declarative programming paradigm where race conditions and strategy decisions are expressed as pattern-matching rules operating on a knowledge base of facts.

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

- [scripts/IS\_agent/N06\_rule\_merging.ipynb128-284](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L128-L284)
- [scripts/IS\_agent/N01\_agent\_setup.ipynb438-488](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb#L438-L488)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py78-235](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L78-L235)

### Core Components and Data Flow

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

The Expert System processes data through several stages before producing recommendations:

```
```

- [scripts/IS\_agent/N06\_rule\_merging.ipynb514-691](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L514-L691)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py238-431](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L238-L431)

## Fact Classes

The Expert System operates on a set of well-defined fact classes that represent different aspects of race state and analysis:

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

| Fact Class               | Purpose                 | Key Fields                                                                               |
| ------------------------ | ----------------------- | ---------------------------------------------------------------------------------------- |
| `TelemetryFact`          | Car performance data    | `lap_time`, `predicted_lap_time`, `tire_age`, `compound_id`, `position`, `driver_number` |
| `DegradationFact`        | Tire condition          | `degradation_rate`, `predicted_rates`, `previous_rates`                                  |
| `GapFact`                | Gaps to other cars      | `gap_ahead`, `gap_behind`, `in_undercut_window`, `consistent_gap_ahead_laps`             |
| `RadioFact`              | NLP-analyzed team radio | `sentiment`, `intent`, `entities` (WEATHER, PIT\_CALL, etc.)                             |
| `RaceStatusFact`         | Overall race state      | `lap`, `total_laps`, `race_phase` (start/mid/end), `track_status`                        |
| `StrategyRecommendation` | Generated advice        | `action`, `confidence`, `explanation`, `priority`                                        |

The fact classes form the data model that rules operate on, with each rule pattern-matching against specific fact attributes.

```
```

- [scripts/IS\_agent/N01\_agent\_setup.ipynb284-417](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb#L284-L417)
- [scripts/IS\_agent/utils/N01\_agent\_setup.py14-101](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N01_agent_setup.py#L14-L101)

## Specialized Rule Systems

The Expert System is modularized into four specialized rule systems, each focusing on a specific aspect of race strategy:

### Degradation Rules System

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

Evaluates tire performance and degradation patterns to recommend pit stops or stint extensions. Key rules include:

- `high_degradation_pit_stop`: Triggers when degradation rates exceed safe thresholds
- `stint_extension_recommendation`: Suggests extending stint when tires perform better than expected
- `early_degradation_warning`: Provides early warnings for preparing pit stops

### Lap Time Rules System

Analyzes current and predicted lap times to identify performance patterns. Key rules include:

- `optimal_performance_window`: Identifies periods of peak performance for push strategies
- `performance_cliff_detection`: Detects sudden performance drops requiring immediate action
- `post_traffic_recovery`: Suggests recovery strategies after being in traffic

### Radio Analysis Rules System

Interprets team radio messages using NLP for strategic insights. Key rules include:

- `grip_issue_response`: Responds to driver reports of grip problems
- `weather_information_adjustment`: Adjusts strategy based on weather reports
- `incident_reaction`: Adapts to incidents reported on track

### Gap Analysis Rules System

Examines the gaps between cars to identify strategic opportunities. Key rules include:

- `undercut_opportunity`: Identifies potential for undercutting competitors
- `defensive_pit_stop`: Suggests defensive pit strategies when under threat
- `strategic_overcut`: Recommends overcut strategies in appropriate conditions

- [scripts/IS\_agent/N06\_rule\_merging.ipynb274-283](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L274-L283)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py227-235](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L227-L235)

## Integrated Strategy Engine

The `F1CompleteStrategyEngine` class inherits from all specialized rule systems, creating a comprehensive strategy engine that can apply rules from any domain. This integrated approach allows for holistic race strategy evaluation.

```
```

The integrated engine also tracks which specialized systems are active during each analysis:

```
```

This tracking helps with conflict resolution and understanding which aspects of the strategy are most influential.

- [scripts/IS\_agent/N06\_rule\_merging.ipynb129-146](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L129-L146)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py90-101](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L90-L101)

## Conflict Resolution

A key feature of the `F1CompleteStrategyEngine` is its ability to resolve conflicting recommendations. When multiple rules fire and suggest contradictory actions, the conflict resolution system determines the optimal strategy.

```
```

The conflict resolution follows these steps:

1. Group recommendations by driver number

2. For each driver's recommendations:

   - Identify conflicting action pairs (e.g., can't both extend stint and pit)
   - For each conflict, compare priority and confidence values
   - Select the recommendation with higher priority/confidence
   - Enhance the explanation of selected recommendations

This approach ensures that drivers receive consistent, logical strategy advice even when multiple rules are triggered.

- [scripts/IS\_agent/N06\_rule\_merging.ipynb152-264](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L152-L264)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py102-215](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L102-L215)

## Data Transformation

Before rules can be applied, raw data must be transformed into fact objects. The `transform_all_facts()` function converts various data sources into fact instances:

1. **Tire prediction data**: Converted to `DegradationFact` and `TelemetryFact`
2. **Lap time prediction data**: Primarily affects `TelemetryFact`
3. **Gap data**: Transformed into `GapFact` with consistency metrics
4. **Radio analysis**: Converted to `RadioFact`
5. **Race status**: Creates `RaceStatusFact`

Each transformation handles error conditions and ensures data consistency before creating fact objects.

- [scripts/IS\_agent/N06\_rule\_merging.ipynb514-691](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L514-L691)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py238-431](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L238-L431)

## End-to-End System Operation

The complete operation of the Expert System typically follows this sequence:

```
```

The `analyze_strategy()` function in [scripts/IS\_agent/utils/N06\_rule\_merging.py522-639](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L522-L639) orchestrates this process, providing a complete pipeline from raw data to strategic recommendations.

## Expert System Implementation and Integration

The Expert System is implemented across several Python files with the core components being:

1. **Base Engine and Facts**: Defined in [scripts/IS\_agent/utils/N01\_agent\_setup.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N01_agent_setup.py)

2. **Specialized Rule Systems**: Defined in separate modules:

   - [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py)
   - [scripts/IS\_agent/utils/N03\_lap\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N03_lap_time_rules.py)
   - [scripts/IS\_agent/utils/N04\_nlp\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py)
   - [scripts/IS\_agent/utils/N05\_gap\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N05_gap_rules.py)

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

3. **Integrated Engine**: Defined in [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)

The system is designed for flexibility, allowing it to be used with different data sources and in various contexts. It can be run on historical race data for analysis or in real-time during races to provide ongoing strategic guidance.

- [scripts/IS\_agent/N06\_rule\_merging.ipynb1-12](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L1-L12)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py1-11](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L1-L11)

## Strategic Actions and Prioritization

The Expert System generates recommendations with the following key action types:

| Action Type          | Description                 | Source Rule System   |
| -------------------- | --------------------------- | -------------------- |
| `pit_stop`           | Immediate pit stop needed   | Degradation/Lap Time |
| `extend_stint`       | Continue on current tires   | Degradation          |
| `prepare_pit`        | Begin preparations for pit  | Degradation          |
| `consider_pit`       | Evaluate pit stop options   | Degradation          |
| `push_strategy`      | Increase pace for advantage | Lap Time             |
| `recovery_push`      | Push after traffic          | Lap Time             |
| `prioritize_pit`     | Urgent pit stop             | Radio                |
| `prepare_rain_tires` | Ready for weather change    | Radio                |
| `perform_undercut`   | Pit early to pass           | Gap                  |
| `defensive_pit`      | Pit to defend position      | Gap                  |
| `perform_overcut`    | Stay out longer to pass     | Gap                  |

Each recommendation includes:

- **Action**: What to do
- **Confidence**: How certain the system is (0.0-1.0)
- **Explanation**: Human-readable justification
- **Priority**: Urgency level (higher = more urgent)

The `get_recommendations()` method sorts recommendations by priority and confidence, ensuring the most important actions are considered first.

- [scripts/IS\_agent/N01\_agent\_setup.ipynb438-488](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb#L438-L488)
- [scripts/IS\_agent/utils/N01\_agent\_setup.py104-153](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N01_agent_setup.py#L104-L153)

## Benefits of the Expert System Approach

The Expert System offers several advantages for F1 strategy management:

1. **Explainability**: Rules provide clear explanations for recommendations
2. **Integration of Diverse Inputs**: Combines numerical data with natural language information
3. **Domain Knowledge Encoding**: Captures F1 strategic expertise in explicit rules
4. **Conflict Management**: Resolves contradictory advice through principled prioritization
5. **Modularity**: Specialized rule systems can be developed and maintained independently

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

These characteristics make the Expert System an ideal complement to the machine learning models, combining data-driven predictions with expert knowledge.

- [scripts/IS\_agent/N01\_agent\_setup.ipynb120-131](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb#L120-L131)

### On this page

- [Expert System](#expert-system.md)
- [Expert System Architecture](#expert-system-architecture.md)
- [Core Components and Data Flow](#core-components-and-data-flow.md)
- [Fact Classes](#fact-classes.md)
- [Specialized Rule Systems](#specialized-rule-systems.md)
- [Degradation Rules System](#degradation-rules-system.md)
- [Lap Time Rules System](#lap-time-rules-system.md)
- [Radio Analysis Rules System](#radio-analysis-rules-system.md)
- [Gap Analysis Rules System](#gap-analysis-rules-system.md)
- [Integrated Strategy Engine](#integrated-strategy-engine.md)
- [Conflict Resolution](#conflict-resolution.md)
- [Data Transformation](#data-transformation.md)
- [End-to-End System Operation](#end-to-end-system-operation.md)
- [Expert System Implementation and Integration](#expert-system-implementation-and-integration.md)
- [Strategic Actions and Prioritization](#strategic-actions-and-prioritization.md)
- [Benefits of the Expert System Approach](#benefits-of-the-expert-system-approach.md)