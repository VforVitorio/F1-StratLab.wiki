# /VforVitorio/F1_Strat_Manager/6-developer-guide

# /VforVitorio/F1_Strat_Manager/6-developer-guide

Developer Guide | VforVitorio/F1\_Strat\_Manager | 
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

# Developer Guide

Relevant source files

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)

This guide provides comprehensive information for developers who want to extend or modify the F1 Strategy Manager system. It covers the system architecture, development environment setup, key components, extension patterns, and integration guidelines. For information about system installation and user setup, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md).

## System Architecture

The F1 Strategy Manager is built with a modular architecture that processes race data through several stages to generate strategic recommendations.

### High-Level Architecture

```
```

Sources: [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py) [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)

### Directory Structure

```
```

Sources: [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py) [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)

## Development Environment Setup

### Prerequisites

- Python 3.10+
- CUDA-compatible GPU (optional, for model training)
- Git

### Setting Up the Development Environment

1. Clone the repository:

```
```

2. Create and activate a virtual environment:

```
```

3. Install dependencies:

```
```

4. Create necessary output directories (if not present):

```
```

Sources: [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md) [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)

## Core Components

### Main Application Structure

The application entry point is `app.py`, which handles navigation between different views and manages session state:

```
```

Key sections in the code:

- Session state initialization: [scripts/app/app.py34-46](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L34-L46)
- Navigation routing: [scripts/app/app.py70-86](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L70-L86)
- Data loading function: [scripts/app/app.py127-156](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L127-L156)
- View routing logic: [scripts/app/app.py170-320](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L170-L320)

Sources: [scripts/app/app.py1-54](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L1-L54) [scripts/app/app.py60-92](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L60-L92)

### Data Processing Pipeline

The `processing.py` module contains the core data transformation functions:

```
```

Key functions:

- `get_processed_race_data()`: Processes raw telemetry with fuel adjustment and degradation metrics
- `get_processed_gap_data()`: Processes gap data and calculates consistency metrics
- `get_lap_time_predictions()`: Runs the lap time prediction model
- `calculate_gap_consistency()`: Identifies consistent gap patterns for strategic opportunities

Sources: [scripts/app/utils/processing.py67-171](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L67-L171) [scripts/app/utils/processing.py172-343](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L172-L343)

### Visualization Utilities

The `visualization.py` module provides plotting functions for different data aspects:

| Function Name                               | Description                                 | Usage Example                   |
| ------------------------------------------- | ------------------------------------------- | ------------------------------- |
| `st_plot_degradation_rate()`                | Creates tire degradation rate visualization | Used in degradation\_view\.py   |
| `st_plot_regular_vs_adjusted_degradation()` | Compares raw and fuel-adjusted degradation  | Used in degradation\_view\.py   |
| `st_plot_speed_vs_tire_age()`               | Shows speed changes over tire life          | Used in degradation\_view\.py   |
| `st_plot_gap_evolution()`                   | Displays gap changes over laps              | Used in gap\_analysis\_view\.py |
| `st_plot_undercut_opportunities()`          | Visualizes strategic opportunities          | Used in gap\_analysis\_view\.py |
| `st_plot_gap_consistency()`                 | Shows consistency of gaps over time         | Used in gap\_analysis\_view\.py |

Sources: [scripts/app/utils/visualization.py31-400](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py#L31-L400)

### Component Structure Pattern

UI components follow a consistent structure illustrated by the degradation\_view component:

```
```

Sources: [scripts/app/components/degradation\_view.py1-87](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py#L1-L87)

## Extending the System

### Adding a New UI Component

To add a new UI component:

1. Create a new file in `scripts/app/components/`:

```
```

2. Add the new component to `app.py`:

```
```

Sources: [scripts/app/app.py70-86](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L70-L86) [scripts/app/app.py170-220](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L170-L220)

### Adding a New Visualization Function

To add a new visualization function to `visualization.py`:

```
```

Sources: [scripts/app/utils/visualization.py31-74](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py#L31-L74) [scripts/app/utils/visualization.py260-310](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py#L260-L310)

### Integration with Processing Pipeline

To add a new data processing function:

```
```

Then integrate into the main processing pipeline:

```
```

Sources: [scripts/app/utils/processing.py400-427](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L400-L427)

## API Reference

### Data Processing API

#### `get_processed_race_data(driver_number=None)`

Loads and processes race data, applying fuel adjustment and degradation metrics.

**Parameters:**

- `driver_number` (int, optional): Filter for a specific driver

**Returns:**

- DataFrame with processed race data

**Usage:**

```
```

#### `get_processed_gap_data(driver_number=None)`

Processes gap data with consistency metrics.

**Parameters:**

- `driver_number` (int, optional): Filter for a specific driver

**Returns:**

- DataFrame with processed gap data

**Usage:**

```
```

#### `get_lap_time_predictions(race_data, model_path=None, include_next_lap=True)`

Runs the lap time prediction model.

**Parameters:**

- `race_data` (DataFrame): Processed race data
- `model_path` (str, optional): Path to the model file
- `include_next_lap` (bool): Whether to include next lap predictions

**Returns:**

- DataFrame with lap time predictions

**Usage:**

```
```

Sources: [scripts/app/utils/processing.py115-159](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L115-L159)

### Visualization API

#### `st_plot_degradation_rate(processed_race_data, driver_number=None)`

Creates a plot of tire degradation rate.

**Parameters:**

- `processed_race_data` (DataFrame): Processed race data
- `driver_number` (int, optional): Driver number to filter for

**Returns:**

- Plotly figure object

**Usage:**

```
```

#### `st_plot_gap_evolution(gap_data, driver_number=None)`

Creates a plot of gap evolution over laps.

**Parameters:**

- `gap_data` (DataFrame): Gap data
- `driver_number` (int, optional): Driver number to filter for

**Returns:**

- Plotly figure object

**Usage:**

```
```

Sources: [scripts/app/utils/visualization.py226-310](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py#L226-L310) [scripts/app/components/degradation\_view.py44-51](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py#L44-L51)

## Integration Guide

### Data Flow Architecture

The system follows this data flow pattern:

```
```

Sources: [scripts/app/app.py127-156](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L127-L156) [scripts/app/utils/processing.py400-427](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L400-L427)

### Adding New ML Models

To integrate a new machine learning model:

1. Add your model code in an appropriate directory
2. Create a prediction function that loads and uses your model:

```
```

3. Add a processing function to prepare data for your model
4. Create visualization functions for your model's outputs

Sources: [scripts/app/utils/processing.py142-159](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L142-L159)

### Integration Patterns and Best Practices

When integrating new components, follow these patterns:

1. **Error Handling**: Use try-except blocks for all external calls and data processing

   ```
   ```

2. **Data Validation**: Always check if data exists and has the right format

   ```
   ```

3. **Modular Design**: Keep processing, visualization, and UI components separate

   ```
   Processing Module (process_data) → 
   Visualization Module (create_visualization) → 
   UI Component (render_component)
   ```

4. **Consistent Naming**: Follow the established naming patterns

   - Processing functions: `get_*`, `calculate_*`, `process_*`
   - Visualization functions: `st_plot_*`
   - UI component functions: `render_*_view`

Sources: [scripts/app/components/degradation\_view.py12-87](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py#L12-L87)

## Troubleshooting

### Common Issues

1. **Missing Data or Model Files**

   - Check that required files exist in the expected locations:

     - Model files in `outputs/week3/` and `outputs/week5/models/`
     - Data files in `outputs/week6/`

   - Use try-except blocks when loading files and provide helpful error messages

2. **Import Errors**

   - Ensure Python modules are properly installed via `requirements.txt`
   - Check the import paths in the code, especially for local modules
   - Use the fallback pattern for imports as shown in [scripts/app/utils/processing.py32-41](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L32-L41)

3. **Visualization Errors**

   - Check that input DataFrames contain the expected columns
   - Handle edge cases like empty DataFrames or missing values
   - Add input validation before creating visualizations

Sources: [scripts/app/utils/processing.py32-64](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py#L32-L64) [scripts/app/utils/visualization.py13-26](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py#L13-L26)

### Performance Optimization

1. **Data Filtering**: Filter data early in the processing pipeline

   ```
   ```

2. **Caching**: Use Streamlit's caching for expensive operations

   ```
   ```

3. **Error Handling with Fallbacks**: Provide alternatives when primary data is unavailable

   ```
   ```

Sources: [scripts/app/app.py127-156](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py#L127-L156)

### Development Workflow

1. **Testing New Components**:

   - Test components in isolation before integrating
   - Use sample data during development
   - Add print statements or `st.write()` for debugging

2. **Extending the UI**:

   - Follow existing component patterns
   - Create self-contained components
   - Handle errors and edge cases gracefully

3. **Working with the Expert System**:

   - Understand the rule-based architecture before extending
   - Test new rules with existing facts
   - Consider rule priority and potential conflicts

Sources: [scripts/app/components/degradation\_view.py42-51](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py#L42-L51)

Auto-refresh not enabled yet

Try 
### On this page

- [Developer Guide](#developer-guide.md)
- [System Architecture](#system-architecture.md)
- [High-Level Architecture](#high-level-architecture.md)
- [Directory Structure](#directory-structure.md)
- [Development Environment Setup](#development-environment-setup.md)
- [Prerequisites](#prerequisites.md)
- [Setting Up the Development Environment](#setting-up-the-development-environment.md)
- [Core Components](#core-components.md)
- [Main Application Structure](#main-application-structure.md)
- [Data Processing Pipeline](#data-processing-pipeline.md)
- [Visualization Utilities](#visualization-utilities.md)
- [Component Structure Pattern](#component-structure-pattern.md)
- [Extending the System](#extending-the-system.md)
- [Adding a New UI Component](#adding-a-new-ui-component.md)
- [Adding a New Visualization Function](#adding-a-new-visualization-function.md)
- [Integration with Processing Pipeline](#integration-with-processing-pipeline.md)
- [API Reference](#api-reference.md)
- [Data Processing API](#data-processing-api.md)
- [\`get\_processed\_race\_data(driver\_number=None)\`](#get_processed_race_datadriver_numbernone.md)
- [\`get\_processed\_gap\_data(driver\_number=None)\`](#get_processed_gap_datadriver_numbernone.md)
- [\`get\_lap\_time\_predictions(race\_data, model\_path=None, include\_next\_lap=True)\`](#get_lap_time_predictionsrace_data-model_pathnone-include_next_laptrue.md)
- [Visualization API](#visualization-api.md)
- [\`st\_plot\_degradation\_rate(processed\_race\_data, driver\_number=None)\`](#st_plot_degradation_rateprocessed_race_data-driver_numbernone.md)
- [\`st\_plot\_gap\_evolution(gap\_data, driver\_number=None)\`](#st_plot_gap_evolutiongap_data-driver_numbernone.md)
- [Integration Guide](#integration-guide.md)
- [Data Flow Architecture](#data-flow-architecture.md)
- [Adding New ML Models](#adding-new-ml-models.md)
- [Integration Patterns and Best Practices](#integration-patterns-and-best-practices.md)
- [Troubleshooting](#troubleshooting.md)
- [Common Issues](#common-issues.md)
- [Performance Optimization](#performance-optimization.md)
- [Development Workflow](#development-workflow.md)