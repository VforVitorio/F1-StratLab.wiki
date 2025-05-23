# /VforVitorio/F1_Strat_Manager/5.3-radio-message-rules

# /VforVitorio/F1_Strat_Manager/5.3-radio-message-rules

Radio Message Rules | VforVitorio/F1\_Strat\_Manager | 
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

# Radio Message Rules

Relevant source files

- [scripts/IS\_agent/N03\_lap\_time\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N03_lap_time_rules.ipynb)
- [scripts/IS\_agent/N04\_nlp\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N04_nlp_rules.ipynb)
- [scripts/IS\_agent/utils/N03\_lap\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N03_lap_time_rules.py)
- [scripts/IS\_agent/utils/N04\_nlp\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py)
- [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb)
- [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb)
- [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb)

This page documents the radio message rules component of the F1 Strategy Manager system. These rules analyze natural language communications from team radio to generate strategic recommendations. For information about other rule systems, see [Degradation Rules](VforVitorio/F1_Strat_Manager/5.1-degradation-rules.md), [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md), or the complete [Integrated Rule Engine](VforVitorio/F1_Strat_Manager/5.4-integrated-rule-engine.md).

## 1. Overview

The Radio Message Rules subsystem leverages Natural Language Processing (NLP) to extract valuable strategic information from team radio communications. This component connects the qualitative driver and team feedback with the quantitative race analysis, enabling a more comprehensive strategy engine.

```
```

Sources: [scripts/IS\_agent/N04\_nlp\_rules.ipynb1-45](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N04_nlp_rules.ipynb#L1-L45) [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb1-45](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L1-L45)

## 2. NLP Pipeline Architecture

The radio message analysis pipeline transforms unstructured radio communications into structured data using a three-model approach:

1. **Sentiment Analysis**: Determines emotional tone (positive, negative, neutral)
2. **Intent Classification**: Categorizes communication purpose (ORDER, INFORMATION, etc.)
3. **Named Entity Recognition**: Extracts specific entities (actions, situations, incidents)

### 2.1. Sentiment Analysis Model

The sentiment model classifies radio messages into three categories:

- Positive
- Negative
- Neutral

```
```

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb146-193](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L146-L193)

### 2.2. Intent Classification Model

The intent model categorizes messages into five types:

- INFORMATION: Factual updates about race conditions
- PROBLEM: Driver-reported issues
- ORDER: Direct instructions to the driver
- WARNING: Alerts about potential issues
- QUESTION: Queries requiring driver input

```
```

Sources: [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb77-115](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb#L77-L115)

### 2.3. Named Entity Recognition

The NER model identifies key entities in radio messages using the BIO (Beginning-Inside-Outside) tagging scheme:

| Entity Type           | Description                  |
| --------------------- | ---------------------------- |
| ACTION                | Direct commands or actions   |
| SITUATION             | Racing context descriptions  |
| INCIDENT              | Accidents or on-track events |
| STRATEGY\_INSTRUCTION | Strategic directives         |
| POSITION\_CHANGE      | References to positions      |
| PIT\_CALL             | Calls for pit stops          |
| TRACK\_CONDITION      | Track state mentions         |
| TECHNICAL\_ISSUE      | Car-related problems         |
| WEATHER               | Weather conditions           |

```
```

Sources: [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb97-148](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb#L97-L148)

### 2.4. Pipeline Integration

The complete pipeline combines these models to produce structured data:

```
```

Example structured output:

```
```

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb600-670](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L600-L670)

## 3. Radio Rules Implementation

The `F1RadioRules` class extends the base `F1StrategyEngine` and implements three main rules that trigger specific strategy recommendations based on radio analysis.

```
```

Sources: [scripts/IS\_agent/N04\_nlp\_rules.ipynb30-65](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N04_nlp_rules.ipynb#L30-L65) [scripts/IS\_agent/utils/N04\_nlp\_rules.py40-125](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py#L40-L125)

### 3.1. Grip Issue Response Rule

This rule detects when a driver reports grip problems or technical issues with the car.

**Conditions**:

- Radio message has negative sentiment
- Contains grip-related terms or TECHNICAL\_ISSUE entities

**Action**:

- Recommends prioritizing a pit stop with 85% confidence
- Medium-high priority (2 out of 3)

```
```

Sources: [scripts/IS\_agent/utils/N04\_nlp\_rules.py45-75](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py#L45-L75)

### 3.2. Weather Information Adjustment Rule

This rule identifies when weather changes are reported that might require strategy adjustments.

**Conditions**:

- Contains WEATHER entities
- OR contains TRACK\_CONDITION entities mentioning "wet"

**Action**:

- Recommends preparing rain tires with 90% confidence
- High priority (3 out of 3)

```
```

Sources: [scripts/IS\_agent/utils/N04\_nlp\_rules.py77-99](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py#L77-L99)

### 3.3. Incident Reaction Rule

This rule detects safety car deployments or yellow flag situations.

**Conditions**:

- Contains INCIDENT entities with "safety" reference
- OR contains SITUATION entities with "yellow" reference

**Action**:

- Recommends reevaluating pit window with 85% confidence
- High priority (3 out of 3)

```
```

Sources: [scripts/IS\_agent/utils/N04\_nlp\_rules.py101-125](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py#L101-L125)

## 4. Integration Flow

The following diagram illustrates how radio messages are processed by the system, from input to strategy recommendation:

```
```

Sources: [scripts/IS\_agent/N04\_nlp\_rules.ipynb134-180](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N04_nlp_rules.ipynb#L134-L180) [scripts/IS\_agent/utils/N04\_nlp\_rules.py128-146](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py#L128-L146)

## 5. Example Usage and Testing

The system can be tested with different radio message scenarios to verify rule activation:

```
```

The `test_radio_rules` function demonstrates the full pipeline:

1. Analyze the radio message using NLP
2. Create a RadioFact from the analysis
3. Run the F1RadioRules engine with the fact
4. Return strategy recommendations

Sources: [scripts/IS\_agent/utils/N04\_nlp\_rules.py128-179](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py#L128-L179)

## 6. Transcription Capability

For processing audio radio communications, the system includes a transcription module based on OpenAI's Whisper model:

```
```

The transcription process converts audio messages to text before running them through the same analysis pipeline.

Example usage:

```
```

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb677-696](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L677-L696)

## 7. Performance and Limitations

The Radio Message Rules system has the following characteristics:

1. **Strengths**:

   - Integrates qualitative driver feedback into quantitative strategy
   - Handles both text and audio inputs
   - Rapidly identifies critical race conditions (weather, incidents)

2. **Limitations**:

   - Effectiveness depends on NLP model accuracy
   - Relies on specific linguistic patterns and keywords
   - May miss nuanced or complex communications

3. **Error Handling**:

   - Confidence scores indicate rule certainty
   - Rules prioritize recommendations (1-3 scale)
   - System can function with partial information

Sources: [scripts/IS\_agent/N04\_nlp\_rules.ipynb1-20](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N04_nlp_rules.ipynb#L1-L20) [scripts/IS\_agent/utils/N04\_nlp\_rules.py40-125](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py#L40-L125)

Auto-refresh not enabled yet

Try 
### On this page

- [Radio Message Rules](#radio-message-rules.md)
- [1. Overview](#1-overview.md)
- [2. NLP Pipeline Architecture](#2-nlp-pipeline-architecture.md)
- [2.1. Sentiment Analysis Model](#21-sentiment-analysis-model.md)
- [2.2. Intent Classification Model](#22-intent-classification-model.md)
- [2.3. Named Entity Recognition](#23-named-entity-recognition.md)
- [2.4. Pipeline Integration](#24-pipeline-integration.md)
- [3. Radio Rules Implementation](#3-radio-rules-implementation.md)
- [3.1. Grip Issue Response Rule](#31-grip-issue-response-rule.md)
- [3.2. Weather Information Adjustment Rule](#32-weather-information-adjustment-rule.md)
- [3.3. Incident Reaction Rule](#33-incident-reaction-rule.md)
- [4. Integration Flow](#4-integration-flow.md)
- [5. Example Usage and Testing](#5-example-usage-and-testing.md)
- [6. Transcription Capability](#6-transcription-capability.md)
- [7. Performance and Limitations](#7-performance-and-limitations.md)