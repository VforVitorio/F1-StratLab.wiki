# /VforVitorio/F1_Strat_Manager/2.3-radio-analysis-view

# /VforVitorio/F1_Strat_Manager/2.3-radio-analysis-view

Radio Analysis View | VforVitorio/F1\_Strat\_Manager | 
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

# Radio Analysis View

Relevant source files

- [scripts/app/app\_modules/nlp\_radio\_processing/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/nlp_radio_processing/N03_bert_sentiment.py)
- [scripts/app/components/gap\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py)
- [scripts/app/components/overview\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/overview_view.py)
- [scripts/app/components/radio\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/radio_analysis_view.py)
- [scripts/app/components/team\_radio\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py)

## Purpose and Scope

The Radio Analysis View provides capabilities for analyzing Formula 1 team radio communications to extract strategic insights. This component allows users to upload team radio audio files, transcribe them, analyze the content for sentiment and strategic significance, and integrate findings into the F1 Strategy Manager's recommendation system. For information about NLP models that power this functionality, see [NLP Pipeline](VforVitorio/F1_Strat_Manager/4-nlp-pipeline.md).

Sources: [scripts/app/components/radio\_analysis\_view.py1-59](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/radio_analysis_view.py#L1-L59) [scripts/app/components/team\_radio\_view.py1-43](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py#L1-L43)

## Component Architecture

The Radio Analysis View consists of two main components that work together to provide complete team radio analysis functionality:

1. **Radio Analysis Upload Component** - Allows users to upload and process MP3 audio files
2. **Team Radio Analysis Component** - Displays radio-based strategic recommendations

These components integrate with the broader NLP pipeline that processes team radio communications through multiple stages of analysis.

### Radio Analysis System Architecture

```
```

Sources: [scripts/app/components/radio\_analysis\_view.py1-59](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/radio_analysis_view.py#L1-L59) [scripts/app/components/team\_radio\_view.py1-43](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py#L1-L43)

## Radio Upload Interface

The Radio Analysis Upload component allows users to upload MP3 files containing team radio communications. The component handles the complete processing pipeline from audio to structured data:

1. File upload via Streamlit's file uploader
2. Audio playback for user verification
3. Transcription using Whisper-based speech recognition
4. Analysis of transcribed text for sentiment, intent and entities
5. Display of analysis results in JSON format

### Implementation Workflow

```
```

Sources: [scripts/app/components/radio\_analysis\_view.py12-58](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/radio_analysis_view.py#L12-L58)

## Team Radio Analysis View

The Team Radio Analysis component displays strategic recommendations derived from radio communications. It filters the overall recommendation set to show only those based on radio analysis, such as:

- Weather-related pit stop decisions (`prepare_rain_tires`)
- Strategy adjustments (`reevaluate_pit_window`)
- Pit stop prioritization (`prioritize_pit`)

Each recommendation includes:

- The strategic action to take
- The lap where the recommendation applies
- A detailed explanation of the reasoning
- A confidence score for the recommendation

### Radio Recommendations Display

```
```

Sources: [scripts/app/components/team\_radio\_view.py7-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py#L7-L42)

## NLP Pipeline for Radio Analysis

The Radio Analysis component is powered by a sophisticated natural language processing pipeline that extracts valuable insights from team radio communications. This multi-stage pipeline processes audio files through:

1. **Audio Transcription** - Using Whisper model to convert speech to text
2. **Sentiment Analysis** - Using RoBERTa to classify the emotional tone
3. **Intent Classification** - Identifying the purpose of the message
4. **Named Entity Recognition** - Extracting key entities like drivers, components, and conditions

### RoBERTa Sentiment Analysis Model

The sentiment analysis uses a fine-tuned RoBERTa model specifically adapted for Formula 1 team radio communications. The model:

- Classifies messages as positive, neutral, or negative
- Was trained on a dataset of 530 labeled F1 radio messages
- Achieves 87.50% accuracy on test data
- Handles F1-specific terminology and communication patterns

```
```

Sources: [scripts/app/app\_modules/nlp\_radio\_processing/N03\_bert\_sentiment.py10-160](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/nlp_radio_processing/N03_bert_sentiment.py#L10-L160) [scripts/app/app\_modules/nlp\_radio\_processing/N03\_bert\_sentiment.py161-300](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/nlp_radio_processing/N03_bert_sentiment.py#L161-L300)

### Sentiment Analysis Performance

The RoBERTa model for sentiment analysis delivers strong performance despite challenges of domain-specific language and class imbalance:

| Sentiment Class | Precision  | Recall     | F1-Score   | Support |
| --------------- | ---------- | ---------- | ---------- | ------- |
| Positive        | 66.67%     | 75.00%     | 70.59%     | 8       |
| Neutral         | 91.38%     | 92.98%     | 92.17%     | 57      |
| Negative        | 84.62%     | 73.33%     | 78.57%     | 15      |
| **Overall**     | **87.65%** | **87.50%** | **87.46%** | **80**  |

Sources: [scripts/app/app\_modules/nlp\_radio\_processing/N03\_bert\_sentiment.py850-914](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/nlp_radio_processing/N03_bert_sentiment.py#L850-L914)

## Integration with Strategy Recommendations

The Radio Analysis View integrates with the F1 Strategy Manager's recommendation system through:

1. Creating `RadioFact` objects from analyzed team radio
2. Feeding these facts into the `F1RadioRules` component of the expert system
3. Generating strategy recommendations based on radio insights
4. Displaying radio-specific recommendations in the Team Radio View

### Radio-Based Strategy Generation

```
```

Sources: [scripts/app/components/team\_radio\_view.py24-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py#L24-L42)

## Technical Implementation Details

### Audio Processing Workflow

The main workflow for audio processing is implemented in the `render_radio_analysis_view()` function, which:

1. Creates a temporary directory for uploaded files
2. Saves the uploaded MP3 file to this directory
3. Calls `transcribe_audio()` to convert speech to text
4. Passes the transcription to `analyze_radio_message()` for NLP analysis
5. Displays the analysis results and cleans up temporary files

Key implementation details:

- Uses Streamlit's file upload widget for the user interface
- Handles errors during transcription and analysis
- Manages temporary file cleanup to prevent storage bloat

### Radio-Based Recommendations

The `render_radio_analysis()` function in `team_radio_view.py` processes strategy recommendations and filters them to display only those related to radio communications:

```
```

These recommendations are then displayed with detailed explanations to provide race strategy context derived from team radio communications.

Sources: [scripts/app/components/radio\_analysis\_view.py12-58](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/radio_analysis_view.py#L12-L58) [scripts/app/components/team\_radio\_view.py7-42](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py#L7-L42)

## Best Practices for Radio Analysis

For optimal results when using the Radio Analysis View:

1. **Audio Quality** - Use clear audio recordings with minimal background noise
2. **Complete Messages** - Upload complete radio messages for proper context analysis
3. **Multiple Sources** - Analyze messages from both the team and driver for full context
4. **Time Context** - Consider race conditions at the time of the radio message
5. **Strategic Verification** - Use radio analysis as supporting information, not the sole decision factor

Sources: [scripts/app/components/radio\_analysis\_view.py1-59](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/radio_analysis_view.py#L1-L59) [scripts/app/components/team\_radio\_view.py1-43](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py#L1-L43)

Auto-refresh not enabled yet

Try 
### On this page

- [Radio Analysis View](#radio-analysis-view.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [Component Architecture](#component-architecture.md)
- [Radio Analysis System Architecture](#radio-analysis-system-architecture.md)
- [Radio Upload Interface](#radio-upload-interface.md)
- [Implementation Workflow](#implementation-workflow.md)
- [Team Radio Analysis View](#team-radio-analysis-view.md)
- [Radio Recommendations Display](#radio-recommendations-display.md)
- [NLP Pipeline for Radio Analysis](#nlp-pipeline-for-radio-analysis.md)
- [RoBERTa Sentiment Analysis Model](#roberta-sentiment-analysis-model.md)
- [Sentiment Analysis Performance](#sentiment-analysis-performance.md)
- [Integration with Strategy Recommendations](#integration-with-strategy-recommendations.md)
- [Radio-Based Strategy Generation](#radio-based-strategy-generation.md)
- [Technical Implementation Details](#technical-implementation-details.md)
- [Audio Processing Workflow](#audio-processing-workflow.md)
- [Radio-Based Recommendations](#radio-based-recommendations.md)
- [Best Practices for Radio Analysis](#best-practices-for-radio-analysis.md)