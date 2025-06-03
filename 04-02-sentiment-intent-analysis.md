# Sentiment and Intent Analysis
![SVG Diagram 2](images/size-4-2-16.svg)
Relevant source files
- [scripts/NLP\_radio\_processing/N00\_data\_labeling.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N00_data_labeling.ipynb)
- [scripts/NLP\_radio\_processing/N02\_sentiment\_analysis\_vader.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N02_sentiment_analysis_vader.ipynb)
- [scripts/NLP\_radio\_processing/N03\_bert\_sentiment.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N03_bert_sentiment.ipynb)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py)
- [scripts/NLP\_radio\_processing/images/The-RoBERTa-model-architecture.jpg](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/images/The-RoBERTa-model-architecture.jpg)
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