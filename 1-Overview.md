# 🔍 Overview & Architecture

Project overview, system architecture, and installation procedures

## # System Architecture

DeepWiki

VforVitorio/F1_Strat_Manager

## Get free private DeepWikis with

Devin
## Share

Last indexed: 13 June 2025 (0638ba)
## Overview

System Architecture
## Installation and Setup

Documentation Workflow
## Streamlit Dashboard

Strategy Recommendations View
## Gap Analysis View

Radio Analysis View
## Time Predictions View

Strategy Chat Interface
## Machine Learning Models

Lap Time Prediction
## Tire Degradation Modeling

Vision-based Gap Calculation
## NLP Pipeline

Radio Transcription
## Sentiment and Intent Analysis

Named Entity Recognition
## Integrated NLP Pipeline

Expert System
## Facts and Data Transformation

Degradation Rules
## Gap Analysis Rules

Radio Message Rules
## Integrated Rule Engine

Developer Guide
## Data Processing Utilities

Model Artifacts and Deployment
## Development Environment

System Architecture
## Relevant source files

Purpose and Scope

This document provides a detailed technical overview of the F1 Strategy Manager's modular architecture, covering the integration of data pipelines, machine learning models, expert systems, and application interfaces. The architecture supports real-time F1 race strategy analysis through AI-powered decision making.

For specific implementation details of individual components, see Machine Learning Models, Expert System, and Streamlit Dashboard. For deployment and development setup, see Installation and Setup.

Overall System Architecture

The F1 Strategy Manager follows a layered, modular architecture that processes multiple data sources through machine learning pipelines and expert systems to generate strategic recommendations.

High-Level System Overview

Application Layer

Expert System Core

Data Processing Layer

External Data Sources

## FastF1 API

Race Telemetry

## OpenF1 API

Team Radios

## Roboflow

Annotated Videos

## YouTube

Race Footage

extract_radios.ipynb
gap_calculation.ipynb
N01_radio_transcription.ipynb

## XGBoost Models

TCN/LSTM Models
## YOLO Models

NLP Pipeline

## TelemetryFact

DegradationFact
## GapFact

RadioFact
RaceStatusFact

## F1CompleteStrategyEngine

Multiple Rule Systems

## Conflict Resolution

Recommendation Ranking

main.py
Streamlit Dashboard

## Strategy Chat

LLM Integration

## Sources: 

README.md
19-68
 
scripts/IS_agent/N06_rule_merging.ipynb
115-137

Core Component Architecture

Data Transformation

Fact Definitions

Expert System Framework

## F1CompleteStrategyEngine

Multiple Inheritance

## F1DegradationRules

Tire Strategy

## F1LapTimeRules

Performance Analysis

## F1RadioRules

Communication Analysis

## F1GapRules

Position Strategy

TelemetryFact
lap_time, tire_age
position, driver_number

DegradationFact
degradation_rate
predicted_rates

GapFact
gap_ahead, gap_behind
in_undercut_window

RadioFact
sentiment, intent
entities

RaceStatusFact
lap, total_laps
race_phase

transform_tire_predictions()

transform_lap_time_predictions()

transform_gap_data_with_consistency()

transform_radio_analysis()

transform_all_facts()

Sources: 
scripts/app/app_modules/agent/N06_rule_merging.py
78-101
 
scripts/app/app_modules/agent/N01_agent_setup.py
14-103

Data Flow Architecture

The system processes data through a multi-stage pipeline that transforms raw race data into actionable strategic recommendations.

Data Processing Pipeline

Strategy Generation

Fact Generation

ML Prediction Layer

Raw Data Ingestion

## Race CSV

Telemetry Data

## MP3 Files

Team Radio

## MP4 Files

Race Footage

## Gap CSV

Position Data

load_tire_predictions()
N02_model_tire_predictions

predict_lap_times()
N00_model_lap_prediction

## YOLO Inference

Car Detection

analyze_radio_message()
N06_model_merging

transform_all_facts()
Data → Facts

engine.declare(fact)
Fact Registration

engine.run()
Rule Firing

_resolve_conflicts()
Priority Resolution

get_recommendations()
Sorted Results

Sources: 
scripts/app/app_modules/agent/N06_rule_merging.py
238-431
 
scripts/app/app_modules/agent/N06_rule_merging.py
522-639

Rule Engine Integration Architecture

Recommendation Output

Conflict Resolution

Rule System Inheritance

## F1StrategyEngine

KnowledgeEngine

F1DegradationRules
high_degradation_pit_stop
stint_extension_recommendation

F1LapTimeRules
optimal_performance_window
performance_cliff_detection

F1RadioRules
grip_issue_response
weather_information_adjustment

F1GapRules
undercut_opportunity
defensive_pit_stop

## F1CompleteStrategyEngine

Unified Rule System

action_groups
Group by Action Type

conflicting_pairs
extend_stint vs pit_stop
perform_undercut vs perform_overcut

_resolve_conflicts()
Priority + Confidence

StrategyRecommendation
action, confidence
explanation, priority

## Sorted by Priority

Conflict-Free Results

Sources: 
scripts/app/app_modules/agent/N06_rule_merging.py
143-215
 
scripts/IS_agent/N06_rule_merging.ipynb
127-282

Code Organization and Module Structure

The codebase follows a hierarchical organization with clear separation of concerns across different functional domains.

## Module Hierarchy

Module Path	Primary Classes/Functions	Responsibility
scripts/app/app_modules/agent/	F1CompleteStrategyEngine, transform_all_facts	Expert system integration
scripts/app/app_modules/agent/N01_agent_setup.py	TelemetryFact, DegradationFact, GapFact	Core fact definitions
scripts/app/app_modules/agent/N02_degradation_time_rules.py	F1DegradationRules	Tire degradation rules
scripts/app/app_modules/agent/N03_lap_time_rules.py	F1LapTimeRules	Performance analysis rules
scripts/app/app_modules/agent/N04_nlp_rules.py	F1RadioRules	Radio communication rules
scripts/app/app_modules/agent/N05_gap_rules.py	F1GapRules	Position strategy rules
scripts/app/main.py	Streamlit application	Web interface

Sources: 
scripts/app/app_modules/agent/N06_rule_merging.py
14-48
 
scripts/app/app_modules/agent/N01_agent_setup.py
1-12

Key Integration Points

Application Layer

Engine Layer

Processing Layer

Data Layer

## CSV Files

Race Data

## JSON Files

Radio Analysis

## PKL/PT Files

Trained Models

load_tire_predictions()
load_lap_time_predictions()
load_gap_data()

transform_tire_predictions()
transform_lap_time_predictions()
transform_radio_analysis()

engine.declare(fact)
Working Memory

@Rule decorators
Pattern Matching

## StrategyRecommendation

Facts Generation

st.sidebar, st.columns
User Interface

## Strategy displays

Visualization

Sources: 
scripts/app/app_modules/agent/N06_rule_merging.py
434-519
 
scripts/app/app_modules/agent/N01_agent_setup.py
156-498

The architecture ensures modularity through clear interfaces between components, enabling independent development and testing of machine learning models, rule systems, and user interfaces while maintaining a cohesive strategic analysis capability.

---

## # Installation and Setup

DeepWiki

VforVitorio/F1_Strat_Manager

## Get free private DeepWikis with

Devin
## Share

Last indexed: 13 June 2025 (0638ba)
## Overview

System Architecture
## Installation and Setup

Documentation Workflow
## Streamlit Dashboard

Strategy Recommendations View
## Gap Analysis View

Radio Analysis View
## Time Predictions View

Strategy Chat Interface
## Machine Learning Models

Lap Time Prediction
## Tire Degradation Modeling

Vision-based Gap Calculation
## NLP Pipeline

Radio Transcription
## Sentiment and Intent Analysis

Named Entity Recognition
## Integrated NLP Pipeline

Expert System
## Facts and Data Transformation

Degradation Rules
## Gap Analysis Rules

Radio Message Rules
## Integrated Rule Engine

Developer Guide
## Data Processing Utilities

Model Artifacts and Deployment
## Development Environment

Installation and Setup
Relevant source files

This page provides comprehensive instructions for installing the F1 Strategy Manager system, setting up the required environment, and running the application. For information about the overall system architecture, see System Architecture.

System Requirements

Before installing the F1 Strategy Manager, ensure your system meets the following requirements:

## Component	Requirement

Python	3.10 or higher
## GPU	CUDA-compatible (for local training and video inference)

Storage	At least 5GB of free space for code, dependencies, and models
## Memory	Minimum 8GB RAM (16GB recommended)

OS	Windows, Linux, or macOS

## Sources: 

README.md
53-57

Environment Setup

The F1 Strategy Manager uses Python virtual environments to manage dependencies. The following diagram illustrates the environment setup process:

Model Setup

Environment Setup

Clone Repository

Create Virtual Environment

Activate Environment

Install Dependencies

Download Models (if needed)

Run Application

## Creating a Virtual Environment

Clone the repository:
git clone https://github.com/VforVitorio/F1_Strat_Manager.git
cd F1_Strat_Manager
Create and activate a virtual environment:
# Create virtual environment
python -m venv venv

# Activate on Windows
venv\Scripts\activate

# Activate on Linux/macOS
source venv/bin/activate

## Sources: 

README.md
75-88

Installing Dependencies

The project requires numerous Python libraries for data processing, machine learning, visualization, and the user interface. All dependencies are listed in the requirements.txt file.

Core Dependencies

Computer Vision

opencv-python

roboflow

Visualization

streamlit

plotly

matplotlib

seaborn

Expert System

experta

Machine Learning

torch

xgboost

transformers

openai-whisper

ultralytics

Data Processing

pandas

numpy

fastf1

openf1

To install all dependencies:

pip install -r requirements.txt

The requirements.txt file contains all necessary packages, including version specifications for compatibility.

## Sources: 

README.md
60-72
 
requirements.txt
1-229

Critical Dependencies

The following dependencies are critical for specific subsystems:

Dependency	Purpose	Subsystem
fastf1, openf1	Formula 1 data access	Data Extraction
torch, xgboost	Machine learning models	Predictive Models
ultralytics	YOLOv8 object detection	Vision-based Gap Calculation
transformers, whisper	NLP processing	Radio Analysis Pipeline
streamlit	Web interface	User Interface
experta	Rule-based expert system	Strategy Engine

## Sources: 

README.md
30-42

Running the Application

After installation, you can run the F1 Strategy Manager using Streamlit:

streamlit run app/main.py

The application will start and open in your default web browser. If it doesn't open automatically, access it at http://localhost:8501.

## Sources: 

README.md
98-100

Application Structure

The following diagram shows the key components of the installed system and how they interact:

Backend Components

app/main.py

Streamlit Dashboard

Strategy Recommendations View

Gap Analysis View

Radio Analysis View

Time Predictions View

Strategy Chat Interface

Machine Learning Models

Computer Vision Models

NLP Pipeline

Expert System

## Sources: 

README.md
43-49

Data and Model Management

The F1 Strategy Manager uses several data sources and pre-trained models. Some files are excluded from version control as specified in the gitignore file:

data/           # Raw and processed data
models/         # Trained models
outputs/        # Generated outputs
f1_cache/       # FastF1 cache
yolo-files      # YOLOv8 model files

You may need to download these files separately or generate them by running the training scripts.

Sources: 
.gitignore
3-10

Configuration (Optional)

The system doesn't require explicit configuration after installation, but you may want to customize certain aspects:

FastF1 cache location: The system uses FastF1's built-in caching, which defaults to a directory in the project. You can customize this by setting the appropriate environment variables.

GPU settings: If you have multiple GPUs, you might want to specify which one to use by setting the CUDA_VISIBLE_DEVICES environment variable.

## Troubleshooting

Common Issues
## Issue	Solution

Missing dependencies	Run pip install -r requirements.txt again
## CUDA/GPU errors	Ensure you have compatible NVIDIA drivers installed

Model file missing	Download required model files or check paths
## Memory errors	Reduce batch sizes or use a machine with more RAM

Checking Installation

To verify that all components are correctly installed, run:

python -c "import fastf1; import torch; import streamlit; import experta; print('All dependencies successfully imported')"

If this command executes without errors, the core dependencies are correctly installed.

---

## # Documentation Workflow

DeepWiki

VforVitorio/F1_Strat_Manager

## Get free private DeepWikis with

Devin
## Share

Last indexed: 13 June 2025 (0638ba)
## Overview

System Architecture
## Installation and Setup

Documentation Workflow
## Streamlit Dashboard

Strategy Recommendations View
## Gap Analysis View

Radio Analysis View
## Time Predictions View

Strategy Chat Interface
## Machine Learning Models

Lap Time Prediction
## Tire Degradation Modeling

Vision-based Gap Calculation
## NLP Pipeline

Radio Transcription
## Sentiment and Intent Analysis

Named Entity Recognition
## Integrated NLP Pipeline

Expert System
## Facts and Data Transformation

Degradation Rules
## Gap Analysis Rules

Radio Message Rules
## Integrated Rule Engine

Developer Guide
## Data Processing Utilities

Model Artifacts and Deployment
## Development Environment

Documentation Workflow
## Relevant source files

Purpose and Scope

This document covers the automated documentation synchronization system that maintains the F1 Strategy Manager's GitHub Wiki by fetching content from DeepWiki and processing it into structured markdown files. The system uses GitHub Actions to automatically update the wiki whenever changes are pushed to the main branch.

For information about the overall system architecture, see System Architecture. For details about setting up the development environment, see Installation and Setup.

Workflow Overview

The documentation workflow operates as a fully automated GitHub Actions pipeline that bridges external documentation sources with the project's GitHub Wiki. The system fetches comprehensive documentation from DeepWiki, processes it through multiple transformation stages, and publishes it as organized wiki pages.

Wiki Publishing

Content Processing

DeepWiki Integration

Trigger

push to main branch

Clone DeepWiki MCP

Build DeepWiki MCP

Start HTTP Service on port 3000

Fetch all pages from DeepWiki

Process and Split Pages

clean_deepwiki_content()

categorize_section()

Organize by hierarchy

Checkout .wiki repository

Copy markdown files

Generate Home.md

Commit and push changes

Sources: 
.github/workflows/update-wiki.yml
1-616

Component Architecture

The documentation workflow consists of several distinct components that handle different aspects of the synchronization process:

File Organization

Content Processing Pipeline

DeepWiki MCP Service

External Services

GitHub Actions Workflow

update-wiki job

ubuntu-latest runner

Unsupported markdown: link

github.repository.wiki

deepwiki-mcp repository

HTTP service on localhost:3000

/mcp endpoint

deepwiki_fetch tool

Python processing script

clean_deepwiki_content()

get_page_title_from_content()

categorize_section()

safe_filename()

docs-md/ directory

Individual .md files

f1-strat-manager-complete.md

Home.md

DeepWikeFetch

Sources: 
.github/workflows/update-wiki.yml
18-65
 
.github/workflows/update-wiki.yml
170-521
 
.github/workflows/update-wiki.yml
533-600

Data Processing Pipeline

The content processing pipeline transforms raw DeepWiki content into structured GitHub Wiki pages through multiple stages of data cleaning and organization:

Content Transformation Functions

The system implements several Python functions embedded in the GitHub Actions workflow to process content:

Function	Purpose	Lines
clean_deepwiki_content()	Removes DeepWiki UI elements and navigation	180-223
get_page_title_from_content()	Extracts clean titles from content	224-234
safe_filename()	Generates safe filenames from titles	235-251
categorize_section()	Organizes content by hierarchical structure	252-317

Sources: 
.github/workflows/update-wiki.yml
175-317

Content Categorization System

The workflow implements a sophisticated categorization system that maps content to the project's hierarchical structure:

Subsection Examples

Main Section Types

Hierarchical Categories

Content Classification

Raw DeepWiki Content

Title Extraction

Category Mapping

Main Sections

Subsections

Miscellaneous Content

01-overview.md

02-streamlit-dashboard.md

03-machine-learning-models.md

04-nlp-pipeline.md

05-expert-system.md

06-developer-guide.md

02-01-strategy-recommendations-view.md

03-01-lap-time-prediction.md

04-01-radio-transcription.md

05-01-degradation-rules.md

Sources: 
.github/workflows/update-wiki.yml
252-317
 
.github/workflows/update-wiki.yml
354-418

DeepWiki Integration

The workflow integrates with DeepWiki through the Model Context Protocol (MCP) service, which provides a standardized interface for accessing documentation content:

Service Configuration

The DeepWiki MCP service is configured and started with specific parameters:

Content Fetching

Service Verification

MCP Service Setup

git clone deepwiki-mcp

npm install

Build verification

node ./bin/cli.mjs --http --port 3000

curl localhost:3000/mcp

ps aux | grep node

cat deepwiki.log

JSON-RPC 2.0 request

Unsupported markdown: link

maxDepth: 1, mode: pages

Process JSON response

Sources: 
.github/workflows/update-wiki.yml
18-86
 
.github/workflows/update-wiki.yml
87-169

API Communication

The workflow communicates with DeepWiki using structured JSON-RPC 2.0 requests:

{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "deepwiki_fetch",
    "arguments": {
      "url": "https://deepwiki.com/VforVitorio/F1_Strat_Manager",
      "maxDepth": 1,
      "mode": "pages"
    }
  },
  "id": 1
}

Sources: 
.github/workflows/update-wiki.yml
109-120

Wiki Organization

The processed content is organized into a hierarchical wiki structure with consistent naming conventions and cross-references:

## File Naming Convention

Pattern	Purpose	Example
01-*.md	Overview section	01-overview.md
02-*.md	Streamlit Dashboard	02-streamlit-dashboard.md
02-01-*.md	Dashboard subsections	02-01-strategy-recommendations-view.md
99-*.md	Miscellaneous content	99-section-1.md

Sources: 
.github/workflows/update-wiki.yml
272-316

Home Page Generation

The workflow automatically generates a comprehensive Home.md file that serves as the wiki's entry point with hierarchical navigation:

Cross-References

Navigation Structure

Home Page Structure

Welcome Section

Complete Documentation Link

Hierarchical Table of Contents

Project Overview

## Unsupported markdown: list

Unsupported markdown: list
## Unsupported markdown: list

Unsupported markdown: list
## Unsupported markdown: list

Unsupported markdown: list

DeepWiki Link

Internal Wiki Links

Subsection Links

Sources: 
.github/workflows/update-wiki.yml
551-598

Automation and Deployment

The documentation workflow is fully automated and integrates with GitHub's repository management system:

Trigger Configuration

The workflow activates automatically on pushes to the main branch:

on:
  push:
    branches:
      - main

Sources: 
.github/workflows/update-wiki.yml
3-6

Authentication and Permissions

The workflow uses a Personal Access Token (WIKI_PAT) to access the wiki repository:

with:
  repository: ${{ github.repository }}.wiki
  token: ${{ secrets.WIKI_PAT }}
  path: wiki

Sources: 
.github/workflows/update-wiki.yml
529-531

Change Detection and Commit Process

The workflow implements intelligent change detection to avoid unnecessary commits:

Change Detection

Git Operations

No

Yes

Set git user config

git add all files

git diff --quiet --staged

git commit with timestamp

git push to wiki

Changes detected?

Log: No changes to commit

Log: Changes pushed successfully

Sources: 
.github/workflows/update-wiki.yml
602-615

The automated commit message includes a timestamp for tracking updates:

git commit -m "🔄 Update Complete Wiki from DeepWiki - $(date '+%Y-%m-%d %H:%M')"

Sources: 
.github/workflows/update-wiki.yml
612

---

## VforVitorio/F1_Strat_Manager

DeepWiki

VforVitorio/F1_Strat_Manager

## Get free private DeepWikis with

Devin
## Share

Last indexed: 13 June 2025 (0638ba)
## Overview

System Architecture
## Installation and Setup

Documentation Workflow
## Streamlit Dashboard

Strategy Recommendations View
## Gap Analysis View

Radio Analysis View
## Time Predictions View

Strategy Chat Interface
## Machine Learning Models

Lap Time Prediction
## Tire Degradation Modeling

Vision-based Gap Calculation
## NLP Pipeline

Radio Transcription
## Sentiment and Intent Analysis

Named Entity Recognition
## Integrated NLP Pipeline

Expert System
## Facts and Data Transformation

Degradation Rules
## Gap Analysis Rules

Radio Message Rules
## Integrated Rule Engine

Developer Guide
## Data Processing Utilities

Model Artifacts and Deployment
## Development Environment

Overview
Relevant source files

The F1 Strategy Manager is an integrated AI-powered system for Formula 1 race strategy analysis and decision support. This document provides a technical overview of the system architecture, key components, and data flow, serving as the entry point to understand how the system works.

For detailed setup instructions, see Installation and Setup. For information on the Streamlit interface, see Streamlit Dashboard.

Purpose and Scope

The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:

## Analyze real-time race data from multiple sources

Predict lap times and tire degradation using machine learning models
## Interpret team radio communications

Calculate optimal race strategies based on complex variables
Provide actionable recommendations via an interactive dashboard

It targets technical race strategists who need data-driven decision support for critical race situations.

## Sources: 

README.md
5-11
 
scripts/app/app.py
60-64

System Architecture

The F1 Strategy Manager is structured as a multi-layered system with specialized components for data acquisition, processing, analysis, and visualization:

User Interface

Expert System

Data Processing Pipeline

Data Sources

FastF1 API
(Race Telemetry)

OpenF1 API
(Team Radio)

Race Video Footage

Gap Calculation System
(YOLOv8 Vision Model)

Radio Analysis Pipeline
(Sentiment + Intent + NER)

Lap Time Prediction
(XGBoost Model)

Tire Degradation Prediction
(TCN Model)

utils/processing.py
(Data Transformation)

F1StrategyEngine
(Experta Rule System)

F1DegradationRules

F1GapRules

F1LapTimeRules

F1RadioRules

F1CompleteStrategyEngine
(Conflict Resolution)

app.py
(Streamlit Entry Point)

recommendations_view.py

time_predictions_view.py

gap_analysis_view.py

radio_analysis_view.py

degradation_view.py

strategy_chat.py
(LLM Interface)

Sources: 
scripts/app/app.py
8-21
 
README.md
14-42

## Key Components

Data Sources and Processing

The system ingests and processes data from three primary sources:

## Race Telemetry (FastF1): Lap times, sector data, tire information

Team Radio (OpenF1): Audio transcripts from driver-team communications
Video Footage: Raw race footage for gap calculation and position tracking

Data processing is managed through the utils/processing.py module, which contains functions for transforming raw data into analysis-ready formats:

Function	Purpose	Source File
get_processed_race_data()	Transforms race telemetry with fuel adjustments and degradation metrics	processing.py
get_processed_gap_data()	Calculates gap consistency between cars	processing.py
get_processed_recommendations()	Loads and filters strategic recommendations	processing.py
calculate_gap_consistency()	Determines consecutive laps with similar gap windows	processing.py

Sources: 
scripts/app/utils/processing.py
115-130
 
scripts/app/utils/processing.py
173-270

Machine Learning Models

The system employs several machine learning models for predictive analytics:

XGBoost Model: Predicts lap times with MAE of 0.09s
## TCN (Temporal Convolutional Network): Models tire degradation over time

YOLOv8: Computer vision model for team identification and gap calculation
NLP Pipeline: Uses Whisper, RoBERTa, and BERT models for radio analysis

These models process telemetry data to generate predictions that feed into the expert system for strategic decision-making.

## Sources: 

README.md
31-37

Expert System

At the core of the strategy recommendation engine is a rule-based expert system built on the Experta framework. It consists of several specialized rule sets that analyze different aspects of race data:

KnowledgeEngine

F1StrategyEngine

+get_recommendations()

+record_rule_fired()

F1DegradationRules

F1LapTimeRules

F1RadioRules

F1GapRules

F1CompleteStrategyEngine

+active_systems

+init()

+get_recommendations()

+_resolve_conflicts()

«abstract»

Fact

TelemetryFact

+driver_number

+lap_time

+tire_age

+position

DegradationFact

+degradation_rate

+predicted_rates

GapFact

+gap_ahead

+gap_behind

+consistent_gap_ahead_laps

RadioFact

+sentiment

+intent

+entities

StrategyRecommendation

+action

+confidence

+explanation

+priority

The F1CompleteStrategyEngine integrates multiple rule sets and resolves conflicts to generate coherent strategy recommendations. For more details on the expert system, see Expert System.

## Sources: 

README.md
38-41

Streamlit Interface

The user interface is built with Streamlit and provides multiple specialized views:

## Strategy Recommendations View: Displays AI-powered recommendations

Gap Analysis View: Visualizes gaps between cars and identifies strategic opportunities
## Radio Analysis View: Shows insights from team radio communications

Time Predictions View: Displays lap time predictions
Tire Degradation View: Analyzes tire wear patterns and performance impacts

The UI components are organized in the components directory, with each view implemented as a separate module.

Sources: 
scripts/app/app.py
70-80
 
scripts/app/components/degradation_view.py
12-87

Data Flow

The following diagram illustrates how data flows through the system from input sources to the user interface:

Visualization

Rule Evaluation

Analysis & Prediction

Data Transformation

Input Data

FastF1 API
(Race Telemetry)

OpenF1 API
(Team Radio)

Race Video

utils/processing.py
(get_processed_race_data)

utils/processing.py
(get_processed_gap_data)

utils/processing.py
(get_processed_recommendations)

Lap Time Prediction
(XGBoost)

Tire Degradation
(TCN)

Gap Calculation
(YOLOv8)

Radio Analysis
(NLP Pipeline)

F1DegradationRules

F1GapRules

F1LapTimeRules

F1RadioRules

F1CompleteStrategyEngine

utils/visualization.py

components/recommendations_view.py

components/gap_analysis_view.py

components/degradation_view.py

components/time_predictions_view.py

components/radio_analysis_view.py

Key steps in the data flow:

## Data Acquisition: Raw data is collected from multiple sources

Processing: The processing.py module transforms raw data into standardized formats
## Analysis: Machine learning models generate predictions and insights

Rule Evaluation: The expert system applies rules to generate recommendations
Visualization: The UI components render the processed data and recommendations

Sources: 
scripts/app/utils/processing.py
401-427
 
scripts/app/utils/visualization.py
31-400

Dependencies and Requirements

The system has several key dependencies:

Python 3.10+: Base programming language
## Data Analysis: pandas, numpy, matplotlib

Machine Learning: torch, xgboost, transformers, ultralytics
## API Clients: fastf1, openf1

UI Framework: streamlit, plotly
Expert System: experta

For a complete list of dependencies, see the requirements.txt file.

Sources: 
requirements.txt
1-229
 
README.md
52-73

Getting Started

To run the F1 Strategy Manager:

## Clone the repository

Install the required dependencies
Run the Streamlit application using streamlit run scripts/app/app.py

For detailed setup instructions, see Installation and Setup.

## Sources: 

README.md
74-100

---

## F1_Strat_Manager/documents/banner/f1_strat_manager_banner.jpeg at 0638ba56ff6c91480d16cf4baa086363605f7c18 · VforVitorio/F1_Strat_Manager · GitHub

VforVitorio
/
## F1_Strat_Manager

Public
## Notifications

Fork 0
 Star 3
## Code

Issues
3
## Pull requests

Discussions
## Actions

Projects
## Wiki

Security
## Insights

Files
 0638ba5
.github
.vscode
documents
banner
f1_strat_manager_banner.jpeg
F1-Strat-Manager_presentation.pdf
F1_Strategy_Manager_AI.pdf
scripts
.gitignore
## LICENSE

README.md
requirements.txt
## Breadcrumbs

F1_Strat_Manager/documents/banner
/f1_strat_manager_banner.jpeg
## Latest commit

VforVitorio
added banner and changed documents to a document directory
fab06fd
 · 
## History

History
File metadata and controls
81.7 KB

---

## F1_Strat_Manager/documents/F1-Strat-Manager_presentation.pdf at 0638ba56ff6c91480d16cf4baa086363605f7c18 · VforVitorio/F1_Strat_Manager · GitHub

VforVitorio
/
## F1_Strat_Manager

Public
## Notifications

Fork 0
 Star 3
## Code

Issues
3
## Pull requests

Discussions
## Actions

Projects
## Wiki

Security
## Insights

Files
 0638ba5
.github
.vscode
documents
banner
F1-Strat-Manager_presentation.pdf
F1_Strategy_Manager_AI.pdf
scripts
.gitignore
## LICENSE

README.md
requirements.txt
## Breadcrumbs

F1_Strat_Manager/documents
/F1-Strat-Manager_presentation.pdf
## Latest commit

VforVitorio
added banner and changed documents to a document directory
fab06fd
 · 
## History

History
File metadata and controls
10.6 MB

---

## F1_Strat_Manager/documents/F1_Strategy_Manager_AI.pdf at 0638ba56ff6c91480d16cf4baa086363605f7c18 · VforVitorio/F1_Strat_Manager · GitHub

VforVitorio
/
## F1_Strat_Manager

Public
## Notifications

Fork 0
 Star 3
## Code

Issues
3
## Pull requests

Discussions
## Actions

Projects
## Wiki

Security
## Insights

Files
 0638ba5
.github
.vscode
documents
banner
F1-Strat-Manager_presentation.pdf
F1_Strategy_Manager_AI.pdf
scripts
.gitignore
## LICENSE

README.md
requirements.txt
## Breadcrumbs

F1_Strat_Manager/documents
/F1_Strategy_Manager_AI.pdf
## Latest commit

VforVitorio
added banner and changed documents to a document directory
fab06fd
 · 
## History

History
File metadata and controls
2.37 MB

---

## F1_Strat_Manager/README.md at 0638ba56ff6c91480d16cf4baa086363605f7c18 · VforVitorio/F1_Strat_Manager · GitHub

VforVitorio
/
## F1_Strat_Manager

Public
## Notifications

Fork 0
 Star 3
## Code

Issues
3
## Pull requests

Discussions
## Actions

Projects
## Wiki

Security
## Insights

Files
 0638ba5
.github
.vscode
documents
scripts
.gitignore
## LICENSE

README.md
requirements.txt
## Breadcrumbs

F1_Strat_Manager
/README.md
## Latest commit

VforVitorio
readded readme
623a9f6
 · 
## History

History
## File metadata and controls

Preview
## Code

Blame
122 lines (84 loc) · 3.27 KB
Raw
🏎️ F1 Strategy Manager

Revolutionizing strategic decision-making in Formula 1 through AI-powered models, computer vision, and expert systems. For a deeper insight, see the project's paper here.

🚀 Project Overview

In Formula 1, strategic decisions must be made within seconds while considering complex, dynamic variables like weather, tire wear, track position, and fuel. The F1 Strategy Manager project proposes a solution by integrating advanced predictive models and expert systems to support real-time strategy recommendations.

🧠 Main Objective

Develop an intelligent strategy recommender that, based on processed race data, can offer optimized strategic decisions to the team in real time.

🧩 Project Structure
📦 Data Extraction & Preparation
## Sources : FastF1, OpenF1, Roboflow

Data Types :
## Weather data

Track and race conditions
## Team radio communications

Video frames (used for computer vision models)
## Augmentation & Labelling :

Enhanced image dataset using flips, rotation, blur, etc.
## Manual labelling of radios (sentiment, intent, NER)

Pipeline :
## All data merged into a single structured DataFrame

Generated synthetic variables and filtered irrelevant ones
Divided data by stint and lap sequences
🎯 Machine Learning Models
XGBoost : Lap time prediction with MAE = 0.09s and RMSE = 0.15s
## TCN (Temporal Convolutional Networks) : For tire degradation modeling

YOLOv8 : Team identification from race footage with >90% mAP50
Whisper Turbo + BERT : NLP pipeline for radio communication analysis
🧠 Expert System
Developed using the Experta framework.
Integrates all processed data and model results for strategy suggestion.
📊 App Interface
Built using Streamlit .
## Allows:

Model interaction per section (Vision, NLP, ML)
## Visual exploration and graphing

Chatbot Q&A via LLM for post-race reports and image analysis using Llama3.2-vision
🖥️ Environment Setup & Usage
⚙️ Requirements
Python 3.10+
## CUDA-compatible GPU (for local training and video inference)

Pipenv or venv (recommended)
📦 Main Libraries
pip install -r requirements.txt

If requirements.txt is not available, some key dependencies are:

pandas, numpy, matplotlib, seaborn
fastf1, openf1
opencv-python, roboflow
torch, pytorch-lightning, xgboost
transformers, whisper, experta
streamlit, plotly
🧪 Running the Project
Clone the repository:
git clone https://github.com/your-org/f1-strategy-manager.git
cd f1-strategy-manager
Activate your environment:
python -m venv venv
source venv/bin/activate  # On Windows use venv\Scripts\activate
Install dependencies:
pip install -r requirements.txt
Run the app:
streamlit run app/main.py

Each major module (NLP, Vision, ML) is in its own subfolder with Jupyter notebooks and utility scripts.

---

## F1_Strat_Manager/README.md at main · VforVitorio/F1_Strat_Manager · GitHub

VforVitorio
/
## F1_Strat_Manager

Public
## Notifications

Fork 0
 Star 3
## Code

Issues
3
## Pull requests

Discussions
## Actions

Projects
## Wiki

Security
## Insights

Files
 main
.github
.vscode
documents
scripts
.gitignore
## LICENSE

README.md
requirements.txt
## Breadcrumbs

F1_Strat_Manager
/README.md
## Latest commit

VforVitorio
Update README.md
48ccb78
 · 
## History

History
## File metadata and controls

Preview
## Code

Blame
151 lines (101 loc) · 4.13 KB
Raw
🏎️ F1 Strategy Manager

Revolutionizing strategic decision-making in Formula 1 through AI-powered models, computer vision, and expert systems. For a deeper insight, see the project's paper here.

🚀 Project Overview

In Formula 1, strategic decisions must be made within seconds while considering complex, dynamic variables like weather, tire wear, track position, and fuel. The F1 Strategy Manager project proposes a solution by integrating advanced predictive models and expert systems to support real-time strategy recommendations.

📚 Docs

Warning

Documentation & Wiki

This repository has a wiki generated automatically with GitHub Actions, based on DeepWiki.

However, the documentation on the DeepWiki page is much better structured and highly recommended for obtaining clearer and more navigable information about the project.

👉 Access the full documentation here: https://deepwiki.com/VforVitorio/F1_Strat_Manager

🧠 Main Objective

Develop an intelligent strategy recommender that, based on processed race data, can offer optimized strategic decisions to the team in real time.

🧩 Project Structure
📦 Data Extraction & Preparation
## Sources : FastF1, OpenF1, Roboflow

Data Types :
## Weather data

Track and race conditions
## Team radio communications

Video frames (used for computer vision models)
## Augmentation & Labelling :

Enhanced image dataset using flips, rotation, blur, etc.
## Manual labelling of radios (sentiment, intent, NER)

Pipeline :
## All data merged into a single structured DataFrame

Generated synthetic variables and filtered irrelevant ones
Divided data by stint and lap sequences
🎯 Machine Learning Models
XGBoost : Lap time prediction with MAE = 0.09s and RMSE = 0.15s
## TCN (Temporal Convolutional Networks) : For tire degradation modeling

YOLOv8 : Team identification from race footage with >90% mAP50

⚠️ This section is no longer updated. Further development continues in an independent repository, now using YOLOv12.
See: VforVitorio/F1_AI_team_detection

Whisper Turbo + BERT : NLP pipeline for radio communication analysis
🧠 Expert System
Developed using the Experta framework.
Integrates all processed data and model results for strategy suggestion.
📊 App Interface
Built using Streamlit .
## Allows:

Model interaction per section (Vision, NLP, ML)
## Visual exploration and graphing

Chatbot Q&A via LLM for post-race reports and image analysis using Llama3.2-vision
🖥️ Environment Setup & Usage
⚙️ Requirements
Python 3.10+
## CUDA-compatible GPU (for local training and video inference)

Pipenv or venv (recommended)
📦 Main Libraries
pip install -r requirements.txt

If requirements.txt is not available, some key dependencies are:

pandas, numpy, matplotlib, seaborn
fastf1, openf1
opencv-python, roboflow
torch, pytorch-lightning, xgboost
transformers, whisper, experta
streamlit, plotly
🧪 Running the Project
Clone the repository:
git clone https://github.com/your-org/f1-strategy-manager.git
cd f1-strategy-manager
Activate your environment:
python -m venv venv
source venv/bin/activate  # On Windows use venv\Scripts\activate
Install dependencies:
pip install -r requirements.txt
Run the app:
streamlit run app/main.py

Each major module (NLP, Vision, ML) is in its own subfolder with Jupyter notebooks and utility scripts.

---

## F1 Strategy Manager - Complete Documentation

> AI-Powered Formula 1 Race Strategy Analysis and Decision Support System

## Table of Contents

- [Commits ·  · GitHub](#commits-0638ba56)
- [](#1-overview)
- [System Architecture |](#1-1-system-architecture)
- [Installation and Setup |](#1-2-installation-and-setup)
- [Documentation Workflow |](#1-3-documentation-workflow)
- [Streamlit Dashboard |](#2-streamlit-dashboard)
- [Strategy Recommendations View |](#2-1-strategy-recommendations-view)
- [Gap Analysis View |](#2-2-gap-analysis-view)
- [Radio Analysis View |](#2-3-radio-analysis-view)
- [Time Predictions View |](#2-4-time-predictions-view)
- [Strategy Chat Interface |](#2-5-strategy-chat-interface)
- [Machine Learning Models |](#3-machine-learning-models)
- [Lap Time Prediction |](#3-1-lap-time-prediction)
- [Tire Degradation Modeling |](#3-2-tire-degradation-modeling)
- [Vision-based Gap Calculation |](#3-3-vision-based-gap-calculation)
- [NLP Pipeline |](#4-nlp-pipeline)
- [Radio Transcription |](#4-1-radio-transcription)
- [Sentiment and Intent Analysis |](#4-2-sentiment-and-intent-analysis)
- [Named Entity Recognition |](#4-3-named-entity-recognition)
- [Integrated NLP Pipeline |](#4-4-integrated-nlp-pipeline)
- [Expert System |](#5-expert-system)
- [Facts and Data Transformation |](#5-1-facts-and-data-transformation)
- [Degradation Rules |](#5-2-degradation-rules)
- [Gap Analysis Rules |](#5-3-gap-analysis-rules)
- [Radio Message Rules |](#5-4-radio-message-rules)
- [Integrated Rule Engine |](#5-5-integrated-rule-engine)
- [Developer Guide |](#6-developer-guide)
- [Data Processing Utilities |](#6-1-data-processing-utilities)
- [Model Artifacts and Deployment |](#6-2-model-artifacts-and-deployment)
- [Development Environment |](#6-3-development-environment)
- [F1_Strat_Manager/README.md at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub](#blob-0638ba56-readme-md)
- [F1_Strat_Manager/documents/F1-Strat-Manager_presentation.pdf at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub](#blob-0638ba56-documents-f1-strat-manager-presentation-pdf)
- [F1_Strat_Manager/documents/F1_Strategy_Manager_AI.pdf at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub](#blob-0638ba56-documents-f1-strategy-manager-ai-pdf)
- [F1_Strat_Manager/documents/banner/f1_strat_manager_banner.jpeg at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub](#blob-0638ba56-documents-banner-f1-strat-manager-banner-jpeg)
- [F1_Strat_Manager/README.md at main ·  · GitHub](#blob-main-readme-md)

---

VforVitorio/F1_Strat_Manager

## Devin

Overview
## System Architecture

Installation and Setup
## Documentation Workflow

Streamlit Dashboard
## Strategy Recommendations View

Gap Analysis View
## Radio Analysis View

Time Predictions View
## Strategy Chat Interface

Machine Learning Models
## Lap Time Prediction

Tire Degradation Modeling
## Vision-based Gap Calculation

NLP Pipeline
## Radio Transcription

Sentiment and Intent Analysis
## Named Entity Recognition

Integrated NLP Pipeline
## Expert System

Facts and Data Transformation
## Degradation Rules

Gap Analysis Rules
## Radio Message Rules

Integrated Rule Engine
## Developer Guide

Data Processing Utilities
## Model Artifacts and Deployment

Development Environment
## Overview

The F1 Strategy Manager is an integrated AI-powered system for Formula 1 race strategy analysis and decision support. This document provides a technical overview of the system architecture, key components, and data flow, serving as the entry point to understand how the system works.

For detailed setup instructions, see Installation and Setup. For information on the Streamlit interface, see Streamlit Dashboard.

Purpose and Scope

The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:

## Analyze real-time race data from multiple sources

Predict lap times and tire degradation using machine learning models
## Interpret team radio communications

Calculate optimal race strategies based on complex variables
Provide actionable recommendations via an interactive dashboard

It targets technical race strategists who need data-driven decision support for critical race situations.

README.md
5-11
 
scripts/app/app.py
60-64

System Architecture

The F1 Strategy Manager is structured as a multi-layered system with specialized components for data acquisition, processing, analysis, and visualization:

User Interface

Expert System

Data Processing Pipeline

Data Sources

FastF1 API
(Race Telemetry)

OpenF1 API
(Team Radio)

Race Video Footage

Gap Calculation System
(YOLOv8 Vision Model)

Radio Analysis Pipeline
(Sentiment + Intent + NER)

Lap Time Prediction
(XGBoost Model)

Tire Degradation Prediction
(TCN Model)

utils/processing.py
(Data Transformation)

F1StrategyEngine
(Experta Rule System)

F1DegradationRules

F1GapRules

F1LapTimeRules

F1RadioRules

F1CompleteStrategyEngine
(Conflict Resolution)

app.py
(Streamlit Entry Point)

recommendations_view.py

time_predictions_view.py

gap_analysis_view.py

radio_analysis_view.py

degradation_view.py

strategy_chat.py
(LLM Interface)

scripts/app/app.py
8-21
 
README.md
14-42

## Key Components

Data Sources and Processing

The system ingests and processes data from three primary sources:

## Race Telemetry (FastF1): Lap times, sector data, tire information

Team Radio (OpenF1): Audio transcripts from driver-team communications
Video Footage: Raw race footage for gap calculation and position tracking

Data processing is managed through the utils/processing.py module, which contains functions for transforming raw data into analysis-ready formats:

Function	Purpose	Source File
get_processed_race_data()	Transforms race telemetry with fuel adjustments and degradation metrics	processing.py
get_processed_gap_data()	Calculates gap consistency between cars	processing.py
get_processed_recommendations()	Loads and filters strategic recommendations	processing.py
calculate_gap_consistency()	Determines consecutive laps with similar gap windows	processing.py

scripts/app/utils/processing.py
115-130
 
scripts/app/utils/processing.py
173-270

Machine Learning Models

The system employs several machine learning models for predictive analytics:

XGBoost Model: Predicts lap times with MAE of 0.09s
## TCN (Temporal Convolutional Network): Models tire degradation over time

YOLOv8: Computer vision model for team identification and gap calculation
NLP Pipeline: Uses Whisper, RoBERTa, and BERT models for radio analysis

These models process telemetry data to generate predictions that feed into the expert system for strategic decision-making.

README.md
31-37

Expert System

At the core of the strategy recommendation engine is a rule-based expert system built on the Experta framework. It consists of several specialized rule sets that analyze different aspects of race data:

KnowledgeEngine

F1StrategyEngine

+get_recommendations()

+record_rule_fired()

F1DegradationRules

F1LapTimeRules

F1RadioRules

F1GapRules

F1CompleteStrategyEngine

+active_systems

+init()

+get_recommendations()

+_resolve_conflicts()

«abstract»

Fact

TelemetryFact

+driver_number

+lap_time

+tire_age

+position

DegradationFact

+degradation_rate

+predicted_rates

GapFact

+gap_ahead

+gap_behind

+consistent_gap_ahead_laps

RadioFact

+sentiment

+intent

+entities

StrategyRecommendation

+action

+confidence

+explanation

+priority

The F1CompleteStrategyEngine integrates multiple rule sets and resolves conflicts to generate coherent strategy recommendations. For more details on the expert system, see Expert System.

README.md
38-41

Streamlit Interface

The user interface is built with Streamlit and provides multiple specialized views:

## Strategy Recommendations View: Displays AI-powered recommendations

Gap Analysis View: Visualizes gaps between cars and identifies strategic opportunities
## Radio Analysis View: Shows insights from team radio communications

Time Predictions View: Displays lap time predictions
Tire Degradation View: Analyzes tire wear patterns and performance impacts

The UI components are organized in the components directory, with each view implemented as a separate module.

scripts/app/app.py
70-80
 
scripts/app/components/degradation_view.py
12-87

Data Flow

The following diagram illustrates how data flows through the system from input sources to the user interface:

Visualization

Rule Evaluation

Analysis & Prediction

Data Transformation

Input Data

FastF1 API
(Race Telemetry)

OpenF1 API
(Team Radio)

Race Video

utils/processing.py
(get_processed_race_data)

utils/processing.py
(get_processed_gap_data)

utils/processing.py
(get_processed_recommendations)

Lap Time Prediction
(XGBoost)

Tire Degradation
(TCN)

Gap Calculation
(YOLOv8)

Radio Analysis
(NLP Pipeline)

F1DegradationRules

F1GapRules

F1LapTimeRules

F1RadioRules

F1CompleteStrategyEngine

utils/visualization.py

components/recommendations_view.py

components/gap_analysis_view.py

components/degradation_view.py

components/time_predictions_view.py

components/radio_analysis_view.py

Key steps in the data flow:

## Data Acquisition: Raw data is collected from multiple sources

Processing: The processing.py module transforms raw data into standardized formats
## Analysis: Machine learning models generate predictions and insights

Rule Evaluation: The expert system applies rules to generate recommendations
Visualization: The UI components render the processed data and recommendations

scripts/app/utils/processing.py
401-427
 
scripts/app/utils/visualization.py
31-400

Dependencies and Requirements

The system has several key dependencies:

Python 3.10+: Base programming language
## Data Analysis: pandas, numpy, matplotlib

Machine Learning: torch, xgboost, transformers, ultralytics
## API Clients: fastf1, openf1

UI Framework: streamlit, plotly
Expert System: experta

For a complete list of dependencies, see the requirements.txt file.

requirements.txt
1-229
 
README.md
52-73

Getting Started

To run the F1 Strategy Manager:

## Clone the repository

Install the required dependencies
Run the Streamlit application using streamlit run scripts/app/app.py

For detailed setup instructions, see Installation and Setup.

README.md
74-100

---

## Commits · VforVitorio/F1_Strat_Manager · GitHub

VforVitorio
/
## F1_Strat_Manager

Public
## Notifications

Fork 0
 Star 3
## Code

Issues
3
## Pull requests

Discussions
## Actions

Projects
## Wiki

Security
## Insights

Commits
Branch selector
 0638ba5
## User selector

All users
## Datepicker

All time
## Commit History

Commits on Jun 13, 2025
stable version
VforVitorio
committed
0638ba5
readding the wiki
VforVitorio
committed
·
1 / 1
a05f7ac
readding the wiki
VforVitorio
committed
·
1 / 1
911ce34
🐛 Fix Python EOF syntax error in workflow
VforVitorio
committed
a3a1da1
🔧 Fix wiki update workflow - Force complete refresh and better change detection
VforVitorio
committed
88cdf34
readding the wiki
VforVitorio
committed
·
1 / 1
9edd859
readding the wiki
VforVitorio
committed
·
1 / 1
767fb0d
readding the wiki
VforVitorio
committed
·
1 / 1
4a8a7b1
readding the wiki
VforVitorio
committed
502fb1f
readding the wiki
VforVitorio
committed
bd11b57
stable version
VforVitorio
committed
·
1 / 1
904788a
stable version
VforVitorio
committed
·
1 / 1
57b6485
stable version
VforVitorio
committed
·
1 / 1
e5babda
readded readme
VforVitorio
committed
·
1 / 1
623a9f6
## Merge branch 'test'

VforVitorio
committed
·
1 / 1
3662b51
added license
VforVitorio
committed
1e8e6b2
readded license.txt
VforVitorio
committed
·
1 / 1
91c11e3
## Merge branch 'test'

VforVitorio
committed
·
1 / 1
2ad4f94
readded license.txt
VforVitorio
committed
1f8e750
test
VforVitorio
committed
·
1 / 1
13d7833
testing where to put introduction text
VforVitorio
committed
4c4d7c7
testing where to put introduction text
VforVitorio
committed
7ac2ce0
added banner and changed documents to a document directory
VforVitorio
committed
fab06fd
Commits on Jun 4, 2025
all code translated to english
VforVitorio
committed
0734bf2
## Merge branch 'test'

VforVitorio
committed
·
1 / 1
02d5d3d
fixed bug of degradation rates not passing correctly
VforVitorio
committed
e4cce22
## Merge branch 'test'

VforVitorio
committed
·
1 / 1
048d155
fixed bug of degradation rates not passing correctly
VforVitorio
committed
01efa0e
added disclaimer for an experta package
VforVitorio
committed
0345f56
Commits on Jun 3, 2025
going back to stable version
VforVitorio
committed
·
1 / 1
160f405
going back to stable version
VforVitorio
committed
·
1 / 1
571540f
trying adding images
VforVitorio
committed
·
1 / 1
7a315eb
trying adding images
VforVitorio
committed
·
1 / 1
a2ffbe5
🔧 Fix SVG diagram extraction and integration
VforVitorio
committed
·
1 / 1
7f7879a
trying adding images
VforVitorio
committed
·
1 / 1
f99b21a
## Pagination

Previous
Next

---

## F1 Strategy Manager - Complete Documentation

> AI-Powered Formula 1 Race Strategy Analysis and Decision Support System

## Table of Contents

- [Commits ·  · GitHub](#commits-0638ba56)
- [](#1-overview)
- [System Architecture |](#1-1-system-architecture)
- [Installation and Setup |](#1-2-installation-and-setup)
- [Documentation Workflow |](#1-3-documentation-workflow)
- [Streamlit Dashboard |](#2-streamlit-dashboard)
- [Strategy Recommendations View |](#2-1-strategy-recommendations-view)
- [Gap Analysis View |](#2-2-gap-analysis-view)
- [Radio Analysis View |](#2-3-radio-analysis-view)
- [Time Predictions View |](#2-4-time-predictions-view)
- [Strategy Chat Interface |](#2-5-strategy-chat-interface)
- [Machine Learning Models |](#3-machine-learning-models)
- [Lap Time Prediction |](#3-1-lap-time-prediction)
- [Tire Degradation Modeling |](#3-2-tire-degradation-modeling)
- [Vision-based Gap Calculation |](#3-3-vision-based-gap-calculation)
- [NLP Pipeline |](#4-nlp-pipeline)
- [Radio Transcription |](#4-1-radio-transcription)
- [Sentiment and Intent Analysis |](#4-2-sentiment-and-intent-analysis)
- [Named Entity Recognition |](#4-3-named-entity-recognition)
- [Integrated NLP Pipeline |](#4-4-integrated-nlp-pipeline)
- [Expert System |](#5-expert-system)
- [Facts and Data Transformation |](#5-1-facts-and-data-transformation)
- [Degradation Rules |](#5-2-degradation-rules)
- [Gap Analysis Rules |](#5-3-gap-analysis-rules)
- [Radio Message Rules |](#5-4-radio-message-rules)
- [Integrated Rule Engine |](#5-5-integrated-rule-engine)
- [Developer Guide |](#6-developer-guide)
- [Data Processing Utilities |](#6-1-data-processing-utilities)
- [Model Artifacts and Deployment |](#6-2-model-artifacts-and-deployment)
- [Development Environment |](#6-3-development-environment)
- [F1_Strat_Manager/README.md at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub](#blob-0638ba56-readme-md)
- [F1_Strat_Manager/documents/F1-Strat-Manager_presentation.pdf at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub](#blob-0638ba56-documents-f1-strat-manager-presentation-pdf)
- [F1_Strat_Manager/documents/F1_Strategy_Manager_AI.pdf at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub](#blob-0638ba56-documents-f1-strategy-manager-ai-pdf)
- [F1_Strat_Manager/documents/banner/f1_strat_manager_banner.jpeg at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub](#blob-0638ba56-documents-banner-f1-strat-manager-banner-jpeg)
- [F1_Strat_Manager/README.md at main ·  · GitHub](#blob-main-readme-md)

---

DeepWiki

VforVitorio/F1_Strat_Manager

## Get free private DeepWikis with

Devin
## Share

Last indexed: 13 June 2025 (0638ba)
## Overview

System Architecture
## Installation and Setup

Documentation Workflow
## Streamlit Dashboard

Strategy Recommendations View
## Gap Analysis View

Radio Analysis View
## Time Predictions View

Strategy Chat Interface
## Machine Learning Models

Lap Time Prediction
## Tire Degradation Modeling

Vision-based Gap Calculation
## NLP Pipeline

Radio Transcription
## Sentiment and Intent Analysis

Named Entity Recognition
## Integrated NLP Pipeline

Expert System
## Facts and Data Transformation

Degradation Rules
## Gap Analysis Rules

Radio Message Rules
## Integrated Rule Engine

Developer Guide
## Data Processing Utilities

Model Artifacts and Deployment
## Development Environment

Overview
Relevant source files

The F1 Strategy Manager is an integrated AI-powered system for Formula 1 race strategy analysis and decision support. This document provides a technical overview of the system architecture, key components, and data flow, serving as the entry point to understand how the system works.

For detailed setup instructions, see Installation and Setup. For information on the Streamlit interface, see Streamlit Dashboard.

Purpose and Scope

The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:

## Analyze real-time race data from multiple sources

Predict lap times and tire degradation using machine learning models
## Interpret team radio communications

Calculate optimal race strategies based on complex variables
Provide actionable recommendations via an interactive dashboard

It targets technical race strategists who need data-driven decision support for critical race situations.

## Sources: 

README.md
5-11
 
scripts/app/app.py
60-64

System Architecture

The F1 Strategy Manager is structured as a multi-layered system with specialized components for data acquisition, processing, analysis, and visualization:

User Interface

Expert System

Data Processing Pipeline

Data Sources

FastF1 API
(Race Telemetry)

OpenF1 API
(Team Radio)

Race Video Footage

Gap Calculation System
(YOLOv8 Vision Model)

Radio Analysis Pipeline
(Sentiment + Intent + NER)

Lap Time Prediction
(XGBoost Model)

Tire Degradation Prediction
(TCN Model)

utils/processing.py
(Data Transformation)

F1StrategyEngine
(Experta Rule System)

F1DegradationRules

F1GapRules

F1LapTimeRules

F1RadioRules

F1CompleteStrategyEngine
(Conflict Resolution)

app.py
(Streamlit Entry Point)

recommendations_view.py

time_predictions_view.py

gap_analysis_view.py

radio_analysis_view.py

degradation_view.py

strategy_chat.py
(LLM Interface)

Sources: 
scripts/app/app.py
8-21
 
README.md
14-42

## Key Components

Data Sources and Processing

The system ingests and processes data from three primary sources:

## Race Telemetry (FastF1): Lap times, sector data, tire information

Team Radio (OpenF1): Audio transcripts from driver-team communications
Video Footage: Raw race footage for gap calculation and position tracking

Data processing is managed through the utils/processing.py module, which contains functions for transforming raw data into analysis-ready formats:

Function	Purpose	Source File
get_processed_race_data()	Transforms race telemetry with fuel adjustments and degradation metrics	processing.py
get_processed_gap_data()	Calculates gap consistency between cars	processing.py
get_processed_recommendations()	Loads and filters strategic recommendations	processing.py
calculate_gap_consistency()	Determines consecutive laps with similar gap windows	processing.py

Sources: 
scripts/app/utils/processing.py
115-130
 
scripts/app/utils/processing.py
173-270

Machine Learning Models

The system employs several machine learning models for predictive analytics:

XGBoost Model: Predicts lap times with MAE of 0.09s
## TCN (Temporal Convolutional Network): Models tire degradation over time

YOLOv8: Computer vision model for team identification and gap calculation
NLP Pipeline: Uses Whisper, RoBERTa, and BERT models for radio analysis

These models process telemetry data to generate predictions that feed into the expert system for strategic decision-making.

## Sources: 

README.md
31-37

Expert System

At the core of the strategy recommendation engine is a rule-based expert system built on the Experta framework. It consists of several specialized rule sets that analyze different aspects of race data:

KnowledgeEngine

F1StrategyEngine

+get_recommendations()

+record_rule_fired()

F1DegradationRules

F1LapTimeRules

F1RadioRules

F1GapRules

F1CompleteStrategyEngine

+active_systems

+init()

+get_recommendations()

+_resolve_conflicts()

«abstract»

Fact

TelemetryFact

+driver_number

+lap_time

+tire_age

+position

DegradationFact

+degradation_rate

+predicted_rates

GapFact

+gap_ahead

+gap_behind

+consistent_gap_ahead_laps

RadioFact

+sentiment

+intent

+entities

StrategyRecommendation

+action

+confidence

+explanation

+priority

The F1CompleteStrategyEngine integrates multiple rule sets and resolves conflicts to generate coherent strategy recommendations. For more details on the expert system, see Expert System.

## Sources: 

README.md
38-41

Streamlit Interface

The user interface is built with Streamlit and provides multiple specialized views:

## Strategy Recommendations View: Displays AI-powered recommendations

Gap Analysis View: Visualizes gaps between cars and identifies strategic opportunities
## Radio Analysis View: Shows insights from team radio communications

Time Predictions View: Displays lap time predictions
Tire Degradation View: Analyzes tire wear patterns and performance impacts

The UI components are organized in the components directory, with each view implemented as a separate module.

Sources: 
scripts/app/app.py
70-80
 
scripts/app/components/degradation_view.py
12-87

Data Flow

The following diagram illustrates how data flows through the system from input sources to the user interface:

Visualization

Rule Evaluation

Analysis & Prediction

Data Transformation

Input Data

FastF1 API
(Race Telemetry)

OpenF1 API
(Team Radio)

Race Video

utils/processing.py
(get_processed_race_data)

utils/processing.py
(get_processed_gap_data)

utils/processing.py
(get_processed_recommendations)

Lap Time Prediction
(XGBoost)

Tire Degradation
(TCN)

Gap Calculation
(YOLOv8)

Radio Analysis
(NLP Pipeline)

F1DegradationRules

F1GapRules

F1LapTimeRules

F1RadioRules

F1CompleteStrategyEngine

utils/visualization.py

components/recommendations_view.py

components/gap_analysis_view.py

components/degradation_view.py

components/time_predictions_view.py

components/radio_analysis_view.py

Key steps in the data flow:

## Data Acquisition: Raw data is collected from multiple sources

Processing: The processing.py module transforms raw data into standardized formats
## Analysis: Machine learning models generate predictions and insights

Rule Evaluation: The expert system applies rules to generate recommendations
Visualization: The UI components render the processed data and recommendations

Sources: 
scripts/app/utils/processing.py
401-427
 
scripts/app/utils/visualization.py
31-400

Dependencies and Requirements

The system has several key dependencies:

Python 3.10+: Base programming language
## Data Analysis: pandas, numpy, matplotlib

Machine Learning: torch, xgboost, transformers, ultralytics
## API Clients: fastf1, openf1

UI Framework: streamlit, plotly
Expert System: experta

For a complete list of dependencies, see the requirements.txt file.

Sources: 
requirements.txt
1-229
 
README.md
52-73

Getting Started

To run the F1 Strategy Manager:

## Clone the repository

Install the required dependencies
Run the Streamlit application using streamlit run scripts/app/app.py

For detailed setup instructions, see Installation and Setup.

## Sources: 

README.md
74-100

---


*📝 This documentation is automatically generated using browser automation.*  
*🕒 Last updated: $(date '+%Y-%m-%d %H:%M:%S UTC')*
*📊 Auto-organized from 12 content files*
