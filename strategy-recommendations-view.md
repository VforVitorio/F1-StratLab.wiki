# Strategy Recommendations View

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

# Strategy Recommendations View

- [scripts/app/assets/style.css](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/assets/style.css)
- [scripts/app/components/recommendations\_module/\_\_init\_\_.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_module/__init__.py)
- [scripts/app/components/recommendations\_module/optimal\_strategy\_generator.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_module/optimal_strategy_generator.py)
- [scripts/app/components/recommendations\_module/recommendations\_helpers.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_module/recommendations_helpers.py)
- [scripts/app/components/recommendations\_module/strategy\_comparator.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_module/strategy_comparator.py)
- [scripts/app/components/recommendations\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_view.py)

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

## Purpose and Scope

The Strategy Recommendations View is a critical component of the F1 Strategy Manager dashboard that presents AI-powered race strategy recommendations to users. This view enables teams to analyze, filter, and visualize strategic recommendations generated by the expert system, explore optimal strategy plans, and compare alternative approaches. For information about the underlying expert system that generates these recommendations, see [Expert System](VforVitorio/F1_Strat_Manager/5-expert-system.md) and [Integrated Rule Engine](VforVitorio/F1_Strat_Manager/5.4-integrated-rule-engine.md).

## Component Overview

This component serves as the primary interface for interacting with the strategy recommendations generated by the expert system. It processes recommendation data, provides filtering capabilities, and offers multiple visualizations to help users understand and evaluate potential race strategies.

```
```

## Main Components

### 1. Statistics Dashboard

The top section displays key metrics of the recommendations:

- Total number of recommendations
- Number of unique action types
- Average confidence score
- Maximum priority level

```
```

### 2. Filtering and Sorting Controls

The view provides extensive filtering capabilities:

- Confidence threshold slider
- Priority level multiselect
- Race phase filtering
- Sorting options (lap-based, confidence-based, or priority-based)

The filters affect all visualizations and cards displayed below.

### 3. Visualization Components

#### 3.1 Recommendation Timeline

A scatter plot visualization where:

- X-axis represents lap numbers
- Y-axis represents different recommendation types
- Point size represents confidence level
- Color represents action type

This timeline provides a race-wide overview of when different recommendations are triggered.

```
```

#### 3.2 Distribution Charts

Two charts that show:

1. **Priority Distribution** - Pie chart showing the distribution of recommendations by priority level
2. **Confidence Distribution** - Histogram showing the distribution of confidence scores

These visualizations help users understand the overall characteristics of the recommendations dataset.

### 4. Recommendation Cards

Detailed cards displaying specific recommendation information:

- Action type and lap number
- Explanation text
- Confidence score and priority level
- Rule that fired the recommendation
- Additional context (tire compound, race phase)
- Simulation capability for impact analysis

The cards can be viewed in two modes:

- Grouped by action type
- Chronological view (sorted by lap number)

## Optimal Strategy Generation

The view includes functionality to generate an optimal race strategy by selecting a compatible subset of recommendations. The algorithm resolves conflicts between incompatible actions that occur within a short time span.

```
```

### Conflict Resolution Logic

The optimal strategy generator identifies and resolves conflicts using an incompatibility matrix. Actions that are mutually exclusive (like pit\_stop and extend\_stint) cannot both be included if they occur within 2 laps of each other. The algorithm prioritizes recommendations based on:

1. Lap number (ascending)
2. Priority (descending)
3. Confidence (descending)

It ensures at least one pit stop is included in the final strategy, even if it needs to be added separately.

### Strategy Visualizations

The optimal strategy is visualized through:

1. **Step Chart** - Shows the sequence of actions across laps
2. **Swimlane Chart** - Displays actions organized by type across laps
3. **Summary Table** - Tabular data with all recommendation details

## Strategy Comparison

The strategy comparison section allows users to compare different strategy approaches:

1. **Optimal Strategy** - Balanced approach based on priority, confidence, and timing
2. **Aggressive Strategy** - Higher priority actions earlier in the race
3. **Conservative Strategy** - Lower priority actions later in the race

```
```

### Key Comparison Metrics

The comparison extracts and displays:

- First pit stop lap
- Number of pit stops
- Shortest and longest stint durations
- Action counts by type
- Total number of actions
- Action sequence visualization

These metrics help teams evaluate the trade-offs between aggressive and conservative approaches.

### Alternative Strategy Generation

The component can generate alternative strategies using modified selection algorithms:

1. **Aggressive Strategy** - Prioritizes:

   - Highest priority actions
   - Earliest intervention
   - Higher confidence scores

2. **Conservative Strategy** - Prioritizes:

   - Lowest priority actions
   - Later interventions
   - Higher confidence scores

Both alternatives use the same conflict resolution approach as the optimal strategy but with different sorting priorities.

## Data Flow and Integration

The Strategy Recommendations View integrates with other components in the F1 Strategy Manager system:

```
```

The view receives recommendation data from the expert system, processes it using helper functions, generates optimal strategies, and renders the UI components through Streamlit.

## Styling and Visual Design

The component uses custom CSS styling defined in the application's style.css file for:

- Stat cards
- Recommendation cards
- Charts and visualizations
- Filters and controls

The styling follows a dark theme with consistent color coding for different action types.

| Action Type             | Color Code |
| ----------------------- | ---------- |
| pit\_stop               | #FF5733    |
| extend\_stint           | #33FF57    |
| prepare\_pit            | #5733FF    |
| perform\_undercut       | #33FFEC    |
| defensive\_pit          | #FF33EB    |
| prioritize\_pit         | #FFBD33    |
| prepare\_rain\_tires    | #3385FF    |
| reevaluate\_pit\_window | #FF3333    |
| recovery\_push          | #FCFF33    |
| push\_strategy          | #33FFBD    |
| perform\_overcut        | #BD33FF    |
| consider\_pit           | #FF8833    |
| adjust\_pit\_window     | #33FFC1    |

### On this page

- [Strategy Recommendations View](#strategy-recommendations-view.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [Component Overview](#component-overview.md)
- [Main Components](#main-components.md)
- [1. Statistics Dashboard](#1-statistics-dashboard.md)
- [2. Filtering and Sorting Controls](#2-filtering-and-sorting-controls.md)
- [3. Visualization Components](#3-visualization-components.md)
- [3.1 Recommendation Timeline](#31-recommendation-timeline.md)
- [3.2 Distribution Charts](#32-distribution-charts.md)
- [4. Recommendation Cards](#4-recommendation-cards.md)
- [Optimal Strategy Generation](#optimal-strategy-generation.md)
- [Conflict Resolution Logic](#conflict-resolution-logic.md)
- [Strategy Visualizations](#strategy-visualizations.md)
- [Strategy Comparison](#strategy-comparison.md)
- [Key Comparison Metrics](#key-comparison-metrics.md)
- [Alternative Strategy Generation](#alternative-strategy-generation.md)
- [Data Flow and Integration](#data-flow-and-integration.md)
- [Styling and Visual Design](#styling-and-visual-design.md)