# /VforVitorio/F1_Strat_Manager/4.3-named-entity-recognition

# /VforVitorio/F1_Strat_Manager/4.3-named-entity-recognition

Named Entity Recognition | VforVitorio/F1\_Strat\_Manager | 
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

# Named Entity Recognition

Relevant source files

- [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb)
- [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb)
- [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py)

This document details the Named Entity Recognition (NER) component of the F1 Strategy Manager's Natural Language Processing pipeline. The NER system extracts structured information from team radio communications, identifying key racing concepts such as actions, track conditions, and strategic instructions. This structured data enables the expert system to make informed strategy decisions based on radio communications.

For information about the overall NLP pipeline, see [NLP Pipeline](VforVitorio/F1_Strat_Manager/4-nlp-pipeline.md), and for details on other components like sentiment analysis and intent classification, see [Sentiment and Intent Analysis](VforVitorio/F1_Strat_Manager/4.2-sentiment-and-intent-analysis.md).

## 1. Overview and Purpose

The Named Entity Recognition system identifies and extracts domain-specific entities from Formula 1 team radio messages. While traditional NER systems focus on general entities like people and locations, our custom F1 NER system recognizes racing-specific concepts such as track conditions, pit call instructions, and technical issues.

```
```

Sources: [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb29-41](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb#L29-L41) [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb7-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb#L7-L42)

## 2. Entity Types

The F1 NER system recognizes nine domain-specific entity types, each capturing critical information for race strategy:

| Entity Type           | Description                          | Example                                |
| --------------------- | ------------------------------------ | -------------------------------------- |
| ACTION                | Direct commands or actions           | "push now", "follow my instruction"    |
| SITUATION             | Racing context or circumstances      | "Hamilton is 2 seconds behind"         |
| INCIDENT              | Accidents or on-track events         | "Ferrari in the wall"                  |
| STRATEGY\_INSTRUCTION | Strategic directives                 | "We're looking at Plan B"              |
| POSITION\_CHANGE      | References to overtakes or positions | "You're P4", "gaining on Verstappen"   |
| PIT\_CALL             | Specific pit stop instructions       | "Box this lap"                         |
| TRACK\_CONDITION      | Mentions of track state              | "yellows in turn 7", "track is drying" |
| TECHNICAL\_ISSUE      | Car-related problems                 | "losing grip on the rear"              |
| WEATHER               | Weather conditions                   | "rain expected in 5 minutes"           |

Sources: [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb120-144](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb#L120-L144)

## 3. Technical Implementation

The NER component implements a fine-tuned BERT model customized for the F1 domain with a BIO (Beginning-Inside-Outside) tagging scheme.

### 3.1 BIO Tagging Approach

The NER system uses BIO tagging, a standard approach in sequence labeling:

- **B-**: Marks the Beginning of an entity
- **I-**: Marks the Inside (continuation) of an entity
- **O**: Marks tokens Outside any entity

For example, the message "Ferrari in the wall, no? Yes, that's Charles stopped" would be tagged as:

| Word    | Tag        |
| ------- | ---------- |
| Ferrari | B-INCIDENT |
| in      | I-INCIDENT |
| the     | I-INCIDENT |
| wall    | I-INCIDENT |
| ,       | O          |
| no      | O          |
| ?       | O          |
| Yes     | O          |
| ,       | O          |
| that's  | B-INCIDENT |
| Charles | I-INCIDENT |
| stopped | I-INCIDENT |

Sources: [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb338-407](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb#L338-L407)

### 3.2 Model Architecture

The NER system uses a BERT-based token classification model:

```
```

The technical components include:

1. **Base Model**: BERT-large-cased-finetuned-conll03-english
2. **Customization**: Fine-tuned on annotated F1 radio communications
3. **Output Layer**: 19 output classes (B- and I- for each of the 9 entity types, plus O)
4. **Training Approach**: Focused fine-tuning with class weights to handle entity imbalance

Sources: [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb282-304](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb#L282-L304) [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py281-304](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py#L281-L304)

## 4. Data Processing Pipeline

The NER system transforms raw text into structured entity data through several processing steps:

```
```

Key steps in the process:

1. **Tokenization**: The raw text is tokenized using BERT's WordPiece tokenizer
2. **Prediction**: Tokens are processed through the model to predict BIO tags
3. **Entity Extraction**: Consecutive tokens with matching entity types are combined
4. **Structured Output**: Entities are formatted into a JSON structure for the expert system

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb272-375](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L272-L375) [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py272-375](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L272-L375)

## 5. Integration with NLP Pipeline

The NER component is integrated with sentiment analysis and intent classification to provide comprehensive understanding of radio messages:

```
```

The pipeline outputs a standardized JSON format including:

- Original message text
- Sentiment classification (positive, negative, neutral)
- Intent classification (ORDER, INFORMATION, QUESTION, etc.)
- Extracted entities with their types

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb7-70](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L7-L70) [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb42-70](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb#L42-L70)

## 6. Example Output

Here's an example of a processed radio message showing the full pipeline output:

```
```

This structured output enables the expert system to understand:

- The message contains a pit stop instruction (ORDER intent)
- The emotional tone is neutral
- There are specific actions (box), pit instructions (this lap for softs), and a situational update (Hamilton is catching up)

Sources: [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb52-71](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb#L52-L71) [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb387-396](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L387-L396)

## 7. From NER to Strategy Decisions

The NER-extracted entities directly inform strategic decision-making in the expert system:

```
```

Examples of how NER-extracted information influences strategy:

- **PIT\_CALL entities**: Trigger pit stop preparation rules
- **TRACK\_CONDITION entities**: Activate weather strategy adjustment rules
- **TECHNICAL\_ISSUE entities**: Inform tire management or defensive driving recommendations
- **POSITION\_CHANGE entities**: Update race situation awareness for overtake opportunities

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb388-410](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L388-L410) [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb42-71](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb#L42-L71)

## 8. Implementation Details

The F1 NER system is implemented using the following key technologies and patterns:

1. **Data Preparation**:

   - Character-span annotation to BIO tag conversion
   - Custom tokenization handling for BERT model

2. **Model Configuration**:

   - BertForTokenClassification with custom classification head
   - Entity-specific class weighting to handle imbalance

3. **Inference Functions**:

   - `analyze_f1_radio()`: Main function for entity extraction
   - Custom post-processing to merge BIO tags into entities

4. **Integration Interface**:

   - Module organization: `NLP_utils/N05_ner_models.py`
   - Integration point: `analyze_radio_message()` in N06\_model\_merging.py

Sources: [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py282-304](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py#L282-L304) [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py375-411](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L375-L411)

## 9. Usage in the Strategy System

The structured entity information from the NER component is consumed by the F1 Strategy Engine as `RadioFact` objects, which trigger specific rules in the expert system:

```
```

The NER results inform strategic decisions such as:

- When to pit based on weather changes mentioned in radio
- How to respond to technical issues reported by the driver
- Adjusting race tactics based on incidents or track conditions
- Monitoring competitor strategies mentioned in radio communications

Sources: [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb427-477](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb#L427-L477)

Auto-refresh not enabled yet

Try 
### On this page

- [Named Entity Recognition](#named-entity-recognition.md)
- [1. Overview and Purpose](#1-overview-and-purpose.md)
- [2. Entity Types](#2-entity-types.md)
- [3. Technical Implementation](#3-technical-implementation.md)
- [3.1 BIO Tagging Approach](#31-bio-tagging-approach.md)
- [3.2 Model Architecture](#32-model-architecture.md)
- [4. Data Processing Pipeline](#4-data-processing-pipeline.md)
- [5. Integration with NLP Pipeline](#5-integration-with-nlp-pipeline.md)
- [6. Example Output](#6-example-output.md)
- [7. From NER to Strategy Decisions](#7-from-ner-to-strategy-decisions.md)
- [8. Implementation Details](#8-implementation-details.md)
- [9. Usage in the Strategy System](#9-usage-in-the-strategy-system.md)