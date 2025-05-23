# Strategy Chat Interface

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

# Strategy Chat Interface

- [scripts/app/components/strategy\_chat.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/strategy_chat.py)
- [scripts/app/utils/data\_loader.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/data_loader.py)

```mermaid
flowchart LR
    subgraph "Data Layer"
        A[Telemetry Data]
        B[Radio Data]
        C[Video Data]
    end
    
    subgraph "Processing Layer"
        D[Data Processing]
        E[Feature Engineering]
    end
    
    subgraph "Analysis Layer"
        F[ML Models]
        G[Computer Vision]
        H[NLP Pipeline]
    end
    
    subgraph "Strategy Layer"
        I[Expert System]
        J[Rule Engine]
    end
    
    subgraph "UI Layer"
        K[Streamlit Dashboard]
    end
    
    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    F --> I
    G --> I
    H --> I
    I --> J
    J --> K
```

The Strategy Chat Interface is an LLM-powered conversational component of the F1 Strategy Manager that enables users to interact with the system through natural language. It provides a ChatGPT-style interface where users can ask questions, seek explanations about race strategy, and analyze F1-related data including uploaded images such as charts and graphs.

This interface serves as a complementary tool to the other specialized data visualization views in the system (see [Strategy Recommendations View](VforVitorio/F1_Strat_Manager/2.1-strategy-recommendations-view.md), [Gap Analysis View](VforVitorio/F1_Strat_Manager/2.2-gap-analysis-view.md), [Radio Analysis View](VforVitorio/F1_Strat_Manager/2.3-radio-analysis-view.md), and [Time Predictions View](VforVitorio/F1_Strat_Manager/2.4-time-predictions-view.md)). While those components provide structured visualizations of specific data types, the Strategy Chat Interface offers a more flexible, conversational way to explore F1 strategy concepts.

## 1. Architecture Overview

The Strategy Chat Interface is built as a Streamlit component that integrates with a locally-hosted LLM service (Ollama) to provide F1-specific strategic insights and explanations.

### Component Architecture

```
```

### Data Flow

```
```

## 2. Key Components

### 2.1 Chat Interface Components

The Streamlit-based interface is divided into three main areas:

1. **Chat History Display**: Shows the conversation history with user and assistant messages
2. **Message Input Area**: Allows users to enter text messages and upload images
3. **Sidebar Management Panel**: Provides chat session management and model configuration options

```
```

### 2.2 Message Structure

The system handles multiple message types (text and images) and maintains them in a standardized format within the session state.

| Field     | Description     | Example                   |
| --------- | --------------- | ------------------------- |
| `role`    | Message author  | `"user"` or `"assistant"` |
| `type`    | Content type    | `"text"` or `"image"`     |
| `content` | Message content | Text string or image data |

## 3. Functionality

### 3.1 Formula 1 Strategic Assistant

The chat interface is specialized for Formula 1 strategy assistance through a carefully crafted system prompt that defines its scope and capabilities:

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Streamlit UI
    participant P as Processing
    participant ML as ML Models
    participant ES as Expert System
    participant D as Data Sources
    
    U->>UI: Request Analysis
    UI->>P: Process Data Request
    P->>D: Fetch Raw Data
    D-->>P: Return Data
    P->>ML: Run Predictions
    ML-->>P: Return Predictions
    P->>ES: Apply Rules
    ES-->>P: Return Recommendations
    P-->>UI: Processed Results
    UI-->>U: Display Analysis
```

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

- Race strategy analysis and recommendations
- Interpretation of F1 data visualizations (charts, tables, etc.)
- Historical race data, driver information, and technical context
- Analysis of uploaded images including lap time charts, tire degradation graphs, and race statistics

The system prompt directs the model to focus exclusively on F1-related topics and to use appropriate F1 terminology.

### 3.2 Image Analysis Capabilities

The interface supports multimodal interaction through image uploads, allowing users to:

1. Upload charts, graphs, or other F1-related images
2. Ask specific questions about the visuals
3. Receive detailed analysis from the F1 strategy assistant

This feature is particularly useful for analyzing complex race data visualizations and getting expert interpretations.

### 3.3 Chat Session Management

Users can manage multiple chat sessions through the sidebar interface:

- Create new chats with the "New chat" button
- Browse and load saved chat sessions
- Delete the current chat session
- Automatically name chat sessions based on context or initial message

This allows users to maintain separate conversations about different aspects of F1 strategy or different races.

## 4. Implementation Details

### 4.1 Streaming Responses

Rather than waiting for the complete LLM response, the interface streams the response in chunks, providing a more interactive experience:

1. User input is sent to the LLM via `handle_user_input_streaming()`
2. Response chunks are streamed back through `stream_llm_response()`
3. The UI is updated in real-time as new chunks arrive
4. The complete response is added to chat history when streaming completes

### 4.2 Model Configuration

Users can customize their interaction through model parameters:

- Select from available Ollama models (with `llama3.2-vision` as default)
- Adjust temperature (creativity) from 0.0 to 1.0 (default 0.2)

The system retrieves available models dynamically from the Ollama service.

### 4.3 External Integration

The `open_chat_with_image()` function allows other components of the F1 Strategy Manager to programmatically open the chat interface with a specific image (such as a chart) for analysis:

```
```

This enables seamless integration between the data visualization components and the conversational interface.

## 5. UI Design

The chat interface follows a modern chat application design with:

- Right-aligned user messages with navy blue background
- Left-aligned assistant messages with gray background
- Support for both text and image content
- Custom CSS styling for readability
- Racing-themed icons (🏎️ for user, 🏁 for assistant)

## 6. Technical Requirements

The Strategy Chat Interface requires:

1. A locally running Ollama service on port 11434
2. Compatible LLM models with multimodal support (for image analysis)
3. Streamlit for the web interface components

If the Ollama service is unavailable, the interface will display appropriate error messages and fallback gracefully.

### On this page

- [Strategy Chat Interface](#strategy-chat-interface.md)
- [1. Architecture Overview](#1-architecture-overview.md)
- [Component Architecture](#component-architecture.md)
- [Data Flow](#data-flow.md)
- [2. Key Components](#2-key-components.md)
- [2.1 Chat Interface Components](#21-chat-interface-components.md)
- [2.2 Message Structure](#22-message-structure.md)
- [3. Functionality](#3-functionality.md)
- [3.1 Formula 1 Strategic Assistant](#31-formula-1-strategic-assistant.md)
- [3.2 Image Analysis Capabilities](#32-image-analysis-capabilities.md)
- [3.3 Chat Session Management](#33-chat-session-management.md)
- [4. Implementation Details](#4-implementation-details.md)
- [4.1 Streaming Responses](#41-streaming-responses.md)
- [4.2 Model Configuration](#42-model-configuration.md)
- [4.3 External Integration](#43-external-integration.md)
- [5. UI Design](#5-ui-design.md)
- [6. Technical Requirements](#6-technical-requirements.md)