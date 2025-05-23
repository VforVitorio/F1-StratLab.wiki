# Sentiment and Intent Analysis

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

# Sentiment and Intent Analysis

- [scripts/NLP\_radio\_processing/N00\_data\_labeling.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N00_data_labeling.ipynb)
- [scripts/NLP\_radio\_processing/N02\_sentiment\_analysis\_vader.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N02_sentiment_analysis_vader.ipynb)
- [scripts/NLP\_radio\_processing/N03\_bert\_sentiment.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N03_bert_sentiment.ipynb)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py)
- [scripts/NLP\_radio\_processing/images/The-RoBERTa-model-architecture.jpg](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/images/The-RoBERTa-model-architecture.jpg)

This page explains the Natural Language Processing (NLP) system for analyzing team radio communications in Formula 1 races. The system extracts sentiment, intent, and entity information from radio messages exchanged between drivers and race engineers, providing structured data for strategic decision-making. For information about the full NLP pipeline including radio transcription and named entity recognition, see [NLP Pipeline](VforVitorio/F1_Strat_Manager/4-nlp-pipeline.md).

## Overview

The sentiment and intent analysis system transforms unstructured team radio messages into actionable data that feeds into the F1 Strategy Engine. This enables the strategy system to incorporate communications data alongside telemetry and timing information when making recommendations.

```
```

- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py36-76](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L36-L76)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py53-76](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py#L53-L76)

## Sentiment Analysis Model

The system uses a fine-tuned RoBERTa-base model to classify radio messages into three sentiment categories: positive, neutral, and negative. This sentiment information helps the strategy engine understand the emotional context of communications, which can inform decisions about driver management and race approach.

### Model Architecture

RoBERTa (Robustly Optimized BERT Pretraining Approach) was selected for its superior performance on sentiment analysis tasks and ability to understand domain-specific language like F1 radio communications.

```
```

- [scripts/NLP\_radio\_processing/N03\_bert\_sentiment.ipynb46-86](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N03_bert_sentiment.ipynb#L46-L86)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py34-109](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py#L34-L109)

### Model Training

The sentiment model was fine-tuned on a dataset of 530 manually labeled F1 radio messages with the following distribution:

| Sentiment | Count | Percentage |
| --------- | ----- | ---------- |
| Neutral   | 379   | 71.5%      |
| Negative  | 101   | 19.1%      |
| Positive  | 50    | 9.4%       |

The model was trained using a cross-entropy loss function with class weighting to handle the class imbalance. The training process involved:

1. Splitting data into train (70%), validation (15%), and test (15%) sets
2. Tokenizing with a maximum sequence length of 128 tokens
3. Fine-tuning the pre-trained RoBERTa-base model
4. Early stopping based on validation loss

- [scripts/NLP\_radio\_processing/N03\_bert\_sentiment.ipynb202-211](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N03_bert_sentiment.ipynb#L202-L211)
- [scripts/NLP\_radio\_processing/N03\_bert\_sentiment.ipynb303-337](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N03_bert_sentiment.ipynb#L303-L337)
- [scripts/NLP\_radio\_processing/N00\_data\_labeling.ipynb482-483](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N00_data_labeling.ipynb#L482-L483)

### Prediction Function

The model uses the following function to predict sentiment from text:

```
```

- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py243-289](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L243-L289)

## Intent Classification

The intent classification model categorizes radio messages based on their communicative purpose, using a fine-tuned RoBERTa-large model.

### Intent Categories

The system recognizes five distinct intent types:

| Intent Type | Description                           | Example                        |
| ----------- | ------------------------------------- | ------------------------------ |
| INFORMATION | Factual updates about race conditions | "Hamilton is 2 seconds behind" |
| PROBLEM     | Messages indicating issues            | "My left wing is broken"       |
| ORDER       | Direct instructions to the driver     | "Box this lap for softs"       |
| WARNING     | Alerts about potential issues         | "Watch your fuel consumption"  |
| QUESTION    | Queries requiring driver input        | "How are the tyres feeling?"   |

- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py90-116](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py#L90-L116)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py90-91](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L90-L91)

### Model Implementation

The intent classifier uses the same architectural approach as the sentiment model but with RoBERTa-large as the base model for improved performance on this more complex task:

```
```

- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py167-206](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L167-L206)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py296-340](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L296-L340)

## Integrated Radio Analysis Pipeline

The system combines sentiment analysis, intent classification, and named entity recognition into a unified pipeline to extract comprehensive information from each radio message.

### Pipeline Architecture

```
```

- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py343-411](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L343-L411)

### Output Format

The pipeline generates a standardized JSON output containing the original message and complete analysis:

```
```

- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py387-406](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L387-L406)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py61-76](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py#L61-L76)

## Integration with Strategy Engine

The sentiment and intent analysis system feeds directly into the F1 Strategy Engine, providing critical context for strategic decision-making during races.

```
```

- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py436-476](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L436-L476)

### Key Use Cases

Radio analysis enhances strategic decision-making in several key ways:

1. **Driver Mood Detection**: Sentiment analysis identifies driver stress or confidence levels, allowing appropriate strategy adjustments

2. **Action Prioritization**: Intent classification distinguishes between urgent orders and routine information

3. **Information Extraction**: Entity recognition pulls out specific information like track conditions or technical issues

4. **Competitor Intelligence**: Analysis of team radio from other drivers can reveal strategy intentions

- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py15-35](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py#L15-L35)

## Model Loading and Inference

The system defines utility functions to load and run inference with the trained models:

### Model Loading

The `load_sentiment_model()`, `load_intent_model()`, and `load_bert_ner_model()` functions handle model loading with appropriate configurations:

```
```

- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py125-162](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L125-L162)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py169-206](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L169-L206)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py213-238](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L213-L238)

### Prediction Process

The overall prediction process is streamlined through the `analyze_radio_message()` function:

```
```

- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py343-411](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L343-L411)

## Audio Transcription Integration

For live audio feeds, the system can directly transcribe radio messages using Whisper before performing analysis:

```
```

- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py413-432](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L413-L432)

### On this page

- [Sentiment and Intent Analysis](#sentiment-and-intent-analysis.md)
- [Overview](#overview.md)
- [Sentiment Analysis Model](#sentiment-analysis-model.md)
- [Model Architecture](#model-architecture.md)
- [Model Training](#model-training.md)
- [Prediction Function](#prediction-function.md)
- [Intent Classification](#intent-classification.md)
- [Intent Categories](#intent-categories.md)
- [Model Implementation](#model-implementation.md)
- [Integrated Radio Analysis Pipeline](#integrated-radio-analysis-pipeline.md)
- [Pipeline Architecture](#pipeline-architecture.md)
- [Output Format](#output-format.md)
- [Integration with Strategy Engine](#integration-with-strategy-engine.md)
- [Key Use Cases](#key-use-cases.md)
- [Model Loading and Inference](#model-loading-and-inference.md)
- [Model Loading](#model-loading.md)
- [Prediction Process](#prediction-process.md)
- [Audio Transcription Integration](#audio-transcription-integration.md)