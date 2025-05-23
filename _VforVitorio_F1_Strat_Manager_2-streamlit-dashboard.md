# /VforVitorio/F1_Strat_Manager/2-streamlit-dashboard

# /VforVitorio/F1_Strat_Manager/2-streamlit-dashboard

Streamlit Dashboard | VforVitorio/F1\_Strat\_Manager | 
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

# Streamlit Dashboard

Relevant source files

- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/components/gap\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py)
- [scripts/app/components/overview\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/overview_view.py)
- [scripts/app/components/team\_radio\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)

The Streamlit Dashboard serves as the primary user interface for the F1 Strategy Manager system. It provides an interactive environment where race engineers can analyze data, visualize insights, and receive strategic recommendations. This central hub integrates output from various subsystems including tire degradation models, gap analysis, lap time predictions, and team radio analysis.

For information about the expert system generating recommendations, see [Expert System](VforVitorio/F1_Strat_Manager/5-expert-system.md), and for details on the machine learning models powering the predictions, see [Machine Learning Models](VforVitorio/F1_Strat_Manager/3-machine-learning-models.md).

## Dashboard Architecture

The dashboard is built with Streamlit, a Python framework for creating data applications. It follows a modular design with separate components for each analysis view, connected through a central navigation system.

```
```

Sources: [scripts/app/app.py46-92](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L46-L92) [scripts/app/app.py126-156](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L126-L156)

## Navigation and User Interface

The dashboard provides a consistent navigation structure through a sidebar that allows users to switch between different analysis views. The main application file handles the routing logic and maintains the application state.

### Main Navigation Structure

The navigation is implemented as a sidebar with radio buttons for different views:

```
- Overview
- Tire Analysis
- Gap Analysis
- Lap Time Predictions
- Team Radio Analysis
- Strategy Recommendations
- Competitive Analysis
- Vision Gap Extraction
- Strategy Chat
- Export Strategy Report
```

Sources: [scripts/app/app.py67-87](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L67-L87)

### Data Selection

The sidebar also contains controls for data selection, allowing users to:

- View race information (currently fixed to "Spain 2023")
- Select a driver to analyze (from available drivers in the dataset)

When a new driver is selected, the relevant data is reloaded and processed for the selected driver.

Sources: [scripts/app/app.py94-124](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L94-L124)

## Data Flow

The dashboard implements a data flow pattern that loads, processes, and visualizes race data and strategic recommendations. Data is cached in the Streamlit session state to improve performance when navigating between views.

```
```

Sources: [scripts/app/app.py126-156](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L126-L156) [scripts/app/utils/processing.py114-156](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L114-L156)

## Main View Components

The dashboard consists of several key view components, each focusing on a specific aspect of race strategy analysis.

### Overview View

The Overview view provides a high-level summary of the race performance for the selected driver. It includes:

- Key metrics (average degradation, pit stops, final position)
- Lap time evolution chart with tire compound visualization
- Multi-driver lap time comparison

Sources: [scripts/app/components/overview\_view.py9-253](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/overview_view.py#L9-L253)

### Tire Analysis View

The Tire Analysis view focuses on tire performance and degradation throughout the race. It uses a tabbed interface to organize different analyses:

1. **Degradation Rate Analysis**: Shows how quickly tire performance degrades over time
2. **Fuel-Adjusted Analysis**: Compares raw vs. fuel-adjusted tire degradation
3. **Speed Comparison**: Analyzes how sector speeds evolve as tires age

The view uses specialized visualization functions such as `st_plot_degradation_rate()`, `st_plot_regular_vs_adjusted_degradation()`, and `st_plot_speed_vs_tire_age()`.

Sources: [scripts/app/components/degradation\_view.py12-87](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py#L12-L87) [scripts/app/utils/visualization.py31-158](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py#L31-L158)

### Gap Analysis View

The Gap Analysis view examines the gaps between cars throughout the race. It includes:

1. **Gap Evolution**: Shows how gaps to cars ahead and behind evolved during the race
2. **Undercut Opportunities**: Visualizes windows where undercut or overcut strategies were possible
3. **Gap Consistency**: Displays how consistently gaps were maintained over multiple laps
4. **Strategic Insights**: Summarizes strategic opportunities identified from gap analysis

This view helps race engineers identify strategic opportunities based on car position.

Sources: [scripts/app/components/gap\_analysis\_view.py15-139](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py#L15-L139) [scripts/app/utils/visualization.py260-399](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py#L260-L399)

### Lap Time Predictions View

This view displays predictions for future lap times based on machine learning models, helping teams anticipate performance changes. It provides:

- Visualization of predicted lap times
- Comparison between actual and predicted performance
- Fuel-adjusted lap time analysis

The predictions are generated using XGBoost models trained on historical race data.

Sources: [scripts/app/app.py192-201](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L192-L201) [scripts/app/utils/processing.py152-159](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L152-L159)

### Team Radio Analysis View

This view analyzes team radio communications for strategic insights, including:

- Radio-based strategic recommendations
- Radio message sentiment analysis
- Key communications that might impact race strategy

The system identifies radio messages that could indicate important events (weather changes, strategic decisions by competitors, etc.).

Sources: [scripts/app/components/team\_radio\_view.py7-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py#L7-L42)

### Strategy Recommendations View

This central view displays AI-generated strategy recommendations from the expert system. Engineers can review and filter recommendations based on:

- Confidence levels
- Action types
- Strategic urgency

Sources: [scripts/app/app.py211-216](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L211-L216)

### Strategy Chat Interface

A unique feature allowing engineers to ask natural language questions about race strategy. This LLM-powered interface:

- Provides conversational access to strategy insights
- Explains reasoning behind recommendations
- Allows exploration of alternative strategies

Sources: [scripts/app/app.py228-229](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L228-L229)

## Data Visualization

The dashboard heavily uses interactive visualizations to present complex race data in an intuitive format. These visualizations are implemented using Plotly and are rendered through specialized functions in the `visualization.py` file.

### Key Visualization Functions

| Function                                    | Purpose                                    | Source                                                                                                              |
| ------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| `st_plot_degradation_rate()`                | Visualizes tire degradation rates          | [visualization.py227-257](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/visualization.py#L227-L257) |
| `st_plot_regular_vs_adjusted_degradation()` | Compares raw vs. fuel-adjusted degradation | [visualization.py76-158](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/visualization.py#L76-L158)   |
| `st_plot_gap_evolution()`                   | Shows gap evolution over time              | [visualization.py260-310](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/visualization.py#L260-L310) |
| `st_plot_undercut_opportunities()`          | Highlights strategic windows               | [visualization.py313-362](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/visualization.py#L313-L362) |
| `st_plot_gap_consistency()`                 | Visualizes gap consistency metrics         | [visualization.py365-399](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/visualization.py#L365-L399) |
| `st_plot_fuel_adjusted_degradation()`       | Shows fuel-adjusted degradation data       | [visualization.py161-191](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/visualization.py#L161-L191) |

Each visualization function takes processed data and creates interactive Plotly charts that engineers can explore within the dashboard.

## Integration with Other Subsystems

The dashboard integrates with multiple subsystems to provide a comprehensive strategy management platform:

```
```

Sources: [scripts/app/utils/processing.py30-64](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L30-L64) [scripts/app/app.py8-21](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L8-L21)

## Performance Considerations

The dashboard implements several performance optimizations:

1. **Session State Caching**: Data is loaded once and cached in session state to avoid redundant processing
2. **Selective Data Loading**: Only data for the selected driver is processed when possible
3. **Error Handling**: Robust error handling prevents dashboard crashes when data is missing or models fail

Sources: [scripts/app/app.py34-46](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L34-L46) [scripts/app/app.py126-156](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L126-L156)

## Key Files and Functions

The dashboard is implemented across several key files:

| File                     | Purpose                                        |
| ------------------------ | ---------------------------------------------- |
| `app.py`                 | Main application entry point and routing logic |
| `utils/processing.py`    | Data processing functions                      |
| `utils/visualization.py` | Visualization functions                        |
| `utils/data_loader.py`   | Data loading functions                         |
| `components/*.py`        | Individual view components                     |

The modular structure allows for easy maintenance and extension of dashboard functionality.

## Conclusion

The Streamlit Dashboard provides a comprehensive interface for the F1 Strategy Manager system, integrating data from various sources and presenting it through intuitive visualizations. The dashboard connects ML models, the expert system, and raw data to deliver actionable insights for race engineers.

Future enhancements may include additional views, more advanced visualizations, and deeper integration with live data sources during races.

Auto-refresh not enabled yet

Try 
### On this page

- [Streamlit Dashboard](#streamlit-dashboard.md)
- [Dashboard Architecture](#dashboard-architecture.md)
- [Navigation and User Interface](#navigation-and-user-interface.md)
- [Main Navigation Structure](#main-navigation-structure.md)
- [Data Selection](#data-selection.md)
- [Data Flow](#data-flow.md)
- [Main View Components](#main-view-components.md)
- [Overview View](#overview-view.md)
- [Tire Analysis View](#tire-analysis-view.md)
- [Gap Analysis View](#gap-analysis-view.md)
- [Lap Time Predictions View](#lap-time-predictions-view.md)
- [Team Radio Analysis View](#team-radio-analysis-view.md)
- [Strategy Recommendations View](#strategy-recommendations-view.md)
- [Strategy Chat Interface](#strategy-chat-interface.md)
- [Data Visualization](#data-visualization.md)
- [Key Visualization Functions](#key-visualization-functions.md)
- [Integration with Other Subsystems](#integration-with-other-subsystems.md)
- [Performance Considerations](#performance-considerations.md)
- [Key Files and Functions](#key-files-and-functions.md)
- [Conclusion](#conclusion.md)