# F1 Strategy Manager - Complete Documentation

This document contains the complete documentation for the F1 Strategy Manager project, organized in a hierarchical structure.

## Table of Contents

### NLP Pipeline
- **[NLP Pipeline](#nlp-pipeline)**
  - [Named Entity Recognition](#named-entity-recognition)
  - [Sentiment and Intent Analysis](#sentiment-and-intent-analysis)

### Expert System
- **[Expert System](#expert-system)**

### Developer Guide
- **[Developer Guide](#developer-guide)**

### Other Sections
- [Documentation](#documentation)
- [/](#/)
- [Documentation](#documentation)
- [Documentation](#documentation)
- [Documentation](#documentation)
- [Documentation](#documentation)
- [Documentation](#documentation)
- [Documentation](#documentation)
- [/private-repo](#/private-repo)
- [Documentation](#documentation)


---

# Radio Message Rules
Relevant source files
- [scripts/IS\_agent/N03\_lap\_time\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N03_lap_time_rules.ipynb)
- [scripts/IS\_agent/N04\_nlp\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N04_nlp_rules.ipynb)
- [scripts/IS\_agent/utils/N03\_lap\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N03_lap_time_rules.py)
- [scripts/IS\_agent/utils/N04\_nlp\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py)
- [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb)
- [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb)
- [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb)
### 2.1. Sentiment Analysis Model
The sentiment model classifies radio messages into three categories:
- Positive
- Negative
- Neutral
```
```
### 2.2. Intent Classification Model
The intent model categorizes messages into five types:
- INFORMATION: Factual updates about race conditions
- PROBLEM: Driver-reported issues
- ORDER: Direct instructions to the driver
- WARNING: Alerts about potential issues
- QUESTION: Queries requiring driver input
```
```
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
### 2.4. Pipeline Integration
The complete pipeline combines these models to produce structured data:
```
```
Example structured output:
```
```
## 3. Radio Rules Implementation
The `F1RadioRules` class extends the base `F1StrategyEngine` and implements three main rules that trigger specific strategy recommendations based on radio analysis.
```
```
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
## 4. Integration Flow
The following diagram illustrates how radio messages are processed by the system, from input to strategy recommendation:
```
```
## 5. Example Usage and Testing
The system can be tested with different radio message scenarios to verify rule activation:
```
```
The `test_radio_rules` function demonstrates the full pipeline:
1. Analyze the radio message using NLP
2. Create a RadioFact from the analysis
3. Run the F1RadioRules engine with the fact
4. Return strategy recommendations
## 6. Transcription Capability
For processing audio radio communications, the system includes a transcription module based on OpenAI's Whisper model:
```
```
The transcription process converts audio messages to text before running them through the same analysis pipeline.
Example usage:
```
```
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

#### Named Entity Recognition
Relevant source files
- [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb)
- [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb)
- [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py)
#### 2. Entity Types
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
#### 3. Technical Implementation
The NER component implements a fine-tuned BERT model customized for the F1 domain with a BIO (Beginning-Inside-Outside) tagging scheme.
#### 3.1 BIO Tagging Approach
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
#### 3.2 Model Architecture
The NER system uses a BERT-based token classification model:
```
```
The technical components include:
1. **Base Model**: BERT-large-cased-finetuned-conll03-english
2. **Customization**: Fine-tuned on annotated F1 radio communications
3. **Output Layer**: 19 output classes (B- and I- for each of the 9 entity types, plus O)
4. **Training Approach**: Focused fine-tuning with class weights to handle entity imbalance
#### 4. Data Processing Pipeline
The NER system transforms raw text into structured entity data through several processing steps:
```
```
Key steps in the process:
1. **Tokenization**: The raw text is tokenized using BERT's WordPiece tokenizer
2. **Prediction**: Tokens are processed through the model to predict BIO tags
3. **Entity Extraction**: Consecutive tokens with matching entity types are combined
#### 6. Example Output
Here's an example of a processed radio message showing the full pipeline output:
```
```
This structured output enables the expert system to understand:
- The message contains a pit stop instruction (ORDER intent)
- The emotional tone is neutral
- There are specific actions (box), pit instructions (this lap for softs), and a situational update (Hamilton is catching up)
#### 7. From NER to Strategy Decisions
The NER-extracted entities directly inform strategic decision-making in the expert system:
```
```
Examples of how NER-extracted information influences strategy:
- **PIT\_CALL entities**: Trigger pit stop preparation rules
- **TRACK\_CONDITION entities**: Activate weather strategy adjustment rules
- **TECHNICAL\_ISSUE entities**: Inform tire management or defensive driving recommendations
- **POSITION\_CHANGE entities**: Update race situation awareness for overtake opportunities
#### 8. Implementation Details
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
#### 9. Usage in the Strategy System
The structured entity information from the NER component is consumed by the F1 Strategy Engine as `RadioFact` objects, which trigger specific rules in the expert system:
```
```
The NER results inform strategic decisions such as:
- When to pit based on weather changes mentioned in radio

#### Sentiment and Intent Analysis
Relevant source files
- [scripts/NLP\_radio\_processing/N00\_data\_labeling.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N00_data_labeling.ipynb)
- [scripts/NLP\_radio\_processing/N02\_sentiment\_analysis\_vader.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N02_sentiment_analysis_vader.ipynb)
- [scripts/NLP\_radio\_processing/N03\_bert\_sentiment.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N03_bert_sentiment.ipynb)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py)
- [scripts/NLP\_radio\_processing/images/The-RoBERTa-model-architecture.jpg](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/images/The-RoBERTa-model-architecture.jpg)
#### Sentiment Analysis Model
The system uses a fine-tuned RoBERTa-base model to classify radio messages into three sentiment categories: positive, neutral, and negative. This sentiment information helps the strategy engine understand the emotional context of communications, which can inform decisions about driver management and race approach.
#### Model Architecture
RoBERTa (Robustly Optimized BERT Pretraining Approach) was selected for its superior performance on sentiment analysis tasks and ability to understand domain-specific language like F1 radio communications.
```
```
- [scripts/NLP\_radio\_processing/N03\_bert\_sentiment.ipynb46-86](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N03_bert_sentiment.ipynb#L46-L86)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py34-109](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py#L34-L109)
#### Model Training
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
#### Prediction Function
The model uses the following function to predict sentiment from text:
```
```
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py243-289](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L243-L289)
#### Intent Classification
The intent classification model categorizes radio messages based on their communicative purpose, using a fine-tuned RoBERTa-large model.
#### Intent Categories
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
#### Model Implementation
The intent classifier uses the same architectural approach as the sentiment model but with RoBERTa-large as the base model for improved performance on this more complex task:
```
```
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py167-206](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L167-L206)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py296-340](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L296-L340)
#### Integrated Radio Analysis Pipeline
The system combines sentiment analysis, intent classification, and named entity recognition into a unified pipeline to extract comprehensive information from each radio message.
#### Pipeline Architecture
```
```
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py343-411](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L343-L411)
#### Output Format
The pipeline generates a standardized JSON output containing the original message and complete analysis:
```
```
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py387-406](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L387-L406)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py61-76](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py#L61-L76)
#### Integration with Strategy Engine
The sentiment and intent analysis system feeds directly into the F1 Strategy Engine, providing critical context for strategic decision-making during races.
```
```
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py436-476](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L436-L476)
#### Key Use Cases
Radio analysis enhances strategic decision-making in several key ways:
1. **Driver Mood Detection**: Sentiment analysis identifies driver stress or confidence levels, allowing appropriate strategy adjustments
2. **Action Prioritization**: Intent classification distinguishes between urgent orders and routine information
3. **Information Extraction**: Entity recognition pulls out specific information like track conditions or technical issues
4. **Competitor Intelligence**: Analysis of team radio from other drivers can reveal strategy intentions
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py15-35](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py#L15-L35)
#### Model Loading and Inference
The system defines utility functions to load and run inference with the trained models:
#### Model Loading
The `load_sentiment_model()`, `load_intent_model()`, and `load_bert_ner_model()` functions handle model loading with appropriate configurations:
```
```
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py125-162](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L125-L162)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py169-206](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L169-L206)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py213-238](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L213-L238)
#### Prediction Process
The overall prediction process is streamlined through the `analyze_radio_message()` function:
```
```
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py343-411](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py#L343-L411)

---

# Integrated Rule Engine
Relevant source files
- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)
- [scripts/app/app\_modules/agent/N01\_agent\_setup.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N01_agent_setup.py)
- [scripts/app/app\_modules/agent/N02\_degradation\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N02_degradation_time_rules.py)
- [scripts/app/app\_modules/agent/N03\_lap\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N03_lap_time_rules.py)
- [scripts/app/app\_modules/agent/N04\_nlp\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N04_nlp_rules.py)
- [scripts/app/app\_modules/agent/N05\_gap\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N05_gap_rules.py)
- [scripts/app/app\_modules/agent/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py)
- [scripts/app/components/strategy\_overview.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/strategy_overview.py)
The Integrated Rule Engine is the central component of the F1 Strategy Manager that combines all specialized rule systems into a unified decision-making framework. It integrates separate rule engines for tire degradation, lap time prediction, gap analysis, and radio communication analysis, while providing sophisticated conflict resolution capabilities to ensure consistent and coherent strategy recommendations.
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

---

# API Reference
Relevant source files
- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)
- [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py)
- [scripts/ML\_tyre\_pred/N00\_model\_lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N00_model_lap_prediction.ipynb)
- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)
- [scripts/lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/lap_prediction.ipynb)
This document provides a comprehensive reference for the programmatic interfaces available in the F1 Strategy Manager application. It covers the core APIs for data loading, processing, machine learning models, expert system integration, and visualization components.
For information about extending the system with new data sources or rules, see [Integration Guide](VforVitorio/F1_Strat_Manager/6.2-integration-guide.md).
## 1. Core API Structure
The F1 Strategy Manager system is organized into several interconnected API layers that handle different aspects of F1 strategy analysis.
```
```
## 2. Data Loading and Processing APIs
### 2.1 Data Loading Functions
The system provides functions to load race data, recommendations, and driver information.
```
```
These functions handle the acquisition of data from various sources, including CSV/parquet files.
### 2.2 Data Processing Functions
These functions transform raw data into formats suitable for analysis and visualization.
```
```
Key processing functions:
| Function                                               | Description                                                         | Parameters                                                    |
| ------------------------------------------------------ | ------------------------------------------------------------------- | ------------------------------------------------------------- |
| `get_processed_race_data(driver_number=None)`          | Loads race data and applies fuel adjustment and degradation metrics | `driver_number`: Optional driver to filter for                |
| `get_processed_recommendations(driver_number=None)`    | Loads and filters strategic recommendations                         | `driver_number`: Optional driver to filter for                |
| `get_processed_gap_data(driver_number=None)`           | Loads and processes gap data with consistency metrics               | `driver_number`: Optional driver to filter for                |
| `get_lap_time_predictions(race_data, model_path=None)` | Runs lap time prediction models                                     | `race_data`: Race telemetry, `model_path`: Path to model file |
| `calculate_gap_consistency(gap_df)`                    | Calculates consistency of gaps between cars                         | `gap_df`: DataFrame with gap data                             |
## 3. Machine Learning Model APIs
### 3.1 Lap Time Prediction API
The lap time prediction API provides functionality to predict lap times based on telemetry data.
```
```
Main function:
```
```
Parameters:
- `input_data`: DataFrame or path to CSV with telemetry data
- `model_path`: Path to the model file (defaults to project standard location)
- `include_next_lap`: Whether to include prediction for the next lap
Returns a DataFrame with lap time predictions and relevant metrics.
Supporting functions:
- `load_lap_prediction_model(model_path=None)`: Loads the XGBoost model
- `validate_lap_data(input_data)`: Validates input telemetry data
- `add_sequential_features(df)`: Adds features based on previous laps
- `prepare_features_for_prediction(df, feature_names)`: Prepares model inputs
### 4.3 Rule Engine API
The `F1CompleteStrategyEngine` class is the main interface for generating strategy recommendations.
Key methods:
| Method                         | Description                                              | Parameters                |
| ------------------------------ | -------------------------------------------------------- | ------------------------- |
| `F1CompleteStrategyEngine()`   | Constructor for the integrated rule engine               | None                      |
| `reset()`                      | Reinitializes the engine's working memory                | None                      |
| `declare(fact)`                | Adds a fact to the knowledge base                        | `fact`: Fact object       |
| `run()`                        | Executes all rules against the knowledge base            | None                      |
| `get_recommendations()`        | Returns strategy recommendations with conflicts resolved | None                      |
| `record_rule_fired(rule_name)` | Tracks which rules have fired                            | `rule_name`: Name of rule |
### 4.4 Integrated Analysis Functions
High-level functions for running the complete strategy analysis:
```
```
This function coordinates:
1. Loading data from all sources
2. Transforming data into facts for the rule engine
3. Running the integrated engine with all rule systems
4. Returning prioritized strategy recommendations
Supporting functions:
- `transform_all_facts()`: Converts data into expert system facts
- `load_all_data()`: Loads data from various sources
## 5. Visualization API
The visualization module provides functions to create standardized visualizations for the various dashboards.
### 5.1 Degradation Visualization Functions
```
```
Key functions:
| Function                                    | Description                                | Key Parameters                                        |
| ------------------------------------------- | ------------------------------------------ | ----------------------------------------------------- |
| `st_plot_degradation_rate()`                | Plots tire degradation rate                | `processed_race_data`, `driver_number`                |
| `st_plot_regular_vs_adjusted_degradation()` | Compares raw vs. fuel-adjusted degradation | `tire_deg_data`, `compound_names`, `compound_colors`  |
| `st_plot_speed_vs_tire_age()`               | Shows sector speeds vs. tire age           | `processed_race_data`, `driver_number`, `compound_id` |
| `st_plot_fuel_adjusted_degradation()`       | Shows fuel-adjusted degradation            | `processed_race_data`, `driver_number`                |
### 5.2 Gap Analysis Visualization Functions
```
```
Key functions:
| Function                           | Description                   | Key Parameters              |
| ---------------------------------- | ----------------------------- | --------------------------- |
| `st_plot_gap_evolution()`          | Shows gap evolution over time | `gap_data`, `driver_number` |
| `st_plot_undercut_opportunities()` | Visualizes undercut windows   | `gap_data`, `driver_number` |
| `st_plot_gap_consistency()`        | Shows consistency of gaps     | `gap_data`, `driver_number` |
## 6. UI Component APIs
The Streamlit dashboard components provide high-level interfaces for rendering different views.
```
```
Key rendering functions:
| Function                         | Description                | File                                  |
| -------------------------------- | -------------------------- | ------------------------------------- |
| `render_overview()`              | Main dashboard overview    | `components/overview_view.py`         |
| `render_degradation_view()`      | Tire degradation analysis  | `components/degradation_view.py`      |
| `render_gap_analysis()`          | Gap analysis visualization | `components/gap_analysis_view.py`     |
| `render_time_predictions_view()` | Lap time predictions       | `components/time_predictions_view.py` |
| `render_radio_analysis()`        | Team radio analysis        | `components/radio_analysis_view.py`   |
| `render_recommendations_view()`  | Strategy recommendations   | `components/recommendations_view.py`  |
| `render_strategy_chat()`         | LLM-powered strategy chat  | `components/strategy_chat.py`         |
## 7. Main Application Flow
The main application flow in `app.py` coordinates all the APIs:
```
```
## 8. Extending the System
To extend the system with new capabilities:
1. **Add new data sources**: Implement a data loader function and add to `utils/data_loader.py`
2. **Add new processing**: Implement processing function in `utils/processing.py`
3. **Add new models**: Create a prediction module following the pattern in `ML_tyre_pred/ML_utils/`
4. **Add new rules**: Extend one of the rule classes or create a new rule class
5. **Add new visualizations**: Add functions to `utils/visualization.py`
6. **Add new UI components**: Create new component files in `components/`
For detailed guidance on extending the system, see the [Integration Guide](VforVitorio/F1_Strat_Manager/6.2-integration-guide.md).

---

# Documentation

## Purpose and Scope
The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:
1. Analyze real-time race data from multiple sources
## Key Components
### Data Sources and Processing
The system ingests and processes data from three primary sources:
1. **Race Telemetry (FastF1)**: Lap times, sector data, tire information
2. **Team Radio (OpenF1)**: Audio transcripts from driver-team communications
3. **Video Footage**: Raw race footage for gap calculation and position tracking
Data processing is managed through the `utils/processing.py` module, which contains functions for transforming raw data into analysis-ready formats:
| Function                          | Purpose                                                                 | Source File   |
| --------------------------------- | ----------------------------------------------------------------------- | ------------- |
| `get_processed_race_data()`       | Transforms race telemetry with fuel adjustments and degradation metrics | processing.py |
| `get_processed_gap_data()`        | Calculates gap consistency between cars                                 | processing.py |
### Streamlit Interface
The user interface is built with Streamlit and provides multiple specialized views:
1. **Strategy Recommendations View**: Displays AI-powered recommendations
2. **Gap Analysis View**: Visualizes gaps between cars and identifies strategic opportunities
3. **Radio Analysis View**: Shows insights from team radio communications
4. **Time Predictions View**: Displays lap time predictions
5. **Tire Degradation View**: Analyzes tire wear patterns and performance impacts
The UI components are organized in the `components` directory, with each view implemented as a separate module.
## Data Flow
The following diagram illustrates how data flows through the system from input sources to the user interface:
```
```
Key steps in the data flow:
1. **Data Acquisition**: Raw data is collected from multiple sources
2. **Processing**: The `processing.py` module transforms raw data into standardized formats
3. **Analysis**: Machine learning models generate predictions and insights
4. **Rule Evaluation**: The expert system applies rules to generate recommendations
5. **Visualization**: The UI components render the processed data and recommendations

---

# /
[powered by](https://devin.ai)
[Devin](https://devin.ai)
Add repo
[microsoft/vscode](microsoft/vscode.md)
[Visual Studio Code](microsoft/vscode.md)
[170.1k](microsoft/vscode.md)
[mark3labs/mcp-go](mark3labs/mcp-go.md)
[A Go implementation of the Model Context Protocol (MCP), enabling seamless integration between LLM applications and external data sources and tools.](mark3labs/mcp-go.md)
[3.4k](mark3labs/mcp-go.md)
[antiwork/gumroad](antiwork/gumroad.md)
[5.2k](antiwork/gumroad.md)
[langchain-ai/local-deep-researcher](langchain-ai/local-deep-researcher.md)
[Fully local web research and report writing assistant](langchain-ai/local-deep-researcher.md)
[7.0k](langchain-ai/local-deep-researcher.md)
[meta-llama/llama-models](meta-llama/llama-models.md)
[Utilities intended for use with Llama models.](meta-llama/llama-models.md)
[6.8k](meta-llama/llama-models.md)
[huggingface/transformers](huggingface/transformers.md)
[🤗 Transformers: State-of-the-art Machine Learning for Pytorch, TensorFlow, and JAX.](huggingface/transformers.md)
[143.1k](huggingface/transformers.md)
[langchain-ai/langchain](langchain-ai/langchain.md)
[🦜🔗 Build context-aware reasoning applications](langchain-ai/langchain.md)
[105.8k](langchain-ai/langchain.md)
[expressjs/express](expressjs/express.md)
[lodash/lodash](lodash/lodash.md)
[A modern JavaScript utility library delivering modularity, performance, & extras.](lodash/lodash.md)
[60.3k](lodash/lodash.md)
[sqlite/sqlite](sqlite/sqlite.md)
[Official Git mirror of the SQLite source tree](sqlite/sqlite.md)
[7.7k](sqlite/sqlite.md)
[microsoft/monaco-editor](microsoft/monaco-editor.md)
[A browser based code editor](microsoft/monaco-editor.md)
[42.1k](microsoft/monaco-editor.md)
[openai/openai-agents-python](openai/openai-agents-python.md)
[A lightweight, powerful framework for multi-agent workflows](openai/openai-agents-python.md)
[8.8k](openai/openai-agents-python.md)
[openai/openai-python](openai/openai-python.md)
[The official Python library for the OpenAI API](openai/openai-python.md)
[26.3k](openai/openai-python.md)
[anthropics/anthropic-sdk-python](anthropics/anthropic-sdk-python.md)
[1.9k](anthropics/anthropic-sdk-python.md)
[microsoft/markitdown](microsoft/markitdown.md)
[Python tool for converting files and office documents to Markdown.](microsoft/markitdown.md)
[49.2k](microsoft/markitdown.md)
[hydralauncher/hydra](hydralauncher/hydra.md)
[Hydra is a game launcher with its own embedded bittorrent client](hydralauncher/hydra.md)
[12.3k](hydralauncher/hydra.md)
[redis/redis](redis/redis.md)
[microsoft/BitNet](microsoft/BitNet.md)
[Official inference framework for 1-bit LLMs](microsoft/BitNet.md)
[13.2k](microsoft/BitNet.md)
[infiniflow/ragflow](infiniflow/ragflow.md)
[RAGFlow is an open-source RAG (Retrieval-Augmented Generation) engine based on deep document understanding.](infiniflow/ragflow.md)
[49.3k](infiniflow/ragflow.md)
[localsend/localsend](localsend/localsend.md)
[An open-source cross-platform alternative to AirDrop](localsend/localsend.md)
[60.1k](localsend/localsend.md)
[colinhacks/zod](colinhacks/zod.md)
[TypeScript-first schema validation with static type inference](colinhacks/zod.md)
[37.1k](colinhacks/zod.md)
[mermaid-js/mermaid](mermaid-js/mermaid.md)
[Generation of diagrams like flowcharts or sequence diagrams from text in a similar manner as markdown](mermaid-js/mermaid.md)
[78.2k](mermaid-js/mermaid.md)
[microsoft/playwright](microsoft/playwright.md)
[Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API.](microsoft/playwright.md)
[71.7k](microsoft/playwright.md)
[remy/nodemon](remy/nodemon.md)
[Monitor for any changes in your node.js application and automatically restart the server - perfect for development](remy/nodemon.md)
[26.5k](remy/nodemon.md)
[mlflow/mlflow](mlflow/mlflow.md)
[Open source platform for the machine learning lifecycle](mlflow/mlflow.md)
[20.2k](mlflow/mlflow.md)
[freeCodeCamp/freeCodeCamp](freeCodeCamp/freeCodeCamp.md)
[freeCodeCamp.org's open-source codebase and curriculum. Learn to code for free.](freeCodeCamp/freeCodeCamp.md)
[416.6k](freeCodeCamp/freeCodeCamp.md)
[codecrafters-io/build-your-own-x](codecrafters-io/build-your-own-x.md)
[Master programming by recreating your favorite technologies from scratch.](codecrafters-io/build-your-own-x.md)
[372.1k](codecrafters-io/build-your-own-x.md)
[EbookFoundation/free-programming-books](EbookFoundation/free-programming-books.md)
[:books: Freely available programming books](EbookFoundation/free-programming-books.md)
[355.0k](EbookFoundation/free-programming-books.md)
[public-apis/public-apis](public-apis/public-apis.md)
[A collective list of free APIs](public-apis/public-apis.md)
[335.7k](public-apis/public-apis.md)
[jwasham/coding-interview-university](jwasham/coding-interview-university.md)
[A complete computer science study plan to become a software engineer.](jwasham/coding-interview-university.md)
[314.4k](jwasham/coding-interview-university.md)
[kamranahmedse/developer-roadmap](kamranahmedse/developer-roadmap.md)
[Interactive roadmaps, guides and other educational content to help developers grow in their careers.](kamranahmedse/developer-roadmap.md)
[313.8k](kamranahmedse/developer-roadmap.md)
[donnemartin/system-design-primer](donnemartin/system-design-primer.md)
[Learn how to design large-scale systems. Prep for the system design interview. Includes Anki flashcards.](donnemartin/system-design-primer.md)
[296.5k](donnemartin/system-design-primer.md)
[996icu/996.ICU](996icu/996.ICU.md)
[Repo for counting stars and contributing. Press F to pay respect to glorious developers.](996icu/996.ICU.md)
[270.5k](996icu/996.ICU.md)
[facebook/react](facebook/react.md)
[The library for web and native user interfaces.](facebook/react.md)
[234.7k](facebook/react.md)
[practical-tutorials/project-based-learning](practical-tutorials/project-based-learning.md)
[Curated list of project-based tutorials](practical-tutorials/project-based-learning.md)
[224.5k](practical-tutorials/project-based-learning.md)
[vuejs/vue](vuejs/vue.md)
[This is the repo for Vue 2. For Vue 3, go to https://github.com/vuejs/core](vuejs/vue.md)
[208.7k](vuejs/vue.md)
[TheAlgorithms/Python](TheAlgorithms/Python.md)
[All Algorithms implemented in Python](TheAlgorithms/Python.md)
[199.5k](TheAlgorithms/Python.md)
[torvalds/linux](torvalds/linux.md)
[Linux kernel source tree](torvalds/linux.md)
[191.8k](torvalds/linux.md)
[trekhleb/javascript-algorithms](trekhleb/javascript-algorithms.md)
[📝 Algorithms and data structures implemented in JavaScript with explanations and links to further readings](trekhleb/javascript-algorithms.md)
[191.0k](trekhleb/javascript-algorithms.md)
[tensorflow/tensorflow](tensorflow/tensorflow.md)
[An Open Source Machine Learning Framework for Everyone](tensorflow/tensorflow.md)
[189.4k](tensorflow/tensorflow.md)
[getify/You-Dont-Know-JS](getify/You-Dont-Know-JS.md)
[A book series (2 published editions) on the JS language.](getify/You-Dont-Know-JS.md)
[181.8k](getify/You-Dont-Know-JS.md)
[CyC2018/CS-Notes](CyC2018/CS-Notes.md)
[:books: 技术面试必备基础知识、Leetcode、计算机操作系统、计算机网络、系统设计](CyC2018/CS-Notes.md)
[179.8k](CyC2018/CS-Notes.md)
[ossu/computer-science](ossu/computer-science.md)
[🎓 Path to a free self-taught education in Computer Science!](ossu/computer-science.md)
[178.2k](ossu/computer-science.md)
[Significant-Gravitas/AutoGPT](Significant-Gravitas/AutoGPT.md)
[AutoGPT is the vision of accessible AI for everyone, to use and to build on. Our mission is to provide the tools, so that you can focus on what matters.](Significant-Gravitas/AutoGPT.md)
[174.5k](Significant-Gravitas/AutoGPT.md)
[twbs/bootstrap](twbs/bootstrap.md)
[The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web.](twbs/bootstrap.md)
[172.2k](twbs/bootstrap.md)
[flutter/flutter](flutter/flutter.md)
[Flutter makes it easy and fast to build beautiful apps for mobile and beyond](flutter/flutter.md)
[169.8k](flutter/flutter.md)
[github/gitignore](github/gitignore.md)
[A collection of useful .gitignore templates](github/gitignore.md)
[165.8k](github/gitignore.md)
[jackfrued/Python-100-Days](jackfrued/Python-100-Days.md)
[Python - 100天从新手到大师](jackfrued/Python-100-Days.md)
[164.1k](jackfrued/Python-100-Days.md)
[trimstray/the-book-of-secret-knowledge](trimstray/the-book-of-secret-knowledge.md)
[A collection of inspiring lists, manuals, cheatsheets, blogs, hacks, one-liners, cli/web tools and more.](trimstray/the-book-of-secret-knowledge.md)
[163.3k](trimstray/the-book-of-secret-knowledge.md)
[jlevy/the-art-of-command-line](jlevy/the-art-of-command-line.md)
[Master the command line, in one page](jlevy/the-art-of-command-line.md)
[155.6k](jlevy/the-art-of-command-line.md)
[AUTOMATIC1111/stable-diffusion-webui](AUTOMATIC1111/stable-diffusion-webui.md)
[Stable Diffusion web UI](AUTOMATIC1111/stable-diffusion-webui.md)
[151.3k](AUTOMATIC1111/stable-diffusion-webui.md)
[Snailclimb/JavaGuide](Snailclimb/JavaGuide.md)
[「Java学习+面试指南」一份涵盖大部分 Java 程序员所需要掌握的核心知识。准备 Java 面试，首选 JavaGuide！](Snailclimb/JavaGuide.md)
[149.2k](Snailclimb/JavaGuide.md)
[airbnb/javascript](airbnb/javascript.md)
[JavaScript Style Guide](airbnb/javascript.md)
[146.6k](airbnb/javascript.md)
[ollama/ollama](ollama/ollama.md)
[Get up and running with Llama 3.3, DeepSeek-R1, Phi-4, Gemma 3, Mistral Small 3.1 and other large language models.](ollama/ollama.md)
[137.6k](ollama/ollama.md)
[ytdl-org/youtube-dl](ytdl-org/youtube-dl.md)
[Command-line program to download videos from YouTube.com and other video sites](ytdl-org/youtube-dl.md)
[135.2k](ytdl-org/youtube-dl.md)
[massgravel/Microsoft-Activation-Scripts](massgravel/Microsoft-Activation-Scripts.md)
[Open-source Windows and Office activator featuring HWID, Ohook, TSforge, KMS38, and Online KMS activation methods, along with advanced troubleshooting.](massgravel/Microsoft-Activation-Scripts.md)
[131.3k](massgravel/Microsoft-Activation-Scripts.md)
[vercel/next.js](vercel/next.js.md)
[The React Framework](vercel/next.js.md)
[131.1k](vercel/next.js.md)
[labuladong/fucking-algorithm](labuladong/fucking-algorithm.md)
[刷算法全靠套路，认准 labuladong 就够了！English version supported! Crack LeetCode, not only how, but also why.](labuladong/fucking-algorithm.md)
[127.6k](labuladong/fucking-algorithm.md)
[golang/go](golang/go.md)
[The Go programming language](golang/go.md)
[127.2k](golang/go.md)
[yangshun/tech-interview-handbook](yangshun/tech-interview-handbook.md)
[💯 Curated coding interview preparation materials for busy software engineers](yangshun/tech-interview-handbook.md)
[125.3k](yangshun/tech-interview-handbook.md)
[Chalarangelo/30-seconds-of-code](Chalarangelo/30-seconds-of-code.md)
[Coding articles to level up your development skills](Chalarangelo/30-seconds-of-code.md)
[123.4k](Chalarangelo/30-seconds-of-code.md)
[facebook/react-native](facebook/react-native.md)
[A framework for building native applications using React](facebook/react-native.md)
[121.6k](facebook/react-native.md)
[Genymobile/scrcpy](Genymobile/scrcpy.md)
[Display and control your Android device](Genymobile/scrcpy.md)
[120.7k](Genymobile/scrcpy.md)
[microsoft/PowerToys](microsoft/PowerToys.md)
[Windows system utilities to maximize productivity](microsoft/PowerToys.md)
[117.4k](microsoft/PowerToys.md)
[electron/electron](electron/electron.md)
[:electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS](electron/electron.md)
[116.4k](electron/electron.md)
[kubernetes/kubernetes](kubernetes/kubernetes.md)
[Production-Grade Container Scheduling and Management](kubernetes/kubernetes.md)
[114.5k](kubernetes/kubernetes.md)
[justjavac/free-programming-books-zh\_CN](justjavac/free-programming-books-zh_CN.md)
[:books: 免费的计算机编程类中文书籍，欢迎投稿](justjavac/free-programming-books-zh_CN.md)
[113.4k](justjavac/free-programming-books-zh_CN.md)
[krahets/hello-algo](krahets/hello-algo.md)
[《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 代码。简体版和繁体版同步更新，English version ongoing](krahets/hello-algo.md)
[111.7k](krahets/hello-algo.md)
[nodejs/node](nodejs/node.md)
[Node.js JavaScript runtime ✨🐢🚀✨](nodejs/node.md)
[110.6k](nodejs/node.md)
[d3/d3](d3/d3.md)
[Bring data to life with SVG, Canvas and HTML. :bar\_chart::chart\_with\_upwards\_trend::tada:](d3/d3.md)
[110.4k](d3/d3.md)
[yt-dlp/yt-dlp](yt-dlp/yt-dlp.md)
[A feature-rich command-line audio/video downloader](yt-dlp/yt-dlp.md)
[107.9k](yt-dlp/yt-dlp.md)
[axios/axios](axios/axios.md)
[Promise based HTTP client for the browser and node.js](axios/axios.md)
[106.7k](axios/axios.md)
[microsoft/TypeScript](microsoft/TypeScript.md)
[TypeScript is a superset of JavaScript that compiles to clean JavaScript output.](microsoft/TypeScript.md)
[104.0k](microsoft/TypeScript.md)
[facebook/create-react-app](facebook/create-react-app.md)
[Set up a modern web app by running one command.](facebook/create-react-app.md)
[103.2k](facebook/create-react-app.md)
[rust-lang/rust](rust-lang/rust.md)
[Empowering everyone to build reliable and efficient software.](rust-lang/rust.md)
[102.8k](rust-lang/rust.md)
[denoland/deno](denoland/deno.md)
[A modern runtime for JavaScript and TypeScript.](denoland/deno.md)
[102.6k](denoland/deno.md)
[goldbergyoni/nodebestpractices](goldbergyoni/nodebestpractices.md)
[:white\_check\_mark: The Node.js best practices list (July 2024)](goldbergyoni/nodebestpractices.md)
[102.4k](goldbergyoni/nodebestpractices.md)
[521xueweihan/HelloGitHub](521xueweihan/HelloGitHub.md)
[101.5k](521xueweihan/HelloGitHub.md)
[microsoft/terminal](microsoft/terminal.md)
[The new Windows Terminal and the original Windows console host, all in the same place!](microsoft/terminal.md)
[97.7k](microsoft/terminal.md)
[excalidraw/excalidraw](excalidraw/excalidraw.md)
[Virtual whiteboard for sketching hand-drawn like diagrams](excalidraw/excalidraw.md)
[97.7k](excalidraw/excalidraw.md)
[angular/angular](angular/angular.md)
[Deliver web apps with confidence 🚀](angular/angular.md)
[97.5k](angular/angular.md)
[godotengine/godot](godotengine/godot.md)
[Godot Engine – Multi-platform 2D and 3D game engine](godotengine/godot.md)
[96.3k](godotengine/godot.md)
[deepseek-ai/DeepSeek-V3](deepseek-ai/DeepSeek-V3.md)
[95.7k](deepseek-ai/DeepSeek-V3.md)
[mui/material-ui](mui/material-ui.md)
[Material UI: Comprehensive React component library that implements Google's Material Design. Free forever.](mui/material-ui.md)
[95.4k](mui/material-ui.md)
[ripienaar/free-for-dev](ripienaar/free-for-dev.md)
[A list of SaaS, PaaS and IaaS offerings that have free tiers of interest to devops and infradev](ripienaar/free-for-dev.md)
[94.7k](ripienaar/free-for-dev.md)
[ant-design/ant-design](ant-design/ant-design.md)
[An enterprise-class UI design language and React UI library](ant-design/ant-design.md)
[94.3k](ant-design/ant-design.md)
[ryanmcdermott/clean-code-javascript](ryanmcdermott/clean-code-javascript.md)
[Clean Code concepts adapted for JavaScript](ryanmcdermott/clean-code-javascript.md)
[92.8k](ryanmcdermott/clean-code-javascript.md)
[fatedier/frp](fatedier/frp.md)
[A fast reverse proxy to help you expose a local server behind a NAT or firewall to the internet.](fatedier/frp.md)
[92.7k](fatedier/frp.md)
[iptv-org/iptv](iptv-org/iptv.md)
[Collection of publicly available IPTV channels from all over the world](iptv-org/iptv.md)
[92.5k](iptv-org/iptv.md)
[langgenius/dify](langgenius/dify.md)
[Dify is an open-source LLM app development platform. Dify's intuitive interface combines AI workflow, RAG pipeline, agent capabilities, model management, observability features and more, letting you q...](langgenius/dify.md)
[92.4k](langgenius/dify.md)
[papers-we-love/papers-we-love](papers-we-love/papers-we-love.md)
[Papers from the computer science community to read and discuss.](papers-we-love/papers-we-love.md)
[92.4k](papers-we-love/papers-we-love.md)
[tauri-apps/tauri](tauri-apps/tauri.md)
[Build smaller, faster, and more secure desktop and mobile applications with a web frontend.](tauri-apps/tauri.md)
[91.6k](tauri-apps/tauri.md)
[nvbn/thefuck](nvbn/thefuck.md)
[Magnificent app which corrects your previous console command.](nvbn/thefuck.md)
[91.5k](nvbn/thefuck.md)
[iluwatar/java-design-patterns](iluwatar/java-design-patterns.md)
[Design patterns implemented in Java](iluwatar/java-design-patterns.md)
[91.3k](iluwatar/java-design-patterns.md)
[puppeteer/puppeteer](puppeteer/puppeteer.md)
[JavaScript API for Chrome and Firefox](puppeteer/puppeteer.md)
[90.4k](puppeteer/puppeteer.md)
[open-webui/open-webui](open-webui/open-webui.md)
[User-friendly AI Interface (Supports Ollama, OpenAI API, ...)](open-webui/open-webui.md)
[89.9k](open-webui/open-webui.md)
[PanJiaChen/vue-element-admin](PanJiaChen/vue-element-admin.md)
[:tada: A magical vue admin https://panjiachen.github.io/vue-element-admin](PanJiaChen/vue-element-admin.md)
[89.1k](PanJiaChen/vue-element-admin.md)
[pytorch/pytorch](pytorch/pytorch.md)
[Tensors and Dynamic neural networks in Python with strong GPU acceleration](pytorch/pytorch.md)
[89.1k](pytorch/pytorch.md)
[neovim/neovim](neovim/neovim.md)
[Vim-fork focused on extensibility and usability](neovim/neovim.md)
[88.7k](neovim/neovim.md)
[deepseek-ai/DeepSeek-R1](deepseek-ai/DeepSeek-R1.md)
[88.5k](deepseek-ai/DeepSeek-R1.md)
[microsoft/Web-Dev-For-Beginners](microsoft/Web-Dev-For-Beginners.md)
[24 Lessons, 12 Weeks, Get Started as a Web Developer](microsoft/Web-Dev-For-Beginners.md)
[87.3k](microsoft/Web-Dev-For-Beginners.md)
[tailwindlabs/tailwindcss](tailwindlabs/tailwindcss.md)
[A utility-first CSS framework for rapid UI development.](tailwindlabs/tailwindcss.md)
[87.2k](tailwindlabs/tailwindcss.md)
[rustdesk/rustdesk](rustdesk/rustdesk.md)
[An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer.](rustdesk/rustdesk.md)
[86.9k](rustdesk/rustdesk.md)
[mtdvio/every-programmer-should-know](mtdvio/every-programmer-should-know.md)
[A collection of (mostly) technical things every software developer should know about](mtdvio/every-programmer-should-know.md)
[86.9k](mtdvio/every-programmer-should-know.md)
[storybookjs/storybook](storybookjs/storybook.md)
[Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation](storybookjs/storybook.md)
[86.4k](storybookjs/storybook.md)
[shadcn-ui/ui](shadcn-ui/ui.md)
[A set of beautifully-designed, accessible components and a code distribution platform. Works with your favorite frameworks. Open Source. Open Code.](shadcn-ui/ui.md)
[85.5k](shadcn-ui/ui.md)
[nvm-sh/nvm](nvm-sh/nvm.md)
[Node Version Manager - POSIX-compliant bash script to manage multiple active node.js versions](nvm-sh/nvm.md)
[84.0k](nvm-sh/nvm.md)
[fastapi/fastapi](fastapi/fastapi.md)
[FastAPI framework, high performance, easy to learn, fast to code, ready for production](fastapi/fastapi.md)
[83.4k](fastapi/fastapi.md)
[django/django](django/django.md)
[The Web framework for perfectionists with deadlines.](django/django.md)
[83.2k](django/django.md)
[florinpop17/app-ideas](florinpop17/app-ideas.md)
[A Collection of application ideas which can be used to improve your coding skills.](florinpop17/app-ideas.md)
[82.9k](florinpop17/app-ideas.md)
[bitcoin/bitcoin](bitcoin/bitcoin.md)
[Bitcoin Core integration/staging tree](bitcoin/bitcoin.md)
[82.9k](bitcoin/bitcoin.md)
[ChatGPTNextWeb/NextChat](ChatGPTNextWeb/NextChat.md)
[✨ Light and Fast AI Assistant. Support: Web | iOS | MacOS | Android | Linux | Windows](ChatGPTNextWeb/NextChat.md)
[82.8k](ChatGPTNextWeb/NextChat.md)
[sveltejs/svelte](sveltejs/svelte.md)
[web development for the rest of us](sveltejs/svelte.md)
[82.3k](sveltejs/svelte.md)
[n8n-io/n8n](n8n-io/n8n.md)
[Fair-code workflow automation platform with native AI capabilities. Combine visual building with custom code, self-host or cloud, 400+ integrations.](n8n-io/n8n.md)
[82.1k](n8n-io/n8n.md)
[gin-gonic/gin](gin-gonic/gin.md)
[Gin is a HTTP web framework written in Go (Golang). It features a Martini-like API with much better performance -- up to 40 times faster. If you need smashing performance, get yourself some Gin.](gin-gonic/gin.md)
[81.8k](gin-gonic/gin.md)
[opencv/opencv](opencv/opencv.md)
[Open Source Computer Vision Library](opencv/opencv.md)
[81.7k](opencv/opencv.md)
[animate-css/animate.css](animate-css/animate.css.md)
[🍿 A cross-browser library of CSS animations. As easy to use as an easy thing.](animate-css/animate.css.md)
[81.6k](animate-css/animate.css.md)
[gothinkster/realworld](gothinkster/realworld.md)
["The mother of all demo apps" — Exemplary fullstack Medium.com clone powered by React, Angular, Node, Django, and many more](gothinkster/realworld.md)
[81.4k](gothinkster/realworld.md)
[supabase/supabase](supabase/supabase.md)
[The open source Firebase alternative. Supabase gives you a dedicated Postgres database to build your web, mobile, and AI applications.](supabase/supabase.md)
[81.0k](supabase/supabase.md)
[laravel/laravel](laravel/laravel.md)
[Laravel is a web application framework with expressive, elegant syntax. We’ve already laid the foundation for your next big idea — freeing you to create without sweating the small things.](laravel/laravel.md)
[80.6k](laravel/laravel.md)
[openai/whisper](openai/whisper.md)
[Robust Speech Recognition via Large-Scale Weak Supervision](openai/whisper.md)
[80.1k](openai/whisper.md)
[macrozheng/mall](macrozheng/mall.md)
[mall项目是一套电商系统，包括前台商城系统及后台管理系统，基于Spring Boot+MyBatis实现，采用Docker容器化部署。 前台商城系统包含首页门户、商品推荐、商品搜索、商品展示、购物车、订单流程、会员中心、客户服务、帮助中心等模块。 后台管理系统包含商品管理、订单管理、会员管理、促销管理、运营管理、内容管理、统计报表、财务管理、权限管理、设置等模块。](macrozheng/mall.md)
[79.9k](macrozheng/mall.md)
[gohugoio/hugo](gohugoio/hugo.md)
[The world’s fastest framework for building websites.](gohugoio/hugo.md)
[79.6k](gohugoio/hugo.md)
[tonsky/FiraCode](tonsky/FiraCode.md)
[Free monospaced font with programming ligatures](tonsky/FiraCode.md)
[78.7k](tonsky/FiraCode.md)
[microsoft/generative-ai-for-beginners](microsoft/generative-ai-for-beginners.md)
[21 Lessons, Get Started Building with Generative AI 🔗 https://microsoft.github.io/generative-ai-for-beginners/](microsoft/generative-ai-for-beginners.md)
[78.5k](microsoft/generative-ai-for-beginners.md)
[ggml-org/llama.cpp](ggml-org/llama.cpp.md)
[LLM inference in C/C++](ggml-org/llama.cpp.md)
[78.3k](ggml-org/llama.cpp.md)
[2dust/v2rayN](2dust/v2rayN.md)
[A GUI client for Windows, Linux and macOS, support Xray and sing-box and others](2dust/v2rayN.md)
[78.2k](2dust/v2rayN.md)
[oven-sh/bun](oven-sh/bun.md)
[Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one](oven-sh/bun.md)
[77.5k](oven-sh/bun.md)
[tensorflow/models](tensorflow/models.md)
[Models and examples built with TensorFlow](tensorflow/models.md)
[77.5k](tensorflow/models.md)
[doocs/advanced-java](doocs/advanced-java.md)
[😮 Core Interview Questions & Answers For Experienced Java(Backend) Developers | 互联网 Java 工程师进阶知识完全扫盲：涵盖高并发、分布式、高可用、微服务、海量数据处理等领域知识](doocs/advanced-java.md)
[77.5k](doocs/advanced-java.md)
[spring-projects/spring-boot](spring-projects/spring-boot.md)
[Spring Boot helps you to create Spring-powered, production-grade applications and services with absolute minimum fuss.](spring-projects/spring-boot.md)
[76.8k](spring-projects/spring-boot.md)
[3b1b/manim](3b1b/manim.md)
[Animation engine for explanatory math videos](3b1b/manim.md)
[76.8k](3b1b/manim.md)
[MisterBooo/LeetCodeAnimation](MisterBooo/LeetCodeAnimation.md)
[Demonstrate all the questions on LeetCode in the form of animation.（用动画的形式呈现解LeetCode题目的思路）](MisterBooo/LeetCodeAnimation.md)
[75.8k](MisterBooo/LeetCodeAnimation.md)
[FortAwesome/Font-Awesome](FortAwesome/Font-Awesome.md)
[The iconic SVG, font, and CSS toolkit](FortAwesome/Font-Awesome.md)
[74.9k](FortAwesome/Font-Awesome.md)
[comfyanonymous/ComfyUI](comfyanonymous/ComfyUI.md)
[The most powerful and modular diffusion model GUI, api and backend with a graph/nodes interface.](comfyanonymous/ComfyUI.md)
[74.5k](comfyanonymous/ComfyUI.md)
[netdata/netdata](netdata/netdata.md)
[X-Ray Vision for your infrastructure!](netdata/netdata.md)
[74.3k](netdata/netdata.md)
[typicode/json-server](typicode/json-server.md)
[Get a full fake REST API with zero coding in less than 30 seconds (seriously)](typicode/json-server.md)
[74.0k](typicode/json-server.md)
[bregman-arie/devops-exercises](bregman-arie/devops-exercises.md)
[Linux, Jenkins, AWS, SRE, Prometheus, Docker, Python, Ansible, Git, Kubernetes, Terraform, OpenStack, SQL, NoSQL, Azure, GCP, DNS, Elastic, Network, Virtualization. DevOps Interview Questions](bregman-arie/devops-exercises.md)
[74.0k](bregman-arie/devops-exercises.md)
[Anduin2017/HowToCook](Anduin2017/HowToCook.md)
[程序员在家做饭方法指南。Programmer's guide about how to cook at home (Simplified Chinese only).](Anduin2017/HowToCook.md)
[73.8k](Anduin2017/HowToCook.md)
[nomic-ai/gpt4all](nomic-ai/gpt4all.md)
[GPT4All: Run Local LLMs on Any Device. Open-source and available for commercial use.](nomic-ai/gpt4all.md)
[73.1k](nomic-ai/gpt4all.md)
[anuraghazra/github-readme-stats](anuraghazra/github-readme-stats.md)
[:zap: Dynamically generated stats for your github readmes](anuraghazra/github-readme-stats.md)
[72.6k](anuraghazra/github-readme-stats.md)
[fighting41love/funNLP](fighting41love/funNLP.md)
[中英文敏感词、语言检测、中外手机/电话归属地/运营商查询、名字推断性别、手机号抽取、身份证抽取、邮箱抽取、中日文人名库、中文缩写库、拆字词典、词汇情感值、停用词、反动词表、暴恐词表、繁简体转换、英文模拟中文发音、汪峰歌词生成器、职业名称词库、同义词库、反义词库、否定词库、汽车品牌词库、汽车零件词库、连续英文切割、各种中文词向量、公司名字大全、古诗词库、IT词库、财经词库、成语词库、地名词库、历史名...](fighting41love/funNLP.md)
[72.5k](fighting41love/funNLP.md)
[vitejs/vite](vitejs/vite.md)
[Next generation frontend tooling. It's fast!](vitejs/vite.md)
[72.1k](vitejs/vite.md)
[microsoft/ML-For-Beginners](microsoft/ML-For-Beginners.md)
[12 weeks, 26 lessons, 52 quizzes, classic Machine Learning for all](microsoft/ML-For-Beginners.md)
[71.9k](microsoft/ML-For-Beginners.md)
[ByteByteGoHq/system-design-101](ByteByteGoHq/system-design-101.md)
[Explain complex systems using visuals and simple terms. Help you prepare for system design interviews.](ByteByteGoHq/system-design-101.md)
[71.7k](ByteByteGoHq/system-design-101.md)
[hoppscotch/hoppscotch](hoppscotch/hoppscotch.md)
[Open source API development ecosystem - https://hoppscotch.io (open-source alternative to Postman, Insomnia)](hoppscotch/hoppscotch.md)
[71.2k](hoppscotch/hoppscotch.md)
[coder/code-server](coder/code-server.md)
[VS Code in the browser](coder/code-server.md)
[71.1k](coder/code-server.md)
[nestjs/nest](nestjs/nest.md)
[A progressive Node.js framework for building efficient, scalable, and enterprise-grade server-side applications with TypeScript/JavaScript 🚀](nestjs/nest.md)
[70.5k](nestjs/nest.md)
[CompVis/stable-diffusion](CompVis/stable-diffusion.md)
[A latent text-to-image diffusion model](CompVis/stable-diffusion.md)
[70.4k](CompVis/stable-diffusion.md)
[thedaviddias/Front-End-Checklist](thedaviddias/Front-End-Checklist.md)
[🗂 The perfect Front-End Checklist for modern websites and meticulous developers](thedaviddias/Front-End-Checklist.md)
[69.9k](thedaviddias/Front-End-Checklist.md)
[abi/screenshot-to-code](abi/screenshot-to-code.md)
[Drop in a screenshot and convert it to clean code (HTML/Tailwind/React/Vue)](abi/screenshot-to-code.md)
[69.6k](abi/screenshot-to-code.md)
[moby/moby](moby/moby.md)
[The Moby Project - a collaborative project for the container ecosystem to assemble container-based systems](moby/moby.md)
[69.5k](moby/moby.md)
[syncthing/syncthing](syncthing/syncthing.md)
[Open Source Continuous File Synchronization](syncthing/syncthing.md)
[69.5k](syncthing/syncthing.md)
[junegunn/fzf](junegunn/fzf.md)
[:cherry\_blossom: A command-line fuzzy finder](junegunn/fzf.md)
[69.5k](junegunn/fzf.md)
[pallets/flask](pallets/flask.md)
[The Python micro framework for building web applications.](pallets/flask.md)
[69.3k](pallets/flask.md)
[hakimel/reveal.js](hakimel/reveal.js.md)
[The HTML Presentation Framework](hakimel/reveal.js.md)
[68.7k](hakimel/reveal.js.md)
[base/node](base/node.md)
[Everything required to run your own Base node](base/node.md)
[68.5k](base/node.md)
[Developer-Y/cs-video-courses](Developer-Y/cs-video-courses.md)
[List of Computer Science courses with video lectures.](Developer-Y/cs-video-courses.md)
[68.5k](Developer-Y/cs-video-courses.md)
[d2l-ai/d2l-zh](d2l-ai/d2l-zh.md)
[《动手学深度学习》：面向中文读者、能运行、可讨论。中英文版被70多个国家的500多所大学用于教学。](d2l-ai/d2l-zh.md)
[68.5k](d2l-ai/d2l-zh.md)
[swiftlang/swift](swiftlang/swift.md)
[The Swift Programming Language](swiftlang/swift.md)
[68.4k](swiftlang/swift.md)
[binary-husky/gpt\_academic](binary-husky/gpt_academic.md)
[为GPT/GLM等LLM大语言模型提供实用化交互接口，特别优化论文阅读/润色/写作体验，模块化设计，支持自定义快捷按钮&函数插件，支持Python和C++等项目剖析&自译解功能，PDF/LaTex论文翻译&总结功能，支持并行问询多种LLM模型，支持chatglm3等本地模型。接入通义千问, deepseekcoder, 讯飞星火, 文心一言, llama2, rwkv, claude2, moss...](binary-husky/gpt_academic.md)
[68.2k](binary-husky/gpt_academic.md)
[grafana/grafana](grafana/grafana.md)
[The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more....](grafana/grafana.md)
[67.5k](grafana/grafana.md)
[protocolbuffers/protobuf](protocolbuffers/protobuf.md)
[Protocol Buffers - Google's data interchange format](protocolbuffers/protobuf.md)
[67.3k](protocolbuffers/protobuf.md)
[louislam/uptime-kuma](louislam/uptime-kuma.md)
[A fancy self-hosted monitoring tool](louislam/uptime-kuma.md)
[67.3k](louislam/uptime-kuma.md)
[sdmg15/Best-websites-a-programmer-should-visit](sdmg15/Best-websites-a-programmer-should-visit.md)
[:link: Some useful websites for programmers.](sdmg15/Best-websites-a-programmer-should-visit.md)
[66.6k](sdmg15/Best-websites-a-programmer-should-visit.md)
[python/cpython](python/cpython.md)
[The Python programming language](python/cpython.md)
[66.3k](python/cpython.md)
[tesseract-ocr/tesseract](tesseract-ocr/tesseract.md)
[Tesseract Open Source OCR Engine (main repository)](tesseract-ocr/tesseract.md)
[66.2k](tesseract-ocr/tesseract.md)
[strapi/strapi](strapi/strapi.md)
[🚀 Strapi is the leading open-source headless CMS. It’s 100% JavaScript/TypeScript, fully customizable, and developer-first.](strapi/strapi.md)
[66.1k](strapi/strapi.md)
[ventoy/Ventoy](ventoy/Ventoy.md)
[A new bootable USB solution.](ventoy/Ventoy.md)
[66.1k](ventoy/Ventoy.md)
[apache/superset](apache/superset.md)
[Apache Superset is a Data Visualization and Data Exploration Platform](apache/superset.md)
[65.8k](apache/superset.md)
[chartjs/Chart.js](chartjs/Chart.js.md)
[Simple HTML5 Charts using the \<canvas> tag](chartjs/Chart.js.md)
[65.7k](chartjs/Chart.js.md)
[webpack/webpack](webpack/webpack.md)
[A bundler for javascript and friends. Packs many modules into a few bundled assets. Code Splitting allows for loading parts of the application on demand. Through "loaders", modules can be CommonJs, AM...](webpack/webpack.md)
[65.2k](webpack/webpack.md)
[leonardomso/33-js-concepts](leonardomso/33-js-concepts.md)
[📜 33 JavaScript concepts every developer should know.](leonardomso/33-js-concepts.md)
[65.0k](leonardomso/33-js-concepts.md)
[ocornut/imgui](ocornut/imgui.md)
[Dear ImGui: Bloat-free Graphical User interface for C++ with minimal dependencies](ocornut/imgui.md)
[64.8k](ocornut/imgui.md)
[ansible/ansible](ansible/ansible.md)
[Ansible is a radically simple IT automation platform that makes your applications and systems easier to deploy and maintain. Automate everything from code deployment to network configuration to cloud ...](ansible/ansible.md)
[64.8k](ansible/ansible.md)
[swisskyrepo/PayloadsAllTheThings](swisskyrepo/PayloadsAllTheThings.md)
[A list of useful payloads and bypass for Web Application Security and Pentest/CTF](swisskyrepo/PayloadsAllTheThings.md)
[64.7k](swisskyrepo/PayloadsAllTheThings.md)
[kdn251/interviews](kdn251/interviews.md)
[Everything you need to know to get the job.](kdn251/interviews.md)
[64.1k](kdn251/interviews.md)
[xtekky/gpt4free](xtekky/gpt4free.md)
[The official gpt4free repository | various collection of powerful language models | o3 and deepseek r1, gpt-4.5](xtekky/gpt4free.md)
[64.1k](xtekky/gpt4free.md)
[immich-app/immich](immich-app/immich.md)
[High performance self-hosted photo and video management solution.](immich-app/immich.md)
[63.8k](immich-app/immich.md)
[lydiahallie/javascript-questions](lydiahallie/javascript-questions.md)
[A long list of (advanced) JavaScript questions, and their explanations :sparkles:](lydiahallie/javascript-questions.md)
[63.8k](lydiahallie/javascript-questions.md)
[sherlock-project/sherlock](sherlock-project/sherlock.md)
[Hunt down social media accounts by username across social networks](sherlock-project/sherlock.md)
[63.7k](sherlock-project/sherlock.md)
[obsproject/obs-studio](obsproject/obs-studio.md)
[OBS Studio - Free and open source software for live streaming and screen recording](obsproject/obs-studio.md)
[63.6k](obsproject/obs-studio.md)
[caddyserver/caddy](caddyserver/caddy.md)
[Fast and extensible multi-platform HTTP/1-2-3 web server with automatic HTTPS](caddyserver/caddy.md)
[63.6k](caddyserver/caddy.md)
[apache/echarts](apache/echarts.md)
[Apache ECharts is a powerful, interactive charting and data visualization library for browser](apache/echarts.md)
[63.3k](apache/echarts.md)
[openai/openai-cookbook](openai/openai-cookbook.md)
[Examples and guides for using the OpenAI API](openai/openai-cookbook.md)
[63.2k](openai/openai-cookbook.md)
[twitter/the-algorithm](twitter/the-algorithm.md)
[Source code for Twitter's Recommendation Algorithm](twitter/the-algorithm.md)
[63.1k](twitter/the-algorithm.md)
[Eugeny/tabby](Eugeny/tabby.md)
[A terminal for a more modern age](Eugeny/tabby.md)
[63.1k](Eugeny/tabby.md)
[keras-team/keras](keras-team/keras.md)
[Deep Learning for humans](keras-team/keras.md)
[62.9k](keras-team/keras.md)
[kelseyhightower/nocode](kelseyhightower/nocode.md)
[The best way to write secure and reliable applications. Write nothing; deploy nowhere.](kelseyhightower/nocode.md)
[62.6k](kelseyhightower/nocode.md)
[resume/resume.github.com](resume/resume.github.com.md)
[Resumes generated using the GitHub informations](resume/resume.github.com.md)
[62.4k](resume/resume.github.com.md)
[FuelLabs/sway](FuelLabs/sway.md)
[🌴 Empowering everyone to build reliable and efficient smart contracts.](FuelLabs/sway.md)
[62.4k](FuelLabs/sway.md)
[danielmiessler/SecLists](danielmiessler/SecLists.md)
[SecLists is the security tester's companion. It's a collection of multiple types of lists used during security assessments, collected in one place. List types include usernames, passwords, URLs, sensi...](danielmiessler/SecLists.md)
[62.2k](danielmiessler/SecLists.md)
[AppFlowy-IO/AppFlowy](AppFlowy-IO/AppFlowy.md)
[Bring projects, wikis, and teams together with AI. AppFlowy is the AI collaborative workspace where you achieve more without losing control of your data. The leading open source Notion alternative.](AppFlowy-IO/AppFlowy.md)
[62.1k](AppFlowy-IO/AppFlowy.md)
[PKUFlyingPig/cs-self-learning](PKUFlyingPig/cs-self-learning.md)
[计算机自学指南](PKUFlyingPig/cs-self-learning.md)
[62.1k](PKUFlyingPig/cs-self-learning.md)
[scikit-learn/scikit-learn](scikit-learn/scikit-learn.md)
[scikit-learn: machine learning in Python](scikit-learn/scikit-learn.md)
[61.8k](scikit-learn/scikit-learn.md)
[chrislgarry/Apollo-11](chrislgarry/Apollo-11.md)
[Original Apollo 11 Guidance Computer (AGC) source code for the command and lunar modules.](chrislgarry/Apollo-11.md)
[61.6k](chrislgarry/Apollo-11.md)
[TheAlgorithms/Java](TheAlgorithms/Java.md)
[All Algorithms implemented in Java](TheAlgorithms/Java.md)
[61.3k](TheAlgorithms/Java.md)
[reduxjs/redux](reduxjs/redux.md)
[A JS library for predictable global state management](reduxjs/redux.md)
[61.1k](reduxjs/redux.md)
[Alvin9999/new-pac](Alvin9999/new-pac.md)
[翻墙-科学上网、自由上网、免费科学上网、免费翻墙、fanqiang、油管youtube/视频下载、软件、VPN、一键翻墙浏览器，vps一键搭建翻墙服务器脚本/教程，免费shadowsocks/ss/ssr/v2ray/goflyway账号/节点，翻墙梯子，电脑、手机、iOS、安卓、windows、Mac、Linux、路由器翻墙、科学上网、youtube视频下载、youtube油管镜像/免翻墙网站、...](Alvin9999/new-pac.md)
[60.5k](Alvin9999/new-pac.md)
[bradtraversy/design-resources-for-developers](bradtraversy/design-resources-for-developers.md)
[Curated list of design and UI resources from stock photos, web templates, CSS frameworks, UI libraries, tools and much more](bradtraversy/design-resources-for-developers.md)
[60.4k](bradtraversy/design-resources-for-developers.md)
[atom/atom](atom/atom.md)
[:atom: The hackable text editor](atom/atom.md)
[60.4k](atom/atom.md)
[h5bp/Front-end-Developer-Interview-Questions](h5bp/Front-end-Developer-Interview-Questions.md)
[A list of helpful front-end related questions you can use to interview potential candidates, test yourself or completely ignore.](h5bp/Front-end-Developer-Interview-Questions.md)
[60.2k](h5bp/Front-end-Developer-Interview-Questions.md)
[xingshaocheng/architect-awesome](xingshaocheng/architect-awesome.md)
[后端架构师技术图谱](xingshaocheng/architect-awesome.md)
[60.1k](xingshaocheng/architect-awesome.md)
[labmlai/annotated\_deep\_learning\_paper\_implementations](labmlai/annotated_deep_learning_paper_implementations.md)
[🧑‍🏫 60+ Implementations/tutorials of deep learning papers with side-by-side notes 📝; including transformers (original, xl, switch, feedback, vit, ...), optimizers (adam, adabelief, sophia, ...), ga...](labmlai/annotated_deep_learning_paper_implementations.md)
[60.0k](labmlai/annotated_deep_learning_paper_implementations.md)
[adam-p/markdown-here](adam-p/markdown-here.md)
[Google Chrome, Firefox, and Thunderbird extension that lets you write email in Markdown and render it before sending.](adam-p/markdown-here.md)
[59.9k](adam-p/markdown-here.md)
[nektos/act](nektos/act.md)
[Run your GitHub Actions locally 🚀](nektos/act.md)
[59.8k](nektos/act.md)
[facebook/docusaurus](facebook/docusaurus.md)
[Easy to maintain open source documentation websites.](facebook/docusaurus.md)
[59.4k](facebook/docusaurus.md)
[OpenInterpreter/open-interpreter](OpenInterpreter/open-interpreter.md)
[A natural language interface for computers](OpenInterpreter/open-interpreter.md)
[59.1k](OpenInterpreter/open-interpreter.md)
[lobehub/lobe-chat](lobehub/lobe-chat.md)
[🤯 Lobe Chat - an open-source, modern-design AI chat framework. Supports Multi AI Providers( OpenAI / Claude 3 / Gemini / Ollama / DeepSeek / Qwen), Knowledge Base (file upload / knowledge management ...](lobehub/lobe-chat.md)
[58.9k](lobehub/lobe-chat.md)
[jesseduffield/lazygit](jesseduffield/lazygit.md)
[simple terminal UI for git commands](jesseduffield/lazygit.md)
[58.9k](jesseduffield/lazygit.md)
[shadowsocks/shadowsocks-windows](shadowsocks/shadowsocks-windows.md)
[A C# port of shadowsocks](shadowsocks/shadowsocks-windows.md)
[58.8k](shadowsocks/shadowsocks-windows.md)
[localstack/localstack](localstack/localstack.md)
[💻 A fully functional local AWS cloud stack. Develop and test your cloud & Serverless apps offline](localstack/localstack.md)
[58.6k](localstack/localstack.md)
[alacritty/alacritty](alacritty/alacritty.md)
[A cross-platform, OpenGL terminal emulator.](alacritty/alacritty.md)
[58.4k](alacritty/alacritty.md)
[prometheus/prometheus](prometheus/prometheus.md)
[The Prometheus monitoring system and time series database.](prometheus/prometheus.md)
[58.2k](prometheus/prometheus.md)
[meta-llama/llama](meta-llama/llama.md)
[Inference code for Llama models](meta-llama/llama.md)
[58.1k](meta-llama/llama.md)
[spring-projects/spring-framework](spring-projects/spring-framework.md)
[Spring Framework](spring-projects/spring-framework.md)
[57.9k](spring-projects/spring-framework.md)
[juliangarnier/anime](juliangarnier/anime.md)
[JavaScript animation engine](juliangarnier/anime.md)
[57.8k](juliangarnier/anime.md)
[FuelLabs/fuel-core](FuelLabs/fuel-core.md)
[Rust full node implementation of the Fuel v2 protocol.](FuelLabs/fuel-core.md)
[57.7k](FuelLabs/fuel-core.md)
[rust-lang/rustlings](rust-lang/rustlings.md)
[:crab: Small exercises to get you used to reading and writing Rust code!](rust-lang/rustlings.md)
[57.7k](rust-lang/rustlings.md)
[ryanoasis/nerd-fonts](ryanoasis/nerd-fonts.md)
[Iconic font aggregator, collection, & patcher. 3,600+ icons, 50+ patched fonts: Hack, Source Code Pro, more. Glyph collections: Font Awesome, Material Design Icons, Octicons, & more](ryanoasis/nerd-fonts.md)
[57.3k](ryanoasis/nerd-fonts.md)
[zed-industries/zed](zed-industries/zed.md)
[Code at the speed of thought – Zed is a high-performance, multiplayer code editor from the creators of Atom and Tree-sitter.](zed-industries/zed.md)
[57.1k](zed-industries/zed.md)
[nuxt/nuxt](nuxt/nuxt.md)
[The Intuitive Vue Framework.](nuxt/nuxt.md)
[56.8k](nuxt/nuxt.md)
[browser-use/browser-use](browser-use/browser-use.md)
[Make websites accessible for AI agents](browser-use/browser-use.md)
[56.4k](browser-use/browser-use.md)
[NationalSecurityAgency/ghidra](NationalSecurityAgency/ghidra.md)
[Ghidra is a software reverse engineering (SRE) framework](NationalSecurityAgency/ghidra.md)
[56.3k](NationalSecurityAgency/ghidra.md)
[Stirling-Tools/Stirling-PDF](Stirling-Tools/Stirling-PDF.md)
[#1 Locally hosted web application that allows you to perform various operations on PDF files](Stirling-Tools/Stirling-PDF.md)
[56.0k](Stirling-Tools/Stirling-PDF.md)
[scutan90/DeepLearning-500-questions](scutan90/DeepLearning-500-questions.md)
[深度学习500问，以问答形式对常用的概率知识、线性代数、机器学习、深度学习、计算机视觉等热点问题进行阐述，以帮助自己及有需要的读者。 全书分为18个章节，50余万字。由于水平有限，书中不妥之处恳请广大读者批评指正。 未完待续............ 如有意合作，联系scutjy2015@163.com 版权所有，违权必究 Tan 2018.0...](scutan90/DeepLearning-500-questions.md)
[55.8k](scutan90/DeepLearning-500-questions.md)
[gatsbyjs/gatsby](gatsbyjs/gatsby.md)
[The best React-based framework with performance, scalability and security built in.](gatsbyjs/gatsby.md)
[55.8k](gatsbyjs/gatsby.md)
[zylon-ai/private-gpt](zylon-ai/private-gpt.md)
[Interact with your documents using the power of GPT, 100% privately, no data leaks](zylon-ai/private-gpt.md)
[55.6k](zylon-ai/private-gpt.md)
[youngyangyang04/leetcode-master](youngyangyang04/leetcode-master.md)
[《代码随想录》LeetCode 刷题攻略：200道经典题目刷题顺序，共60w字的详细图解，视频难点剖析，50余张思维导图，支持C++，Java，Python，Go，JavaScript等多语言版本，从此算法学习不再迷茫！🔥🔥 来看看，你会发现相见恨晚！🚀](youngyangyang04/leetcode-master.md)
[55.5k](youngyangyang04/leetcode-master.md)
[soimort/you-get](soimort/you-get.md)
[:arrow\_double\_down: Dumb downloader that scrapes the web](soimort/you-get.md)
[55.5k](soimort/you-get.md)
[azl397985856/leetcode](azl397985856/leetcode.md)
[LeetCode Solutions: A Record of My Problem Solving Journey.( leetcode题解，记录自己的leetcode解题之路。)](azl397985856/leetcode.md)
[55.2k](azl397985856/leetcode.md)
[langflow-ai/langflow](langflow-ai/langflow.md)
[Langflow is a powerful tool for building and deploying AI-powered agents and workflows.](langflow-ai/langflow.md)
[55.2k](langflow-ai/langflow.md)
[dair-ai/Prompt-Engineering-Guide](dair-ai/Prompt-Engineering-Guide.md)
[🐙 Guides, papers, lecture, notebooks and resources for prompt engineering](dair-ai/Prompt-Engineering-Guide.md)
[55.1k](dair-ai/Prompt-Engineering-Guide.md)
[clash-verge-rev/clash-verge-rev](clash-verge-rev/clash-verge-rev.md)
[A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience](clash-verge-rev/clash-verge-rev.md)
[55.1k](clash-verge-rev/clash-verge-rev.md)
[tldr-pages/tldr](tldr-pages/tldr.md)
[📚 Collaborative cheatsheets for console commands](tldr-pages/tldr.md)
[54.8k](tldr-pages/tldr.md)
[geekan/MetaGPT](geekan/MetaGPT.md)
[🌟 The Multi-Agent Framework: First AI Software Company, Towards Natural Language Programming](geekan/MetaGPT.md)
[54.7k](geekan/MetaGPT.md)
[ageitgey/face\_recognition](ageitgey/face_recognition.md)
[The world's simplest facial recognition api for Python and the command line](ageitgey/face_recognition.md)
[54.6k](ageitgey/face_recognition.md)
[remix-run/react-router](remix-run/react-router.md)
[Declarative routing for React](remix-run/react-router.md)
[54.6k](remix-run/react-router.md)
[unionlabs/union](unionlabs/union.md)
[The trust-minimized, zero-knowledge bridging protocol, designed for censorship resistance, extremely high security, and usage in decentralized finance.](unionlabs/union.md)
[54.4k](unionlabs/union.md)
[ElemeFE/element](ElemeFE/element.md)
[A Vue.js 2.0 UI Toolkit for Web](ElemeFE/element.md)
[54.2k](ElemeFE/element.md)
[traefik/traefik](traefik/traefik.md)
[The Cloud Native Application Proxy](traefik/traefik.md)
[54.2k](traefik/traefik.md)
[ruanyf/weekly](ruanyf/weekly.md)
[科技爱好者周刊，每周五发布](ruanyf/weekly.md)
[54.2k](ruanyf/weekly.md)
[CorentinJ/Real-Time-Voice-Cloning](CorentinJ/Real-Time-Voice-Cloning.md)
[Clone a voice in 5 seconds to generate arbitrary speech in real-time](CorentinJ/Real-Time-Voice-Cloning.md)
[54.0k](CorentinJ/Real-Time-Voice-Cloning.md)
[jgraph/drawio-desktop](jgraph/drawio-desktop.md)
[Official electron build of draw.io](jgraph/drawio-desktop.md)
[53.9k](jgraph/drawio-desktop.md)
[AntonOsika/gpt-engineer](AntonOsika/gpt-engineer.md)
[CLI platform to experiment with codegen. Precursor to: https://lovable.dev](AntonOsika/gpt-engineer.md)
[53.9k](AntonOsika/gpt-engineer.md)
[nocodb/nocodb](nocodb/nocodb.md)
[🔥 🔥 🔥 Open Source Airtable Alternative](nocodb/nocodb.md)
[53.8k](nocodb/nocodb.md)
[lencx/ChatGPT](lencx/ChatGPT.md)
[🔮 ChatGPT Desktop Application (Mac, Windows and Linux)](lencx/ChatGPT.md)
[53.7k](lencx/ChatGPT.md)
[deepfakes/faceswap](deepfakes/faceswap.md)
[Deepfakes Software For All](deepfakes/faceswap.md)
[53.7k](deepfakes/faceswap.md)
[ultralytics/yolov5](ultralytics/yolov5.md)
[YOLOv5 🚀 in PyTorch > ONNX > CoreML > TFLite](ultralytics/yolov5.md)
[53.4k](ultralytics/yolov5.md)
[FiloSottile/mkcert](FiloSottile/mkcert.md)
[A simple zero-config tool to make locally trusted development certificates with any names you'd like.](FiloSottile/mkcert.md)
[53.1k](FiloSottile/mkcert.md)
[commaai/openpilot](commaai/openpilot.md)
[openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.](commaai/openpilot.md)
[53.1k](commaai/openpilot.md)
[necolas/normalize.css](necolas/normalize.css.md)
[A modern alternative to CSS resets](necolas/normalize.css.md)
[53.0k](necolas/normalize.css.md)
[All-Hands-AI/OpenHands](All-Hands-AI/OpenHands.md)
[🙌 OpenHands: Code Less, Make More](All-Hands-AI/OpenHands.md)
[52.9k](All-Hands-AI/OpenHands.md)
[gorhill/uBlock](gorhill/uBlock.md)
[uBlock Origin - An efficient blocker for Chromium and Firefox. Fast and lean.](gorhill/uBlock.md)
[52.8k](gorhill/uBlock.md)
[psf/requests](psf/requests.md)
[A simple, yet elegant, HTTP library.](psf/requests.md)
[52.8k](psf/requests.md)
[topjohnwu/Magisk](topjohnwu/Magisk.md)
[The Magic Mask for Android](topjohnwu/Magisk.md)
[52.2k](topjohnwu/Magisk.md)
[sharkdp/bat](sharkdp/bat.md)
[A cat(1) clone with wings.](sharkdp/bat.md)
[52.2k](sharkdp/bat.md)
[Z4nzu/hackingtool](Z4nzu/hackingtool.md)
[ALL IN ONE Hacking Tool For Hackers](Z4nzu/hackingtool.md)
[52.2k](Z4nzu/hackingtool.md)
[golang-standards/project-layout](golang-standards/project-layout.md)
[Standard Go Project Layout](golang-standards/project-layout.md)
[51.9k](golang-standards/project-layout.md)
[minio/minio](minio/minio.md)
[MinIO is a high-performance, S3 compatible object store, open sourced under GNU AGPLv3 license.](minio/minio.md)
[51.8k](minio/minio.md)
[BurntSushi/ripgrep](BurntSushi/ripgrep.md)
[ripgrep recursively searches directories for a regex pattern while respecting your gitignore](BurntSushi/ripgrep.md)
[51.7k](BurntSushi/ripgrep.md)
[Textualize/rich](Textualize/rich.md)
[Rich is a Python library for rich text and beautiful formatting in the terminal.](Textualize/rich.md)
[51.7k](Textualize/rich.md)
[pmndrs/zustand](pmndrs/zustand.md)
[🐻 Bear necessities for state management in React](pmndrs/zustand.md)
[51.7k](pmndrs/zustand.md)
[ionic-team/ionic-framework](ionic-team/ionic-framework.md)
[A powerful cross-platform UI toolkit for building native-quality iOS, Android, and Progressive Web Apps with HTML, CSS, and JavaScript.](ionic-team/ionic-framework.md)
[51.6k](ionic-team/ionic-framework.md)
[pi-hole/pi-hole](pi-hole/pi-hole.md)
[A black hole for Internet advertisements](pi-hole/pi-hole.md)
[51.5k](pi-hole/pi-hole.md)
[google/material-design-icons](google/material-design-icons.md)
[Material Design icons by Google (Material Symbols)](google/material-design-icons.md)
[51.4k](google/material-design-icons.md)
[Semantic-Org/Semantic-UI](Semantic-Org/Semantic-UI.md)
[Semantic is a UI component framework based around useful principles from natural language.](Semantic-Org/Semantic-UI.md)
[51.2k](Semantic-Org/Semantic-UI.md)
[google/guava](google/guava.md)
[Google core libraries for Java](google/guava.md)
[50.7k](google/guava.md)
[withastro/astro](withastro/astro.md)
[The web framework for content-driven websites. ⭐️ Star to support our work!](withastro/astro.md)
[50.5k](withastro/astro.md)
[meilisearch/meilisearch](meilisearch/meilisearch.md)
[A lightning-fast search engine API bringing AI-powered hybrid search to your sites and applications.](meilisearch/meilisearch.md)
[50.5k](meilisearch/meilisearch.md)
[mozilla/pdf.js](mozilla/pdf.js.md)
[PDF Reader in JavaScript](mozilla/pdf.js.md)
[50.5k](mozilla/pdf.js.md)
[tiimgreen/github-cheat-sheet](tiimgreen/github-cheat-sheet.md)
[A list of cool features of Git and GitHub.](tiimgreen/github-cheat-sheet.md)
[50.4k](tiimgreen/github-cheat-sheet.md)
[JetBrains/kotlin](JetBrains/kotlin.md)
[The Kotlin Programming Language.](JetBrains/kotlin.md)
[50.4k](JetBrains/kotlin.md)
[wagoodman/dive](wagoodman/dive.md)
[A tool for exploring each layer in a docker image](wagoodman/dive.md)
[50.3k](wagoodman/dive.md)
[hacksider/Deep-Live-Cam](hacksider/Deep-Live-Cam.md)
[real time face swap and one-click video deepfake with only a single image](hacksider/Deep-Live-Cam.md)
[50.3k](hacksider/Deep-Live-Cam.md)
[prettier/prettier](prettier/prettier.md)
[Prettier is an opinionated code formatter.](prettier/prettier.md)
[50.3k](prettier/prettier.md)
[xai-org/grok-1](xai-org/grok-1.md)
[Grok open release](xai-org/grok-1.md)
[50.2k](xai-org/grok-1.md)
[sickcodes/Docker-OSX](sickcodes/Docker-OSX.md)
[Run macOS VM in a Docker! Run near native OSX-KVM in Docker! X11 Forwarding! CI/CD for OS X Security Research! Docker mac Containers.](sickcodes/Docker-OSX.md)
[50.2k](sickcodes/Docker-OSX.md)
[astral-sh/uv](astral-sh/uv.md)
[An extremely fast Python package and project manager, written in Rust.](astral-sh/uv.md)
[50.0k](astral-sh/uv.md)
[rclone/rclone](rclone/rclone.md)
["rsync for cloud storage" - Google Drive, S3, Dropbox, Backblaze B2, One Drive, Swift, Hubic, Wasabi, Google Cloud Storage, Azure Blob, Azure Files, Yandex Files](rclone/rclone.md)
[49.9k](rclone/rclone.md)
[toeverything/AFFiNE](toeverything/AFFiNE.md)
[There can be more than Notion and Miro. AFFiNE(pronounced \[ə‘fain\]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and r...](toeverything/AFFiNE.md)
[49.8k](toeverything/AFFiNE.md)
[facebookresearch/segment-anything](facebookresearch/segment-anything.md)
[The repository provides code for running inference with the SegmentAnything Model (SAM), links for downloading the trained model checkpoints, and example notebooks that show how to use the model.](facebookresearch/segment-anything.md)
[49.8k](facebookresearch/segment-anything.md)
[jgthms/bulma](jgthms/bulma.md)
[Modern CSS framework based on Flexbox](jgthms/bulma.md)
[49.7k](jgthms/bulma.md)
[vuejs/core](vuejs/core.md)
[🖖 Vue.js is a progressive, incrementally-adoptable JavaScript framework for building UI on the web.](vuejs/core.md)
[49.7k](vuejs/core.md)
[ngosang/trackerslist](ngosang/trackerslist.md)
[Updated list of public BitTorrent trackers](ngosang/trackerslist.md)
[49.5k](ngosang/trackerslist.md)
[marktext/marktext](marktext/marktext.md)
[📝A simple and elegant markdown editor, available for Linux, macOS and Windows.](marktext/marktext.md)
[49.3k](marktext/marktext.md)
[mlabonne/llm-course](mlabonne/llm-course.md)
[Course to get into Large Language Models (LLMs) with roadmaps and Colab notebooks.](mlabonne/llm-course.md)
[49.3k](mlabonne/llm-course.md)
[FFmpeg/FFmpeg](FFmpeg/FFmpeg.md)
[Mirror of https://git.ffmpeg.org/ffmpeg.git](FFmpeg/FFmpeg.md)
[49.2k](FFmpeg/FFmpeg.md)
[etcd-io/etcd](etcd-io/etcd.md)
[Distributed reliable key-value store for the most critical data of a distributed system](etcd-io/etcd.md)
[49.1k](etcd-io/etcd.md)
[TryGhost/Ghost](TryGhost/Ghost.md)
[Independent technology for modern publishing, memberships, subscriptions and newsletters.](TryGhost/Ghost.md)
[49.0k](TryGhost/Ghost.md)
[chinese-poetry/chinese-poetry](chinese-poetry/chinese-poetry.md)
[The most comprehensive database of Chinese poetry 🧶最全中华古诗词数据库, 唐宋两朝近一万四千古诗人, 接近5.5万首唐诗加26万宋诗. 两宋时期1564位词人，21050首词。](chinese-poetry/chinese-poetry.md)
[49.0k](chinese-poetry/chinese-poetry.md)
[romkatv/powerlevel10k](romkatv/powerlevel10k.md)
[A Zsh theme](romkatv/powerlevel10k.md)
[48.8k](romkatv/powerlevel10k.md)
[ethereum/go-ethereum](ethereum/go-ethereum.md)
[Go implementation of the Ethereum protocol](ethereum/go-ethereum.md)
[48.8k](ethereum/go-ethereum.md)
[laurent22/joplin](laurent22/joplin.md)
[Joplin - the privacy-focused note taking app with sync capabilities for Windows, macOS, Linux, Android and iOS.](laurent22/joplin.md)
[48.8k](laurent22/joplin.md)
[cypress-io/cypress](cypress-io/cypress.md)
[Fast, easy and reliable testing for anything that runs in a browser.](cypress-io/cypress.md)
[48.5k](cypress-io/cypress.md)
[AlistGo/alist](AlistGo/alist.md)
[🗂️A file list/WebDAV program that supports multiple storages, powered by Gin and Solidjs. / 一个支持多存储的文件列表/WebDAV程序，使用 Gin 和 Solidjs。](AlistGo/alist.md)
[48.4k](AlistGo/alist.md)
[PaddlePaddle/PaddleOCR](PaddlePaddle/PaddleOCR.md)
[Awesome multilingual OCR toolkits based on PaddlePaddle (practical ultra lightweight OCR system, support 80+ languages recognition, provide data annotation and synthesis tools, support training and de...](PaddlePaddle/PaddleOCR.md)
[48.4k](PaddlePaddle/PaddleOCR.md)
[NARKOZ/hacker-scripts](NARKOZ/hacker-scripts.md)
[Based on a true story](NARKOZ/hacker-scripts.md)
[48.4k](NARKOZ/hacker-scripts.md)
[appwrite/appwrite](appwrite/appwrite.md)
[Build like a team of hundreds\_](appwrite/appwrite.md)
[48.2k](appwrite/appwrite.md)
[go-gitea/gitea](go-gitea/gitea.md)
[Git with a cup of tea! Painless self-hosted all-in-one software development service, including Git hosting, code review, team collaboration, package registry and CI/CD](go-gitea/gitea.md)
[48.2k](go-gitea/gitea.md)

---

# Documentation

## Purpose and Scope
The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:
1. Analyze real-time race data from multiple sources
## Key Components
### Data Sources and Processing
The system ingests and processes data from three primary sources:
1. **Race Telemetry (FastF1)**: Lap times, sector data, tire information
2. **Team Radio (OpenF1)**: Audio transcripts from driver-team communications
3. **Video Footage**: Raw race footage for gap calculation and position tracking
Data processing is managed through the `utils/processing.py` module, which contains functions for transforming raw data into analysis-ready formats:
| Function                          | Purpose                                                                 | Source File   |
| --------------------------------- | ----------------------------------------------------------------------- | ------------- |
| `get_processed_race_data()`       | Transforms race telemetry with fuel adjustments and degradation metrics | processing.py |
| `get_processed_gap_data()`        | Calculates gap consistency between cars                                 | processing.py |
### Streamlit Interface
The user interface is built with Streamlit and provides multiple specialized views:
1. **Strategy Recommendations View**: Displays AI-powered recommendations
2. **Gap Analysis View**: Visualizes gaps between cars and identifies strategic opportunities
3. **Radio Analysis View**: Shows insights from team radio communications
4. **Time Predictions View**: Displays lap time predictions
5. **Tire Degradation View**: Analyzes tire wear patterns and performance impacts
The UI components are organized in the `components` directory, with each view implemented as a separate module.
## Data Flow
The following diagram illustrates how data flows through the system from input sources to the user interface:
```
```
Key steps in the data flow:
1. **Data Acquisition**: Raw data is collected from multiple sources
2. **Processing**: The `processing.py` module transforms raw data into standardized formats
3. **Analysis**: Machine learning models generate predictions and insights
4. **Rule Evaluation**: The expert system applies rules to generate recommendations
5. **Visualization**: The UI components render the processed data and recommendations

---

# Documentation

### System Components Diagram
```
```
### Data Flow Architecture
```
```
## 2. Data Sources and Processing Pipeline
The system integrates multiple data sources that are processed through specialized pipelines before being transformed into facts for the expert system.
### Data Sources
The F1 Strategy Manager relies on three primary data sources:
1. **FastF1 API**: Provides official F1 telemetry data including lap times, tire usage, and driver position
2. **OpenF1 API**: Provides team radio communications between drivers and engineers
3. **Race Video Footage**: Used for visual gap calculation between cars
### Processing Components
```
```
### Class Hierarchy
```
```
### Fact Classes Structure
```
```
### Dashboard Component Structure
```
```
### Data Processing Flow Within Dashboard
```
```
## 5. Integration Points
The system uses several integration mechanisms to connect components across different layers.
### Session State Management
Streamlit's session state is used to manage application state and data caching:
```
```
### Fact Transformation and Rule Execution
The integration between data processing and the expert system is managed through fact transformation:
```
```
## 7. System Initialization Sequence
The startup sequence of the application is managed through app.py, which initializes all the necessary components:
```
```
## Summary
The F1 Strategy Manager's architecture integrates multiple data sources and processing pipelines through a modular design centered around an expert system. The system:
1. Collects data from FastF1, OpenF1, and race video
2. Processes this data through specialized pipelines for gap calculation, radio analysis, lap time prediction, and tire degradation modeling
3. Transforms processed data into facts for the rule engine
4. Applies domain-specific rules through the F1CompleteStrategyEngine
5. Resolves conflicts between competing strategy recommendations
6. Presents the results through an interactive Streamlit dashboard
This architecture enables the system to provide comprehensive strategy recommendations that take into account all aspects of Formula 1 racing, from tire wear to gap dynamics and team communications.

---

# Documentation

## Dashboard Architecture
The dashboard is built with Streamlit, a Python framework for creating data applications. It follows a modular design with separate components for each analysis view, connected through a central navigation system.
```
```
### Data Selection
The sidebar also contains controls for data selection, allowing users to:
- View race information (currently fixed to "Spain 2023")
- Select a driver to analyze (from available drivers in the dataset)
When a new driver is selected, the relevant data is reloaded and processed for the selected driver.
## Data Flow
The dashboard implements a data flow pattern that loads, processes, and visualizes race data and strategic recommendations. Data is cached in the Streamlit session state to improve performance when navigating between views.
### Tire Analysis View
The Tire Analysis view focuses on tire performance and degradation throughout the race. It uses a tabbed interface to organize different analyses:
1. **Degradation Rate Analysis**: Shows how quickly tire performance degrades over time
2. **Fuel-Adjusted Analysis**: Compares raw vs. fuel-adjusted tire degradation
3. **Speed Comparison**: Analyzes how sector speeds evolve as tires age
The view uses specialized visualization functions such as `st_plot_degradation_rate()`, `st_plot_regular_vs_adjusted_degradation()`, and `st_plot_speed_vs_tire_age()`.
### Gap Analysis View
The Gap Analysis view examines the gaps between cars throughout the race. It includes:
1. **Gap Evolution**: Shows how gaps to cars ahead and behind evolved during the race
2. **Undercut Opportunities**: Visualizes windows where undercut or overcut strategies were possible
3. **Gap Consistency**: Displays how consistently gaps were maintained over multiple laps
4. **Strategic Insights**: Summarizes strategic opportunities identified from gap analysis
This view helps race engineers identify strategic opportunities based on car position.
### Lap Time Predictions View
This view displays predictions for future lap times based on machine learning models, helping teams anticipate performance changes. It provides:
- Visualization of predicted lap times
- Comparison between actual and predicted performance
- Fuel-adjusted lap time analysis
The predictions are generated using XGBoost models trained on historical race data.
### Team Radio Analysis View
This view analyzes team radio communications for strategic insights, including:
- Radio-based strategic recommendations
- Radio message sentiment analysis
- Key communications that might impact race strategy
The system identifies radio messages that could indicate important events (weather changes, strategic decisions by competitors, etc.).
### Strategy Recommendations View
This central view displays AI-generated strategy recommendations from the expert system. Engineers can review and filter recommendations based on:
- Confidence levels
- Action types
- Strategic urgency
### Strategy Chat Interface
A unique feature allowing engineers to ask natural language questions about race strategy. This LLM-powered interface:
- Provides conversational access to strategy insights
- Explains reasoning behind recommendations
- Allows exploration of alternative strategies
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
## Performance Considerations
The dashboard implements several performance optimizations:
1. **Session State Caching**: Data is loaded once and cached in session state to avoid redundant processing
2. **Selective Data Loading**: Only data for the selected driver is processed when possible
3. **Error Handling**: Robust error handling prevents dashboard crashes when data is missing or models fail
## Key Files and Functions
The dashboard is implemented across several key files:
| File                     | Purpose                                        |

---

# Documentation

## Model Architecture and Data Flow
The machine learning subsystem follows a multi-stage pipeline pattern, where raw data is processed through feature engineering steps before being fed into specialized models. The outputs are then standardized for consumption by the expert system.
```
```
## Lap Time Prediction Model
The lap time prediction component uses XGBoost to forecast lap times with high accuracy (MAE = 0.09s and RMSE = 0.15s). It takes into account multiple factors that influence lap performance including tire compound, tire age, fuel load, and track conditions.
### Model Features and Implementation
The XGBoost model processes a rich set of features derived from race telemetry:
| Feature Category | Examples                                         | Notes                                  |
| ---------------- | ------------------------------------------------ | -------------------------------------- |
| Driver/Team      | `DriverNumber`, `TeamID`                         | Captures team-specific performance     |
| Tire             | `CompoundID`, `TyreAge`                          | Critical for performance understanding |
| Speed            | `SpeedI1`, `SpeedI2`, `SpeedFL`, `SpeedST`       | Speed at different track sectors       |
| Sequential       | `Prev_LapTime`, `LapTime_Delta`, `LapTime_Trend` | Captures performance trends            |
| Race Context     | `Position`, `FuelLoad`, `DRSUsed`                | Situational race factors               |
The model handles sequential data by creating derived features that track changes between laps and performance trends:
```
```
### Usage and Integration
The lap time prediction model is exposed through a central `predict_lap_times()` function that handles the entire pipeline:
1. Loading the trained model
2. Validating input telemetry data
3. Engineering sequential features
4. Making predictions
5. Formatting results for downstream use
The function serves as the main interface between raw telemetry data and the expert system, providing both historical lap time analysis and future lap time forecasts.
## Tire Degradation Model
The tire degradation component uses Temporal Convolutional Networks (TCN) to model how tire performance decreases over time. The model captures the non-linear nature of tire degradation for different compounds.
### Degradation Metrics and Analysis
The system calculates several key degradation metrics from raw lap time data:
| Metric                    | Description                          | Usage                       |
| ------------------------- | ------------------------------------ | --------------------------- |
| `TireDegAbsolute`         | Raw lap time increase from baseline  | Direct performance loss     |
| `TireDegPercent`          | Percentage lap time increase         | Relative performance change |
| `FuelAdjustedDegAbsolute` | Degradation with fuel effect removed | Isolates tire effects       |
| `DegradationRate`         | Lap-to-lap change in performance     | Rate of performance loss    |
These metrics are calculated using functions like `calculate_fuel_adjusted_metrics()` and `calculate_degradation_rate()`.
```
```
### TCN Architecture and Implementation
The Temporal Convolutional Network is specifically designed to handle sequence modeling problems. For tire degradation, it:
1. Takes a window of previous lap performance data (typically 5 laps)
2. Processes through convolutional layers with dilated filters
3. Outputs predictions for future degradation (next 3-5 laps)
This approach captures how tire performance evolves over time, allowing for more accurate pit stop planning.
```
```
## Vision-based Gap Calculation
The YOLOv8 computer vision model is used to identify teams from race footage, enabling gap calculation when telemetry data is unavailable or needs confirmation.
## Performance and Accuracy Metrics
The machine learning models are evaluated on various metrics to ensure reliable strategy recommendations:
| Model                       | Key Metrics               | Performance               |
| --------------------------- | ------------------------- | ------------------------- |
| XGBoost Lap Time Prediction | MAE, RMSE                 | MAE = 0.09s, RMSE = 0.15s |
| TCN Tire Degradation        | Degradation Rate Accuracy | Within ±0.05s/lap         |
| YOLOv8 Team Detection       | mAP50                     | >90%                      |
These metrics guide ongoing model improvements and help users understand the confidence level of strategy recommendations.
## Future Model Enhancements
The machine learning subsystem is designed for extensibility, with plans for:

---

# Documentation

## Purpose and Scope
The NLP pipeline processes Formula 1 team radio messages to extract:
- Overall sentiment (positive, negative, neutral)
- Communication intent (orders, information, questions, etc.)
- Specific racing entities (actions, incidents, track conditions, etc.)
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

---

# Documentation

### Degradation Rules System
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

---

# /private-repo
Private Repository Access - Devin
[powered by](https://devin.ai)
[Devin](https://devin.ai)
# Sign up forDevinto access private repos
You need to sign up for Devin to access and index private repositories.
- Wiki and search for all your Github repos
- $20 minimum to get started on the Core Plan
- Build more with Devin, the AI software engineering agent
[Sign up](https://app.devin.ai/signup)

---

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

---

