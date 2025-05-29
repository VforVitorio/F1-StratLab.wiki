# Documentation

### High-Level Architecture

```
```

### Directory Structure

```
```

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

### Data Processing Pipeline

The `processing.py` module contains the core data transformation functions:

```
```

Key functions:

- `get_processed_race_data()`: Processes raw telemetry with fuel adjustment and degradation metrics
- `get_processed_gap_data()`: Processes gap data and calculates consistency metrics
- `get_lap_time_predictions()`: Runs the lap time prediction model
- `calculate_gap_consistency()`: Identifies consistent gap patterns for strategic opportunities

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

### Component Structure Pattern

UI components follow a consistent structure illustrated by the degradation\_view component:

```
```

## Extending the System

### Adding a New UI Component

To add a new UI component:

1. Create a new file in `scripts/app/components/`:

```
```

2. Add the new component to `app.py`:

```
```

### Adding a New Visualization Function

To add a new visualization function to `visualization.py`:

```
```

### Integration with Processing Pipeline

To add a new data processing function:

```
```

Then integrate into the main processing pipeline:

```
```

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

## Integration Guide

### Data Flow Architecture

The system follows this data flow pattern:

```
```

### Adding New ML Models

To integrate a new machine learning model:

1. Add your model code in an appropriate directory
2. Create a prediction function that loads and uses your model:

```
```

3. Add a processing function to prepare data for your model
4. Create visualization functions for your model's outputs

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

### Performance Optimization

1. **Data Filtering**: Filter data early in the processing pipeline

   ```
   ```

2. **Caching**: Use Streamlit's caching for expensive operations

   ```
   ```

3. **Error Handling with Fallbacks**: Provide alternatives when primary data is unavailable