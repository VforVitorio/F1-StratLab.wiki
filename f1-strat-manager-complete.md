# F1 Strategy Manager - Complete Documentation

This document contains the complete documentation for the F1 Strategy Manager project.

> **Note**: Some diagrams are represented as Mermaid diagrams or placeholders. For the original visual representations, please visit the [DeepWiki documentation](https://deepwiki.com/VforVitorio/F1_Strat_Manager).

## Table of Contents

- [Overview](#overview)
- [/](#/)
- [System Architecture](#system-architecture)
- [Strategy Recommendations View](#strategy-recommendations-view)
- [Streamlit Dashboard](#streamlit-dashboard)
- [Installation and Setup](#installation-and-setup)
- [Gap Analysis View](#gap-analysis-view)
- [Radio Analysis View](#radio-analysis-view)
- [Overview](#overview)
- [Strategy Chat Interface](#strategy-chat-interface)
- [Machine Learning Models](#machine-learning-models)
- [Lap Time Prediction](#lap-time-prediction)
- [Tire Degradation Modeling](#tire-degradation-modeling)
- [Time Predictions View](#time-predictions-view)
- [NLP Pipeline](#nlp-pipeline)
- [Radio Transcription](#radio-transcription)
- [Sentiment and Intent Analysis](#sentiment-and-intent-analysis)
- [Vision-based Gap Calculation](#vision-based-gap-calculation)
- [Expert System](#expert-system)
- [Named Entity Recognition](#named-entity-recognition)
- [Degradation Rules](#degradation-rules)
- [Gap Analysis Rules](#gap-analysis-rules)
- [Developer Guide](#developer-guide)
- [Integrated Rule Engine](#integrated-rule-engine)
- [API Reference](#api-reference)
- [Integration Guide](#integration-guide)
- [Radio Message Rules](#radio-message-rules)
- [/private-repo](#/private-repo)

---

# Overview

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

# Overview

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)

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

The F1 Strategy Manager is an integrated AI-powered system for Formula 1 race strategy analysis and decision support. This document provides a technical overview of the system architecture, key components, and data flow, serving as the entry point to understand how the system works.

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

For detailed setup instructions, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md). For information on the Streamlit interface, see [Streamlit Dashboard](VforVitorio/F1_Strat_Manager/2-streamlit-dashboard.md).

## Purpose and Scope

The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:

1. Analyze real-time race data from multiple sources
2. Predict lap times and tire degradation using machine learning models
3. Interpret team radio communications
4. Calculate optimal race strategies based on complex variables
5. Provide actionable recommendations via an interactive dashboard

It targets technical race strategists who need data-driven decision support for critical race situations.

## System Architecture

The F1 Strategy Manager is structured as a multi-layered system with specialized components for data acquisition, processing, analysis, and visualization:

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

```
```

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
| `get_processed_recommendations()` | Loads and filters strategic recommendations                             | processing.py |
| `calculate_gap_consistency()`     | Determines consecutive laps with similar gap windows                    | processing.py |

### Machine Learning Models

The system employs several machine learning models for predictive analytics:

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

1. **XGBoost Model**: Predicts lap times with MAE of 0.09s
2. **TCN (Temporal Convolutional Network)**: Models tire degradation over time
3. **YOLOv8**: Computer vision model for team identification and gap calculation
4. **NLP Pipeline**: Uses Whisper, RoBERTa, and BERT models for radio analysis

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

These models process telemetry data to generate predictions that feed into the expert system for strategic decision-making.

### Expert System

At the core of the strategy recommendation engine is a rule-based expert system built on the Experta framework. It consists of several specialized rule sets that analyze different aspects of race data:

```
```

The `F1CompleteStrategyEngine` integrates multiple rule sets and resolves conflicts to generate coherent strategy recommendations. For more details on the expert system, see [Expert System](VforVitorio/F1_Strat_Manager/5-expert-system.md).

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

```
```

Key steps in the data flow:

1. **Data Acquisition**: Raw data is collected from multiple sources
2. **Processing**: The `processing.py` module transforms raw data into standardized formats
3. **Analysis**: Machine learning models generate predictions and insights
4. **Rule Evaluation**: The expert system applies rules to generate recommendations
5. **Visualization**: The UI components render the processed data and recommendations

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

## Dependencies and Requirements

The system has several key dependencies:

- **Python 3.10+**: Base programming language
- **Data Analysis**: pandas, numpy, matplotlib
- **Machine Learning**: torch, xgboost, transformers, ultralytics
- **API Clients**: fastf1, openf1
- **UI Framework**: streamlit, plotly
- **Expert System**: experta

For a complete list of dependencies, see the requirements.txt file.

## Getting Started

To run the F1 Strategy Manager:

1. Clone the repository
2. Install the required dependencies
3. Run the Streamlit application using `streamlit run scripts/app/app.py`

For detailed setup instructions, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md).

### On this page

- [Overview](#overview.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [System Architecture](#system-architecture.md)
- [Key Components](#key-components.md)
- [Data Sources and Processing](#data-sources-and-processing.md)
- [Machine Learning Models](#machine-learning-models.md)
- [Expert System](#expert-system.md)
- [Streamlit Interface](#streamlit-interface.md)
- [Data Flow](#data-flow.md)
- [Dependencies and Requirements](#dependencies-and-requirements.md)
- [Getting Started](#getting-started.md)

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

# System Architecture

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

# System Architecture

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)
- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)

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

This document provides a comprehensive overview of the F1 Strategy Manager's system architecture, explaining how different components interact to deliver strategic recommendations for Formula 1 racing. The architecture combines data acquisition, machine learning models, natural language processing, expert systems, and visualization components into a cohesive application.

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

For information about installing and setting up the system, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md).

## 1. High-Level Architecture Overview

The F1 Strategy Manager follows a layered architecture where data flows from external sources through processing pipelines to an expert system that generates recommendations, which are then presented through a Streamlit dashboard.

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

### System Components Diagram

```
```

### Data Flow Architecture

```
```

## 2. Data Sources and Processing Pipeline

The system integrates multiple data sources that are processed through specialized pipelines before being transformed into facts for the expert system.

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

### Data Sources

The F1 Strategy Manager relies on three primary data sources:

1. **FastF1 API**: Provides official F1 telemetry data including lap times, tire usage, and driver position
2. **OpenF1 API**: Provides team radio communications between drivers and engineers
3. **Race Video Footage**: Used for visual gap calculation between cars

### Processing Components

```
```

### Fact Transformation Pipeline

A critical aspect of the architecture is the transformation of raw data into facts that can be processed by the expert system rule engine:

```
```

## 3. Expert System Architecture

The expert system is the core decision-making component that evaluates facts, applies domain-specific rules, and generates strategy recommendations.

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

### Class Hierarchy

```
```

### Fact Classes Structure

```
```

### Rule Conflict Resolution Process

```
```

## 4. Streamlit Dashboard Architecture

The user interface is built with Streamlit and organized into multiple views for different aspects of strategy analysis.

### Dashboard Component Structure

```
```

### Data Processing Flow Within Dashboard

```
```

## 5. Integration Points

The system uses several integration mechanisms to connect components across different layers.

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

### Session State Management

Streamlit's session state is used to manage application state and data caching:

```
```

### Fact Transformation and Rule Execution

The integration between data processing and the expert system is managed through fact transformation:

```
```

## 6. Technologies and Dependencies

The system relies on a wide range of technologies and libraries to deliver its functionality:

| Component       | Technologies                   | Purpose                               |
| --------------- | ------------------------------ | ------------------------------------- |
| Data Sources    | FastF1, OpenF1, OpenCV         | Retrieve race data and process video  |
| ML Models       | XGBoost, PyTorch (TCN), YOLOv8 | Prediction and computer vision        |
| NLP Pipeline    | Whisper, BERT, RoBERTa         | Audio transcription and text analysis |
| Expert System   | Experta (Python rule engine)   | Rule-based strategy generation        |
| Dashboard       | Streamlit, Plotly              | Interactive visualization             |
| Data Processing | Pandas, NumPy                  | Data manipulation and analysis        |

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

This architecture enables the system to provide comprehensive strategy recommendations that take into account all aspects of Formula 1 racing, from tire wear to gap dynamics and team communications.

### On this page

- [System Architecture](#system-architecture.md)
- [1. High-Level Architecture Overview](#1-high-level-architecture-overview.md)
- [System Components Diagram](#system-components-diagram.md)
- [Data Flow Architecture](#data-flow-architecture.md)
- [2. Data Sources and Processing Pipeline](#2-data-sources-and-processing-pipeline.md)
- [Data Sources](#data-sources.md)
- [Processing Components](#processing-components.md)
- [Fact Transformation Pipeline](#fact-transformation-pipeline.md)
- [3. Expert System Architecture](#3-expert-system-architecture.md)
- [Class Hierarchy](#class-hierarchy.md)
- [Fact Classes Structure](#fact-classes-structure.md)
- [Rule Conflict Resolution Process](#rule-conflict-resolution-process.md)
- [4. Streamlit Dashboard Architecture](#4-streamlit-dashboard-architecture.md)
- [Dashboard Component Structure](#dashboard-component-structure.md)
- [Data Processing Flow Within Dashboard](#data-processing-flow-within-dashboard.md)
- [5. Integration Points](#5-integration-points.md)
- [Session State Management](#session-state-management.md)
- [Fact Transformation and Rule Execution](#fact-transformation-and-rule-execution.md)
- [6. Technologies and Dependencies](#6-technologies-and-dependencies.md)
- [7. System Initialization Sequence](#7-system-initialization-sequence.md)
- [Summary](#summary.md)

---

# Strategy Recommendations View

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

# Strategy Recommendations View

- [scripts/app/assets/style.css](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/assets/style.css)
- [scripts/app/components/recommendations\_module/\_\_init\_\_.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_module/__init__.py)
- [scripts/app/components/recommendations\_module/optimal\_strategy\_generator.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_module/optimal_strategy_generator.py)
- [scripts/app/components/recommendations\_module/recommendations\_helpers.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_module/recommendations_helpers.py)
- [scripts/app/components/recommendations\_module/strategy\_comparator.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_module/strategy_comparator.py)
- [scripts/app/components/recommendations\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/recommendations_view.py)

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

## Purpose and Scope

The Strategy Recommendations View is a critical component of the F1 Strategy Manager dashboard that presents AI-powered race strategy recommendations to users. This view enables teams to analyze, filter, and visualize strategic recommendations generated by the expert system, explore optimal strategy plans, and compare alternative approaches. For information about the underlying expert system that generates these recommendations, see [Expert System](VforVitorio/F1_Strat_Manager/5-expert-system.md) and [Integrated Rule Engine](VforVitorio/F1_Strat_Manager/5.4-integrated-rule-engine.md).

## Component Overview

This component serves as the primary interface for interacting with the strategy recommendations generated by the expert system. It processes recommendation data, provides filtering capabilities, and offers multiple visualizations to help users understand and evaluate potential race strategies.

```
```

## Main Components

### 1. Statistics Dashboard

The top section displays key metrics of the recommendations:

- Total number of recommendations
- Number of unique action types
- Average confidence score
- Maximum priority level

```
```

### 2. Filtering and Sorting Controls

The view provides extensive filtering capabilities:

- Confidence threshold slider
- Priority level multiselect
- Race phase filtering
- Sorting options (lap-based, confidence-based, or priority-based)

The filters affect all visualizations and cards displayed below.

### 3. Visualization Components

#### 3.1 Recommendation Timeline

A scatter plot visualization where:

- X-axis represents lap numbers
- Y-axis represents different recommendation types
- Point size represents confidence level
- Color represents action type

This timeline provides a race-wide overview of when different recommendations are triggered.

```
```

#### 3.2 Distribution Charts

Two charts that show:

1. **Priority Distribution** - Pie chart showing the distribution of recommendations by priority level
2. **Confidence Distribution** - Histogram showing the distribution of confidence scores

These visualizations help users understand the overall characteristics of the recommendations dataset.

### 4. Recommendation Cards

Detailed cards displaying specific recommendation information:

- Action type and lap number
- Explanation text
- Confidence score and priority level
- Rule that fired the recommendation
- Additional context (tire compound, race phase)
- Simulation capability for impact analysis

The cards can be viewed in two modes:

- Grouped by action type
- Chronological view (sorted by lap number)

## Optimal Strategy Generation

The view includes functionality to generate an optimal race strategy by selecting a compatible subset of recommendations. The algorithm resolves conflicts between incompatible actions that occur within a short time span.

```
```

### Conflict Resolution Logic

The optimal strategy generator identifies and resolves conflicts using an incompatibility matrix. Actions that are mutually exclusive (like pit\_stop and extend\_stint) cannot both be included if they occur within 2 laps of each other. The algorithm prioritizes recommendations based on:

1. Lap number (ascending)
2. Priority (descending)
3. Confidence (descending)

It ensures at least one pit stop is included in the final strategy, even if it needs to be added separately.

### Strategy Visualizations

The optimal strategy is visualized through:

1. **Step Chart** - Shows the sequence of actions across laps
2. **Swimlane Chart** - Displays actions organized by type across laps
3. **Summary Table** - Tabular data with all recommendation details

## Strategy Comparison

The strategy comparison section allows users to compare different strategy approaches:

1. **Optimal Strategy** - Balanced approach based on priority, confidence, and timing
2. **Aggressive Strategy** - Higher priority actions earlier in the race
3. **Conservative Strategy** - Lower priority actions later in the race

```
```

### Key Comparison Metrics

The comparison extracts and displays:

- First pit stop lap
- Number of pit stops
- Shortest and longest stint durations
- Action counts by type
- Total number of actions
- Action sequence visualization

These metrics help teams evaluate the trade-offs between aggressive and conservative approaches.

### Alternative Strategy Generation

The component can generate alternative strategies using modified selection algorithms:

1. **Aggressive Strategy** - Prioritizes:

   - Highest priority actions
   - Earliest intervention
   - Higher confidence scores

2. **Conservative Strategy** - Prioritizes:

   - Lowest priority actions
   - Later interventions
   - Higher confidence scores

Both alternatives use the same conflict resolution approach as the optimal strategy but with different sorting priorities.

## Data Flow and Integration

The Strategy Recommendations View integrates with other components in the F1 Strategy Manager system:

```
```

The view receives recommendation data from the expert system, processes it using helper functions, generates optimal strategies, and renders the UI components through Streamlit.

## Styling and Visual Design

The component uses custom CSS styling defined in the application's style.css file for:

- Stat cards
- Recommendation cards
- Charts and visualizations
- Filters and controls

The styling follows a dark theme with consistent color coding for different action types.

| Action Type             | Color Code |
| ----------------------- | ---------- |
| pit\_stop               | #FF5733    |
| extend\_stint           | #33FF57    |
| prepare\_pit            | #5733FF    |
| perform\_undercut       | #33FFEC    |
| defensive\_pit          | #FF33EB    |
| prioritize\_pit         | #FFBD33    |
| prepare\_rain\_tires    | #3385FF    |
| reevaluate\_pit\_window | #FF3333    |
| recovery\_push          | #FCFF33    |
| push\_strategy          | #33FFBD    |
| perform\_overcut        | #BD33FF    |
| consider\_pit           | #FF8833    |
| adjust\_pit\_window     | #33FFC1    |

### On this page

- [Strategy Recommendations View](#strategy-recommendations-view.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [Component Overview](#component-overview.md)
- [Main Components](#main-components.md)
- [1. Statistics Dashboard](#1-statistics-dashboard.md)
- [2. Filtering and Sorting Controls](#2-filtering-and-sorting-controls.md)
- [3. Visualization Components](#3-visualization-components.md)
- [3.1 Recommendation Timeline](#31-recommendation-timeline.md)
- [3.2 Distribution Charts](#32-distribution-charts.md)
- [4. Recommendation Cards](#4-recommendation-cards.md)
- [Optimal Strategy Generation](#optimal-strategy-generation.md)
- [Conflict Resolution Logic](#conflict-resolution-logic.md)
- [Strategy Visualizations](#strategy-visualizations.md)
- [Strategy Comparison](#strategy-comparison.md)
- [Key Comparison Metrics](#key-comparison-metrics.md)
- [Alternative Strategy Generation](#alternative-strategy-generation.md)
- [Data Flow and Integration](#data-flow-and-integration.md)
- [Styling and Visual Design](#styling-and-visual-design.md)

---

# Streamlit Dashboard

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

# Streamlit Dashboard

- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/components/gap\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py)
- [scripts/app/components/overview\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/overview_view.py)
- [scripts/app/components/team\_radio\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)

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

The Streamlit Dashboard serves as the primary user interface for the F1 Strategy Manager system. It provides an interactive environment where race engineers can analyze data, visualize insights, and receive strategic recommendations. This central hub integrates output from various subsystems including tire degradation models, gap analysis, lap time predictions, and team radio analysis.

For information about the expert system generating recommendations, see [Expert System](VforVitorio/F1_Strat_Manager/5-expert-system.md), and for details on the machine learning models powering the predictions, see [Machine Learning Models](VforVitorio/F1_Strat_Manager/3-machine-learning-models.md).

## Dashboard Architecture

The dashboard is built with Streamlit, a Python framework for creating data applications. It follows a modular design with separate components for each analysis view, connected through a central navigation system.

```
```

## Navigation and User Interface

The dashboard provides a consistent navigation structure through a sidebar that allows users to switch between different analysis views. The main application file handles the routing logic and maintains the application state.

### Main Navigation Structure

The navigation is implemented as a sidebar with radio buttons for different views:

```
- Overview
- Tire Analysis
- Gap Analysis
- Lap Time Predictions
- Team Radio Analysis
- Strategy Recommendations
- Competitive Analysis
- Vision Gap Extraction
- Strategy Chat
- Export Strategy Report
```

### Data Selection

The sidebar also contains controls for data selection, allowing users to:

- View race information (currently fixed to "Spain 2023")
- Select a driver to analyze (from available drivers in the dataset)

When a new driver is selected, the relevant data is reloaded and processed for the selected driver.

## Data Flow

The dashboard implements a data flow pattern that loads, processes, and visualizes race data and strategic recommendations. Data is cached in the Streamlit session state to improve performance when navigating between views.

```
```

## Main View Components

The dashboard consists of several key view components, each focusing on a specific aspect of race strategy analysis.

### Overview View

The Overview view provides a high-level summary of the race performance for the selected driver. It includes:

- Key metrics (average degradation, pit stops, final position)
- Lap time evolution chart with tire compound visualization
- Multi-driver lap time comparison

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
| ------------------------ | ---------------------------------------------- |
| `app.py`                 | Main application entry point and routing logic |
| `utils/processing.py`    | Data processing functions                      |
| `utils/visualization.py` | Visualization functions                        |
| `utils/data_loader.py`   | Data loading functions                         |
| `components/*.py`        | Individual view components                     |

The modular structure allows for easy maintenance and extension of dashboard functionality.

## Conclusion

The Streamlit Dashboard provides a comprehensive interface for the F1 Strategy Manager system, integrating data from various sources and presenting it through intuitive visualizations. The dashboard connects ML models, the expert system, and raw data to deliver actionable insights for race engineers.

Future enhancements may include additional views, more advanced visualizations, and deeper integration with live data sources during races.

### On this page

- [Streamlit Dashboard](#streamlit-dashboard.md)
- [Dashboard Architecture](#dashboard-architecture.md)
- [Navigation and User Interface](#navigation-and-user-interface.md)
- [Main Navigation Structure](#main-navigation-structure.md)
- [Data Selection](#data-selection.md)
- [Data Flow](#data-flow.md)
- [Main View Components](#main-view-components.md)
- [Overview View](#overview-view.md)
- [Tire Analysis View](#tire-analysis-view.md)
- [Gap Analysis View](#gap-analysis-view.md)
- [Lap Time Predictions View](#lap-time-predictions-view.md)
- [Team Radio Analysis View](#team-radio-analysis-view.md)
- [Strategy Recommendations View](#strategy-recommendations-view.md)
- [Strategy Chat Interface](#strategy-chat-interface.md)
- [Data Visualization](#data-visualization.md)
- [Key Visualization Functions](#key-visualization-functions.md)
- [Integration with Other Subsystems](#integration-with-other-subsystems.md)
- [Performance Considerations](#performance-considerations.md)
- [Key Files and Functions](#key-files-and-functions.md)
- [Conclusion](#conclusion.md)

---

# Installation and Setup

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

# Installation and Setup

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/app/components/\_\_init\_\_.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/__init__.py)
- [scripts/app/utils/\_\_init\_\_.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/__init__.py)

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

This page provides comprehensive instructions for installing the F1 Strategy Manager system, setting up the required environment, and running the application. For information about the overall system architecture, see [System Architecture](VforVitorio/F1_Strat_Manager/1.1-system-architecture.md).

## System Requirements

Before installing the F1 Strategy Manager, ensure your system meets the following requirements:

| Component | Requirement                                                   |
| --------- | ------------------------------------------------------------- |
| Python    | 3.10 or higher                                                |
| GPU       | CUDA-compatible (for local training and video inference)      |
| Storage   | At least 5GB of free space for code, dependencies, and models |
| Memory    | Minimum 8GB RAM (16GB recommended)                            |
| OS        | Windows, Linux, or macOS                                      |

## Environment Setup

The F1 Strategy Manager uses Python virtual environments to manage dependencies. The following diagram illustrates the environment setup process:

```
```

### Creating a Virtual Environment

1. Clone the repository:

```
```

2. Create and activate a virtual environment:

```
```

## Installing Dependencies

The project requires numerous Python libraries for data processing, machine learning, visualization, and the user interface. All dependencies are listed in the requirements.txt file.

### Core Dependencies

```
```

To install all dependencies:

```
```

The requirements.txt file contains all necessary packages, including version specifications for compatibility.

### Critical Dependencies

The following dependencies are critical for specific subsystems:

| Dependency            | Purpose                  | Subsystem                    |
| --------------------- | ------------------------ | ---------------------------- |
| fastf1, openf1        | Formula 1 data access    | Data Extraction              |
| torch, xgboost        | Machine learning models  | Predictive Models            |
| ultralytics           | YOLOv8 object detection  | Vision-based Gap Calculation |
| transformers, whisper | NLP processing           | Radio Analysis Pipeline      |
| streamlit             | Web interface            | User Interface               |
| experta               | Rule-based expert system | Strategy Engine              |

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

## Running the Application

After installation, you can run the F1 Strategy Manager using Streamlit:

```
```

The application will start and open in your default web browser. If it doesn't open automatically, access it at `http://localhost:8501`.

## Application Structure

The following diagram shows the key components of the installed system and how they interact:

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

```
```

## Data and Model Management

The F1 Strategy Manager uses several data sources and pre-trained models. Some files are excluded from version control as specified in the gitignore file:

```
data/           # Raw and processed data
models/         # Trained models
outputs/        # Generated outputs
f1_cache/       # FastF1 cache
yolo-files      # YOLOv8 model files
```

You may need to download these files separately or generate them by running the training scripts.

## Configuration (Optional)

The system doesn't require explicit configuration after installation, but you may want to customize certain aspects:

1. **FastF1 cache location**: The system uses FastF1's built-in caching, which defaults to a directory in the project. You can customize this by setting the appropriate environment variables.

2. **GPU settings**: If you have multiple GPUs, you might want to specify which one to use by setting the `CUDA_VISIBLE_DEVICES` environment variable.

## Troubleshooting

### Common Issues

| Issue                | Solution                                            |
| -------------------- | --------------------------------------------------- |
| Missing dependencies | Run `pip install -r requirements.txt` again         |
| CUDA/GPU errors      | Ensure you have compatible NVIDIA drivers installed |
| Model file missing   | Download required model files or check paths        |
| Memory errors        | Reduce batch sizes or use a machine with more RAM   |

### Checking Installation

To verify that all components are correctly installed, run:

```
```

If this command executes without errors, the core dependencies are correctly installed.

### On this page

- [Installation and Setup](#installation-and-setup.md)
- [System Requirements](#system-requirements.md)
- [Environment Setup](#environment-setup.md)
- [Creating a Virtual Environment](#creating-a-virtual-environment.md)
- [Installing Dependencies](#installing-dependencies.md)
- [Core Dependencies](#core-dependencies.md)
- [Critical Dependencies](#critical-dependencies.md)
- [Running the Application](#running-the-application.md)
- [Application Structure](#application-structure.md)
- [Data and Model Management](#data-and-model-management.md)
- [Configuration (Optional)](#configuration-optional.md)
- [Troubleshooting](#troubleshooting.md)
- [Common Issues](#common-issues.md)
- [Checking Installation](#checking-installation.md)

---

# Gap Analysis View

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

# Gap Analysis View

- [scripts/app/components/competitive\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/competitive_analysis_view.py)
- [scripts/app/components/gap\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py)
- [scripts/app/components/overview\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/overview_view.py)
- [scripts/app/components/report\_export.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/report_export.py)
- [scripts/app/components/team\_radio\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py)
- [scripts/app/components/time\_predictions\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py)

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

## Purpose and Scope

The Gap Analysis View is a critical component of the F1 Strategy Manager dashboard that provides comprehensive visualization and analysis of the gaps between cars throughout a race. This view enables strategists to identify potential undercut and overcut opportunities, analyze gap consistency, and detect strategic windows for pit stops. For information about strategy recommendations derived from gap analysis, see [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md).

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

## System Architecture

The Gap Analysis View integrates with the overall F1 Strategy Manager system as a component of the Streamlit dashboard. It processes gap data collected through telemetry and vision-based gap calculation to provide strategic insights.

### Integration with F1 Strategy Manager

```
```

### Data Flow Process

```
```

## Core Components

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

### 1. Gap Evolution Visualization

The Gap Evolution visualization shows how the gaps to cars ahead and behind changed throughout the race. This helps identify critical phases where relative performance shifted and potential passing opportunities arose.

```
```

### 2. Undercut Opportunities Detection

The Undercut Opportunities visualization identifies specific windows in the race where undercut or overcut strategies were possible based on gap profiles and tire performance.

```
```

### 3. Gap Consistency Analysis

The Gap Consistency Analysis measures how consistently gaps were maintained over multiple laps, which indicates driver performance and tire management capabilities.

```
```

### 4. Strategic Insights Dashboard

The Strategic Insights dashboard provides a summary of identified opportunities based on the gap analysis, including counts of undercut, overcut, and defensive windows.

```
```

## User Interface Structure

The Gap Analysis View is organized into four tabs that provide different perspectives on the gap data:

1. **Gap Evolution**: Visualizes how gaps to cars ahead and behind evolved throughout the race
2. **Undercut Opportunities**: Shows windows where undercut or overcut strategies were possible
3. **Gap Consistency**: Analyzes how consistently gaps were maintained over multiple laps
4. **Strategic Insights**: Provides a summary of strategic opportunities identified from gap analysis

### Tab Structure Implementation

```
```

## Strategic Windows Calculation

The Gap Analysis View relies on the `calculate_strategic_windows` function to identify potential strategic opportunities based on gap data. This function processes raw gap data and adds the following derived fields:

- `consistent_gap_ahead_laps`: Number of consecutive laps with a consistent gap to the car ahead
- `consistent_gap_behind_laps`: Number of consecutive laps with a consistent gap to the car behind
- `undercut_opportunity`: Boolean flag indicating a potential undercut opportunity
- `overcut_opportunity`: Boolean flag indicating a potential overcut opportunity
- `defensive_needed`: Boolean flag indicating a need for defensive strategy

### Strategic Window Data Structure

| Field                         | Type  | Description                                 |
| ----------------------------- | ----- | ------------------------------------------- |
| LapNumber                     | int   | Lap number in the race                      |
| GapToCarAhead                 | float | Gap to car ahead in seconds                 |
| GapToCarBehind                | float | Gap to car behind in seconds                |
| consistent\_gap\_ahead\_laps  | int   | Consecutive laps with consistent gap ahead  |
| consistent\_gap\_behind\_laps | int   | Consecutive laps with consistent gap behind |
| undercut\_opportunity         | bool  | Potential undercut opportunity exists       |
| overcut\_opportunity          | bool  | Potential overcut opportunity exists        |
| defensive\_needed             | bool  | Defensive strategy needed                   |

## Integration with Export Functionality

The Gap Analysis View integrates with the report export functionality, allowing users to include gap analysis visualizations in exported strategy reports.

```
```

## Performance Considerations

The Gap Analysis View is designed to handle potentially large datasets efficiently by:

1. Limiting displayed laps to a valid range (1-66)
2. Using efficient Plotly visualizations for interactive charts
3. Error handling to gracefully manage missing or incomplete data
4. Conditional rendering of components based on data availability

## Practical Application

The Gap Analysis View is particularly useful for:

1. **Race Strategists**: To identify optimal pit stop windows and passing opportunities
2. **Performance Engineers**: To analyze consistent gap maintenance as a driver performance metric
3. **Team Principals**: To understand race dynamics and strategic decision points
4. **Post-Race Analysis**: To evaluate if all strategic opportunities were correctly identified and executed

### On this page

- [Gap Analysis View](#gap-analysis-view.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [System Architecture](#system-architecture.md)
- [Integration with F1 Strategy Manager](#integration-with-f1-strategy-manager.md)
- [Data Flow Process](#data-flow-process.md)
- [Core Components](#core-components.md)
- [1. Gap Evolution Visualization](#1-gap-evolution-visualization.md)
- [2. Undercut Opportunities Detection](#2-undercut-opportunities-detection.md)
- [3. Gap Consistency Analysis](#3-gap-consistency-analysis.md)
- [4. Strategic Insights Dashboard](#4-strategic-insights-dashboard.md)
- [User Interface Structure](#user-interface-structure.md)
- [Tab Structure Implementation](#tab-structure-implementation.md)
- [Strategic Windows Calculation](#strategic-windows-calculation.md)
- [Strategic Window Data Structure](#strategic-window-data-structure.md)
- [Integration with Export Functionality](#integration-with-export-functionality.md)
- [Performance Considerations](#performance-considerations.md)
- [Practical Application](#practical-application.md)

---

# Radio Analysis View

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

# Radio Analysis View

- [scripts/app/app\_modules/nlp\_radio\_processing/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/nlp_radio_processing/N03_bert_sentiment.py)
- [scripts/app/components/gap\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/gap_analysis_view.py)
- [scripts/app/components/overview\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/overview_view.py)
- [scripts/app/components/radio\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/radio_analysis_view.py)
- [scripts/app/components/team\_radio\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/team_radio_view.py)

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

## Purpose and Scope

The Radio Analysis View provides capabilities for analyzing Formula 1 team radio communications to extract strategic insights. This component allows users to upload team radio audio files, transcribe them, analyze the content for sentiment and strategic significance, and integrate findings into the F1 Strategy Manager's recommendation system. For information about NLP models that power this functionality, see [NLP Pipeline](VforVitorio/F1_Strat_Manager/4-nlp-pipeline.md).

## Component Architecture

The Radio Analysis View consists of two main components that work together to provide complete team radio analysis functionality:

1. **Radio Analysis Upload Component** - Allows users to upload and process MP3 audio files
2. **Team Radio Analysis Component** - Displays radio-based strategic recommendations

These components integrate with the broader NLP pipeline that processes team radio communications through multiple stages of analysis.

### Radio Analysis System Architecture

```
```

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

## NLP Pipeline for Radio Analysis

The Radio Analysis component is powered by a sophisticated natural language processing pipeline that extracts valuable insights from team radio communications. This multi-stage pipeline processes audio files through:

1. **Audio Transcription** - Using Whisper model to convert speech to text
2. **Sentiment Analysis** - Using RoBERTa to classify the emotional tone
3. **Intent Classification** - Identifying the purpose of the message
4. **Named Entity Recognition** - Extracting key entities like drivers, components, and conditions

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

### RoBERTa Sentiment Analysis Model

The sentiment analysis uses a fine-tuned RoBERTa model specifically adapted for Formula 1 team radio communications. The model:

- Classifies messages as positive, neutral, or negative
- Was trained on a dataset of 530 labeled F1 radio messages
- Achieves 87.50% accuracy on test data
- Handles F1-specific terminology and communication patterns

```
```

### Sentiment Analysis Performance

The RoBERTa model for sentiment analysis delivers strong performance despite challenges of domain-specific language and class imbalance:

| Sentiment Class | Precision  | Recall     | F1-Score   | Support |
| --------------- | ---------- | ---------- | ---------- | ------- |
| Positive        | 66.67%     | 75.00%     | 70.59%     | 8       |
| Neutral         | 91.38%     | 92.98%     | 92.17%     | 57      |
| Negative        | 84.62%     | 73.33%     | 78.57%     | 15      |
| **Overall**     | **87.65%** | **87.50%** | **87.46%** | **80**  |

## Integration with Strategy Recommendations

The Radio Analysis View integrates with the F1 Strategy Manager's recommendation system through:

1. Creating `RadioFact` objects from analyzed team radio
2. Feeding these facts into the `F1RadioRules` component of the expert system
3. Generating strategy recommendations based on radio insights
4. Displaying radio-specific recommendations in the Team Radio View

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

### Radio-Based Strategy Generation

```
```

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

## Best Practices for Radio Analysis

For optimal results when using the Radio Analysis View:

1. **Audio Quality** - Use clear audio recordings with minimal background noise
2. **Complete Messages** - Upload complete radio messages for proper context analysis
3. **Multiple Sources** - Analyze messages from both the team and driver for full context
4. **Time Context** - Consider race conditions at the time of the radio message
5. **Strategic Verification** - Use radio analysis as supporting information, not the sole decision factor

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

---

# Overview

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

# Overview

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)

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

The F1 Strategy Manager is an integrated AI-powered system for Formula 1 race strategy analysis and decision support. This document provides a technical overview of the system architecture, key components, and data flow, serving as the entry point to understand how the system works.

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

For detailed setup instructions, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md). For information on the Streamlit interface, see [Streamlit Dashboard](VforVitorio/F1_Strat_Manager/2-streamlit-dashboard.md).

## Purpose and Scope

The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:

1. Analyze real-time race data from multiple sources
2. Predict lap times and tire degradation using machine learning models
3. Interpret team radio communications
4. Calculate optimal race strategies based on complex variables
5. Provide actionable recommendations via an interactive dashboard

It targets technical race strategists who need data-driven decision support for critical race situations.

## System Architecture

The F1 Strategy Manager is structured as a multi-layered system with specialized components for data acquisition, processing, analysis, and visualization:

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

```
```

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
| `get_processed_recommendations()` | Loads and filters strategic recommendations                             | processing.py |
| `calculate_gap_consistency()`     | Determines consecutive laps with similar gap windows                    | processing.py |

### Machine Learning Models

The system employs several machine learning models for predictive analytics:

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

1. **XGBoost Model**: Predicts lap times with MAE of 0.09s
2. **TCN (Temporal Convolutional Network)**: Models tire degradation over time
3. **YOLOv8**: Computer vision model for team identification and gap calculation
4. **NLP Pipeline**: Uses Whisper, RoBERTa, and BERT models for radio analysis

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

These models process telemetry data to generate predictions that feed into the expert system for strategic decision-making.

### Expert System

At the core of the strategy recommendation engine is a rule-based expert system built on the Experta framework. It consists of several specialized rule sets that analyze different aspects of race data:

```
```

The `F1CompleteStrategyEngine` integrates multiple rule sets and resolves conflicts to generate coherent strategy recommendations. For more details on the expert system, see [Expert System](VforVitorio/F1_Strat_Manager/5-expert-system.md).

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

```
```

Key steps in the data flow:

1. **Data Acquisition**: Raw data is collected from multiple sources
2. **Processing**: The `processing.py` module transforms raw data into standardized formats
3. **Analysis**: Machine learning models generate predictions and insights
4. **Rule Evaluation**: The expert system applies rules to generate recommendations
5. **Visualization**: The UI components render the processed data and recommendations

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

## Dependencies and Requirements

The system has several key dependencies:

- **Python 3.10+**: Base programming language
- **Data Analysis**: pandas, numpy, matplotlib
- **Machine Learning**: torch, xgboost, transformers, ultralytics
- **API Clients**: fastf1, openf1
- **UI Framework**: streamlit, plotly
- **Expert System**: experta

For a complete list of dependencies, see the requirements.txt file.

## Getting Started

To run the F1 Strategy Manager:

1. Clone the repository
2. Install the required dependencies
3. Run the Streamlit application using `streamlit run scripts/app/app.py`

For detailed setup instructions, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md).

### On this page

- [Overview](#overview.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [System Architecture](#system-architecture.md)
- [Key Components](#key-components.md)
- [Data Sources and Processing](#data-sources-and-processing.md)
- [Machine Learning Models](#machine-learning-models.md)
- [Expert System](#expert-system.md)
- [Streamlit Interface](#streamlit-interface.md)
- [Data Flow](#data-flow.md)
- [Dependencies and Requirements](#dependencies-and-requirements.md)
- [Getting Started](#getting-started.md)

---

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

---

# Machine Learning Models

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

# Machine Learning Models

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py)
- [scripts/ML\_tyre\_pred/ML\_utils/N01\_tire\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py)
- [scripts/ML\_tyre\_pred/N00\_model\_lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N00_model_lap_prediction.ipynb)
- [scripts/ML\_tyre\_pred/N01\_tire\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N01_tire_prediction.ipynb)
- [scripts/lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/lap_prediction.ipynb)

This page documents the machine learning models implemented in the F1 Strategy Manager system. These models are critical components that provide predictive analytics and data processing capabilities across various aspects of Formula 1 racing strategy. For information about the natural language processing pipeline specifically, see [NLP Pipeline](VforVitorio/F1_Strat_Manager/4-nlp-pipeline.md).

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

## Overview of Machine Learning Components

The F1 Strategy Manager leverages multiple specialized machine learning models to handle different aspects of race strategy prediction:

1. **Lap Time Prediction (XGBoost)** - Forecasts expected lap times based on numerous race factors
2. **Tire Degradation Modeling (TCN)** - Predicts tire performance decline over race stints
3. **Vision-based Gap Calculation (YOLOv8)** - Uses computer vision to identify cars and calculate gaps

These models work together to feed the expert system with the predictions needed to generate optimal race strategies.

```
```

## Model Architecture and Data Flow

The machine learning subsystem follows a multi-stage pipeline pattern, where raw data is processed through feature engineering steps before being fed into specialized models. The outputs are then standardized for consumption by the expert system.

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

### YOLOv8 Implementation

The system uses YOLOv8, a state-of-the-art object detection model that achieves over 90% mAP50 on team identification tasks. This model:

1. Takes video frames as input
2. Detects F1 cars in the frame
3. Identifies the team/driver through livery recognition
4. Calculates spatial relationships between detected cars

This provides an independent source of gap data that complements telemetry-based calculations.

## Integration with Expert System

The machine learning models are integrated with the expert system through a fact-based architecture. Each model outputs predictions that are converted into fact objects:

```
```

These facts trigger rules in the expert system, which then generates strategic recommendations based on the combined insights from all models.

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

1. Enhanced weather impact modeling
2. Driver-specific performance modeling
3. Circuit-specific optimization models
4. Expanded vision-based analytics

These enhancements will continue to improve the accuracy and scope of the strategy recommendations.

### On this page

- [Machine Learning Models](#machine-learning-models.md)
- [Overview of Machine Learning Components](#overview-of-machine-learning-components.md)
- [Model Architecture and Data Flow](#model-architecture-and-data-flow.md)
- [Lap Time Prediction Model](#lap-time-prediction-model.md)
- [Model Features and Implementation](#model-features-and-implementation.md)
- [Usage and Integration](#usage-and-integration.md)
- [Tire Degradation Model](#tire-degradation-model.md)
- [Degradation Metrics and Analysis](#degradation-metrics-and-analysis.md)
- [TCN Architecture and Implementation](#tcn-architecture-and-implementation.md)
- [Vision-based Gap Calculation](#vision-based-gap-calculation.md)
- [YOLOv8 Implementation](#yolov8-implementation.md)
- [Integration with Expert System](#integration-with-expert-system.md)
- [Performance and Accuracy Metrics](#performance-and-accuracy-metrics.md)
- [Future Model Enhancements](#future-model-enhancements.md)

---

# Lap Time Prediction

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

# Lap Time Prediction

- [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py)
- [scripts/ML\_tyre\_pred/N00\_model\_lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N00_model_lap_prediction.ipynb)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py)
- [scripts/lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/lap_prediction.ipynb)

## Purpose and Scope

The Lap Time Prediction system is a core component of the F1 Strategy Manager that estimates future lap times for drivers based on historical telemetry data, tire conditions, and other race factors. These predictions enable strategic decision-making, particularly for pit stop timing and race pace management.

For related prediction systems, see [Tire Degradation Modeling](VforVitorio/F1_Strat_Manager/3.2-tire-degradation-modeling.md) which focuses specifically on tire performance decline over time.

## System Overview

The lap time prediction system uses an XGBoost machine learning model trained on historical race data to predict lap times with high accuracy (Mean Absolute Error of approximately 0.09 seconds). The system processes telemetry data from FastF1 API, enriches it with sequential features, and generates predictions that feed into the F1 Strategy Engine's decision-making process.

```
```

## Data Pipeline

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

### Data Sources

The prediction system relies on multiple data sources to build a comprehensive view of race conditions:

| Data Source | Description                  | Key Fields                                      |
| ----------- | ---------------------------- | ----------------------------------------------- |
| Laps        | Individual lap telemetry     | LapTime, Compound, TyreLife, Speed measurements |
| Weather     | Environmental conditions     | AirTemp, TrackTemp, Humidity, WindSpeed         |
| Intervals   | Gap information between cars | gap\_to\_leader, interval\_in\_seconds          |
| Pitstops    | Pit stop information         | PitInTime, PitOutTime, Compound change          |

The system primarily focuses on lap-specific data including tire compounds, tire age, sector times, and speed measurements at various points on the track.

### Data Validation and Processing

Before prediction can occur, the system validates input data through the following steps:

1. **Input Validation**: Checks for required columns and correct data types
2. **Data Type Conversion**: Ensures numerical values are properly formatted
3. **Missing Value Handling**: Adds placeholders or calculates values for missing data points
4. **Sequential Feature Creation**: Generates features that capture time-series relationships

```
```

## Model Architecture

### XGBoost Model

The lap time prediction system utilizes an XGBoost regression model, which was selected for its:

- High accuracy on time-series data
- Robustness to outliers
- Ability to capture non-linear relationships
- Fast prediction speed for real-time strategy decisions

The model is trained on historical race data and achieves a Mean Absolute Error (MAE) of approximately 0.09 seconds, making it reliable for strategic decision-making.

### Feature Importance

The model relies on several key feature types:

1. **Current State Features**:

   - Tire compound (SOFT, MEDIUM, HARD, etc.)
   - Tire age (number of laps)
   - Current position in race
   - Speed measurements (SpeedI1, SpeedI2, SpeedFL, SpeedST)

2. **Sequential Features**:

   - Previous lap time
   - Speed deltas between consecutive laps
   - Lap time trends

3. **External Factors**:

   - Track status
   - Team/driver identifier

## Prediction Process

### Step 1: Model Loading

The prediction process begins by loading the pre-trained XGBoost model:

```
```

### Step 2: Prediction Pipeline

The complete prediction pipeline consists of the following steps:

1. **Load model** - Retrieves the trained XGBoost model
2. **Validate data** - Ensures input data meets requirements
3. **Add sequential features** - Creates time-series based features
4. **Prepare features** - Aligns input with model expectations
5. **Make predictions** - Generates lap time estimates
6. **Format results** - Structures output for consumption by other systems

```
```

### Step 3: Next Lap Prediction

A key feature of the system is its ability to predict the next lap time based on the current state:

1. The system identifies the last lap for each driver
2. Creates a synthetic next lap entry with incremented tire age
3. Predicts the lap time for this future state

This next lap prediction is crucial for real-time strategy decisions during a race.

## Integration with Strategy Engine

The lap time predictions are a critical input to the F1 Strategy Engine, which uses them to evaluate potential strategy options:

```
```

The predictions flow into the expert system as facts, where they are processed by rule-based components to generate strategic recommendations.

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

## Usage in Application

### Streamlit Dashboard Integration

The lap time predictions are visualized in the Streamlit dashboard's Time Predictions View, allowing race engineers to observe:

1. Historical lap time performance
2. Current predicted lap times
3. Forecasted next lap times
4. Comparative analysis between drivers

This visualization helps race strategists understand the current race pace and make informed decisions.

### Prediction Function API

The system exposes a primary function for generating predictions:

```
```

This function accepts telemetry data as input and returns structured predictions that can be used by other system components.

## Performance and Limitations

### Model Accuracy

The XGBoost model achieves strong performance metrics:

- Mean Absolute Error (MAE): 0.09 seconds
- Handles various tire compounds and track conditions reliably

### Limitations

- Requires at least two previous laps to generate sequential features
- Performance may degrade in highly unusual race conditions
- Dependent on the quality and completeness of telemetry data

### On this page

- [Lap Time Prediction](#lap-time-prediction.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [System Overview](#system-overview.md)
- [Data Pipeline](#data-pipeline.md)
- [Data Sources](#data-sources.md)
- [Data Validation and Processing](#data-validation-and-processing.md)
- [Model Architecture](#model-architecture.md)
- [XGBoost Model](#xgboost-model.md)
- [Feature Importance](#feature-importance.md)
- [Prediction Process](#prediction-process.md)
- [Step 1: Model Loading](#step-1-model-loading.md)
- [Step 2: Prediction Pipeline](#step-2-prediction-pipeline.md)
- [Step 3: Next Lap Prediction](#step-3-next-lap-prediction.md)
- [Integration with Strategy Engine](#integration-with-strategy-engine.md)
- [Usage in Application](#usage-in-application.md)
- [Streamlit Dashboard Integration](#streamlit-dashboard-integration.md)
- [Prediction Function API](#prediction-function-api.md)
- [Performance and Limitations](#performance-and-limitations.md)
- [Model Accuracy](#model-accuracy.md)
- [Limitations](#limitations.md)

---

# Tire Degradation Modeling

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

# Tire Degradation Modeling

- [scripts/ML\_tyre\_pred/ML\_utils/N01\_tire\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py)
- [scripts/ML\_tyre\_pred/ML\_utils/N02\_model\_tire\_predictions.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N02_model_tire_predictions.py)
- [scripts/ML\_tyre\_pred/ML\_utils/pitstops\_bar.jpg](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/pitstops_bar.jpg)
- [scripts/ML\_tyre\_pred/N01\_tire\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N01_tire_prediction.ipynb)
- [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.ipynb)

## Purpose and Scope

This document details the tire degradation modeling subsystem of the F1 Strategy Manager. The system uses machine learning to predict how tire performance deteriorates over successive laps in a Formula 1 race, which is critical for optimal pit stop strategy planning. This module provides accurate predictions of future tire performance that feed directly into the expert system's rule engine.

For information about how these predictions are used in strategy decisions, see [Degradation Rules](VforVitorio/F1_Strat_Manager/5.1-degradation-rules.md).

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

## Core Concepts

### Tire Degradation in Formula 1

Tire degradation in Formula 1 racing refers to the progressive loss of tire performance over the course of a stint. This degradation is reflected in increasing lap times as tires wear out. The degradation pattern is not strictly linear and depends on multiple factors:

- **Tire compound** (Soft, Medium, Hard)
- **Track conditions** (temperature, surface)
- **Driving style**
- **Fuel load**

Our system models this complex relationship using sequence-based machine learning techniques that can capture non-linear patterns in the data.

The tire life cycle follows three distinct phases:

1. **Initial Phase**: First few laps where performance is stable

2. **Critical Monitoring Phase**: When meaningful degradation patterns emerge

   - Soft Compounds: \~6 laps
   - Medium Compounds: \~12 laps
   - Hard Compounds: \~25 laps

3. **End-of-Life Phase**: Severe performance drop-off ("cliff")

Our modeling focuses particularly on the Critical Monitoring Phase, as this is when strategic decisions become most relevant.

### Fuel Effect Adjustment

A key aspect of accurate tire degradation modeling is isolating the tire effect from the fuel effect. As cars burn fuel during a race, they become lighter and therefore faster, which can mask the true tire degradation.

Our system uses a constant value of **0.055 seconds per lap** as the empirical improvement due to fuel burn. This value is added back to the lap times to create "fuel-adjusted" metrics that more accurately reflect the pure tire degradation.

```
FuelAdjustedLapTime = ActualLapTime + (LapsFromBaseline * 0.055)
```

## Data Processing Pipeline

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

The tire degradation modeling system follows a sophisticated data processing pipeline that transforms raw telemetry data into prediction-ready inputs.

### Data Pipeline Diagram

```
```

- [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py119-233](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L119-L233)
- [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py258-367](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L258-L367)
- [scripts/ML\_tyre\_pred/N02\_model\_tire\_predictions.py432-501](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N02_model_tire_predictions.py#L432-L501)

### Required Input Data

The tire degradation model requires specific telemetry data for each lap:

| Column Name               | Description                              | Purpose                           |
| ------------------------- | ---------------------------------------- | --------------------------------- |
| LapTime                   | Time taken to complete the lap           | Primary performance metric        |
| CompoundID                | Tire compound (1=Soft, 2=Medium, 3=Hard) | Determines degradation pattern    |
| TyreAge                   | Number of laps tire has completed        | Primary predictor of degradation  |
| Stint                     | Current stint number                     | Tracks tire changes               |
| SpeedI1, SpeedI2, SpeedFL | Speed at various track points            | Additional performance indicators |
| FuelLoad                  | Estimated fuel load in kg                | Used in fuel adjustment           |
| Position                  | Current race position                    | Race context                      |
| DriverNumber              | Driver's race number                     | Identifies the driver             |

### Degradation Metrics Calculation

The system calculates several key metrics to quantify tire degradation:

1. **FuelAdjustedLapTime**: Actual lap time with fuel effect added back
2. **FuelAdjustedDegPercent**: Percentage degradation compared to baseline (first lap on a new set)
3. **DegradationRate**: Rate of change in lap time from one lap to the next

```
```

### Sequence Creation

The system treats tire degradation as a sequential problem, using a window of consecutive laps to predict future degradation. Sequences are created based on compound-specific starting laps:

```
```

These thresholds focus the model on the most strategically relevant phases of tire life.

## Model Architecture

### Temporal Convolutional Network (TCN)

The tire degradation prediction system uses an enhanced Temporal Convolutional Network (TCN) architecture, which is well-suited for capturing both short and long-term patterns in sequential data.

```
```

### Key Model Components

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

1. **Multi-scale Dilated Convolutions**: Captures patterns at different time scales

   - Dilation rates: 1, 2, 4, 8
   - Each block includes BatchNorm and ReLU activation
   - Residual connections to help with gradient flow

2. **Temporal Attention Mechanism**: Focuses the model on the most relevant time steps

   - Implemented as a learnable weighted sum over the time dimension
   - Helps extract key information from the input sequence

3. **Fully Connected Layers**: Transform convolutional features into predictions

   - Dropout (0.3) for regularization
   - Output is the predicted degradation for the next 3 laps

### Ensemble Prediction Approach

The system employs an ensemble approach that combines:

1. **Global Model**: Trained on data from all tire compounds
2. **Specialized Models**: Separate models trained specifically for each compound

Predictions are combined using a weighted average based on model performance:

```
ensemble_prediction = (global_weight * global_prediction + 
                      specialized_weight * specialized_prediction)
```

Weights are derived from the inverse of each model's RMSE (Root Mean Square Error):

| Model          | RMSE     | Use Case                                 |
| -------------- | -------- | ---------------------------------------- |
| Global         | 0.355017 | General predictions across all compounds |
| Soft (ID: 1)   | 0.334325 | Specialized predictions for soft tires   |
| Medium (ID: 2) | 0.392661 | Specialized predictions for medium tires |
| Hard (ID: 3)   | 0.295417 | Specialized predictions for hard tires   |

## Prediction Process

### Model Loading and Preparation

The system loads pre-trained models from disk, including both the global model and any available compound-specific models:

```
```

### Making Predictions

The prediction process involves several steps:

1. **Sequence Preparation**: Convert sequences of laps into tensors
2. **Global Model Prediction**: Get predictions from the global model
3. **Specialized Model Prediction**: For applicable compounds, get predictions from specialized models
4. **Ensemble Weighting**: Combine predictions with appropriate weighting
5. **Formatting Results**: Structure predictions in an easy-to-use format

```
```

### Output Format

The final output of the tire degradation prediction system is a structured DataFrame containing:

| Column                   | Description                                       |
| ------------------------ | ------------------------------------------------- |
| DriverNumber             | Driver identifier                                 |
| Stint                    | Current stint number                              |
| CompoundID               | Numeric compound ID                               |
| CompoundName             | Human-readable compound name (Soft, Medium, Hard) |
| CurrentTyreAge           | Current age of tires in laps                      |
| CurrentLapTime           | Most recent lap time                              |
| FutureLap                | Future lap number (TyreAge)                       |
| LapsAheadPred            | How many laps ahead of current (1-3)              |
| PredictedDegradationRate | Predicted degradation rate in seconds             |

## Integration with Strategy Engine

The tire degradation predictions are integrated into the F1 Strategy Engine through degradation facts and rules.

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

### System Integration Diagram

```
```

### Integration with Expert System

The tire degradation predictions feed into the expert system to trigger rules like:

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

1. **High Degradation Pit Stop**: When degradation exceeds thresholds
2. **Performance Cliff Detection**: Detecting imminent severe performance drops
3. **Comparative Strategy Evaluation**: Assessing different compound choices

The output of the tire degradation model serves as input facts for the `F1DegradationRules` component in the expert system.

### Real-time Prediction for Strategy Decisions

The system supports real-time prediction during a race, with monitoring starting at compound-specific lap thresholds:

```
```

This approach focuses computational resources on strategically relevant predictions while aligning with how F1 teams monitor tires during races.

## Conclusion

The tire degradation modeling subsystem provides crucial strategic intelligence for F1 race strategy. By accurately predicting how tire performance will evolve over future laps, it enables more informed pit stop decisions and compound selections.

Key strengths of the system include:

1. **Fuel-adjusted metrics** that isolate true tire degradation
2. **Compound-specific modeling** that accounts for different degradation patterns
3. **Ensemble approach** that combines general and specialized knowledge
4. **Integration with expert system** for actionable strategy recommendations

This module represents a critical component in the F1 Strategy Manager's ability to provide data-driven strategy recommendations.

### On this page

- [Tire Degradation Modeling](#tire-degradation-modeling.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [Core Concepts](#core-concepts.md)
- [Tire Degradation in Formula 1](#tire-degradation-in-formula-1.md)
- [Fuel Effect Adjustment](#fuel-effect-adjustment.md)
- [Data Processing Pipeline](#data-processing-pipeline.md)
- [Data Pipeline Diagram](#data-pipeline-diagram.md)
- [Required Input Data](#required-input-data.md)
- [Degradation Metrics Calculation](#degradation-metrics-calculation.md)
- [Sequence Creation](#sequence-creation.md)
- [Model Architecture](#model-architecture.md)
- [Temporal Convolutional Network (TCN)](#temporal-convolutional-network-tcn.md)
- [Key Model Components](#key-model-components.md)
- [Ensemble Prediction Approach](#ensemble-prediction-approach.md)
- [Prediction Process](#prediction-process.md)
- [Model Loading and Preparation](#model-loading-and-preparation.md)
- [Making Predictions](#making-predictions.md)
- [Output Format](#output-format.md)
- [Integration with Strategy Engine](#integration-with-strategy-engine.md)
- [System Integration Diagram](#system-integration-diagram.md)
- [Integration with Expert System](#integration-with-expert-system.md)
- [Real-time Prediction for Strategy Decisions](#real-time-prediction-for-strategy-decisions.md)
- [Conclusion](#conclusion.md)

---

# Time Predictions View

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

# Time Predictions View

- [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py)
- [scripts/ML\_tyre\_pred/N00\_model\_lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N00_model_lap_prediction.ipynb)
- [scripts/app/components/competitive\_analysis\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/competitive_analysis_view.py)
- [scripts/app/components/report\_export.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/report_export.py)
- [scripts/app/components/time\_predictions\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/time_predictions_view.py)
- [scripts/lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/lap_prediction.ipynb)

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

The Time Predictions View is a component of the F1 Strategy Manager that visualizes the comparison between predicted and actual lap times for selected drivers. This documentation explains how the view is implemented, its visual components, and its integration with the underlying prediction models.

For information about the lap time prediction model implementation, see [Lap Time Prediction](VforVitorio/F1_Strat_Manager/3.1-lap-time-prediction.md).

## Purpose

This component allows race strategists to:

1. Visualize predicted vs. actual lap times for any driver
2. Evaluate prediction accuracy through error metrics
3. Identify laps with significant prediction errors
4. Understand performance trends to inform strategy decisions

## Component Architecture

The Time Predictions View connects the lap time prediction model with the Streamlit dashboard interface, transforming prediction data into actionable visualizations.

```
```

## Core Implementation

The component is implemented through the `render_time_predictions_view` function, which generates three main visualization elements:

```
```

## Visualization Components

The Time Predictions View generates three main visual elements:

### 1. Mean Absolute Error (MAE) Metric

A single numeric value that quantifies the overall prediction accuracy. Lower values indicate better prediction performance.

```
```

### 2. Top Errors Table

A tabular display showing the 5 laps with the largest prediction errors, helping identify specific problematic predictions.

| Lap | Real Lap Time | Predicted Lap Time | Absolute Error |
| --- | ------------- | ------------------ | -------------- |
| 24  | 84.234        | 85.012             | 0.778          |
| 42  | 85.121        | 84.452             | 0.669          |
| 18  | 83.998        | 84.567             | 0.569          |
| 36  | 85.765        | 85.254             | 0.511          |
| 11  | 84.321        | 84.789             | 0.468          |

### 3. Comparison Chart

An interactive Plotly line chart that shows real and predicted lap times across all laps, enabling visual analysis of trends and patterns.

```
```

## Data Requirements

For proper functioning, the Time Predictions View requires a DataFrame with the following columns:

| Column           | Description              | Type            |
| ---------------- | ------------------------ | --------------- |
| DriverNumber     | Car number of the driver | integer         |
| LapNumber        | Sequential lap number    | integer         |
| LapTime          | Actual recorded lap time | float (seconds) |
| PredictedLapTime | Model-predicted lap time | float (seconds) |

The view automatically calculates the `AbsError` column as the absolute difference between actual and predicted lap times.

## Prediction Model Integration

The view displays predictions generated by the lap time prediction model. The prediction pipeline involves:

```
```

Key features used for prediction include:

- Tire compound and age
- Speed at various track segments
- Historical data from previous laps
- Sequential features capturing trends

## Integration with Other Views

The Time Predictions View is part of the Streamlit dashboard and works alongside other components in the F1 Strategy Manager:

```
```

The prediction data can also be included in strategy reports via the report export functionality.

## Practical Usage

When using the Time Predictions View:

1. Select a driver from the dashboard
2. The view automatically filters prediction data for that driver
3. Review the MAE to assess overall prediction quality
4. Examine the top errors table to identify specific problematic laps
5. Analyze the comparison chart to detect patterns or trends in performance
6. Use these insights to inform race strategy decisions

The view is particularly valuable for:

- Validating the prediction model's reliability
- Understanding how different race conditions affect performance
- Identifying unexpected performance changes that may require strategy adjustments
- Providing data-driven support for strategic decisions

### On this page

- [Time Predictions View](#time-predictions-view.md)
- [Purpose](#purpose.md)
- [Component Architecture](#component-architecture.md)
- [Core Implementation](#core-implementation.md)
- [Visualization Components](#visualization-components.md)
- [1. Mean Absolute Error (MAE) Metric](#1-mean-absolute-error-mae-metric.md)
- [2. Top Errors Table](#2-top-errors-table.md)
- [3. Comparison Chart](#3-comparison-chart.md)
- [Data Requirements](#data-requirements.md)
- [Prediction Model Integration](#prediction-model-integration.md)
- [Integration with Other Views](#integration-with-other-views.md)
- [Practical Usage](#practical-usage.md)

---

# NLP Pipeline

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

# NLP Pipeline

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

## Pipeline Architecture

### NLP Pipeline Flow

```
```

The pipeline consists of four main components that can be used together or independently:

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

1. **Radio Transcription**: Converts audio files to text using Whisper model
2. **Sentiment Analysis**: Classifies message sentiment using RoBERTa
3. **Intent Classification**: Categorizes message purpose using RoBERTa
4. **Named Entity Recognition**: Extracts specific entities using BERT

These components are integrated into a unified pipeline that produces a standardized JSON output used by the expert system.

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

## Usage and Integration with Strategy Engine

The NLP pipeline's output is designed to integrate seamlessly with the F1 Strategy Engine as `RadioFact` objects. These facts are used by the expert system to trigger rules based on radio communications.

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

### Data Flow to Expert System

```
```

The expert system uses the structured radio analysis to:

- Identify driver complaints about tires or car handling
- Detect weather changes reported via radio
- Monitor competitor strategies mentioned in communications
- Combine radio insights with telemetry data for comprehensive race strategy

The NLP pipeline acts as a crucial bridge between unstructured communication and actionable race strategy intelligence.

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

---

# Radio Transcription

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

# Radio Transcription

- [scripts/NLP\_radio\_processing/N01\_radio\_transcription.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N01_radio_transcription.ipynb)

## Purpose and Scope

This document provides a technical overview of the Radio Transcription component within the F1 Strategy Manager's NLP pipeline. The system is responsible for converting Formula 1 team radio audio messages into text transcriptions, which serve as the foundation for downstream NLP analysis including sentiment analysis, intent classification, and named entity recognition (for more information on these components, see [Sentiment and Intent Analysis](VforVitorio/F1_Strat_Manager/4.2-sentiment-and-intent-analysis.md) and [Named Entity Recognition](VforVitorio/F1_Strat_Manager/4.3-named-entity-recognition.md)).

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

The radio transcription module processes raw audio files from race communications and produces structured text data that becomes a critical input for the strategy engine's radio-based rules.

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

## System Architecture

The radio transcription system follows a straightforward pipeline that processes audio files and transforms them into machine-readable text. The system leverages OpenAI's Whisper speech recognition model to perform accurate transcription of team radio communications, which are often challenging due to background noise, varying accents, and radio quality issues.

```
```

## Audio File Management

The transcription process begins with loading and organizing audio files from a directory structure. The system is designed to work with F1 team radio files organized by driver.

### File Loading Process

The `load_audio_files()` function traverses a directory structure where audio files are organized in driver-specific folders (e.g., "driver\_(1,)") and collects metadata along with file paths.

```
```

The function returns a list of dictionaries with the following structure:

- `driver`: Driver number extracted from directory name
- `file_path`: Full path to the audio file
- `filename`: Base filename without directory path

This structured approach allows for systematic processing and maintains the association between transcriptions and their sources.

## Whisper Transcription Process

### Model Selection

The system uses OpenAI's Whisper model for audio transcription. The implementation allows for different model sizes to be selected based on available computational resources and accuracy requirements.

| Model    | Size (GB) | Parameters | VRAM Required | Speed                  | Use Case                                         |
| -------- | --------- | ---------- | ------------- | ---------------------- | ------------------------------------------------ |
| tiny     | \~0.07 GB | 39M        | \~1 GB        | Fastest                | Quick testing, resource-constrained environments |
| base     | \~0.14 GB | 74M        | \~1.5 GB      | Very Fast              | Basic transcription needs                        |
| small    | \~0.46 GB | 244M       | \~2.5 GB      | Fast                   | Better accuracy with reasonable resources        |
| medium   | \~1.5 GB  | 769M       | \~5 GB        | Moderate               | Good accuracy-resource balance                   |
| turbo    | \~2.9 GB  | 809M       | \~6 GB        | \~8x faster than large | Optimized performance, preferred for this system |
| large-v1 | \~2.9 GB  | 1550M      | \~10 GB       | Slow                   | Highest accuracy, resource intensive             |
| large-v2 | \~2.9 GB  | 1550M      | \~12 GB       | Slow                   | Latest high-accuracy model                       |

For the F1 Strategy Manager's implementation, the `turbo` model is used as the primary choice, optimizing for both accuracy and speed with consideration for typical GPU memory constraints.

### Transcription Process

The transcription workflow consists of several key steps:

```
```

The `transcribe_audio_files()` function performs these operations:

1. Loads each audio file using Librosa with 16kHz sampling rate
2. Calculates audio duration
3. Calls the Whisper model to transcribe the audio
4. Combines all segments into a single text
5. Stores the transcription with metadata in a DataFrame
6. Exports the results to a CSV file

The function preserves the association between the transcription and its metadata, including:

- Driver number
- Original filename
- File path
- Transcription text
- Audio duration

## Performance Optimizations

### GPU Acceleration

The system is designed to utilize GPU acceleration through PyTorch's CUDA support. Before processing, it verifies CUDA availability and selects the appropriate device.

```
```

### Mixed Precision

To optimize GPU memory usage, the system employs FP16 (half-precision) when running on GPU. This is implemented via the `fp16=torch.cuda.is_available()` parameter in the Whisper transcription call, which:

- Reduces VRAM requirements by approximately 50%
- Speeds up computation with minimal impact on transcription quality
- Allows for larger batch sizes or models on the same hardware

## Output Format and Integration

### Data Structure

The transcription process produces a structured CSV file with the following columns:

- `driver`: Driver number
- `filename`: Original audio filename
- `file_path`: Path to the audio file
- `text`: The full transcription text
- `duration`: Length of the audio in seconds

This CSV file (`radios_raw.csv`) becomes the input for subsequent NLP processing stages:

```
```

The structured transcription data serves as the foundation for extracting strategic insights from team radio communications. These insights feed into the F1 Strategy Engine's rule system to influence race strategy recommendations.

## Limitations and Future Enhancements

The current implementation has several limitations and potential areas for improvement:

1. **Audio Quality Variations**: F1 team radios often contain background noise, engine sounds, and transmission artifacts that can impact transcription quality.

2. **Terminology and Jargon**: Specialized F1 terminology may not be well-represented in the base Whisper model's training data.

3. **Processing Time**: Transcribing large volumes of audio files can be time-consuming, especially without GPU acceleration.

Potential enhancements could include:

- Fine-tuning the Whisper model on F1-specific audio data
- Implementing post-processing to correct common F1 terminology errors
- Adding batch processing for parallel transcription of multiple files
- Creating a custom vocabulary for F1-specific terms and driver/team names

### On this page

- [Radio Transcription](#radio-transcription.md)
- [Purpose and Scope](#purpose-and-scope.md)
- [System Architecture](#system-architecture.md)
- [Audio File Management](#audio-file-management.md)
- [File Loading Process](#file-loading-process.md)
- [Whisper Transcription Process](#whisper-transcription-process.md)
- [Model Selection](#model-selection.md)
- [Transcription Process](#transcription-process.md)
- [Performance Optimizations](#performance-optimizations.md)
- [GPU Acceleration](#gpu-acceleration.md)
- [Mixed Precision](#mixed-precision.md)
- [Output Format and Integration](#output-format-and-integration.md)
- [Data Structure](#data-structure.md)
- [Limitations and Future Enhancements](#limitations-and-future-enhancements.md)

---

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

---

# Vision-based Gap Calculation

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

# Vision-based Gap Calculation

- [scripts/YOLO\_fine\_tune.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/YOLO_fine_tune.ipynb)
- [scripts/gap\_calculation.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/gap_calculation.ipynb)
- [scripts/yolo11n.pt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/yolo11n.pt)

This document explains the computer vision system used to accurately calculate gaps between Formula 1 cars from video footage. The system leverages YOLOv8 object detection to identify cars and their teams, then calculates real-world distances and time gaps to support strategic decision-making. This data feeds into the gap analysis rules covered in [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md) and the gap analysis view described in [Gap Analysis View](VforVitorio/F1_Strat_Manager/2.2-gap-analysis-view.md).

## 1. System Overview

The gap calculation system processes F1 race footage to extract real-time information about the relative positions of cars on track. This information is crucial for identifying undercut opportunities, defensive positioning, and overall race progress.

```
```

## 2. YOLOv8 Model for Team Identification

The system uses a customized YOLOv8 model specifically fine-tuned to identify all 10 Formula 1 teams. This model is essential for tracking cars and ensuring gap measurements are accurate and meaningful by identifying which teams are involved.

### 2.1 Model Architecture and Training

The model was fine-tuned from YOLOv8m (medium) base architecture with customized hyperparameters to optimize for F1 car detection. Special attention was given to teams with similar liveries that were prone to misclassification.

```
```

### 2.2 Model Performance and Thresholds

The model achieves an overall mAP50 of 0.815 with varying performance across teams. To handle teams with poorer detection reliability, team-specific confidence thresholds were implemented.

| Team         | mAP50 | Confidence Threshold | Notes                               |
| ------------ | ----- | -------------------- | ----------------------------------- |
| Williams     | 0.450 | 0.90                 | Requires very high threshold        |
| Alpine       | 0.811 | 0.90                 | Requires very high threshold        |
| Kick Sauber  | 0.710 | 0.40                 | Lower recall (0.5)                  |
| Racing Bulls | 0.995 | 0.40                 | Excellent detection                 |
| Ferrari      | 0.788 | 0.40                 | Good detection                      |
| Mercedes     | 0.995 | 0.50                 | Excellent detection                 |
| McLaren      | 0.775 | 0.30                 | Lower threshold, distinctive livery |
| Haas         | 0.995 | 0.40                 | Excellent detection                 |

## 3. Video Processing Pipeline

The video processing system handles frame-by-frame analysis, car detection, and tracking across frames to maintain consistent car identities.

### 3.1 Frame Processing and Detection

For each frame, the system:

1. Resizes the frame to a standard processing size
2. Applies YOLOv8 detection with appropriate thresholds
3. Processes detection results to extract bounding boxes
4. Assigns car identity through tracking algorithm
5. Calculates gaps between detected cars

```
```

### 3.2 Object Tracking System

The tracking system maintains car identities across frames using position-based matching and classification history to improve stability.

```
```

## 4. Gap Calculation Algorithm

The gap calculation component is responsible for converting pixel distances into real-world measurements in both meters and time.

### 4.1 Distance Calculation Method

The system uses a scale-based approach leveraging the known dimensions of F1 cars (5.63 meters) to convert pixel distances to real-world measurements.

```
```

### 4.2 Implementation Details

The `calculate_gap` function determines the real-world gap between cars:

1. Takes two car bounding boxes as input
2. Calculates the center points of each box
3. Computes the Euclidean distance between centers in pixels
4. Uses the average width of the cars as a scaling factor
5. Converts to real-world distance in meters
6. Calculates time gap assuming 300 km/h (83.33 m/s) speed

The implementation assumes that car width in pixels is proportional to its real-world size, enabling accurate scaling even with perspective changes.

## 5. Data Extraction System

The gap calculation system can operate in two modes:

1. **Real-time visualization**: Processes video and shows gaps between cars with visual overlays
2. **Gap data extraction**: Systematically samples frames to build a dataset of gaps

### 5.1 Sampling Approach

The data extraction mode samples frames at regular intervals (typically 10 seconds) to build a comprehensive dataset of gap evolution throughout a race.

```
```

### 5.2 Output Format and Integration

The gap data is exported as a CSV file with the following structure:

| Column           | Description                            |
| ---------------- | -------------------------------------- |
| frame            | Frame number in video                  |
| timestamp        | Time in seconds from start of video    |
| car1\_id         | ID of the first car (closer to camera) |
| car2\_id         | ID of the second car                   |
| car1\_team       | Team classification of first car       |
| car2\_team       | Team classification of second car      |
| distance\_meters | Gap distance in meters                 |
| gap\_seconds     | Gap time in seconds at 300 km/h        |

This structured data feeds directly into the F1 Strategy Engine's gap analysis rules, providing critical information for race strategy decisions.

## 6. Visualization Capabilities

The system includes comprehensive visualization features that assist in verification and analysis:

1. **Bounding boxes**: Color-coded by team
2. **ID tracking**: Consistent identifiers for each car
3. **Gap overlays**: Visual display of distance and time gaps
4. **Classification confidence**: Display of detection confidence

```
```

## 7. System Integration

The gap calculation system integrates with the broader F1 Strategy Manager system by providing structured gap data that feeds into the expert rule system and gap analysis visualization.

```
```

## 8. Limitations and Considerations

- **Detection accuracy**: While the model achieves good overall performance, certain teams (Williams, Alpine) require higher thresholds due to classification challenges.
- **Speed estimation**: Gap time calculations assume a constant speed of 300 km/h, which is a simplification.
- **Perspective effects**: Distances can be less accurate when cars are far from the camera or in unusual orientations.
- **Occlusion**: Partially visible cars may affect detection and measurement accuracy.

These limitations are mitigated through the classification history system and team-specific thresholds.

### On this page

- [Vision-based Gap Calculation](#vision-based-gap-calculation.md)
- [1. System Overview](#1-system-overview.md)
- [2. YOLOv8 Model for Team Identification](#2-yolov8-model-for-team-identification.md)
- [2.1 Model Architecture and Training](#21-model-architecture-and-training.md)
- [2.2 Model Performance and Thresholds](#22-model-performance-and-thresholds.md)
- [3. Video Processing Pipeline](#3-video-processing-pipeline.md)
- [3.1 Frame Processing and Detection](#31-frame-processing-and-detection.md)
- [3.2 Object Tracking System](#32-object-tracking-system.md)
- [4. Gap Calculation Algorithm](#4-gap-calculation-algorithm.md)
- [4.1 Distance Calculation Method](#41-distance-calculation-method.md)
- [4.2 Implementation Details](#42-implementation-details.md)
- [5. Data Extraction System](#5-data-extraction-system.md)
- [5.1 Sampling Approach](#51-sampling-approach.md)
- [5.2 Output Format and Integration](#52-output-format-and-integration.md)
- [6. Visualization Capabilities](#6-visualization-capabilities.md)
- [7. System Integration](#7-system-integration.md)
- [8. Limitations and Considerations](#8-limitations-and-considerations.md)

---

# Expert System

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

# Expert System

- [scripts/IS\_agent/N01\_agent\_setup.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N01\_agent\_setup.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N01_agent_setup.py)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)

The F1 Strategy Manager's Expert System is a rule-based decision-making component that evaluates race telemetry, prediction model outputs, and team radio communications to generate strategic recommendations for Formula 1 racing. This page documents the architecture, components, and operation of the Expert System, which serves as the analytical core of the strategy platform.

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

For information on the machine learning models that feed into this system, see [Machine Learning Models](VforVitorio/F1_Strat_Manager/3-machine-learning-models.md). For details on the specific rule types implemented, see [Degradation Rules](VforVitorio/F1_Strat_Manager/5.1-degradation-rules.md), [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md), [Radio Message Rules](VforVitorio/F1_Strat_Manager/5.3-radio-message-rules.md), and [Integrated Rule Engine](VforVitorio/F1_Strat_Manager/5.4-integrated-rule-engine.md).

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

## Expert System Architecture

The Expert System is built on the Experta library, which implements the RETE algorithm for efficient rule matching. The system follows a declarative programming paradigm where race conditions and strategy decisions are expressed as pattern-matching rules operating on a knowledge base of facts.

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

```
```

- [scripts/IS\_agent/N06\_rule\_merging.ipynb128-284](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L128-L284)
- [scripts/IS\_agent/N01\_agent\_setup.ipynb438-488](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb#L438-L488)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py78-235](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L78-L235)

### Core Components and Data Flow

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

The Expert System processes data through several stages before producing recommendations:

```
```

- [scripts/IS\_agent/N06\_rule\_merging.ipynb514-691](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L514-L691)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py238-431](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L238-L431)

## Fact Classes

The Expert System operates on a set of well-defined fact classes that represent different aspects of race state and analysis:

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

| Fact Class               | Purpose                 | Key Fields                                                                               |
| ------------------------ | ----------------------- | ---------------------------------------------------------------------------------------- |
| `TelemetryFact`          | Car performance data    | `lap_time`, `predicted_lap_time`, `tire_age`, `compound_id`, `position`, `driver_number` |
| `DegradationFact`        | Tire condition          | `degradation_rate`, `predicted_rates`, `previous_rates`                                  |
| `GapFact`                | Gaps to other cars      | `gap_ahead`, `gap_behind`, `in_undercut_window`, `consistent_gap_ahead_laps`             |
| `RadioFact`              | NLP-analyzed team radio | `sentiment`, `intent`, `entities` (WEATHER, PIT\_CALL, etc.)                             |
| `RaceStatusFact`         | Overall race state      | `lap`, `total_laps`, `race_phase` (start/mid/end), `track_status`                        |
| `StrategyRecommendation` | Generated advice        | `action`, `confidence`, `explanation`, `priority`                                        |

The fact classes form the data model that rules operate on, with each rule pattern-matching against specific fact attributes.

```
```

- [scripts/IS\_agent/N01\_agent\_setup.ipynb284-417](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb#L284-L417)
- [scripts/IS\_agent/utils/N01\_agent\_setup.py14-101](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N01_agent_setup.py#L14-L101)

## Specialized Rule Systems

The Expert System is modularized into four specialized rule systems, each focusing on a specific aspect of race strategy:

### Degradation Rules System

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
5. **Race status**: Creates `RaceStatusFact`

Each transformation handles error conditions and ensures data consistency before creating fact objects.

- [scripts/IS\_agent/N06\_rule\_merging.ipynb514-691](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L514-L691)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py238-431](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L238-L431)

## End-to-End System Operation

The complete operation of the Expert System typically follows this sequence:

```
```

The `analyze_strategy()` function in [scripts/IS\_agent/utils/N06\_rule\_merging.py522-639](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L522-L639) orchestrates this process, providing a complete pipeline from raw data to strategic recommendations.

## Expert System Implementation and Integration

The Expert System is implemented across several Python files with the core components being:

1. **Base Engine and Facts**: Defined in [scripts/IS\_agent/utils/N01\_agent\_setup.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N01_agent_setup.py)

2. **Specialized Rule Systems**: Defined in separate modules:

   - [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py)
   - [scripts/IS\_agent/utils/N03\_lap\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N03_lap_time_rules.py)
   - [scripts/IS\_agent/utils/N04\_nlp\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N04_nlp_rules.py)
   - [scripts/IS\_agent/utils/N05\_gap\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N05_gap_rules.py)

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

3. **Integrated Engine**: Defined in [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)

The system is designed for flexibility, allowing it to be used with different data sources and in various contexts. It can be run on historical race data for analysis or in real-time during races to provide ongoing strategic guidance.

- [scripts/IS\_agent/N06\_rule\_merging.ipynb1-12](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L1-L12)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py1-11](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py#L1-L11)

## Strategic Actions and Prioritization

The Expert System generates recommendations with the following key action types:

| Action Type          | Description                 | Source Rule System   |
| -------------------- | --------------------------- | -------------------- |
| `pit_stop`           | Immediate pit stop needed   | Degradation/Lap Time |
| `extend_stint`       | Continue on current tires   | Degradation          |
| `prepare_pit`        | Begin preparations for pit  | Degradation          |
| `consider_pit`       | Evaluate pit stop options   | Degradation          |
| `push_strategy`      | Increase pace for advantage | Lap Time             |
| `recovery_push`      | Push after traffic          | Lap Time             |
| `prioritize_pit`     | Urgent pit stop             | Radio                |
| `prepare_rain_tires` | Ready for weather change    | Radio                |
| `perform_undercut`   | Pit early to pass           | Gap                  |
| `defensive_pit`      | Pit to defend position      | Gap                  |
| `perform_overcut`    | Stay out longer to pass     | Gap                  |

Each recommendation includes:

- **Action**: What to do
- **Confidence**: How certain the system is (0.0-1.0)
- **Explanation**: Human-readable justification
- **Priority**: Urgency level (higher = more urgent)

The `get_recommendations()` method sorts recommendations by priority and confidence, ensuring the most important actions are considered first.

- [scripts/IS\_agent/N01\_agent\_setup.ipynb438-488](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb#L438-L488)
- [scripts/IS\_agent/utils/N01\_agent\_setup.py104-153](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N01_agent_setup.py#L104-L153)

## Benefits of the Expert System Approach

The Expert System offers several advantages for F1 strategy management:

1. **Explainability**: Rules provide clear explanations for recommendations
2. **Integration of Diverse Inputs**: Combines numerical data with natural language information
3. **Domain Knowledge Encoding**: Captures F1 strategic expertise in explicit rules
4. **Conflict Management**: Resolves contradictory advice through principled prioritization
5. **Modularity**: Specialized rule systems can be developed and maintained independently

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

These characteristics make the Expert System an ideal complement to the machine learning models, combining data-driven predictions with expert knowledge.

- [scripts/IS\_agent/N01\_agent\_setup.ipynb120-131](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N01_agent_setup.ipynb#L120-L131)

### On this page

- [Expert System](#expert-system.md)
- [Expert System Architecture](#expert-system-architecture.md)
- [Core Components and Data Flow](#core-components-and-data-flow.md)
- [Fact Classes](#fact-classes.md)
- [Specialized Rule Systems](#specialized-rule-systems.md)
- [Degradation Rules System](#degradation-rules-system.md)
- [Lap Time Rules System](#lap-time-rules-system.md)
- [Radio Analysis Rules System](#radio-analysis-rules-system.md)
- [Gap Analysis Rules System](#gap-analysis-rules-system.md)
- [Integrated Strategy Engine](#integrated-strategy-engine.md)
- [Conflict Resolution](#conflict-resolution.md)
- [Data Transformation](#data-transformation.md)
- [End-to-End System Operation](#end-to-end-system-operation.md)
- [Expert System Implementation and Integration](#expert-system-implementation-and-integration.md)
- [Strategic Actions and Prioritization](#strategic-actions-and-prioritization.md)
- [Benefits of the Expert System Approach](#benefits-of-the-expert-system-approach.md)

---

# Named Entity Recognition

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

# Named Entity Recognition

- [scripts/NLP\_radio\_processing/N04\_radio\_info.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N04_radio_info.ipynb)
- [scripts/NLP\_radio\_processing/N05\_ner\_models.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N05_ner_models.ipynb)
- [scripts/NLP\_radio\_processing/N06\_model\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/N06_model_merging.ipynb)
- [scripts/NLP\_radio\_processing/NLP\_utils/N03\_bert\_sentiment.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N04\_radio\_info.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N05\_ner\_models.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py)
- [scripts/NLP\_radio\_processing/NLP\_utils/N06\_model\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py)

This document details the Named Entity Recognition (NER) component of the F1 Strategy Manager's Natural Language Processing pipeline. The NER system extracts structured information from team radio communications, identifying key racing concepts such as actions, track conditions, and strategic instructions. This structured data enables the expert system to make informed strategy decisions based on radio communications.

For information about the overall NLP pipeline, see [NLP Pipeline](VforVitorio/F1_Strat_Manager/4-nlp-pipeline.md), and for details on other components like sentiment analysis and intent classification, see [Sentiment and Intent Analysis](VforVitorio/F1_Strat_Manager/4.2-sentiment-and-intent-analysis.md).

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

## 1. Overview and Purpose

The Named Entity Recognition system identifies and extracts domain-specific entities from Formula 1 team radio messages. While traditional NER systems focus on general entities like people and locations, our custom F1 NER system recognizes racing-specific concepts such as track conditions, pit call instructions, and technical issues.

```
```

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

### 3.2 Model Architecture

The NER system uses a BERT-based token classification model:

```
```

The technical components include:

1. **Base Model**: BERT-large-cased-finetuned-conll03-english
2. **Customization**: Fine-tuned on annotated F1 radio communications
3. **Output Layer**: 19 output classes (B- and I- for each of the 9 entity types, plus O)
4. **Training Approach**: Focused fine-tuning with class weights to handle entity imbalance

## 4. Data Processing Pipeline

The NER system transforms raw text into structured entity data through several processing steps:

```
```

Key steps in the process:

1. **Tokenization**: The raw text is tokenized using BERT's WordPiece tokenizer
2. **Prediction**: Tokens are processed through the model to predict BIO tags
3. **Entity Extraction**: Consecutive tokens with matching entity types are combined
4. **Structured Output**: Entities are formatted into a JSON structure for the expert system

## 5. Integration with NLP Pipeline

The NER component is integrated with sentiment analysis and intent classification to provide comprehensive understanding of radio messages:

```
```

The pipeline outputs a standardized JSON format including:

- Original message text
- Sentiment classification (positive, negative, neutral)
- Intent classification (ORDER, INFORMATION, QUESTION, etc.)
- Extracted entities with their types

## 6. Example Output

Here's an example of a processed radio message showing the full pipeline output:

```
```

This structured output enables the expert system to understand:

- The message contains a pit stop instruction (ORDER intent)
- The emotional tone is neutral
- There are specific actions (box), pit instructions (this lap for softs), and a situational update (Hamilton is catching up)

## 7. From NER to Strategy Decisions

The NER-extracted entities directly inform strategic decision-making in the expert system:

```
```

Examples of how NER-extracted information influences strategy:

- **PIT\_CALL entities**: Trigger pit stop preparation rules
- **TRACK\_CONDITION entities**: Activate weather strategy adjustment rules
- **TECHNICAL\_ISSUE entities**: Inform tire management or defensive driving recommendations
- **POSITION\_CHANGE entities**: Update race situation awareness for overtake opportunities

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

## 9. Usage in the Strategy System

The structured entity information from the NER component is consumed by the F1 Strategy Engine as `RadioFact` objects, which trigger specific rules in the expert system:

```
```

The NER results inform strategic decisions such as:

- When to pit based on weather changes mentioned in radio
- How to respond to technical issues reported by the driver
- Adjusting race tactics based on incidents or track conditions
- Monitoring competitor strategies mentioned in radio communications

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

---

# Degradation Rules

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

# Degradation Rules

- [scripts/IS\_agent/N02\_degradation\_time\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N02_degradation_time_rules.ipynb)
- [scripts/IS\_agent/N05\_gap\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N05_gap_rules.ipynb)
- [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py)
- [scripts/IS\_agent/utils/N05\_gap\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N05_gap_rules.py)

This document details the tire degradation rule subsystem within the F1 Strategy Manager's expert system. The component evaluates tire performance metrics to generate strategic pit stop recommendations. For related gap-based strategy rules, see [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md).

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

## Overview

Tire degradation is a critical factor in Formula 1 race strategy. As tires wear, their performance deteriorates, affecting lap times and potentially race position. The `F1DegradationRules` engine continuously monitors tire performance metrics and issues strategic recommendations based on predefined thresholds.

```
```

## Core Rule Definitions

The degradation rule system implements four primary rules that evaluate different aspects of tire performance:

| Rule                        | Condition                                                          | Action          | Confidence | Priority |
| --------------------------- | ------------------------------------------------------------------ | --------------- | ---------- | -------- |
| High Degradation Pit Stop   | `DegradationRate > 0.3 AND TyreAge > 10`                           | "pit\_stop"     | 0.8        | 2        |
| Stint Extension             | `DegradationRate < 0.15 AND PredictedRate < 0.20 AND TyreAge > 12` | "extend\_stint" | 0.75       | 1        |
| Early Warning               | `DegradationRate increase > 0.03 over 3 laps`                      | "prepare\_pit"  | 0.7        | 1        |
| Predicted Degradation Alert | `PredictedRate > 0.2 AND TyreAge > 8`                              | "consider\_pit" | 0.8        | 2        |

## Fact Objects and Data Flow

The rule engine processes three types of facts:

```
```

## Detailed Rule Implementation

### 1. High Degradation Pit Stop Rule

Triggers when tire degradation exceeds critical thresholds, indicating significant performance loss that requires immediate attention.

```
```

### 2. Stint Extension Recommendation Rule

Identifies opportunities to extend the current tire stint when degradation remains low despite tire age, potentially gaining track position.

```
```

### 3. Early Degradation Warning Rule

Monitors for rapid increases in degradation rate over consecutive laps, providing advance notice of potential pit stop needs.

```
```

### 4. Predicted High Degradation Alert Rule

Uses machine learning predictions to anticipate future degradation, allowing proactive strategy adjustments before performance deteriorates.

```
```

## Threshold Determination

The rule thresholds were established through statistical analysis of historical race data.

```
```

The degradation thresholds were derived from quartile analysis:

- **High Degradation (0.3 s/lap)** - Approximates the 75th percentile of observed degradation rates
- **Low Degradation (0.15 s/lap)** - Approximates the 25th percentile
- **Warning Threshold (0.03 s/lap increase)** - Based on empirical analysis of critical performance changes

## Integration with Strategy Engine

The degradation rules are implemented as an extension of the base `F1StrategyEngine` class through inheritance. Each degradation rule generates `StrategyRecommendation` objects that include:

- **Action** - The recommended strategy action (e.g., "pit\_stop", "extend\_stint")
- **Confidence** - A numeric value (0.0-1.0) indicating recommendation confidence
- **Explanation** - A human-readable justification for the recommendation
- **Priority** - Numeric priority level (higher values indicate greater urgency)
- **Lap Issued** - The lap number when the recommendation was generated

These recommendations flow into the complete strategy engine for final decision-making, where they may be combined with recommendations from other rule systems.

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

```
```

## Testing Functions

The module provides several utility functions for testing the rule engine:

### Single Driver Test

`test_with_real_data(race_data_path, models_path)`: Tests the rule engine with a single driver's data.

### Multi-Driver Test

`test_multiple_drivers(race_data_path, models_path, driver_numbers=None)`: Evaluates rules across multiple drivers.

### Visualization Tools

- `analyze_degradation_rate(degradation_data)`: Analyzes distribution of degradation rates
- `plot_driver_degradation_profile(degradation_data, driver_number)`: Visualizes a specific driver's degradation pattern

## Example Output

When the degradation rules engine generates a recommendation, it includes a detailed explanation for the strategy team:

```
Recommendation:
Action: pit_stop
Confidence: 0.8
Explanation: High tire degradation rate detected (0.32 > 0.3) with significant tire age (15 laps)
Priority: 2
Lap issued: 18
```

## Relationship to Other Systems

The degradation rules work in conjunction with other rule systems, particularly:

1. **Gap Rules**: While degradation rules focus on absolute tire performance, gap rules consider relative positions between cars
2. **Lap Time Rules**: Analyze overall performance trends that may be influenced by, but not limited to, tire degradation
3. **Radio Rules**: Process team radio communications that might mention tire conditions

The complete strategy engine reconciles potentially conflicting recommendations from these systems using confidence scores and priority levels.

### On this page

- [Degradation Rules](#degradation-rules.md)
- [Overview](#overview.md)
- [Core Rule Definitions](#core-rule-definitions.md)
- [Fact Objects and Data Flow](#fact-objects-and-data-flow.md)
- [Detailed Rule Implementation](#detailed-rule-implementation.md)
- [1. High Degradation Pit Stop Rule](#1-high-degradation-pit-stop-rule.md)
- [2. Stint Extension Recommendation Rule](#2-stint-extension-recommendation-rule.md)
- [3. Early Degradation Warning Rule](#3-early-degradation-warning-rule.md)
- [4. Predicted High Degradation Alert Rule](#4-predicted-high-degradation-alert-rule.md)
- [Threshold Determination](#threshold-determination.md)
- [Integration with Strategy Engine](#integration-with-strategy-engine.md)
- [Testing Functions](#testing-functions.md)
- [Single Driver Test](#single-driver-test.md)
- [Multi-Driver Test](#multi-driver-test.md)
- [Visualization Tools](#visualization-tools.md)
- [Example Output](#example-output.md)
- [Relationship to Other Systems](#relationship-to-other-systems.md)

---

# Gap Analysis Rules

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

# Gap Analysis Rules

- [scripts/IS\_agent/N02\_degradation\_time\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N02_degradation_time_rules.ipynb)
- [scripts/IS\_agent/N05\_gap\_rules.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N05_gap_rules.ipynb)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N02\_degradation\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N02_degradation_time_rules.py)
- [scripts/IS\_agent/utils/N05\_gap\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N05_gap_rules.py)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)

This page documents the Gap Analysis Rules system within the F1 Strategy Manager. The system analyzes the time differences between cars on track to identify strategic opportunities like undercuts, overcuts, and defensive pit stops. These rules complement the other rule systems - for information about those, see [Degradation Rules](VforVitorio/F1_Strat_Manager/5.1-degradation-rules.md), [Radio Message Rules](VforVitorio/F1_Strat_Manager/5.3-radio-message-rules.md), and [Integrated Rule Engine](VforVitorio/F1_Strat_Manager/5.4-integrated-rule-engine.md).

## Overview

Gap analysis is a critical component of Formula 1 race strategy. By analyzing the time differences between cars, strategists can identify opportunities for overtaking through pit stop timing. The Gap Analysis Rules system converts raw timing data into actionable strategic recommendations.

```
```

## Key Concepts in F1 Strategy

Before discussing the rules, it's important to understand two fundamental concepts in F1 strategy:

### Undercut vs. Overcut

```
```

**Undercut**: When a car pits earlier than the car ahead to gain the advantage of fresh tires, completing faster laps while the car ahead is still on worn tires.

**Overcut**: The opposite approach - staying out longer while competitors pit, maintaining competitive lap times in clean air, then pitting later to gain position.

## Gap Data Processing

The system processes raw timing data to extract actionable gap information through several steps:

### 1. Data Extraction

Racing data is obtained from FastF1 API, providing access to lap timing, position data, and car information:

```
```

### 2. Gap Calculation

The system calculates several critical metrics from the timing data:

```
```

The `calculate_all_gaps()` function processes lap timing data to determine gaps between cars at each lap completion. It:

- Sorts drivers by time to determine their relative positions
- Calculates time differences between adjacent cars
- Generates metrics like gap to leader, gap to car ahead/behind, etc.

### 3. Gap Consistency Analysis

Gap consistency is critical for strategic decisions - a consistently small gap is more likely to present a valid strategic opportunity than a fluctuating one.

The `calculate_gap_consistency()` function:

- Tracks how many consecutive laps a car has maintained a gap within specific windows
- Categorizes gaps into windows (e.g., "undercut\_window", "drs\_window", "safe\_window")
- Records the consistency count for both gaps ahead and behind

This consistency data helps ensure strategic recommendations are based on stable patterns rather than momentary fluctuations.

## Gap Analysis Rules

The `F1GapRules` class implements four key rules that trigger strategic recommendations:

### 1. Undercut Opportunity Rule

```
```

**Description**: Identifies when a driver has been consistently close behind another car, suggesting they may benefit from pitting early to gain an advantage with fresh tires.

**Implementation**: The rule checks if:

- Gap to car ahead is less than 2.0 seconds
- This gap has been consistent for at least 3 laps
- Current lap is within a valid range for an undercut (early or mid-race)

**Response**: Recommends "perform\_undercut" action with high confidence (0.85) and priority (2)

### 2. Defensive Pit Stop Rule

```
```

**Description**: Identifies when a driver is being consistently followed closely by another car, indicating they should pit to avoid being undercut.

**Implementation**: The rule checks if:

- Gap to car behind is less than 2.0 seconds
- This gap has been consistent for at least 3 laps
- Current lap is within a valid range for a defensive stop

**Response**: Recommends "defensive\_pit" action with high confidence (0.8) and priority (2)

### 3. Strategic Overcut Rule

```
```

**Description**: Identifies when a driver might benefit from staying out longer than the car ahead, especially when the gap is slightly larger than undercut range.

**Implementation**: The rule checks if:

- Gap to car ahead is between 2.0 and 3.5 seconds
- This gap has been consistent for at least 4 laps
- Current lap is within a valid range for an overcut strategy

**Response**: Recommends "perform\_overcut" action with high confidence (0.8) and priority (2)

### 4. Traffic Management Rule

```
```

**Description**: Identifies when a driver might encounter traffic after a pit stop, suggesting adjustments to the pit window.

**Implementation**: The rule checks if:

- Car is running in a position behind 10th
- Gap to the leader is more than 30 seconds
- Current lap is within a valid strategic window

**Response**: Recommends "adjust\_pit\_window" action with moderate confidence (0.7) and lower priority (1)

## Strategic Windows and Thresholds

The gap analysis system uses carefully defined thresholds based on F1 strategic principles and empirical data. These thresholds determine when various strategies become viable:

| Strategy           | Gap Range       | Consistency Required | Confidence | Priority |
| ------------------ | --------------- | -------------------- | ---------- | -------- |
| Undercut           | < 2.0s          | ≥ 3 laps             | 0.85       | 2        |
| Overcut            | 2.0-3.5s        | ≥ 4 laps             | 0.80       | 2        |
| Defensive          | < 2.0s behind   | ≥ 3 laps             | 0.80       | 2        |
| Traffic Management | > 30s to leader | N/A                  | 0.70       | 1        |

**Race Phase Consideration**: The system also considers the race phase when evaluating strategies:

- Early stint: Laps 6-26
- Mid stint: Laps 27-48
- Outside these ranges, certain strategies may be less effective

## Integration with the Complete Strategy Engine

The gap analysis rules are integrated with other rule systems in the `F1CompleteStrategyEngine`. This integrated engine ensures that gap-based recommendations work harmoniously with recommendations from other systems.

```
```

### Conflict Resolution

When conflicting recommendations arise from different rule systems, the `F1CompleteStrategyEngine._resolve_conflicts()` method resolves them based on:

1. Priority level of recommendations
2. Confidence scores
3. Predefined conflict rules (e.g., can't extend stint and pit simultaneously)

For example, if the gap analysis suggests an undercut but tire degradation rules suggest extending the stint, the engine will select the recommendation with higher priority and confidence.

The engine also tracks which rule systems have been activated through the `active_systems` dictionary, which includes a key for `'gap'` that is set to `True` when gap rules fire.

## Data Flow and Transformation

The complete data flow for gap analysis, from raw timing data to strategic recommendations, follows this sequence:

```
```

The `transform_all_facts()` function in the rule merging module handles the conversion of various data sources into facts that can be processed by the rule engine:

1. For gap data:

   - Ensures gap consistency is calculated
   - Transforms the data into a `GapFact` object
   - Handles missing or null values with sensible defaults
   - Integrates this with other facts from different systems

## Example: Gap Analysis in Action

To illustrate how the gap analysis system works in practice, let's consider a racing scenario:

1. Driver #44 (Hamilton) is running 2.0 seconds behind Driver #1 (Verstappen) for 4 consecutive laps

2. The system calculates gap metrics through `calculate_all_gaps()`

3. Gap consistency is tracked through `calculate_gap_consistency()`

4. The `GapFact` is created with:

   - `gap_ahead = 2.0`
   - `consistent_gap_ahead_laps = 4`
   - `car_ahead = 1`

5. The `F1GapRules` engine evaluates this fact

6. The `strategic_overcut` rule triggers since the gap is 2.0 seconds and consistency is 4 laps

7. A `StrategyRecommendation` for "perform\_overcut" is generated

8. This is evaluated alongside other system recommendations in the `F1CompleteStrategyEngine`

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

9. After conflict resolution, final recommendations are presented

The system provides not just the recommendation but detailed explanations including the specific gap metrics that triggered the recommendation, giving the strategist insight into the reasoning.

## Implementation Notes

When implementing or extending the Gap Analysis Rules system, consider these key aspects:

1. **Gap Thresholds**: The current thresholds (e.g., 2.0s for undercut, 3.5s for overcut) are based on general F1 principles but may need adjustment for specific tracks or conditions.

2. **Consistency Requirements**: Rules require multiple consecutive laps within a threshold to avoid reacting to momentary fluctuations. These consistency counts (3-4 laps) can be tuned based on track characteristics.

3. **Race Phase Consideration**: Different strategies are appropriate at different race phases. The system currently defines early stint (laps 6-26) and mid stint (laps 27-48), which may need adjustment for races with different lap counts.

4. **Integration**: When implementing new rules, ensure they're properly detected in the `record_rule_fired()` method of `F1CompleteStrategyEngine` to accurately track rule system activation.

### On this page

- [Gap Analysis Rules](#gap-analysis-rules.md)
- [Overview](#overview.md)
- [Key Concepts in F1 Strategy](#key-concepts-in-f1-strategy.md)
- [Undercut vs. Overcut](#undercut-vs-overcut.md)
- [Gap Data Processing](#gap-data-processing.md)
- [1. Data Extraction](#1-data-extraction.md)
- [2. Gap Calculation](#2-gap-calculation.md)
- [3. Gap Consistency Analysis](#3-gap-consistency-analysis.md)
- [Gap Analysis Rules](#gap-analysis-rules-1.md)
- [1. Undercut Opportunity Rule](#1-undercut-opportunity-rule.md)
- [2. Defensive Pit Stop Rule](#2-defensive-pit-stop-rule.md)
- [3. Strategic Overcut Rule](#3-strategic-overcut-rule.md)
- [4. Traffic Management Rule](#4-traffic-management-rule.md)
- [Strategic Windows and Thresholds](#strategic-windows-and-thresholds.md)
- [Integration with the Complete Strategy Engine](#integration-with-the-complete-strategy-engine.md)
- [Conflict Resolution](#conflict-resolution.md)
- [Data Flow and Transformation](#data-flow-and-transformation.md)
- [Example: Gap Analysis in Action](#example-gap-analysis-in-action.md)
- [Implementation Notes](#implementation-notes.md)

---

# Developer Guide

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

# Developer Guide

- [.gitignore](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/.gitignore)
- [README.md](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/README.md)
- [requirements.txt](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/requirements.txt)
- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)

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

This guide provides comprehensive information for developers who want to extend or modify the F1 Strategy Manager system. It covers the system architecture, development environment setup, key components, extension patterns, and integration guidelines. For information about system installation and user setup, see [Installation and Setup](VforVitorio/F1_Strat_Manager/1.2-installation-and-setup.md).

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

## System Architecture

The F1 Strategy Manager is built with a modular architecture that processes race data through several stages to generate strategic recommendations.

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

   ```
   ```

2. **Caching**: Use Streamlit's caching for expensive operations

   ```
   ```

3. **Error Handling with Fallbacks**: Provide alternatives when primary data is unavailable

   ```
   ```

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

---

# Integrated Rule Engine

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

# Integrated Rule Engine

- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)
- [scripts/app/app\_modules/agent/N01\_agent\_setup.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N01_agent_setup.py)
- [scripts/app/app\_modules/agent/N02\_degradation\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N02_degradation_time_rules.py)
- [scripts/app/app\_modules/agent/N03\_lap\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N03_lap_time_rules.py)
- [scripts/app/app\_modules/agent/N04\_nlp\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N04_nlp_rules.py)
- [scripts/app/app\_modules/agent/N05\_gap\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N05_gap_rules.py)
- [scripts/app/app\_modules/agent/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py)
- [scripts/app/components/strategy\_overview.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/strategy_overview.py)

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

The Integrated Rule Engine is the central component of the F1 Strategy Manager that combines all specialized rule systems into a unified decision-making framework. It integrates separate rule engines for tire degradation, lap time prediction, gap analysis, and radio communication analysis, while providing sophisticated conflict resolution capabilities to ensure consistent and coherent strategy recommendations.

For information about specific rule systems, see [Degradation Rules](VforVitorio/F1_Strat_Manager/5.1-degradation-rules.md), [Gap Analysis Rules](VforVitorio/F1_Strat_Manager/5.2-gap-analysis-rules.md), and [Radio Message Rules](VforVitorio/F1_Strat_Manager/5.3-radio-message-rules.md).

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

## Architecture Overview

The Integrated Rule Engine follows a multiple inheritance pattern where the main `F1CompleteStrategyEngine` class inherits from all specialized rule engines. This allows the integrated engine to access and utilize rules from all domains while providing enhanced coordination and conflict resolution.

```
```

- [scripts/IS\_agent/N06\_rule\_merging.ipynb122-133](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L122-L133)
- [scripts/app/app\_modules/agent/N06\_rule\_merging.py78-89](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py#L78-L89)
- [scripts/IS\_agent/N06\_rule\_merging.ipynb281-357](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb#L281-L357)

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

### On this page

- [Integrated Rule Engine](#integrated-rule-engine.md)
- [Architecture Overview](#architecture-overview.md)
- [Fact Types and Knowledge Representation](#fact-types-and-knowledge-representation.md)
- [Core Components](#core-components.md)
- [F1CompleteStrategyEngine Class](#f1completestrategyengine-class.md)
- [Active Systems Tracking](#active-systems-tracking.md)
- [Conflict Resolution Mechanism](#conflict-resolution-mechanism.md)
- [Conflict Resolution Process](#conflict-resolution-process.md)
- [Conflicting Action Pairs](#conflicting-action-pairs.md)
- [Fact Transformation Pipeline](#fact-transformation-pipeline.md)
- [Complete Strategy Analysis Pipeline](#complete-strategy-analysis-pipeline.md)
- [Example Usage](#example-usage.md)
- [Integration with UI](#integration-with-ui.md)
- [Best Practices for Extending the Rule Engine](#best-practices-for-extending-the-rule-engine.md)
- [Conclusion](#conclusion.md)

---

# API Reference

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

# API Reference

- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)
- [scripts/ML\_tyre\_pred/ML\_utils/N00\_model\_lap\_prediction.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py)
- [scripts/ML\_tyre\_pred/N00\_model\_lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/ML_tyre_pred/N00_model_lap_prediction.ipynb)
- [scripts/app/app.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app.py)
- [scripts/app/components/degradation\_view.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/degradation_view.py)
- [scripts/app/utils/processing.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/processing.py)
- [scripts/app/utils/visualization.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/utils/visualization.py)
- [scripts/lap\_prediction.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/lap_prediction.ipynb)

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

This document provides a comprehensive reference for the programmatic interfaces available in the F1 Strategy Manager application. It covers the core APIs for data loading, processing, machine learning models, expert system integration, and visualization components.

For information about extending the system with new data sources or rules, see [Integration Guide](VforVitorio/F1_Strat_Manager/6.2-integration-guide.md).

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

## 1. Core API Structure

The F1 Strategy Manager system is organized into several interconnected API layers that handle different aspects of F1 strategy analysis.

```mermaid
graph TB
    A[Data Sources] --> B[Processing Layer]
    B --> C[Analysis Layer]
    C --> D[Strategy Engine]
    D --> E[User Interface]
    
    A1[FastF1 Telemetry] --> A
    A2[OpenF1 Radio] --> A
    A3[Video Feed] --> A
    
    B1[Data Processing] --> B
    B2[Feature Engineering] --> B
    
    C1[ML Models] --> C
    C2[Computer Vision] --> C
    C3[NLP Pipeline] --> C
    
    D1[Expert System] --> D
    D2[Rule Engine] --> D
    
    E1[Streamlit Dashboard] --> E
    E2[Strategy Views] --> E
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
- `format_lap_predictions(df, predictions)`: Formats prediction results

### 3.2 Tire Degradation Prediction API

Functions to predict tire degradation over time.

```
```

## 4. Expert System API

The expert system provides the strategic intelligence of the application through a rule-based engine.

### 4.1 Class Hierarchy

```
```

### 4.2 Expert System Fact Classes

These classes represent the knowledge used by the rule engine:

```
```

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

For detailed guidance on extending the system, see the [Integration Guide](VforVitorio/F1_Strat_Manager/6.2-integration-guide.md).

### On this page

- [API Reference](#api-reference.md)
- [1. Core API Structure](#1-core-api-structure.md)
- [2. Data Loading and Processing APIs](#2-data-loading-and-processing-apis.md)
- [2.1 Data Loading Functions](#21-data-loading-functions.md)
- [2.2 Data Processing Functions](#22-data-processing-functions.md)
- [3. Machine Learning Model APIs](#3-machine-learning-model-apis.md)
- [3.1 Lap Time Prediction API](#31-lap-time-prediction-api.md)
- [3.2 Tire Degradation Prediction API](#32-tire-degradation-prediction-api.md)
- [4. Expert System API](#4-expert-system-api.md)
- [4.1 Class Hierarchy](#41-class-hierarchy.md)
- [4.2 Expert System Fact Classes](#42-expert-system-fact-classes.md)
- [4.3 Rule Engine API](#43-rule-engine-api.md)
- [4.4 Integrated Analysis Functions](#44-integrated-analysis-functions.md)
- [5. Visualization API](#5-visualization-api.md)
- [5.1 Degradation Visualization Functions](#51-degradation-visualization-functions.md)
- [5.2 Gap Analysis Visualization Functions](#52-gap-analysis-visualization-functions.md)
- [6. UI Component APIs](#6-ui-component-apis.md)
- [7. Main Application Flow](#7-main-application-flow.md)
- [8. Extending the System](#8-extending-the-system.md)

---

# Integration Guide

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

# Integration Guide

- [scripts/IS\_agent/N06\_rule\_merging.ipynb](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/N06_rule_merging.ipynb)
- [scripts/IS\_agent/utils/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/IS_agent/utils/N06_rule_merging.py)
- [scripts/app/app\_modules/agent/N01\_agent\_setup.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N01_agent_setup.py)
- [scripts/app/app\_modules/agent/N02\_degradation\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N02_degradation_time_rules.py)
- [scripts/app/app\_modules/agent/N03\_lap\_time\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N03_lap_time_rules.py)
- [scripts/app/app\_modules/agent/N04\_nlp\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N04_nlp_rules.py)
- [scripts/app/app\_modules/agent/N05\_gap\_rules.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N05_gap_rules.py)
- [scripts/app/app\_modules/agent/N06\_rule\_merging.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/app_modules/agent/N06_rule_merging.py)
- [scripts/app/components/strategy\_overview.py](https://github.com/VforVitorio/F1_Strat_Manager/blob/8615a97d/scripts/app/components/strategy_overview.py)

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

This guide provides detailed instructions on how to integrate new data sources, models, and rules into the F1 Strategy Manager system. It covers the step-by-step process for extending the system's capabilities while maintaining compatibility with the existing architecture.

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

For a high-level overview of the system, see [System Architecture](VforVitorio/F1_Strat_Manager/1.1-system-architecture.md). For API details of existing components, see [API Reference](VforVitorio/F1_Strat_Manager/6.1-api-reference.md).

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

## 1. System Architecture and Integration Points

The F1 Strategy Manager follows a modular architecture that allows for easy integration of new components. Before adding new components, it's important to understand the existing architecture and key integration points.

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

```
```

## 2. Adding New Data Sources

The first step in extending the system is to add new data sources and create transformation functions to convert the data into facts that the rule engine can process.

### 2.1 Data Source Requirements

New data sources should provide one or more of the following types of information:

- Telemetry data (lap times, tire age, etc.)
- Gap information between cars
- Degradation predictions
- Radio communications
- Race status information

### 2.2 Creating Transformation Functions

You need to create a transformation function that converts your data into fact objects. Follow this pattern:

```
```

### 2.3 Implementation Steps

1. Create a new loader function for your data source
2. Create a transformation function that converts the data into facts
3. Add your transformation function to `transform_all_facts()`

Example of adding a new transformation function:

```
```

Then, update the `transform_all_facts()` function to include your new transformation:

```
```

## 3. Creating Custom Fact Classes

If your data doesn't fit into existing fact classes, you'll need to create a new fact class.

### 3.1 Fact Class Requirements

Fact classes must:

- Inherit from `Fact` (from the Experta library)
- Define fields using `Field` with appropriate types
- Include docstrings explaining the purpose of the fact

### 3.2 Implementation Example

```
```

Add your new fact class to the appropriate module, ideally in `agent_setup.py` alongside the other fact classes.

## 4. Creating Custom Rule Systems

To add new strategy rules, you'll need to create a new rule system class.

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

### 4.1 Rule System Architecture

```
```

### 4.2 Implementation Steps

1. Create a new class that inherits from `F1StrategyEngine`
2. Define rules using the `@Rule` decorator from Experta
3. Implement methods that execute when rules are triggered

Example of a custom rule system:

```
```

## 5. Integrating with the Complete Strategy Engine

After creating your custom rule system, you need to integrate it with the `F1CompleteStrategyEngine`.

### 5.1 Updating the Complete Strategy Engine

1. Modify the class definition to include your rule system
2. Update the `record_rule_fired` method to track your rule system
3. Update the `active_systems` dictionary initialization

```
```

### 5.2 Updating Conflict Resolution

You may need to update the conflict resolution mechanism in `_resolve_conflicts` method if your new rules can potentially conflict with existing rules:

```
```

## 6. Testing Integration

Testing is crucial to ensure that your new components integrate properly with the system.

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

### 6.1 Testing Transformation Functions

Create test functions to verify that your transformation functions correctly convert data to facts:

```
```

### 6.2 Testing Rule Activation

Test that your rules are correctly activated when conditions are met:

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

```
```

### 6.3 Integration Testing

Finally, test that your components work within the complete system:

```
```

## 7. Complete Integration Flow

The following diagram provides an end-to-end view of the integration process, from loading data to generating recommendations:

```
```

## 8. Common Integration Issues and Solutions

| Issue                          | Possible Cause                                   | Solution                                                                            |
| ------------------------------ | ------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Rules not activating           | Missing or incorrectly formatted facts           | Verify fact structure with print statements, ensure all required fields are present |
| Type errors in facts           | Incorrect data types in transformation functions | Add explicit type conversion in transformation functions (e.g., `int()`, `float()`) |
| Recommendations not showing up | Conflicts being resolved against your rules      | Check conflict resolution, adjust priorities or confidence levels                   |
| Integration exceptions         | Import path issues                               | Make sure your modules are in the Python path, use absolute imports                 |
| Duplicate rules firing         | Multiple rule systems handling same condition    | Use more specific rule conditions, add mutual exclusion constraints                 |

## 9. Best Practices for Integration

1. **Follow Naming Conventions**: Use consistent prefixes for your rule methods (e.g., `weather_*` for weather rules)

2. **Document Everything**: Add detailed docstrings to all new functions, methods, and classes

3. **Handle Errors Gracefully**: Wrap transformation functions in try-except blocks to prevent failure cascades

4. **Test Incrementally**: Test each component separately before full integration

5. **Be Mindful of Performance**: Avoid expensive operations in rule conditions as they evaluate frequently

6. **Maintain Backward Compatibility**: Don't modify existing fact structures, extend them instead

7. **Use Debug Flags**: Add debug parameters to transformation functions for easier troubleshooting

## Summary

This integration guide provides the foundation for extending the F1 Strategy Manager with new data sources, models, and rules. By following the outlined steps and patterns, you can add new capabilities while maintaining compatibility with the existing system.

The key steps for successful integration are:

1. Create transformation functions for new data sources
2. Define new fact classes if needed
3. Implement a custom rule system
4. Update the complete strategy engine
5. Test each component and the complete integration

For specific implementation details, refer to the existing modules which serve as excellent patterns to follow.

### On this page

- [Integration Guide](#integration-guide.md)
- [1. System Architecture and Integration Points](#1-system-architecture-and-integration-points.md)
- [2. Adding New Data Sources](#2-adding-new-data-sources.md)
- [2.1 Data Source Requirements](#21-data-source-requirements.md)
- [2.2 Creating Transformation Functions](#22-creating-transformation-functions.md)
- [2.3 Implementation Steps](#23-implementation-steps.md)
- [3. Creating Custom Fact Classes](#3-creating-custom-fact-classes.md)
- [3.1 Fact Class Requirements](#31-fact-class-requirements.md)
- [3.2 Implementation Example](#32-implementation-example.md)
- [4. Creating Custom Rule Systems](#4-creating-custom-rule-systems.md)
- [4.1 Rule System Architecture](#41-rule-system-architecture.md)
- [4.2 Implementation Steps](#42-implementation-steps.md)
- [5. Integrating with the Complete Strategy Engine](#5-integrating-with-the-complete-strategy-engine.md)
- [5.1 Updating the Complete Strategy Engine](#51-updating-the-complete-strategy-engine.md)
- [5.2 Updating Conflict Resolution](#52-updating-conflict-resolution.md)
- [6. Testing Integration](#6-testing-integration.md)
- [6.1 Testing Transformation Functions](#61-testing-transformation-functions.md)
- [6.2 Testing Rule Activation](#62-testing-rule-activation.md)
- [6.3 Integration Testing](#63-integration-testing.md)
- [7. Complete Integration Flow](#7-complete-integration-flow.md)
- [8. Common Integration Issues and Solutions](#8-common-integration-issues-and-solutions.md)
- [9. Best Practices for Integration](#9-best-practices-for-integration.md)
- [Summary](#summary.md)

---

# Radio Message Rules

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

# Radio Message Rules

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
   - Rules prioritize recommendations (1-3 scale)
   - System can function with partial information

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

