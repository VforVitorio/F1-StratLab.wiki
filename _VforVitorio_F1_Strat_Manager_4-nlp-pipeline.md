# /VforVitorio/F1_Strat_Manager/4-nlp-pipeline

# /VforVitorio/F1_Strat_Manager/4-nlp-pipeline

NLP Pipeline | VforVitorio/F1\_Strat\_Manager | 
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

# NLP Pipeline

Relevant source files

- [scripts/NLP\_radio\_processing/N01\_radio\_transcription.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N01_radio_transcription.ipynb)
- [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb)
- [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb)
- [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb)

This document describes the Natural Language Processing (NLP) pipeline used in the F1 Strategy Manager system to analyze team radio communications. The pipeline extracts structured information from radio messages that can be used by the strategy engine to make informed race decisions. For information about how these insights are used in the expert system, see [Expert System](VforVitorio/F1_Strat_Manager/5-expert-system.md).

## Purpose and Scope

The NLP pipeline processes Formula 1 team radio messages to extract:

- Overall sentiment (positive, negative, neutral)
- Communication intent (orders, information, questions, etc.)
- Specific racing entities (actions, incidents, track conditions, etc.)

The pipeline transforms unstructured audio or text into structured JSON data that can be directly used by the F1 Strategy Engine's rule system.

Sources: [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb6-71](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb#L6-L71) [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb6-30](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L6-L30)

## Pipeline Architecture

### NLP Pipeline Flow

```
```

The pipeline consists of four main components that can be used together or independently:

1. **Radio Transcription**: Converts audio files to text using Whisper model
2. **Sentiment Analysis**: Classifies message sentiment using RoBERTa
3. **Intent Classification**: Categorizes message purpose using RoBERTa
4. **Named Entity Recognition**: Extracts specific entities using BERT

These components are integrated into a unified pipeline that produces a standardized JSON output used by the expert system.

Sources: [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb46-49](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb#L46-L49) [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb43-50](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L43-L50)

## Radio Transcription Component

The transcription component converts team radio audio files to text using OpenAI's Whisper model.

### Architecture and Implementation

```
```

The transcription component uses Whisper Turbo, a speech-to-text model that balances accuracy and performance. Key implementation details include:

- **Model Size**: Turbo variant (809M parameters) optimized for speed
- **Memory Usage**: \~6GB VRAM, using FP16 precision to reduce memory requirements
- **Audio Processing**: Handles multiple audio formats (MP3, WAV, M4A, OGG)
- **Batch Processing**: Can transcribe multiple files and maintain driver metadata

Example transcription:

```
"Max, we've currently got yellows in turn 7. Ferrari in the wall, no? Yes, that's Charles stopped. 
We are expecting the potential of an aborted start, but just keep to your protocol at the moment."
```

Sources: [scripts/NLP\_radio\_processing/N01\_radio\_transcription.ipynb58-75](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N01_radio_transcription.ipynb#L58-L75) [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb678-695](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L678-L695)

## Sentiment Analysis Component

The sentiment analysis component classifies the emotional tone of radio messages into three categories: positive, negative, or neutral.

### Model Architecture

```
```

The sentiment analyzer uses a fine-tuned RoBERTa-base model trained on labeled F1 radio messages. Key details:

- **Base Model**: RoBERTa with 125M parameters
- **Fine-tuning**: Trained on \~500 labeled team radio messages
- **Output**: 3-class classification with confidence score
- **Integration**: Deployed within predict\_sentiment() function

Example output:

```
{
  "text": "Great move Oscar",
  "sentiment": "positive",
  "confidence": 59.62
}
```

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb160-197](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L160-L197) [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb327-371](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L327-L371)

## Intent Classification Component

The intent classification component identifies the communicative purpose of radio messages, categorizing them into functional types.

### Intent Categories

| Intent      | Description                           | Example                        |
| ----------- | ------------------------------------- | ------------------------------ |
| ORDER       | Direct instructions requiring action  | "Box this lap", "Push now"     |
| INFORMATION | Factual updates about race conditions | "Hamilton is 2 seconds behind" |
| PROBLEM     | Driver-reported issues                | "Losing grip on the rear"      |
| WARNING     | Alerts about potential issues         | "Yellow flag in sector 2"      |
| QUESTION    | Queries requiring driver input        | "How are the tyres feeling?"   |

### Model Architecture

```
```

The intent classifier uses a fine-tuned RoBERTa-large model with:

- **Base Model**: RoBERTa Large (355M parameters)
- **Fine-tuning**: Trained on manually labeled intent data
- **Function**: predict\_intent() provides intent classification with confidence scores

Sources: [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb84-114](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb#L84-L114) [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb463-508](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L463-L508)

## Named Entity Recognition Component

The Named Entity Recognition (NER) component extracts specific racing-related entities from radio messages, providing structured information about actions, situations, incidents, and more.

### Entity Types

```
```

The NER component processes text by:

1. Tokenizing the input text
2. Applying BERT-based token classification
3. Converting token predictions to entity spans
4. Formatting entities as a structured list

Each entity is tagged with its type and the extracted text, enabling strategic analysis of specific racing elements.

Sources: [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb120-148](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb#L120-L148) [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb336-407](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb#L336-L407)

### BIO Tagging Approach

The NER model uses BIO (Beginning-Inside-Outside) tagging to identify multi-word entities:

- **B-** tags mark the first word of an entity (e.g., B-ACTION)
- **I-** tags mark words continuing an entity (e.g., I-ACTION)
- **O** tags mark words not part of any entity

Example BIO tagging:

```
"Max,"            -> O
"we've"           -> B-SITUATION
"currently"       -> I-SITUATION
"got"             -> I-SITUATION
"yellows"         -> I-SITUATION
"in"              -> I-SITUATION
"turn"            -> I-SITUATION
"7."              -> I-SITUATION
"Ferrari"         -> B-INCIDENT
"in"              -> I-INCIDENT
"the"             -> I-INCIDENT
"wall,"           -> I-INCIDENT
```

Sources: [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb351-407](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb#L351-L407) [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb418-502](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb#L418-L502)

## Pipeline Integration

The pipeline components are integrated into a unified analysis system that can process either audio or text input and produce standardized JSON output.

### Integrated Pipeline Architecture

```
```

The integrated pipeline:

1. Loads all three models (sentiment, intent, NER)
2. Processes input through each model in parallel
3. Combines predictions into a standardized format
4. Outputs structured JSON with timestamp

### Standardized JSON Output

The pipeline produces a JSON structure that captures all aspects of radio message analysis:

```
```

This structured output is stored with timestamps and can be directly consumed by the F1 Strategy Engine to inform race decisions.

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb600-669](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L600-L669) [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb52-69](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb#L52-L69)

## Usage and Integration with Strategy Engine

The NLP pipeline's output is designed to integrate seamlessly with the F1 Strategy Engine as `RadioFact` objects. These facts are used by the expert system to trigger rules based on radio communications.

### Data Flow to Expert System

```
```

The expert system uses the structured radio analysis to:

- Identify driver complaints about tires or car handling
- Detect weather changes reported via radio
- Monitor competitor strategies mentioned in communications
- Combine radio insights with telemetry data for comprehensive race strategy

The NLP pipeline acts as a crucial bridge between unstructured communication and actionable race strategy intelligence.

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb824-869](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L824-L869)

Auto-refresh not enabled yet

Try 
### On this page

- [NLP Pipeline](#nlp-pipeline.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [Pipeline Architecture](#pipeline-architecture.md)
- [NLP Pipeline Flow](#nlp-pipeline-flow.md)
- [Radio Transcription Component](#radio-transcription-component.md)
- [Architecture and Implementation](#architecture-and-implementation.md)
- [Sentiment Analysis Component](#sentiment-analysis-component.md)
- [Model Architecture](#model-architecture.md)
- [Intent Classification Component](#intent-classification-component.md)
- [Intent Categories](#intent-categories.md)
- [Model Architecture](#model-architecture-1.md)
- [Named Entity Recognition Component](#named-entity-recognition-component.md)
- [Entity Types](#entity-types.md)
- [BIO Tagging Approach](#bio-tagging-approach.md)
- [Pipeline Integration](#pipeline-integration.md)
- [Integrated Pipeline Architecture](#integrated-pipeline-architecture.md)
- [Standardized JSON Output](#standardized-json-output.md)
- [Usage and Integration with Strategy Engine](#usage-and-integration-with-strategy-engine.md)
- [Data Flow to Expert System](#data-flow-to-expert-system.md)