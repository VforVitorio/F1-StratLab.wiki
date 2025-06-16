# F1 Strategy Manager - Complete Documentation

AI-Powered Formula 1 Race Strategy Analysis and Decision Support System

## Documentation Overview

This documentation is automatically generated from the project's DeepWiki repository analysis using browser automation to extract real content.

### Quick Navigation
- Project Overview
- System Architecture
- Core Components
- Getting Started
- API Reference
- Developer Guide

## 📖 Complete Documentation

# F1 Strategy Manager - Complete Documentation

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

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Overview
The F1 Strategy Manager is an integrated AI-powered system for Formula 1 race strategy analysis and decision support. This document provides a technical overview of the system architecture, key components, and data flow, serving as the entry point to understand how the system works.

For detailed setup instructions, see Installation and Setup. For information on the Streamlit interface, see Streamlit Dashboard.

Purpose and Scope

The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:

Analyze real-time race data from multiple sources
Predict lap times and tire degradation using machine learning models
Interpret team radio communications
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

Key Components
Data Sources and Processing

The system ingests and processes data from three primary sources:

Race Telemetry (FastF1): Lap times, sector data, tire information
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
TCN (Temporal Convolutional Network): Models tire degradation over time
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

Strategy Recommendations View: Displays AI-powered recommendations
Gap Analysis View: Visualizes gaps between cars and identifies strategic opportunities
Radio Analysis View: Shows insights from team radio communications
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

Data Acquisition: Raw data is collected from multiple sources
Processing: The processing.py module transforms raw data into standardized formats
Analysis: Machine learning models generate predictions and insights
Rule Evaluation: The expert system applies rules to generate recommendations
Visualization: The UI components render the processed data and recommendations

scripts/app/utils/processing.py
401-427
 
scripts/app/utils/visualization.py
31-400

Dependencies and Requirements

The system has several key dependencies:

Python 3.10+: Base programming language
Data Analysis: pandas, numpy, matplotlib
Machine Learning: torch, xgboost, transformers, ultralytics
API Clients: fastf1, openf1
UI Framework: streamlit, plotly
Expert System: experta

For a complete list of dependencies, see the requirements.txt file.

requirements.txt
1-229
 
README.md
52-73

Getting Started

To run the F1 Strategy Manager:

Clone the repository
Install the required dependencies
Run the Streamlit application using streamlit run scripts/app/app.py

For detailed setup instructions, see Installation and Setup.

README.md
74-100

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Overview
Purpose and Scope
System Architecture
Key Components
Data Sources and Processing
Machine Learning Models
Expert System
Streamlit Interface
Data Flow
Dependencies and Requirements
Getting Started
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Commits ·  · GitHub {#commits-0638ba56}

VforVitorio
/
F1_Strat_Manager
Public
Notifications
Fork 0
 Star 3
Code
Issues
4
Pull requests
Discussions
Actions
Projects
Wiki
Security
Insights
Commits
Branch selector
 0638ba5
User selector
All users
Datepicker
All time
Commit History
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
·
0 / 1
a3a1da1
🔧 Fix wiki update workflow - Force complete refresh and better change detection
VforVitorio
committed
·
0 / 1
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
·
0 / 1
502fb1f
readding the wiki
VforVitorio
committed
·
0 / 1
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
Merge branch 'test'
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
Merge branch 'test'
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
Merge branch 'test'
VforVitorio
committed
·
1 / 1
02d5d3d
fixed bug of degradation rates not passing correctly
VforVitorio
committed
e4cce22
Merge branch 'test'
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
Pagination
Previous
Next

---

##  {#1-overview}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Overview
The F1 Strategy Manager is an integrated AI-powered system for Formula 1 race strategy analysis and decision support. This document provides a technical overview of the system architecture, key components, and data flow, serving as the entry point to understand how the system works.

For detailed setup instructions, see Installation and Setup. For information on the Streamlit interface, see Streamlit Dashboard.

Purpose and Scope

The F1 Strategy Manager combines telemetry data analysis, computer vision, natural language processing, and rule-based expert systems to:

Analyze real-time race data from multiple sources
Predict lap times and tire degradation using machine learning models
Interpret team radio communications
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

Key Components
Data Sources and Processing

The system ingests and processes data from three primary sources:

Race Telemetry (FastF1): Lap times, sector data, tire information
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
TCN (Temporal Convolutional Network): Models tire degradation over time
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

Strategy Recommendations View: Displays AI-powered recommendations
Gap Analysis View: Visualizes gaps between cars and identifies strategic opportunities
Radio Analysis View: Shows insights from team radio communications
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

Data Acquisition: Raw data is collected from multiple sources
Processing: The processing.py module transforms raw data into standardized formats
Analysis: Machine learning models generate predictions and insights
Rule Evaluation: The expert system applies rules to generate recommendations
Visualization: The UI components render the processed data and recommendations

scripts/app/utils/processing.py
401-427
 
scripts/app/utils/visualization.py
31-400

Dependencies and Requirements

The system has several key dependencies:

Python 3.10+: Base programming language
Data Analysis: pandas, numpy, matplotlib
Machine Learning: torch, xgboost, transformers, ultralytics
API Clients: fastf1, openf1
UI Framework: streamlit, plotly
Expert System: experta

For a complete list of dependencies, see the requirements.txt file.

requirements.txt
1-229
 
README.md
52-73

Getting Started

To run the F1 Strategy Manager:

Clone the repository
Install the required dependencies
Run the Streamlit application using streamlit run scripts/app/app.py

For detailed setup instructions, see Installation and Setup.

README.md
74-100

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Overview
Purpose and Scope
System Architecture
Key Components
Data Sources and Processing
Machine Learning Models
Expert System
Streamlit Interface
Data Flow
Dependencies and Requirements
Getting Started
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## System Architecture | {#1-1-system-architecture}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
System Architecture
This document provides a detailed technical overview of the F1 Strategy Manager's modular architecture, covering the integration of data pipelines, machine learning models, expert systems, and application interfaces. The architecture supports real-time F1 race strategy analysis through AI-powered decision making.

For specific implementation details of individual components, see Machine Learning Models, Expert System, and Streamlit Dashboard. For deployment and development setup, see Installation and Setup.

Overall System Architecture

The F1 Strategy Manager follows a layered, modular architecture that processes multiple data sources through machine learning pipelines and expert systems to generate strategic recommendations.

High-Level System Overview

Application Layer

Expert System Core

Data Processing Layer

External Data Sources

FastF1 API
Race Telemetry

OpenF1 API
Team Radios

Roboflow
Annotated Videos

YouTube
Race Footage

extract_radios.ipynb
gap_calculation.ipynb
N01_radio_transcription.ipynb

XGBoost Models
TCN/LSTM Models
YOLO Models
NLP Pipeline

TelemetryFact
DegradationFact
GapFact
RadioFact
RaceStatusFact

F1CompleteStrategyEngine
Multiple Rule Systems

Conflict Resolution
Recommendation Ranking

main.py
Streamlit Dashboard

Strategy Chat
LLM Integration

README.md
19-68
 
scripts/IS_agent/N06_rule_merging.ipynb
115-137

Core Component Architecture

Data Transformation

Fact Definitions

Expert System Framework

F1CompleteStrategyEngine
Multiple Inheritance

F1DegradationRules
Tire Strategy

F1LapTimeRules
Performance Analysis

F1RadioRules
Communication Analysis

F1GapRules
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

Race CSV
Telemetry Data

MP3 Files
Team Radio

MP4 Files
Race Footage

Gap CSV
Position Data

load_tire_predictions()
N02_model_tire_predictions

predict_lap_times()
N00_model_lap_prediction

YOLO Inference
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

scripts/app/app_modules/agent/N06_rule_merging.py
238-431
 
scripts/app/app_modules/agent/N06_rule_merging.py
522-639

Rule Engine Integration Architecture

Recommendation Output

Conflict Resolution

Rule System Inheritance

F1StrategyEngine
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

F1CompleteStrategyEngine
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

Sorted by Priority
Conflict-Free Results

scripts/app/app_modules/agent/N06_rule_merging.py
143-215
 
scripts/IS_agent/N06_rule_merging.ipynb
127-282

Code Organization and Module Structure

The codebase follows a hierarchical organization with clear separation of concerns across different functional domains.

Module Hierarchy
Module Path	Primary Classes/Functions	Responsibility
scripts/app/app_modules/agent/	F1CompleteStrategyEngine, transform_all_facts	Expert system integration
scripts/app/app_modules/agent/N01_agent_setup.py	TelemetryFact, DegradationFact, GapFact	Core fact definitions
scripts/app/app_modules/agent/N02_degradation_time_rules.py	F1DegradationRules	Tire degradation rules
scripts/app/app_modules/agent/N03_lap_time_rules.py	F1LapTimeRules	Performance analysis rules
scripts/app/app_modules/agent/N04_nlp_rules.py	F1RadioRules	Radio communication rules
scripts/app/app_modules/agent/N05_gap_rules.py	F1GapRules	Position strategy rules
scripts/app/main.py	Streamlit application	Web interface

scripts/app/app_modules/agent/N06_rule_merging.py
14-48
 
scripts/app/app_modules/agent/N01_agent_setup.py
1-12

Key Integration Points

Application Layer

Engine Layer

Processing Layer

Data Layer

CSV Files
Race Data

JSON Files
Radio Analysis

PKL/PT Files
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

StrategyRecommendation
Facts Generation

st.sidebar, st.columns
User Interface

Strategy displays
Visualization

scripts/app/app_modules/agent/N06_rule_merging.py
434-519
 
scripts/app/app_modules/agent/N01_agent_setup.py
156-498

The architecture ensures modularity through clear interfaces between components, enabling independent development and testing of machine learning models, rule systems, and user interfaces while maintaining a cohesive strategic analysis capability.

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
System Architecture
Purpose and Scope
Overall System Architecture
High-Level System Overview
Core Component Architecture
Data Flow Architecture
Data Processing Pipeline
Rule Engine Integration Architecture
Code Organization and Module Structure
Module Hierarchy
Key Integration Points
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Installation and Setup | {#1-2-installation-and-setup}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Installation and Setup
This page provides comprehensive instructions for installing the F1 Strategy Manager system, setting up the required environment, and running the application. For information about the overall system architecture, see System Architecture.

System Requirements

Before installing the F1 Strategy Manager, ensure your system meets the following requirements:

Component	Requirement
Python	3.10 or higher
GPU	CUDA-compatible (for local training and video inference)
Storage	At least 5GB of free space for code, dependencies, and models
Memory	Minimum 8GB RAM (16GB recommended)
OS	Windows, Linux, or macOS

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

Creating a Virtual Environment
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

README.md
30-42

Running the Application

After installation, you can run the F1 Strategy Manager using Streamlit:

streamlit run app/main.py

The application will start and open in your default web browser. If it doesn't open automatically, access it at http://localhost:8501.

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

.gitignore
3-10

Configuration (Optional)

The system doesn't require explicit configuration after installation, but you may want to customize certain aspects:

FastF1 cache location: The system uses FastF1's built-in caching, which defaults to a directory in the project. You can customize this by setting the appropriate environment variables.

GPU settings: If you have multiple GPUs, you might want to specify which one to use by setting the CUDA_VISIBLE_DEVICES environment variable.

Troubleshooting
Common Issues
Issue	Solution
Missing dependencies	Run pip install -r requirements.txt again
CUDA/GPU errors	Ensure you have compatible NVIDIA drivers installed
Model file missing	Download required model files or check paths
Memory errors	Reduce batch sizes or use a machine with more RAM
Checking Installation

To verify that all components are correctly installed, run:

python -c "import fastf1; import torch; import streamlit; import experta; print('All dependencies successfully imported')"

If this command executes without errors, the core dependencies are correctly installed.

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Installation and Setup
System Requirements
Environment Setup
Creating a Virtual Environment
Installing Dependencies
Core Dependencies
Critical Dependencies
Running the Application
Application Structure
Data and Model Management
Configuration (Optional)
Troubleshooting
Common Issues
Checking Installation
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Documentation Workflow | {#1-3-documentation-workflow}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Documentation Workflow

For information about the overall system architecture, see System Architecture. For details about setting up the development environment, see Installation and Setup.

Workflow Overview

Wiki Publishing

Content Processing

Trigger

push to main branch

Start HTTP Service on port 3000

Process and Split Pages

categorize_section()

Organize by hierarchy

Checkout .wiki repository

Copy markdown files

Generate Home.md

Commit and push changes

.github/workflows/update-wiki.yml
1-616

Component Architecture

The documentation workflow consists of several distinct components that handle different aspects of the synchronization process:

File Organization

Content Processing Pipeline

External Services

GitHub Actions Workflow

update-wiki job

ubuntu-latest runner

Unsupported markdown: link

github.repository.wiki

HTTP service on localhost:3000

/mcp endpoint

Python processing script

get_page_title_from_content()

categorize_section()

safe_filename()

docs-md/ directory

Individual .md files

f1-strat-manager-complete.md

Home.md

DeepWikeFetch

.github/workflows/update-wiki.yml
18-65
 
.github/workflows/update-wiki.yml
170-521
 
.github/workflows/update-wiki.yml
533-600

Data Processing Pipeline

Content Transformation Functions

The system implements several Python functions embedded in the GitHub Actions workflow to process content:

Function	Purpose	Lines
get_page_title_from_content()	Extracts clean titles from content	224-234
safe_filename()	Generates safe filenames from titles	235-251
categorize_section()	Organizes content by hierarchical structure	252-317

.github/workflows/update-wiki.yml
175-317

Content Categorization System

The workflow implements a sophisticated categorization system that maps content to the project's hierarchical structure:

Subsection Examples

Main Section Types

Hierarchical Categories

Content Classification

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

.github/workflows/update-wiki.yml
252-317
 
.github/workflows/update-wiki.yml
354-418

Service Configuration

Content Fetching

Service Verification

MCP Service Setup

npm install

Build verification

node ./bin/cli.mjs --http --port 3000

curl localhost:3000/mcp

ps aux | grep node

JSON-RPC 2.0 request

Unsupported markdown: link

maxDepth: 1, mode: pages

Process JSON response

.github/workflows/update-wiki.yml
18-86
 
.github/workflows/update-wiki.yml
87-169

API Communication

{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "arguments": {
      "maxDepth": 1,
      "mode": "pages"
    }
  },
  "id": 1
}

.github/workflows/update-wiki.yml
109-120

Wiki Organization

The processed content is organized into a hierarchical wiki structure with consistent naming conventions and cross-references:

File Naming Convention
Pattern	Purpose	Example
01-*.md	Overview section	01-overview.md
02-*.md	Streamlit Dashboard	02-streamlit-dashboard.md
02-01-*.md	Dashboard subsections	02-01-strategy-recommendations-view.md
99-*.md	Miscellaneous content	99-section-1.md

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

Unsupported markdown: list
Unsupported markdown: list
Unsupported markdown: list
Unsupported markdown: list
Unsupported markdown: list
Unsupported markdown: list

Internal Wiki Links

Subsection Links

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

.github/workflows/update-wiki.yml
3-6

Authentication and Permissions

The workflow uses a Personal Access Token (WIKI_PAT) to access the wiki repository:

with:
  repository: ${{ github.repository }}.wiki
  token: ${{ secrets.WIKI_PAT }}
  path: wiki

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

.github/workflows/update-wiki.yml
602-615

The automated commit message includes a timestamp for tracking updates:

.github/workflows/update-wiki.yml
612

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Documentation Workflow
Purpose and Scope
Workflow Overview
Component Architecture
Data Processing Pipeline
Content Transformation Functions
Content Categorization System
Service Configuration
API Communication
Wiki Organization
File Naming Convention
Home Page Generation
Automation and Deployment
Trigger Configuration
Authentication and Permissions
Change Detection and Commit Process
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Streamlit Dashboard | {#2-streamlit-dashboard}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Streamlit Dashboard
The Streamlit Dashboard serves as the primary user interface for the F1 Strategy Manager system. It provides an interactive environment where race engineers can analyze data, visualize insights, and receive strategic recommendations. This central hub integrates output from various subsystems including tire degradation models, gap analysis, lap time predictions, and team radio analysis.

For information about the expert system generating recommendations, see Expert System, and for details on the machine learning models powering the predictions, see Machine Learning Models.

Dashboard Architecture

The dashboard is built with Streamlit, a Python framework for creating data applications. It follows a modular design with separate components for each analysis view, connected through a central navigation system.

Data Processing Layer

Core Views

Main Application

app.py
Main Dashboard Entry Point

Session State
Data Caching

Navigation Sidebar

Data Selection
- Driver
- Race

render_overview()
Race Performance Summary

render_degradation_view()
Tire Performance Analysis

render_gap_analysis()
Position Gap Tracking

render_time_predictions_view()
Lap Time Forecast

render_radio_analysis()
Team Communication Analysis

render_recommendations_view()
AI Strategy Suggestions

render_strategy_chat()
LLM-based Interactive Chat

Data Loading Functions
load_race_data()
load_recommendation_data()

Data Processing Functions
get_processed_race_data()
get_processed_gap_data()

Visualization Functions
st_plot_degradation_rate()
st_plot_gap_evolution()

scripts/app/app.py
46-92
 
scripts/app/app.py
126-156

Navigation and User Interface

The dashboard provides a consistent navigation structure through a sidebar that allows users to switch between different analysis views. The main application file handles the routing logic and maintains the application state.

Main Navigation Structure

The navigation is implemented as a sidebar with radio buttons for different views:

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

scripts/app/app.py
67-87

Data Selection

The sidebar also contains controls for data selection, allowing users to:

View race information (currently fixed to "Spain 2023")
Select a driver to analyze (from available drivers in the dataset)

When a new driver is selected, the relevant data is reloaded and processed for the selected driver.

scripts/app/app.py
94-124

Data Flow

The dashboard implements a data flow pattern that loads, processes, and visualizes race data and strategic recommendations. Data is cached in the Streamlit session state to improve performance when navigating between views.

Visualization Layer

View Controllers

Processing Pipeline

Data Sources

Race Telemetry Data
(CSV Files)

Strategy Recommendations
(Generated by Expert System)

Gap Analysis Data
(Generated by Vision System)

data_loader.py
Data Loading Functions

processing.py
Data Processing Functions

Session State
Data Caching

degradation_view.py
Tire Analysis

gap_analysis_view.py
Gap Analysis

time_predictions_view.py
Lap Predictions

radio_analysis_view.py
Team Radio

recommendations_view.py
Strategy Recommendations

st_plot_degradation_rate()
st_plot_regular_vs_adjusted_degradation()

st_plot_gap_evolution()
st_plot_undercut_opportunities()

st_plot_fuel_adjusted_degradation()

scripts/app/app.py
126-156
 
scripts/app/utils/processing.py
114-156

Main View Components

The dashboard consists of several key view components, each focusing on a specific aspect of race strategy analysis.

Overview View

The Overview view provides a high-level summary of the race performance for the selected driver. It includes:

Key metrics (average degradation, pit stops, final position)
Lap time evolution chart with tire compound visualization
Multi-driver lap time comparison

scripts/app/components/overview_view.py
9-253

Tire Analysis View

The Tire Analysis view focuses on tire performance and degradation throughout the race. It uses a tabbed interface to organize different analyses:

Degradation Rate Analysis: Shows how quickly tire performance degrades over time
Fuel-Adjusted Analysis: Compares raw vs. fuel-adjusted tire degradation
Speed Comparison: Analyzes how sector speeds evolve as tires age

The view uses specialized visualization functions such as st_plot_degradation_rate(), st_plot_regular_vs_adjusted_degradation(), and st_plot_speed_vs_tire_age().

scripts/app/components/degradation_view.py
12-87
 
scripts/app/utils/visualization.py
31-158

Gap Analysis View

The Gap Analysis view examines the gaps between cars throughout the race. It includes:

Gap Evolution: Shows how gaps to cars ahead and behind evolved during the race
Undercut Opportunities: Visualizes windows where undercut or overcut strategies were possible
Gap Consistency: Displays how consistently gaps were maintained over multiple laps
Strategic Insights: Summarizes strategic opportunities identified from gap analysis

This view helps race engineers identify strategic opportunities based on car position.

scripts/app/components/gap_analysis_view.py
15-139
 
scripts/app/utils/visualization.py
260-399

Lap Time Predictions View

This view displays predictions for future lap times based on machine learning models, helping teams anticipate performance changes. It provides:

Visualization of predicted lap times
Comparison between actual and predicted performance
Fuel-adjusted lap time analysis

The predictions are generated using XGBoost models trained on historical race data.

scripts/app/app.py
192-201
 
scripts/app/utils/processing.py
152-159

Team Radio Analysis View

This view analyzes team radio communications for strategic insights, including:

Radio-based strategic recommendations
Radio message sentiment analysis
Key communications that might impact race strategy

The system identifies radio messages that could indicate important events (weather changes, strategic decisions by competitors, etc.).

scripts/app/components/team_radio_view.py
7-42

Strategy Recommendations View

This central view displays AI-generated strategy recommendations from the expert system. Engineers can review and filter recommendations based on:

Confidence levels
Action types
Strategic urgency

scripts/app/app.py
211-216

Strategy Chat Interface

A unique feature allowing engineers to ask natural language questions about race strategy. This LLM-powered interface:

Provides conversational access to strategy insights
Explains reasoning behind recommendations
Allows exploration of alternative strategies

scripts/app/app.py
228-229

Data Visualization

The dashboard heavily uses interactive visualizations to present complex race data in an intuitive format. These visualizations are implemented using Plotly and are rendered through specialized functions in the visualization.py file.

Key Visualization Functions
Function	Purpose	Source
st_plot_degradation_rate()	Visualizes tire degradation rates	
visualization.py
227-257

st_plot_regular_vs_adjusted_degradation()	Compares raw vs. fuel-adjusted degradation	
visualization.py
76-158

st_plot_gap_evolution()	Shows gap evolution over time	
visualization.py
260-310

st_plot_undercut_opportunities()	Highlights strategic windows	
visualization.py
313-362

st_plot_gap_consistency()	Visualizes gap consistency metrics	
visualization.py
365-399

st_plot_fuel_adjusted_degradation()	Shows fuel-adjusted degradation data	
visualization.py
161-191

Each visualization function takes processed data and creates interactive Plotly charts that engineers can explore within the dashboard.

Integration with Other Subsystems

The dashboard integrates with multiple subsystems to provide a comprehensive strategy management platform:

Expert System

Prediction Systems

Data Processing Layer

User Interface Layer

Streamlit Dashboard
app.py

Processing Utilities
processing.py

Visualization Functions
visualization.py

Data Loading Functions
data_loader.py

XGBoost Lap Time Prediction
get_lap_time_predictions()

TCN Tire Degradation Model
predict_tire_degradation()

YOLOv8 Gap Calculation
Vision-based Gap Detection

F1StrategyEngine
Rule-based Expert System

Strategy Recommendations
recommendations.csv

scripts/app/utils/processing.py
30-64
 
scripts/app/app.py
8-21

Performance Considerations

The dashboard implements several performance optimizations:

Session State Caching: Data is loaded once and cached in session state to avoid redundant processing
Selective Data Loading: Only data for the selected driver is processed when possible
Error Handling: Robust error handling prevents dashboard crashes when data is missing or models fail

scripts/app/app.py
34-46
 
scripts/app/app.py
126-156

Key Files and Functions

The dashboard is implemented across several key files:

File	Purpose
app.py	Main application entry point and routing logic
utils/processing.py	Data processing functions
utils/visualization.py	Visualization functions
utils/data_loader.py	Data loading functions
components/*.py	Individual view components

The modular structure allows for easy maintenance and extension of dashboard functionality.

Conclusion

The Streamlit Dashboard provides a comprehensive interface for the F1 Strategy Manager system, integrating data from various sources and presenting it through intuitive visualizations. The dashboard connects ML models, the expert system, and raw data to deliver actionable insights for race engineers.

Future enhancements may include additional views, more advanced visualizations, and deeper integration with live data sources during races.

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Streamlit Dashboard
Dashboard Architecture
Navigation and User Interface
Main Navigation Structure
Data Selection
Data Flow
Main View Components
Overview View
Tire Analysis View
Gap Analysis View
Lap Time Predictions View
Team Radio Analysis View
Strategy Recommendations View
Strategy Chat Interface
Data Visualization
Key Visualization Functions
Integration with Other Subsystems
Performance Considerations
Key Files and Functions
Conclusion
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Strategy Recommendations View | {#2-1-strategy-recommendations-view}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Strategy Recommendations View
The Strategy Recommendations View is the primary interface component within the Streamlit Dashboard for displaying and analyzing AI-generated F1 strategic recommendations. This component transforms raw recommendation data from the Expert System into an interactive visualization and analysis environment that enables race strategists to evaluate, compare, and understand optimal race strategies.

This document covers the visual interface and recommendation processing capabilities. For information about the underlying recommendation generation logic, see Expert System. For details about the broader dashboard architecture, see Streamlit Dashboard.

System Overview

The Strategy Recommendations View operates as a multi-layered system that processes recommendation data through filtering, visualization, and comparative analysis stages. The component integrates several specialized modules to provide comprehensive strategy analysis capabilities.

Component Architecture

Strategy Comparison

Strategy Generation

Core Functions

Helper Modules

Main Entry Point

render_recommendations_view()

recommendations_helpers.py

optimal_strategy_generator.py

strategy_comparator.py

render_stat_card()

filter_and_sort_recommendations()

plot_recommendation_timeline()

plot_priority_distribution()

plot_confidence_distribution()

render_recommendation_card()

generate_optimal_strategy()

plot_optimal_strategy_step_chart()

plot_optimal_strategy_swimlane()

render_optimal_strategy_summary_table()

render_strategy_comparison()

generate_aggressive_strategy()

generate_conservative_strategy()

extract_strategy_features()

render_comparison_table()

scripts/app/components/recommendations_view.py
1-190
 
scripts/app/components/recommendations_module/recommendations_helpers.py
1-184
 
scripts/app/components/recommendations_module/optimal_strategy_generator.py
1-198
 
scripts/app/components/recommendations_module/strategy_comparator.py
1-347

Data Processing Pipeline

Output Interface

Visualization Layer

Processing Layer

Input Data

recommendations DataFrame

selected_driver

get_processed_race_data()

filter_and_sort_recommendations()

generate_optimal_strategy()

generate_aggressive_strategy()

generate_conservative_strategy()

Stat Cards

Timeline Plots

Distribution Charts

Recommendation Cards

Strategy Charts

Comparison Tables

Streamlit UI Components

scripts/app/components/recommendations_view.py
27-41
 
scripts/app/components/recommendations_view.py
104-111
 
scripts/app/components/recommendations_view.py
157-169

Core Interface Components
Statistical Overview Cards

The interface begins with four statistical overview cards that provide immediate insight into the recommendation dataset. These cards are rendered using the render_stat_card() function and display:

Metric	Description	Source Column
Total Recommendations	Count of all recommendations	len(recommendations)
Types of Actions	Unique action types	recommendations['action'].nunique()
Average Confidence	Mean confidence score	recommendations['confidence'].mean()
Maximum Priority	Highest priority value	recommendations['priority'].max()

scripts/app/components/recommendations_view.py
42-57
 
scripts/app/components/recommendations_module/recommendations_helpers.py
34-43

Interactive Filtering System

The filtering system provides granular control over recommendation display through multiple filter dimensions:

Confidence Threshold Filtering: Users can set a minimum confidence level using a slider that adapts to the data range 
scripts/app/components/recommendations_view.py
63-75

Priority Level Selection: Multi-select dropdown for filtering by priority levels, with dynamic population based on available data 
scripts/app/components/recommendations_view.py
77-86

Race Phase Filtering: Optional filtering by race phases when 'RacePhase' column is present in the data 
scripts/app/components/recommendations_view.py
93-101

Sorting Options: Four sorting modes implemented in filter_and_sort_recommendations():

Lap (Ascending/Descending)
Confidence (High to Low)
Priority (High to Low)

scripts/app/components/recommendations_view.py
59-111
 
scripts/app/components/recommendations_module/recommendations_helpers.py
46-64

Visualization Capabilities

The component provides multiple visualization modes for analyzing recommendation patterns and distributions.

Timeline Visualization

The plot_recommendation_timeline() function creates an interactive scatter plot where:

X-axis represents lap numbers
Y-axis shows action types
Marker size corresponds to confidence levels
Color coding differentiates action types using ACTION_COLORS mapping

ACTION_COLORS Mapping

pit_stop → #FF5733

extend_stint → #33FF57

prepare_pit → #5733FF

perform_undercut → #33FFEC

defensive_pit → #FF33EB

prepare_rain_tires → #3385FF

perform_overcut → #BD33FF

consider_pit → #FF8833

scripts/app/components/recommendations_view.py
112-116
 
scripts/app/components/recommendations_module/recommendations_helpers.py
67-99
 
scripts/app/components/recommendations_module/recommendations_helpers.py
16-31

Distribution Analysis

Two complementary distribution charts provide statistical insights:

Priority Distribution: Pie chart showing recommendation count by priority level using plot_priority_distribution() 
scripts/app/components/recommendations_module/recommendations_helpers.py
102-119

Confidence Distribution: Histogram displaying confidence value distribution using plot_confidence_distribution() 
scripts/app/components/recommendations_module/recommendations_helpers.py
122-132

scripts/app/components/recommendations_view.py
120-126

Detailed Recommendation Cards

Individual recommendations are displayed using render_recommendation_card() which creates formatted cards containing:

Header: Lap number and action type with color-coded border
Content: Explanation text and key metrics (confidence, priority, rule fired)
Expandable Section: Additional information including tire compound and race phase
Simulation Feature: Mock what-if analysis showing potential time savings and position gains

The component supports two viewing modes:

Group by Action Type: Organizes cards in tabs by action type
Chronological View: Displays cards in lap number order

scripts/app/components/recommendations_view.py
128-152
 
scripts/app/components/recommendations_module/recommendations_helpers.py
135-183

Optimal Strategy Generation

The strategy generation system processes raw recommendations to create coherent, conflict-free strategy plans through the generate_optimal_strategy() function.

Conflict Resolution Algorithm

The algorithm implements a sophisticated conflict resolution system:

Selection Criteria

Conflict Detection

Incompatible Actions

pit_stop

extend_stint

perform_undercut

perform_overcut

defensive_pit

consider_pit

Check lap proximity (±2 laps)

Check incompatible_actions mapping

Reject conflicting recommendations

Sort by: LapNumber, priority, confidence

One action per lap maximum

Mandatory pit stop guarantee

scripts/app/components/recommendations_module/optimal_strategy_generator.py
7-59
 
scripts/app/components/recommendations_module/optimal_strategy_generator.py
24-31

Strategy Visualization Types

Step Chart: Line chart with horizontal-vertical steps showing action progression over laps using plot_optimal_strategy_step_chart() 
scripts/app/components/recommendations_module/optimal_strategy_generator.py
100-134

Swimlane Chart: Horizontal bar chart where each action type occupies a separate lane using plot_optimal_strategy_swimlane() 
scripts/app/components/recommendations_module/optimal_strategy_generator.py
137-171

Summary Table: Tabular display of strategy decisions with key metrics using render_optimal_strategy_summary_table() 
scripts/app/components/recommendations_module/optimal_strategy_generator.py
174-197

scripts/app/components/recommendations_view.py
172-184

Strategy Comparison System

The comparison system enables side-by-side analysis of different strategic approaches through the render_strategy_comparison() function.

Strategy Generation Variants

Three strategy variants are generated automatically:

Strategy Type	Selection Logic	Priority Sorting
Optimal	Balanced priority and confidence	["LapNumber", "priority", "confidence"] desc
Aggressive	Highest priority actions first	["priority", "LapNumber", "confidence"] desc
Conservative	Lowest priority actions preferred	["priority", "LapNumber", "confidence"] asc

scripts/app/components/recommendations_module/strategy_comparator.py
185-264
 
scripts/app/components/recommendations_module/strategy_comparator.py
267-346

Feature Extraction and Comparison

The extract_strategy_features() function analyzes strategies across multiple dimensions:

Timing Metrics:

First pit stop lap
Number of pit stops
Stint length analysis (shortest/longest)

Action Analysis:

Action type distribution
Chronological action sequence
Total number of strategic actions

Comparison Visualization:

Action timeline overlay using plot_strategy_action_timeline()
Side-by-side metrics table using render_comparison_table()

scripts/app/components/recommendations_module/strategy_comparator.py
35-83
 
scripts/app/components/recommendations_module/strategy_comparator.py
128-157
 
scripts/app/components/recommendations_module/strategy_comparator.py
86-125

Integration Points

The Strategy Recommendations View integrates with several system components:

Data Source: Receives processed recommendation data from the Expert System via the main Streamlit application 
scripts/app/components/recommendations_view.py
33

Race Data Integration: Utilizes get_processed_race_data() from utils.processing for additional context 
scripts/app/components/recommendations_view.py
24
 
scripts/app/components/recommendations_view.py
189

UI Framework: Built entirely on Streamlit components with extensive use of columns, expanders, tabs, and interactive widgets for responsive user interface design.

scripts/app/components/recommendations_view.py
1-190

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Strategy Recommendations View
Purpose and Scope
System Overview
Component Architecture
Data Processing Pipeline
Core Interface Components
Statistical Overview Cards
Interactive Filtering System
Visualization Capabilities
Timeline Visualization
Distribution Analysis
Detailed Recommendation Cards
Optimal Strategy Generation
Conflict Resolution Algorithm
Strategy Visualization Types
Strategy Comparison System
Strategy Generation Variants
Feature Extraction and Comparison
Integration Points
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Gap Analysis View | {#2-2-gap-analysis-view}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Gap Analysis View
The Gap Analysis View is an interactive visualization component within the Streamlit Dashboard that displays time gaps between F1 cars and identifies strategic opportunities for undercuts and overcuts. This view processes real-time gap data to highlight tactical windows where pit stop timing can gain or defend track position.

For overall dashboard architecture, see Streamlit Dashboard. For lap time predictions and competitive analysis, see Time Predictions View. For AI-generated strategy recommendations, see Strategy Recommendations View.

System Integration

The Gap Analysis View integrates multiple system components to transform raw telemetry data into actionable strategic insights:

Strategic Rules

FastF1 API

calculate_all_gaps()

Gap DataFrame

calculate_gap_consistency()

GapFact Objects

F1GapRules Engine

Strategy Recommendations

Visualization Functions

render_gap_analysis()

undercut_opportunity()

defensive_pit_stop()

strategic_overcut()

traffic_management()

scripts/app/components/gap_analysis_view.py
1-140
 
scripts/IS_agent/utils/N05_gap_rules.py
47-191
 
scripts/IS_agent/N05_gap_rules.ipynb
323-471

Data Processing Pipeline
Gap Calculation Engine

The system calculates precise time gaps between cars at lap completion points using FastF1 telemetry data:

Strategic Flags

Gap Metrics

FastF1 Lap Data

For Each Driver

get_gap_at_lap_completion()

Calculate Gap to Leader

Calculate Relative Gaps

Gap to Car Ahead

Gap to Car Behind

Gap to Leader

Race Position

InUndercutWindow (<2.5s)

InDRSWindow (<1.0s)

The calculate_all_gaps() function processes lap data to generate comprehensive gap metrics. It handles both driver abbreviations and driver numbers, calculates gaps using completion times, and generates strategic flags for undercut and DRS windows.

scripts/IS_agent/utils/N05_gap_rules.py
47-191
 
scripts/IS_agent/N05_gap_rules.ipynb
264-297

Gap Consistency Analysis

Gap consistency metrics track how stable gaps remain over multiple consecutive laps, crucial for strategic decision-making:

Consistency Metrics

Gap DataFrame

calculate_gap_consistency()

Sliding Window Analysis

consistent_gap_ahead_laps

consistent_gap_behind_laps

±0.5s threshold

transform_gap_data_with_consistency()

GapFact Objects

scripts/IS_agent/utils/N01_agent_setup.py
 
scripts/IS_agent/N05_gap_rules.ipynb
139-149

Strategic Analysis Engine
Rule-Based Decision System

The F1GapRules class implements four core strategic rules using the Experta framework:

Strategic Windows

Strategic Actions

Rule Conditions

GapFact

Rule Evaluation

TelemetryFact

RaceStatusFact

gap_ahead < 2.0s AND consistent ≥ 3 laps

gap_behind < 2.0s AND consistent ≥ 3 laps

2.0s < gap_ahead < 3.5s AND consistent ≥ 4 laps

position > 10 AND gap_to_leader > 30.0s

perform_undercut (85% confidence)

defensive_pit (80% confidence)

perform_overcut (80% confidence)

adjust_pit_window (70% confidence)

Laps 6-26

Laps 27-48

Each rule includes specific conditions:

Undercut Opportunity: Triggers when consistently within 2.0s of car ahead for ≥3 laps during strategic windows
Defensive Pit Stop: Activates when car behind maintains <2.0s gap for ≥3 consecutive laps
Strategic Overcut: Recommends staying out when gap ahead remains 2.0-3.5s for ≥4 laps
Traffic Management: Suggests pit window adjustment for cars >10th position with >30s gap to leader

scripts/IS_agent/utils/N05_gap_rules.py
193-301
 
scripts/IS_agent/N05_gap_rules.ipynb
806-880

Visualization Components
Interactive Chart Types

The Gap Analysis View provides four specialized visualizations through tabbed interface:

Tab	Function	Purpose
Gap Evolution	st_plot_gap_evolution()	Time series of gaps to cars ahead/behind
Undercut Opportunities	st_plot_undercut_opportunities()	Strategic zones with color-coded windows
Gap Consistency	st_plot_gap_consistency()	Bar chart of consistent lap counts
Strategic Insights	Metrics and tables	Summary of opportunity statistics

Chart Features

Visualization Functions

Gap Data

render_gap_analysis()

Streamlit Tabs

st_plot_gap_evolution()

st_plot_undercut_opportunities()

st_plot_gap_consistency()

calculate_strategic_windows()

Line plots with markers

Fill areas for strategic zones

Reference lines (2.0s, 1.0s)

Grouped bars for consistency

Strategic Zone Visualization

The undercut opportunities chart uses color-coded zones:

Green zone (0-2.0s): Undercut window
Orange zone (2.0-3.5s): Overcut window
Red zone (>3.5s): No strategy zone

Reference lines mark DRS window (1.0s) and undercut threshold (2.0s) for tactical analysis.

scripts/app/utils/visualization.py
260-362
 
scripts/app/components/gap_analysis_view.py
15-140

User Interface Implementation
Component Structure

The render_gap_analysis() function orchestrates the complete gap analysis interface:

Error Handling

Tab Implementations

render_gap_analysis()

Data Validation

Filter to MAX_LAPS (66)

calculate_strategic_windows()

st.tabs() Creation

Gap Evolution Tab

Undercut Opportunities Tab

Gap Consistency Tab

Strategic Insights Tab

try/except blocks

st.error() messages

st.info() fallbacks

Strategic Insights Dashboard

The Strategic Insights tab provides quantitative analysis through metrics and data tables:

# Opportunity counting from strategic_data
undercut_count = strategic_data['undercut_opportunity'].sum()
overcut_count = strategic_data['overcut_opportunity'].sum() 
defensive_count = strategic_data['defensive_needed'].sum()

# Column layout for metrics display
col1, col2, col3 = st.columns(3)
with col1:
    st.metric("Undercut Windows", f"{int(undercut_count)} laps")

The interface includes expandable detailed tables showing lap-by-lap opportunity data with gap values, consistency metrics, and strategic flags.

scripts/app/components/gap_analysis_view.py
15-140
 
scripts/app/utils/processing.py

Integration with Expert System

The Gap Analysis View connects directly to the F1 Strategy Engine through fact transformation:

Fact Attributes

Gap DataFrame

transform_gap_data_with_consistency()

GapFact Instance

driver_number

gap_ahead

gap_behind

consistent_gap_ahead_laps

consistent_gap_behind_laps

in_undercut_window

F1CompleteStrategyEngine

StrategyRecommendation Objects

The transformation process converts tabular gap data into structured facts that the expert system rules can evaluate, enabling automated strategic decision-making based on gap analysis.

scripts/IS_agent/utils/N01_agent_setup.py
 
scripts/IS_agent/utils/N05_gap_rules.py
303-398

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Gap Analysis View
Purpose and Scope
System Integration
Data Processing Pipeline
Gap Calculation Engine
Gap Consistency Analysis
Strategic Analysis Engine
Rule-Based Decision System
Visualization Components
Interactive Chart Types
Strategic Zone Visualization
User Interface Implementation
Component Structure
Strategic Insights Dashboard
Integration with Expert System
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Radio Analysis View | {#2-3-radio-analysis-view}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Radio Analysis View
The Radio Analysis View provides an interface for uploading and analyzing F1 team radio communications using advanced Natural Language Processing models. This component processes audio files through a multi-stage pipeline that extracts sentiment, intent, and named entities from radio messages, converting unstructured communications into structured data for strategic decision-making.

For information about the underlying NLP pipeline components, see 4. For details about how the extracted radio data integrates with strategic recommendations, see 5.4.

System Architecture

The Radio Analysis View implements a complete audio-to-insights pipeline through four main processing stages:

Output Generation

NLP Analysis Pipeline

Audio Processing

User Interface Layer

file_uploader()

NamedTemporaryFile

st.audio()

transcribe_audio()

Transcribed Text

load_sentiment_model()

load_intent_model()

load_bert_ner_model()

predict_sentiment()

predict_intent()

analyze_f1_radio()

Structured JSON

radio_analysis_timestamp.json

scripts/app/components/radio_analysis_view.py
12-60
 
scripts/NLP_radio_processing/N06_model_merging.ipynb
604-669

Audio Transcription

The system uses OpenAI's Whisper model for audio-to-text conversion of team radio communications:

MP3 File Upload

outputs/temp/

whisper.load_model('turbo')

model.transcribe(audio_path)

result['text']

The transcribe_audio() function handles the complete transcription workflow, loading the Whisper turbo model and processing uploaded audio files. Temporary files are stored in outputs/temp/ directory and cleaned up after processing.

scripts/NLP_radio_processing/N06_model_merging.ipynb
678-700
 
scripts/app/components/radio_analysis_view.py
24-39

Multi-Model NLP Analysis
Model Loading Architecture

The system loads three specialized transformer models for comprehensive text analysis:

Model Component	Base Architecture	Purpose	Output Classes
load_sentiment_model()	RoBERTa-base	Emotional tone analysis	positive, negative, neutral
load_intent_model()	RoBERTa-large	Communication purpose	INFORMATION, PROBLEM, ORDER, WARNING, QUESTION
load_bert_ner_model()	BERT-large-cased	Entity extraction	ACTION, SITUATION, INCIDENT, etc.

Model Loading

Model Initialization

Tokenizers

AutoTokenizer.from_pretrained('roberta-base')

AutoTokenizer.from_pretrained('roberta-large')

BertTokenizer.from_pretrained('dbmdz/bert-large-cased-finetuned-conll03-english')

../../outputs/week4/models/best_roberta_sentiment_model.pt

../../outputs/week4/models/best_roberta_large_intent_model.pt

../../outputs/week4/models/best_focused_bert_model.pt

RobertaForSequenceClassification(num_labels=3)

RobertaForSequenceClassification(num_labels=5)

BertForTokenClassification(num_labels=19)

scripts/NLP_radio_processing/N06_model_merging.ipynb
161-304
 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
100-415

Intent Classification System

The intent classification model categorizes radio messages into strategic communication types:

Intent Categories

INFORMATION: Factual updates

PROBLEM: Driver-reported issues

ORDER: Direct instructions

WARNING: Alerts about issues

QUESTION: Queries requiring input

Radio Message Text

tokenizer(text, max_length=128)

model(input_ids, attention_mask)

torch.nn.functional.softmax(logits)

intent_labels[pred_class]

The intent model achieved 76% accuracy with strong performance across all categories, particularly excelling in QUESTION (F1=0.94) and PROBLEM (F1=0.82) classification.

scripts/NLP_radio_processing/N04_radio_info.ipynb
463-510
 
scripts/NLP_radio_processing/N06_model_merging.ipynb
463-510

Named Entity Recognition

The NER system extracts F1-specific entities using BIO (Beginning-Inside-Outside) tagging:

Processing Pipeline

Tokenized Text

BertForTokenClassification

19-class predictions

entity_mapping dict

BIO Tagging

B-ENTITY: Beginning token

I-ENTITY: Inside token

O: Outside entity

Entity Categories

ACTION: Direct commands

SITUATION: Racing context

INCIDENT: On-track events

STRATEGY_INSTRUCTION: Strategic directives

POSITION_CHANGE: Overtakes/positions

PIT_CALL: Pit stop calls

TRACK_CONDITION: Track state

TECHNICAL_ISSUE: Car problems

WEATHER: Weather conditions

The NER model processes tokenized text through BERT and maps predictions to structured entity categories using a 19-class BIO tagging scheme.

scripts/NLP_radio_processing/N05_ner_models.ipynb
418-460
 
scripts/NLP_radio_processing/N06_model_merging.ipynb
281-304

Integrated Analysis Pipeline

The analyze_radio_message() function orchestrates the complete NLP pipeline:

JSON Structure Generation

Pipeline Orchestration

Response Format

message: original text

analysis.sentiment

analysis.intent

analysis.entities

Radio Message Input

Load All Three Models

Parallel Model Inference

sentiment_prediction

intent_prediction

ner_entities

Structured Response

radio_analysis_YYYYMMDD_HHMMSS.json

The pipeline generates structured JSON output with timestamp-based filenames for integration with the expert system.

scripts/NLP_radio_processing/N06_model_merging.ipynb
604-669
 
scripts/app/components/radio_analysis_view.py
41-53

Streamlit Interface Implementation
User Interface Components

The render_radio_analysis_view() function provides the complete user interface:

Error Handling

st.error('Transcription failed')

st.error('Analysis failed')

File Management

os.makedirs('outputs/temp')

tempfile.NamedTemporaryFile(suffix='.mp3')

os.remove(temp_audio_path)

Streamlit Components

st.header('Analyze a Team Radio Audio File')

st.file_uploader('Upload MP3 file', type=['mp3'])

st.audio(temp_audio_path)

st.spinner('Transcribing audio...')

st.spinner('Analyzing radio message...')

st.code(transcribed_text)

st.json(analysis)

The interface handles file uploads, displays progress indicators during processing, and presents results in both code and JSON formats with comprehensive error handling.

scripts/app/components/radio_analysis_view.py
12-60

Processing Workflow
"JSON File Output"
"analyze_radio_message()"
"transcribe_audio()"
"Temporary Storage"
"render_radio_analysis_view()"
User
"JSON File Output"
"analyze_radio_message()"
"transcribe_audio()"
"Temporary Storage"
"render_radio_analysis_view()"
User
Upload MP3 file
Save to outputs/temp/
Display audio player
Process audio file
Return transcribed text
Display transcription
Analyze transcribed text
Generate timestamped JSON
Return file path
Display analysis results
Clean up temporary files

The processing workflow ensures proper resource management and provides user feedback at each stage of the analysis pipeline.

scripts/app/components/radio_analysis_view.py
23-59

Configuration and Model Artifacts
Model Configuration

The system uses a centralized configuration approach for model paths and label mappings:

Configuration Key	Value	Purpose
sentiment_model_path	best_roberta_sentiment_model.pt	Sentiment analysis weights
intent_model_path	best_roberta_large_intent_model.pt	Intent classification weights
ner_model_path	best_focused_bert_model.pt	NER model weights
whisper_model_size	turbo	Audio transcription model

Output Structure

Standardized JSON format for expert system integration

Label Mappings

['positive', 'negative', 'neutral']

['INFORMATION', 'PROBLEM', 'ORDER', 'WARNING', 'QUESTION']

19 BIO-tagged entity classes

Model Artifacts

best_roberta_sentiment_model.pt

best_roberta_large_intent_model.pt

best_focused_bert_model.pt

scripts/NLP_radio_processing/N06_model_merging.ipynb
99-138

Integration with Expert System

The Radio Analysis View generates structured output that integrates with the F1 strategy expert system:

Expert System Integration

Radio Analysis Output

radio_analysis_timestamp.json

message: original text

analysis.sentiment

analysis.intent

analysis.entities

RadioFact(sentiment, intent, entities)

F1RadioRules engine

Strategic recommendations

The structured JSON format enables the expert system to process radio communications as facts for rule-based strategic decision making.

scripts/NLP_radio_processing/N06_model_merging.ipynb
647-668
 
scripts/app/utils/processing.py
1-475

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Radio Analysis View
System Architecture
Audio Transcription
Multi-Model NLP Analysis
Model Loading Architecture
Intent Classification System
Named Entity Recognition
Integrated Analysis Pipeline
Streamlit Interface Implementation
User Interface Components
Processing Workflow
Configuration and Model Artifacts
Model Configuration
Integration with Expert System
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Time Predictions View | {#2-4-time-predictions-view}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Time Predictions View
The Time Predictions View is a component of the F1 Strategy Manager that visualizes the comparison between predicted and actual lap times for selected drivers. This documentation explains how the view is implemented, its visual components, and its integration with the underlying prediction models.

For information about the lap time prediction model implementation, see Lap Time Prediction.

Purpose

This component allows race strategists to:

Visualize predicted vs. actual lap times for any driver
Evaluate prediction accuracy through error metrics
Identify laps with significant prediction errors
Understand performance trends to inform strategy decisions
Component Architecture

The Time Predictions View processes prediction data through a single main rendering function that produces multiple visualization components for the Streamlit dashboard.

Output Components

render_time_predictions_view Function Flow

predictions_df + selected_driver

Filter data for selected driver
lines 17-18

Check for empty data
lines 20-22

Calculate MAE
lines 25-29

Generate top 5 error table
lines 34-41

Create Plotly figure
lines 44-77

Return fig object
line 80

st.metric MAE display

st.table top errors

st.plotly_chart comparison

scripts/app/components/time_predictions_view.py
6-80

Core Implementation

The component is implemented through the render_time_predictions_view function, which processes predictions data and generates three main visualization elements:

Streamlit Components

render_time_predictions_view

df = predictions_df[predictions_df['DriverNumber'].astype(int) == int(selected_driver)]

valid['AbsError'] = (valid['LapTime'] - valid['PredictedLapTime']).abs()

top_errors = valid.sort_values('AbsError', ascending=False).head(5)

go.Figure() with two traces

st.metric MAE display

st.table error breakdown

st.plotly_chart comparison

scripts/app/components/time_predictions_view.py
6-80

Visualization Components

The Time Predictions View generates three main visual elements:

1. Mean Absolute Error (MAE) Metric

A single numeric value that quantifies the overall prediction accuracy. Lower values indicate better prediction performance.

valid['AbsError'] = (valid['LapTime'] - valid['PredictedLapTime']).abs()
mae = valid['AbsError'].mean()
st.metric("Mean Absolute Error (MAE)", f"{mae:.3f} s")

scripts/app/components/time_predictions_view.py
25-31

2. Top Errors Table

A tabular display showing the 5 laps with the largest prediction errors, generated by sorting the AbsError column in descending order and taking the first 5 rows.

The table displays renamed columns for clarity:

LapNumber → Lap
LapTime → Real Lap Time
PredictedLapTime → Predicted Lap Time
AbsError → Absolute Error
# Code implementation
top_errors = valid.sort_values('AbsError', ascending=False).head(5)
st.table(top_errors[['LapNumber', 'LapTime', 'PredictedLapTime', 'AbsError']].rename(
    columns={'LapNumber': 'Lap', 'LapTime': 'Real Lap Time', 
             'PredictedLapTime': 'Predicted Lap Time', 'AbsError': 'Absolute Error'}))

scripts/app/components/time_predictions_view.py
39-41

3. Comparison Chart

An interactive Plotly line chart created with go.Figure() that displays two traces for visual comparison of real versus predicted lap times.

go.Figure Construction

fig = go.Figure()

fig.add_trace for LapTime
color='deepskyblue', solid line

fig.add_trace for PredictedLapTime
color='orange', dashed line

fig.update_layout with plotly_dark theme

st.plotly_chart with use_container_width=True

Chart specifications:

Real Lap Time trace: color='deepskyblue', width=2, solid line, 4px markers
Predicted Lap Time trace: color='orange', width=2, dashed line, 4px markers
Layout: plotly_dark template, 400px height, horizontal legend positioned above chart
Axes: X-axis shows Lap Number, Y-axis shows Lap Time (s)

scripts/app/components/time_predictions_view.py
44-78

Data Requirements

For proper functioning, the Time Predictions View requires a DataFrame with the following columns:

Column	Description	Type
DriverNumber	Car number of the driver	integer
LapNumber	Sequential lap number	integer
LapTime	Actual recorded lap time	float (seconds)
PredictedLapTime	Model-predicted lap time	float (seconds)

The view automatically calculates the AbsError column as the absolute difference between actual and predicted lap times.

scripts/app/components/time_predictions_view.py
8-9
 
scripts/app/components/time_predictions_view.py
25-28

Data Input Requirements

The Time Predictions View expects a pre-processed DataFrame containing prediction results. The view operates as a pure visualization component that does not perform predictions itself.

Required DataFrame Columns

Input Data Flow

External ML Pipeline

predictions_df DataFrame

render_time_predictions_view

DriverNumber: int

LapNumber: int

LapTime: float

PredictedLapTime: float

The function performs data validation by filtering for the selected driver and dropping rows with missing values in the required columns before processing.

scripts/app/components/time_predictions_view.py
8-9
 
scripts/app/components/time_predictions_view.py
17-19
 
scripts/app/components/time_predictions_view.py
25-26

Integration with Report Export

The Time Predictions View integrates with the report generation system through the render_report_export_ui function, which can include prediction charts in exported HTML reports.

Report Sections

Report Export Integration

render_time_predictions_view

Returned fig object

collect_report_data

prediction_charts parameter

build_html_report

predictions section

lap_time_charts

degradation_charts

The report export system includes prediction visualizations in multiple sections:

Predictions section: Main lap time prediction charts via prediction_charts parameter
Lap time charts: Additional lap time analysis via lap_time_charts parameter
Export logic: Charts converted to base64 images for HTML embedding

scripts/app/components/report_export.py
222-223
 
scripts/app/components/report_export.py
317-322
 
scripts/app/components/report_export.py
508-516

Practical Usage

When using the Time Predictions View:

Select a driver from the dashboard
The view automatically filters prediction data for that driver
Review the MAE to assess overall prediction quality
Examine the top errors table to identify specific problematic laps
Analyze the comparison chart to detect patterns or trends in performance
Use these insights to inform race strategy decisions

The view is particularly valuable for:

Validating the prediction model's reliability
Understanding how different race conditions affect performance
Identifying unexpected performance changes that may require strategy adjustments
Providing data-driven support for strategic decisions

scripts/app/components/time_predictions_view.py
6-80

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Time Predictions View
Purpose
Component Architecture
Core Implementation
Visualization Components
1. Mean Absolute Error (MAE) Metric
2. Top Errors Table
3. Comparison Chart
Data Requirements
Data Input Requirements
Integration with Report Export
Practical Usage
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Strategy Chat Interface | {#2-5-strategy-chat-interface}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Strategy Chat Interface
The Strategy Chat Interface is an LLM-powered conversational component of the F1 Strategy Manager that enables users to interact with the system through natural language. It provides a ChatGPT-style interface where users can ask questions, seek explanations about race strategy, and analyze F1-related data including uploaded images such as charts and graphs.

This interface serves as a complementary tool to the other specialized data visualization views in the system (see Strategy Recommendations View, Gap Analysis View, Radio Analysis View, and Time Predictions View). While those components provide structured visualizations of specific data types, the Strategy Chat Interface offers a more flexible, conversational way to explore F1 strategy concepts.

1. Architecture Overview

The Strategy Chat Interface is built as a Streamlit component that integrates with a locally-hosted LLM service (Ollama) to provide F1-specific strategic insights and explanations.

Component Architecture

Session State

LLM Service

Strategy Chat Interface

handle_user_input_streaming()

stream_llm_response()

User

render_strategy_chat()

Chat History Display

Message Input Area

Chat Management Sidebar

Model Parameters

Ollama API
(localhost:11434)

F1 Strategy Models
(llama3.2-vision, etc.)

strategy_chat_history

strategy_saved_chats

current_chat_name

scripts/app/components/strategy_chat.py
8-81
 
scripts/app/components/strategy_chat.py
310-348

Data Flow
"Ollama LLM Service"
"Input Handler"
"Session State"
"Streamlit UI"
User
"Ollama LLM Service"
"Input Handler"
"Session State"
"Streamlit UI"
User
Enter message or upload image
Click "Send" button
Call handle_user_input_streaming()
Add user message to chat history
Stream request with messages and system prompt
Stream response chunks
Update display with each chunk
Add complete assistant response to history
Update saved chats if necessary
Display complete conversation

scripts/app/components/strategy_chat.py
248-308
 
scripts/app/components/strategy_chat.py
226-246

2. Key Components
2.1 Chat Interface Components

The Streamlit-based interface is divided into three main areas:

Chat History Display: Shows the conversation history with user and assistant messages
Message Input Area: Allows users to enter text messages and upload images
Sidebar Management Panel: Provides chat session management and model configuration options

StrategyChat

+render_strategy_chat(section_title, context)

+initialize_chat_state()

+get_chat_history()

ChatManagement

+create_new_chat(context)

+load_chat(chat_name)

+delete_current_chat()

+generate_chat_name(context, user_message)

MessageHandling

+add_message(role, msg_type, content)

+handle_user_input_streaming(text, image, model, temperature)

+stream_llm_response(messages, model, temperature)

+send_message_to_llm(messages, model, temperature)

ImageSupport

+open_chat_with_image(image, description, new_chat, context)

ModelManagement

+get_available_models()

scripts/app/components/strategy_chat.py
8-130
 
scripts/app/components/strategy_chat.py
146-186
 
scripts/app/components/strategy_chat.py
188-224

2.2 Message Structure

The system handles multiple message types (text and images) and maintains them in a standardized format within the session state.

Field	Description	Example
role	Message author	"user" or "assistant"
type	Content type	"text" or "image"
content	Message content	Text string or image data

scripts/app/components/strategy_chat.py
226-246

3. Functionality
3.1 Formula 1 Strategic Assistant

The chat interface is specialized for Formula 1 strategy assistance through a carefully crafted system prompt that defines its scope and capabilities:

Race strategy analysis and recommendations
Interpretation of F1 data visualizations (charts, tables, etc.)
Historical race data, driver information, and technical context
Analysis of uploaded images including lap time charts, tire degradation graphs, and race statistics

The system prompt directs the model to focus exclusively on F1-related topics and to use appropriate F1 terminology.

scripts/app/components/strategy_chat.py
260-273

3.2 Image Analysis Capabilities

The interface supports multimodal interaction through image uploads, allowing users to:

Upload charts, graphs, or other F1-related images
Ask specific questions about the visuals
Receive detailed analysis from the F1 strategy assistant

This feature is particularly useful for analyzing complex race data visualizations and getting expert interpretations.

scripts/app/components/strategy_chat.py
68-72
 
scripts/app/components/strategy_chat.py
276-292

3.3 Chat Session Management

Users can manage multiple chat sessions through the sidebar interface:

Create new chats with the "New chat" button
Browse and load saved chat sessions
Delete the current chat session
Automatically name chat sessions based on context or initial message

This allows users to maintain separate conversations about different aspects of F1 strategy or different races.

scripts/app/components/strategy_chat.py
16-40
 
scripts/app/components/strategy_chat.py
146-224

4. Implementation Details
4.1 Streaming Responses

Rather than waiting for the complete LLM response, the interface streams the response in chunks, providing a more interactive experience:

User input is sent to the LLM via handle_user_input_streaming()
Response chunks are streamed back through stream_llm_response()
The UI is updated in real-time as new chunks arrive
The complete response is added to chat history when streaming completes

scripts/app/components/strategy_chat.py
248-308
 
scripts/app/components/strategy_chat.py
310-348

4.2 Model Configuration

Users can customize their interaction through model parameters:

Select from available Ollama models (with llama3.2-vision as default)
Adjust temperature (creativity) from 0.0 to 1.0 (default 0.2)

The system retrieves available models dynamically from the Ollama service.

scripts/app/components/strategy_chat.py
42-48
 
scripts/app/components/strategy_chat.py
488-503

4.3 External Integration

The open_chat_with_image() function allows other components of the F1 Strategy Manager to programmatically open the chat interface with a specific image (such as a chart) for analysis:

open_chat_with_image(image, description="Please analyze this tire degradation chart", new_chat=True, context="TireDeg")

This enables seamless integration between the data visualization components and the conversational interface.

scripts/app/components/strategy_chat.py
472-485

5. UI Design

The chat interface follows a modern chat application design with:

Right-aligned user messages with navy blue background
Left-aligned assistant messages with gray background
Support for both text and image content
Custom CSS styling for readability
Racing-themed icons (🏎️ for user, 🏁 for assistant)

scripts/app/components/strategy_chat.py
84-129

6. Technical Requirements

The Strategy Chat Interface requires:

A locally running Ollama service on port 11434
Compatible LLM models with multimodal support (for image analysis)
Streamlit for the web interface components

If the Ollama service is unavailable, the interface will display appropriate error messages and fallback gracefully.

scripts/app/components/strategy_chat.py
323-347
 
scripts/app/components/strategy_chat.py
488-503

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Strategy Chat Interface
1. Architecture Overview
Component Architecture
Data Flow
2. Key Components
2.1 Chat Interface Components
2.2 Message Structure
3. Functionality
3.1 Formula 1 Strategic Assistant
3.2 Image Analysis Capabilities
3.3 Chat Session Management
4. Implementation Details
4.1 Streaming Responses
4.2 Model Configuration
4.3 External Integration
5. UI Design
6. Technical Requirements
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Machine Learning Models | {#3-machine-learning-models}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Machine Learning Models
This page documents the machine learning models implemented in the F1 Strategy Manager system. These models are critical components that provide predictive analytics and data processing capabilities across various aspects of Formula 1 racing strategy. For information about the natural language processing pipeline specifically, see NLP Pipeline.

Overview of Machine Learning Components

The F1 Strategy Manager leverages multiple specialized machine learning models to handle different aspects of race strategy prediction:

Lap Time Prediction (XGBoost) - Forecasts expected lap times based on numerous race factors
Tire Degradation Modeling (TCN) - Predicts tire performance decline over race stints
Vision-based Gap Calculation (YOLOv8) - Uses computer vision to identify cars and calculate gaps

These models work together to feed the expert system with the predictions needed to generate optimal race strategies.

Expert System Integration

Model Outputs

ML Models

Data Sources

FastF1 API Data

Telemetry Stream

Race Video Feed

XGBoost
Lap Time Prediction

TCN
Tire Degradation Model

YOLOv8
Computer Vision Model

Lap Time Predictions

Degradation Forecasts

Car Position & Gap Data

TelemetryFact

DegradationFact

GapFact

Rule Evaluation

lap_prediction.ipynb
1-42
 
scripts/ML_tyre_pred/N01_tire_prediction.ipynb
1-42
 
README.md
32-36

Model Architecture and Data Flow

The machine learning subsystem follows a multi-stage pipeline pattern, where raw data is processed through feature engineering steps before being fed into specialized models. The outputs are then standardized for consumption by the expert system.

Output Transformation

Model Execution

Input Processing

validate_lap_data()

add_sequential_features()

prepare_features_for_prediction()

XGBoost predict()

TCN forward()

YOLOv8 inference()

format_lap_predictions()

calculate_degradation_rate()

Race
Telemetry
Data

Facts for
Expert System

Tire
Performance
Data

Video
Frames

scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
49-107
 
scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py
25-136

Lap Time Prediction Model

The lap time prediction component uses XGBoost to forecast lap times with high accuracy (MAE = 0.09s and RMSE = 0.15s). It takes into account multiple factors that influence lap performance including tire compound, tire age, fuel load, and track conditions.

Model Features and Implementation

The XGBoost model processes a rich set of features derived from race telemetry:

Feature Category	Examples	Notes
Driver/Team	DriverNumber, TeamID	Captures team-specific performance
Tire	CompoundID, TyreAge	Critical for performance understanding
Speed	SpeedI1, SpeedI2, SpeedFL, SpeedST	Speed at different track sectors
Sequential	Prev_LapTime, LapTime_Delta, LapTime_Trend	Captures performance trends
Race Context	Position, FuelLoad, DRSUsed	Situational race factors

The model handles sequential data by creating derived features that track changes between laps and performance trends:

Sequential Features

Feature Engineering Pipeline

Raw Lap Data

Data Validation
validate_lap_data()

Sequential Feature Creation
add_sequential_features()

Feature Preparation
prepare_features_for_prediction()

XGBoost Model
Predict Lap Time

Previous Lap Metrics
Prev_LapTime, Prev_SpeedI1, etc.

Delta Features
LapTime_Delta, SpeedI1_Delta, etc.

Trend Features
LapTime_Trend

lap_prediction.ipynb
75-107
 
scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
150-228

Usage and Integration

The lap time prediction model is exposed through a central predict_lap_times() function that handles the entire pipeline:

Loading the trained model
Validating input telemetry data
Engineering sequential features
Making predictions
Formatting results for downstream use

The function serves as the main interface between raw telemetry data and the expert system, providing both historical lap time analysis and future lap time forecasts.

scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
357-407

Tire Degradation Model

The tire degradation component uses Temporal Convolutional Networks (TCN) to model how tire performance decreases over time. The model captures the non-linear nature of tire degradation for different compounds.

Degradation Metrics and Analysis

The system calculates several key degradation metrics from raw lap time data:

Metric	Description	Usage
TireDegAbsolute	Raw lap time increase from baseline	Direct performance loss
TireDegPercent	Percentage lap time increase	Relative performance change
FuelAdjustedDegAbsolute	Degradation with fuel effect removed	Isolates tire effects
DegradationRate	Lap-to-lap change in performance	Rate of performance loss

These metrics are calculated using functions like calculate_fuel_adjusted_metrics() and calculate_degradation_rate().

Key Metrics Computed

Tire Degradation Analysis

Raw Lap Data

calculate_fuel_adjusted_metrics()

calculate_degradation_rate()

Processed Degradation Metrics

TireDegAbsolute

TireDegPercent

FuelAdjustedDegAbsolute

DegradationRate

TCN Model
Predict Future Degradation

Stint Strategy
Optimization

scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py
25-136

TCN Architecture and Implementation

The Temporal Convolutional Network is specifically designed to handle sequence modeling problems. For tire degradation, it:

Takes a window of previous lap performance data (typically 5 laps)
Processes through convolutional layers with dilated filters
Outputs predictions for future degradation (next 3-5 laps)

This approach captures how tire performance evolves over time, allowing for more accurate pit stop planning.

Features

TCN Model Structure

Input: 5-lap Window
[tire_age, lap_time, speeds, etc.]

Conv Layer 1
Dilation=1

Conv Layer 2
Dilation=2

Conv Layer 3
Dilation=4

Output: Future Degradation
Predictions for Next 3-5 Laps

Tire age

Compound type

Lap time trend

Speeds at track sectors

Fuel effect adjustment

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
14-41

Vision-based Gap Calculation

The YOLOv8 computer vision model is used to identify teams from race footage, enabling gap calculation when telemetry data is unavailable or needs confirmation.

YOLOv8 Implementation

The system uses YOLOv8, a state-of-the-art object detection model that achieves over 90% mAP50 on team identification tasks. This model:

Takes video frames as input
Detects F1 cars in the frame
Identifies the team/driver through livery recognition
Calculates spatial relationships between detected cars

This provides an independent source of gap data that complements telemetry-based calculations.

README.md
34-35

Integration with Expert System

The machine learning models are integrated with the expert system through a fact-based architecture. Each model outputs predictions that are converted into fact objects:

creates

creates

creates

inputs to

inputs to

inputs to

«abstract»

Fact

TelemetryFact

+driver_number

+lap_time

+predicted_lap_time

+position

DegradationFact

+driver_number

+compound_id

+tire_age

+degradation_rate

+predicted_rates

+performance_cliff_lap

GapFact

+lead_car

+follow_car

+gap_seconds

+detection_confidence

XGBoostModel

+predict_lap_times()

TCNModel

+predict_degradation()

YOLOv8Model

+detect_cars()

+calculate_gaps()

F1StrategyEngine

+get_recommendations()

These facts trigger rules in the expert system, which then generates strategic recommendations based on the combined insights from all models.

README.md
38-42

Performance and Accuracy Metrics

The machine learning models are evaluated on various metrics to ensure reliable strategy recommendations:

Model	Key Metrics	Performance
XGBoost Lap Time Prediction	MAE, RMSE	MAE = 0.09s, RMSE = 0.15s
TCN Tire Degradation	Degradation Rate Accuracy	Within ±0.05s/lap
YOLOv8 Team Detection	mAP50	>90%

These metrics guide ongoing model improvements and help users understand the confidence level of strategy recommendations.

README.md
33-35
 
lap_prediction.ipynb
108-116

Future Model Enhancements

The machine learning subsystem is designed for extensibility, with plans for:

Enhanced weather impact modeling
Driver-specific performance modeling
Circuit-specific optimization models
Expanded vision-based analytics

These enhancements will continue to improve the accuracy and scope of the strategy recommendations.

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
38-41

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Machine Learning Models
Overview of Machine Learning Components
Model Architecture and Data Flow
Lap Time Prediction Model
Model Features and Implementation
Usage and Integration
Tire Degradation Model
Degradation Metrics and Analysis
TCN Architecture and Implementation
Vision-based Gap Calculation
YOLOv8 Implementation
Integration with Expert System
Performance and Accuracy Metrics
Future Model Enhancements
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Lap Time Prediction | {#3-1-lap-time-prediction}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Lap Time Prediction
The Lap Time Prediction system is a core component of the F1 Strategy Manager that estimates future lap times for drivers based on historical telemetry data, tire conditions, and other race factors. These predictions enable strategic decision-making, particularly for pit stop timing and race pace management.

For related prediction systems, see Tire Degradation Modeling which focuses specifically on tire performance decline over time.

System Overview

The lap time prediction system uses an XGBoost machine learning model trained on historical race data to predict lap times with high accuracy (Mean Absolute Error of approximately 0.09 seconds). The system processes telemetry data from FastF1 API, enriches it with sequential features, and generates predictions that feed into the F1 Strategy Engine's decision-making process.

Output

Prediction System

Data Processing

Data Collection

FastF1 API

Race Telemetry Data

Data Validation

Feature Engineering

Sequential Feature Creation

XGBoost Model

Prediction Formatting

Next Lap Prediction

F1 Strategy Engine

Streamlit Dashboard

scripts/lap_prediction.ipynb
1-20
 
scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
15-22

Data Pipeline
Data Sources

The prediction system loads data from preprocessed parquet files containing comprehensive race telemetry:

Data Source	File	Description	Key Fields
Laps	Spain_2023_laps.parquet	Individual lap telemetry	LapTime, Compound, TyreLife, SpeedI1, SpeedI2, SpeedFL, SpeedST, Position
Weather	Spain_2023_weather.parquet	Environmental conditions	AirTemp, TrackTemp, Humidity, Pressure, WindSpeed, WindDirection
Intervals	Spain_2023_openf1_intervals.parquet	Gap and position data	gap_to_leader, interval_in_seconds, undercut_window, drs_window
Pitstops	Spain_2023_pitstops.parquet	Pit stop events	PitInTime, PitOutTime, Compound, TyreLife, FreshTyre

The load_all_data() function handles data loading and performs deduplication checks across datasets. The system processes 1,312 lap records, 154 weather measurements, 8,933 interval records, and 43 pit stop events for comprehensive race analysis.

scripts/lap_prediction.ipynb
124-172
 
scripts/lap_prediction.ipynb
224-259

Data Validation and Processing

The modular prediction system in N00_model_lap_prediction.py implements a structured pipeline for data processing:

Input Validation: validate_lap_data() checks for required columns and correct data types
Data Type Conversion: Ensures numerical values are properly formatted for speed measurements
Missing Value Handling: Adds LapNumber and placeholder LapTime columns when missing
Sequential Feature Creation: add_sequential_features() generates time-series relationships

Required Input Columns: DriverNumber, Stint, CompoundID, TyreAge, SpeedI1, SpeedI2, SpeedFL, SpeedST, Position

"format_lap_predictions()"
"XGBoost Model"
"prepare_features_for_prediction()"
"add_sequential_features()"
"validate_lap_data()"
"InputData"
"format_lap_predictions()"
"XGBoost Model"
"prepare_features_for_prediction()"
"add_sequential_features()"
"validate_lap_data()"
"InputData"
"Check required columns
Validate data types
Add LapNumber if missing"
"Create Prev_* columns
Calculate *_Delta features
Generate LapTime_Trend"
"Align with model.feature_names_in_
Handle missing/extra columns
Correct column order"
"Calculate RMSE/MAE metrics
Add PredictedLapTime column
Generate next lap prediction"
"Raw telemetry CSV/DataFrame"
"Validated DataFrame"
"DataFrame with sequential features"
"Feature matrix X"
"model.predict(X)"
"Formatted prediction results"

scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
86-143
 
scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
150-228

Model Architecture
XGBoost Model

The lap time prediction system utilizes an XGBoost regression model, which was selected for its:

High accuracy on time-series data
Robustness to outliers
Ability to capture non-linear relationships
Fast prediction speed for real-time strategy decisions

The model is trained on historical race data and achieves a Mean Absolute Error (MAE) of approximately 0.09 seconds, making it reliable for strategic decision-making.

scripts/lap_prediction.ipynb
15-16

Feature Engineering

The add_sequential_features() function creates time-series features essential for accurate lap time prediction:

Core Features
CompoundID: Tire compound mapping (1=SOFT, 2=MEDIUM, 3=HARD, 4=INTERMEDIATE, 5=WET)
TyreAge: Number of laps on current tire set
Position: Current race position
Speed Measurements: SpeedI1, SpeedI2, SpeedFL, SpeedST at track sectors
Sequential Features (Generated)
Previous Lap Values: Prev_LapTime, Prev_SpeedI1, Prev_SpeedI2, Prev_SpeedFL, Prev_SpeedST, Prev_TyreAge
Delta Features: LapTime_Delta, SpeedI1_Delta, SpeedI2_Delta, SpeedFL_Delta, SpeedST_Delta
Trend Analysis: LapTime_Trend (second derivative for pace trajectory)
Feature Processing Details

No

Yes

Raw Telemetry Data

Group by DriverNumber

Group by Stint

Sort by LapNumber

len(stint_data) >= 2?

Skip stint (insufficient laps)

Create Sequential Features

Add Prev_* columns from i-1 lap

Calculate *_Delta features

Calculate LapTime_Trend (i>=2)

Fill NaN values with 0

Combine all processed rows

The system requires minimum 2 laps per stint to generate meaningful sequential features and skips insufficient data with logging.

scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
31-46
 
scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
150-228

Prediction Process
Model Loading and Initialization

The load_lap_prediction_model() function handles model initialization and feature extraction:

Yes

No

Yes

No

model_path parameter

model_path is None?

../../outputs/week3/xgb_sequential_model.pkl

Use provided path

pickle.load(model)

model.feature_names_in_

Load successful?

Return (model, feature_names)

Return (None, None)

Print: Model loaded with N features

Print: Error loading model

The function extracts model.feature_names_in_ to ensure feature alignment during prediction and provides comprehensive error handling with logging.

scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
49-79

Complete Prediction Pipeline

The predict_lap_times() function orchestrates the entire prediction workflow:

Yes

No

Yes

No

Yes

No

input_data (CSV path or DataFrame)

predict_lap_times()

model_path parameter

Step 1: load_lap_prediction_model()

model is None?

Print: Failed to load model

Step 2: validate_lap_data()

df is None?

Print: Data validation failed

Step 3: add_sequential_features()

len(df_seq) == 0?

Print: Failed to create sequential features

Step 4: prepare_features_for_prediction()

Step 5: model.predict(X)

Step 6: format_lap_predictions()

Print: Predictions complete: N rows

return None

return result_df

The pipeline includes comprehensive error handling at each step with informative logging and graceful failure modes.

scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
359-406

Future Lap Prediction

The format_lap_predictions() function generates next lap predictions for strategic planning:

Yes

No

Prediction Results DataFrame

For each DriverNumber

For each Stint

driver_stint_data.iloc[-1]

Create next_lap dictionary

Set prediction fields:

DriverNumber: same

Stint: same

LapNumber: last + 1

CompoundID: same

TyreAge: last + 1

Position: same

LapTime: None

PredictedLapTime: same as last

IsNextLapPrediction: True

Append to next_lap_predictions[]

More drivers/stints?

pd.concat([result_df, next_lap_df])

fillna(IsNextLapPrediction=False)

This synthetic next lap prediction uses current race state with incremented tire age, providing strategists with immediate next-lap performance estimates.

scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
318-350

Integration with Strategy Engine

The lap time predictions are a critical input to the F1 Strategy Engine, which uses them to evaluate potential strategy options:

Strategy Output

Expert System

Lap Time Prediction System

XGBoost Model

Lap Time Predictions

Next Lap Estimates

TelemetryFact Creation

F1LapTimeRules

F1CompleteStrategyEngine

Strategy Recommendations

Lap Time Visualization

The predictions flow into the expert system as facts, where they are processed by rule-based components to generate strategic recommendations.

scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
405-406

Implementation Structure
Main Training Notebook

The scripts/lap_prediction.ipynb notebook provides the complete training and evaluation pipeline:

Data Loading: Uses load_all_data() to process Spain 2023 Grand Prix data from parquet files
Feature Engineering: Creates sequential features with 5-lap windows for time-series analysis
Model Training: Implements XGBoost with GridSearchCV for hyperparameter optimization
Evaluation: Generates comprehensive performance metrics and visualizations
Model Persistence: Saves trained model to outputs/week3/xgb_sequential_model.pkl
Modular Prediction Interface

The N00_model_lap_prediction.py module provides production-ready prediction capabilities:

Function	Purpose	Key Parameters
load_lap_prediction_model()	Load trained XGBoost model	model_path (optional)
validate_lap_data()	Validate input telemetry data	input_data (CSV path or DataFrame)
add_sequential_features()	Create time-series features	df (validated DataFrame)
prepare_features_for_prediction()	Align features with model	df, feature_names
format_lap_predictions()	Structure prediction output	df, predictions array
predict_lap_times()	Complete prediction pipeline	input_data, model_path, include_next_lap
Compound Mapping Constants
compound_colors = {1: 'red', 2: 'yellow', 3: 'gray', 4: 'green', 5: 'blue'}
compound_names = {1: 'SOFT', 2: 'MEDIUM', 3: 'HARD', 4: 'INTERMEDIATE', 5: 'WET'}

scripts/lap_prediction.ipynb
7-16
 
scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
31-46
 
scripts/ML_tyre_pred/ML_utils/N00_model_lap_prediction.py
359-406

Performance and Limitations
Model Accuracy

The XGBoost model achieves strong performance metrics:

Mean Absolute Error (MAE): 0.09 seconds
Handles various tire compounds and track conditions reliably
Limitations
Requires at least two previous laps to generate sequential features
Performance may degrade in highly unusual race conditions
Dependent on the quality and completeness of telemetry data

scripts/lap_prediction.ipynb
15-16

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Lap Time Prediction
Purpose and Scope
System Overview
Data Pipeline
Data Sources
Data Validation and Processing
Model Architecture
XGBoost Model
Feature Engineering
Core Features
Sequential Features (Generated)
Feature Processing Details
Prediction Process
Model Loading and Initialization
Complete Prediction Pipeline
Future Lap Prediction
Integration with Strategy Engine
Implementation Structure
Main Training Notebook
Modular Prediction Interface
Compound Mapping Constants
Performance and Limitations
Model Accuracy
Limitations
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Tire Degradation Modeling | {#3-2-tire-degradation-modeling}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Tire Degradation Modeling
This document details the tire degradation modeling subsystem of the F1 Strategy Manager. The system uses LSTM and TCN (Temporal Convolutional Network) models to predict how tire performance deteriorates over successive laps in a Formula 1 race. This capability is critical for optimal pit stop strategy planning and feeds directly into the expert system's rule engine.

The system implements sequence-based machine learning models that use 5-lap windows to predict degradation patterns for the next 3-5 laps, with fuel-adjusted metrics to isolate true tire degradation from fuel load effects.

For information about how these predictions are used in strategy decisions, see Degradation Rules.

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
7-42

Core Concepts
Tire Degradation in Formula 1

Tire degradation in Formula 1 racing refers to the progressive loss of tire performance over the course of a stint. This degradation is reflected in increasing lap times as tires wear out. The degradation pattern is not strictly linear and depends on multiple factors:

Tire compound (Soft=1, Medium=2, Hard=3)
Track conditions (temperature, surface)
Driving style
Fuel load

The system models this complex relationship using sequence-based machine learning techniques (LSTM and TCN) that can capture non-linear patterns in sequential lap data.

Implementation Approach

The tire degradation prediction system implements the following approach:

Sequence Length: 5 laps (input) → predict next 3-5 laps
Features: Tire age, compound, lap time trends, fuel load
Target: Derived degradation metric or direct lap time prediction
Models: LSTM network for primary predictions, XGBoost with quantile regression for uncertainty estimation

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
24-36

Compound Mappings

The system uses standardized compound mappings defined in the utility module:

CompoundID	Compound Name	Color Coding
1	SOFT	red
2	MEDIUM	yellow
3	HARD	gray
4	INTERMEDIATE	green
5	WET	blue

scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py
8-19

Fuel Effect Adjustment

A key aspect of accurate tire degradation modeling is isolating the tire effect from the fuel effect. As cars burn fuel during a race, they become lighter and therefore faster, which can mask the true tire degradation.

The system uses a constant value of 0.055 seconds per lap (LAP_TIME_IMPROVEMENT_PER_LAP) as the empirical improvement due to fuel burn. This value is added back to the lap times to create "fuel-adjusted" metrics that more accurately reflect the pure tire degradation.

FuelAdjustedLapTime = ActualLapTime + (LapsFromBaseline * 0.055)

scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py
21-97

Data Processing Pipeline

The tire degradation modeling system follows a sophisticated data processing pipeline that transforms raw telemetry data into prediction-ready inputs.

Data Pipeline Diagram
Unsupported markdown: list
Unsupported markdown: list
Unsupported markdown: list
Unsupported markdown: list

Raw Telemetry Data
CSV Files

Load Sequential Data
pd.read_csv()

calculate_fuel_adjusted_metrics()
Fuel effect removal

calculate_degradation_rate()
Rate calculations

Sequential Feature Engineering
Previous lap features, deltas, trends

Plotting Functions
plot_lap_time_deltas()
plot_fuel_adjusted_degradation()

Model-Ready Sequences
5-lap windows

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
464-467
scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py
25-97
scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py
100-135
Required Input Data

The tire degradation model requires specific telemetry data for each lap:

Column Name	Description	Purpose
LapTime	Time taken to complete the lap	Primary performance metric
CompoundID	Tire compound (1=Soft, 2=Medium, 3=Hard)	Determines degradation pattern
TyreAge	Number of laps tire has completed	Primary predictor of degradation
Stint	Current stint number	Tracks tire changes
SpeedI1, SpeedI2, SpeedFL, SpeedST	Speed at various track sectors	Additional performance indicators
FuelLoad	Estimated fuel load (normalized)	Used in fuel adjustment
Position	Current race position	Race context
DriverNumber	Driver's race number	Identifies the driver
LapsSincePitStop	Laps since last pit stop	Alternative tire age metric
DRSUsed	DRS usage indicator	Performance modifier
TeamID	Team identifier	Team-specific patterns

The system also generates derived sequential features including Prev_LapTime, LapTime_Delta, speed deltas, and LapTime_Trend for enhanced predictive capability.

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
464-467

Degradation Metrics Calculation

The calculate_fuel_adjusted_metrics() function calculates several key metrics to quantify tire degradation:

FuelAdjustedLapTime: Actual lap time with fuel effect added back
FuelAdjustedDegAbsolute: Absolute degradation compared to baseline
FuelAdjustedDegPercent: Percentage degradation compared to baseline
DegradationRate: Rate of change in lap time from one lap to the next
Fuel Adjustment Process

Input Data:
LapTime, TyreAge, CompoundID

Establish Baseline:
TyreAge=1 or minimum available

Calculate:
LapsFromBaseline = TyreAge - baseline_tire_age

Calculate Fuel Effect:
FuelEffect = LapsFromBaseline * 0.055

Calculate:
FuelAdjustedLapTime = LapTime + FuelEffect

Calculate Degradation Metrics:
FuelAdjustedDegAbsolute
FuelAdjustedDegPercent

calculate_degradation_rate():
DegradationRate per tire age

Output:
Enhanced data with degradation metrics

scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py
25-135

Sequential Feature Engineering

The system treats tire degradation as a sequential problem using historical lap data. The sequential dataset includes:

Previous lap features: Prev_LapTime, Prev_SpeedI1, Prev_SpeedI2, Prev_SpeedFL, Prev_SpeedST, Prev_TyreAge
Delta features: LapTime_Delta, SpeedI1_Delta, SpeedI2_Delta, SpeedFL_Delta, SpeedST_Delta
Trend features: LapTime_Trend

The approach uses 5-lap windows to predict future degradation patterns for the next 3-5 laps, focusing on capturing both short-term performance changes and longer-term degradation trends.

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
1000-1004

Model Architecture
LSTM and TCN Models

The tire degradation prediction system implements both LSTM (Long Short-Term Memory) and TCN (Temporal Convolutional Network) architectures for capturing temporal patterns in tire degradation data.

LSTM Architecture

Input Sequence
5 laps with features

LSTM Layer 1
hidden_size units

Dropout Layer
regularization

LSTM Layer 2
hidden_size units

Dropout Layer
regularization

Dense Layer
output_size predictions

Output:
Next 3-5 lap predictions

TCN Architecture

Input Sequence
5 laps with features

1D Convolutional Layers
Dilated convolutions

Residual Connections
Skip connections

ReLU Activation
Non-linear transforms

Global Pooling
Temporal aggregation

Dense Layers
Final predictions

Output:
Degradation predictions

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
24-26

Model Implementation Details

The system uses PyTorch for neural network implementation:

LSTM Implementation:

Multi-layer LSTM with dropout regularization
Handles variable sequence lengths
Outputs predictions for multiple future laps

TCN Implementation:

1D convolutional layers with dilated convolutions
Residual connections for gradient flow
Temporal pooling for sequence aggregation

Training Approach:

Sequence length: 5 laps (input) → predict next 3-5 laps
Features include tire age, compound, lap time trends, fuel load
Both direct lap time prediction and derived degradation metrics
Alternative Modeling Approach

The system also implements XGBoost with quantile regression for uncertainty estimation, providing confidence bounds around degradation predictions (10th, 50th, 90th percentiles).

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
24-41

Model Training and Evaluation
Training Process

The system trains both LSTM and TCN models using PyTorch:

Sequential Lap Data
5-lap windows

Data Preprocessing
Normalization & Feature Engineering

LSTM Model Training
PyTorch implementation

TCN Model Training
Temporal convolutions

XGBoost Training
Quantile regression

Model Evaluation
MAE, RMSE metrics

Model Persistence
torch.save() / pickle

Model Outputs Directory

The trained models are saved to ../../outputs/week5/models/ with the following structure:

LSTM models for tire degradation prediction
TCN models for sequence modeling
XGBoost models for uncertainty quantification
Model metadata and training statistics

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
91-92

Visualization and Analysis
Degradation Analysis Functions

The system provides comprehensive visualization capabilities through utility functions:

Tire Degradation Visualization

Tire Degradation Data
fuel-adjusted metrics

plot_lap_time_deltas()
Delta vs tire age by compound

plot_speed_vs_tire_age()
Sector speeds vs tire age

plot_regular_vs_adjusted_degradation()
Comparison of fuel effects

plot_fuel_adjusted_degradation()
Absolute degradation trends

plot_fuel_adjusted_percentage_degradation()
Percentage degradation

plot_degradation_rate()
Rate of degradation

Key Visualization Functions
Function	Purpose	Output
plot_lap_time_deltas()	Shows lap time changes by tire age	Line plots by compound
plot_speed_vs_tire_age()	Sector speed degradation analysis	Speed trends over tire life
plot_regular_vs_adjusted_degradation()	Compares raw vs fuel-adjusted metrics	Side-by-side comparison
plot_fuel_adjusted_degradation()	Pure tire degradation trends	Compound-specific degradation
plot_degradation_rate()	Rate of performance loss	Degradation rate per lap

All plotting functions use compound-specific colors and return matplotlib figures for integration into analysis workflows.

scripts/ML_tyre_pred/ML_utils/N01_tire_prediction.py
138-416

Integration with Strategy Engine

The tire degradation predictions are integrated into the F1 Strategy Engine through degradation facts and rules.

System Integration Diagram

FastF1 Telemetry Data
CSV lap data

calculate_fuel_adjusted_metrics()
calculate_degradation_rate()

LSTM Model
torch.nn.LSTM

TCN Model
1D Convolutions

XGBoost Model
Quantile regression

DegradationFact
Expert system facts

F1StrategyEngine
Experta-based rules

F1DegradationRules
Tire-specific rules

Strategy Recommendations
Pit stop timing

Integration with Expert System

The tire degradation predictions feed into the expert system to trigger rules like:

High Degradation Pit Stop: When degradation exceeds thresholds
Performance Cliff Detection: Detecting imminent severe performance drops
Comparative Strategy Evaluation: Assessing different compound choices

The output includes:

Predicted degradation rates for next 3-5 laps
Uncertainty bounds (10th, 50th, 90th percentiles)
Compound-specific degradation patterns
Fuel-adjusted performance metrics

These predictions serve as input facts for the F1DegradationRules component in the expert system.

scripts/ML_tyre_pred/N01_tire_prediction.ipynb
7-42

Conclusion

The tire degradation modeling subsystem provides crucial strategic intelligence for F1 race strategy. By accurately predicting how tire performance will evolve over future laps, it enables more informed pit stop decisions and compound selections.

Key strengths of the system include:

Fuel-adjusted metrics that isolate true tire degradation
Compound-specific modeling that accounts for different degradation patterns
Ensemble approach that combines general and specialized knowledge
Integration with expert system for actionable strategy recommendations

This module represents a critical component in the F1 Strategy Manager's ability to provide data-driven strategy recommendations.

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Tire Degradation Modeling
Purpose and Scope
Core Concepts
Tire Degradation in Formula 1
Implementation Approach
Compound Mappings
Fuel Effect Adjustment
Data Processing Pipeline
Data Pipeline Diagram
Required Input Data
Degradation Metrics Calculation
Fuel Adjustment Process
Sequential Feature Engineering
Model Architecture
LSTM and TCN Models
LSTM Architecture
TCN Architecture
Model Implementation Details
Alternative Modeling Approach
Model Training and Evaluation
Training Process
Model Outputs Directory
Visualization and Analysis
Degradation Analysis Functions
Tire Degradation Visualization
Key Visualization Functions
Integration with Strategy Engine
System Integration Diagram
Integration with Expert System
Conclusion
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Vision-based Gap Calculation | {#3-3-vision-based-gap-calculation}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Vision-based Gap Calculation
This document covers the computer vision system for detecting Formula 1 cars in video footage and calculating time/distance gaps between vehicles. The system uses YOLO-based object detection to identify and track F1 cars, enabling real-time gap analysis for strategic decision-making.

For information about integrating gap data with strategic rules, see Gap Analysis Rules. For details about the overall machine learning pipeline, see Machine Learning Models.

System Overview

The vision-based gap calculation system processes F1 race video footage to extract structured gap data between competing cars. It combines computer vision techniques with domain-specific knowledge of F1 racing to provide accurate measurements that feed into the broader strategy analysis pipeline.

Core Capabilities
Real-time Car Detection: Uses fine-tuned YOLO models to detect and classify F1 cars by team
Gap Measurement: Calculates both distance (meters) and time (seconds) gaps between consecutive vehicles
Object Tracking: Maintains consistent car identification across video frames
Data Extraction: Exports structured CSV data for integration with the expert system
Interactive Visualization: Provides real-time overlay with gap measurements and team identification

scripts/gap_calculation.ipynb
1-50
 
scripts/YOLO_fine_tune.ipynb
1-30

Architecture Overview

Output Systems

Gap Analysis

Tracking System

Detection Pipeline

Input Sources

F1 Race Video
MP4 Files

YOLO Model Weights
model_anti_alpine.pt
yolo11n.pt

cv2.VideoCapture

Frame Processing
Resize & Normalize

YOLO Model Inference
Car Detection

Object ID Assignment
Track Consistency

Team Classification
Confidence Thresholds

Classification History
Stabilization

calculate_gap()
Distance & Time

Car Dimensions
5.63m Length

300km/h Reference
83.33 m/s

Real-time Visualization
OpenCV Display

CSV Data Export
Structured Gap Data

Expert System
Gap-based Rules

scripts/gap_calculation.ipynb
15-26
 
scripts/gap_calculation.ipynb
346-352
 
scripts/gap_calculation.ipynb
477-754

YOLO Model Configuration

The system uses fine-tuned YOLO models specifically trained for F1 car detection and team classification. The models achieve high accuracy in detecting cars while maintaining real-time performance.

Model Loading and Device Configuration
Configuration	Value	Purpose
DEVICE	'cuda:0' or 'cpu'	GPU acceleration when available
FRAME_WIDTH	1280	Processing resolution for balance of speed/accuracy
CAR_LENGTH_METERS	5.63	Real F1 car length for scale calculation
GAP_DETECTION_THRESHOLD	0.25	Low threshold to maximize car detections

The model weights are loaded from trained checkpoints, with the primary model being model_anti_alpine.pt which provides specialized performance for F1 car detection.

Performance Metrics

Team Classes

Model Architecture

Input Frame
1280x720

YOLOv8 Backbone
Feature Extraction

Feature Pyramid
Multi-scale Detection

Detection Head
10 F1 Teams + Background

Ferrari, Mercedes, Red Bull
McLaren, Aston Martin
Alpine, Williams, Haas
Kick Sauber, Racing Bulls

mAP50: 0.815

Precision: 0.654

Recall: 0.794

Inference: ~36ms/frame

scripts/gap_calculation.ipynb
346-351
 
scripts/gap_calculation.ipynb
381-423
 
scripts/YOLO_fine_tune.ipynb
304-315

Gap Calculation Algorithm

The core gap calculation converts pixel distances between detected cars into real-world measurements using the known dimensions of F1 cars as a scale reference.

Distance and Time Conversion

The calculate_gap() function implements the mathematical conversion from pixel space to physical measurements:

Parameter	Formula	Purpose
Pixel Distance	np.hypot(cx2 - cx1, cy2 - cy1)	Euclidean distance between car centers
Scale Factor	CAR_LENGTH_METERS / avg_width	Pixels-to-meters conversion
Physical Distance	pixel_distance * scale	Distance in meters
Time Gap	physical_distance / 83.33	Time at 300km/h reference speed

The algorithm assumes a reference speed of 300km/h (83.33 m/s) to convert physical distances into strategically relevant time gaps that indicate overtaking opportunities.

Output Metrics

Distance Calculation

Center Calculation

Input Detection

Car 1 Bounding Box
(x1, y1, x2, y2)

Car 2 Bounding Box
(x1, y1, x2, y2)

cx1 = (x1 + x2) / 2
cy1 = (y1 + y2) / 2

cx2 = (x1 + x2) / 2
cy2 = (y1 + y2) / 2

pixel_distance =
sqrt((cx2-cx1)² + (cy2-cy1)²)

avg_width =
((box1_width + box2_width) / 2)

scale = 5.63m / avg_width

distance_meters =
pixel_distance × scale

gap_seconds =
distance_meters / 83.33

scripts/gap_calculation.ipynb
439-461

Object Tracking and Classification

The system maintains consistent object identification across video frames to enable accurate gap tracking over time. This involves both spatial tracking and team classification stabilization.

Tracking Algorithm
Component	Method	Purpose
ID Assignment	Distance-based matching	Link detections across frames
Classification History	Rolling 5-frame buffer	Stabilize team identification
Confidence Thresholds	Team-specific values	Handle model uncertainty
Spatial Tracking	100-pixel proximity threshold	Associate objects between frames

The tracking system uses team-specific confidence thresholds to handle the varying detection reliability across different F1 teams:

class_thresholds = {
    'Williams': 0.90,     # Very high - difficult to classify
    'Alpine': 0.90,       # Very high - model struggles
    'McLaren': 0.30,      # Low - easily detected
    'Red Bull': 0.85,     # High - distinctive livery
    # ... other teams
}

scripts/gap_calculation.ipynb
405-423
 
scripts/gap_calculation.ipynb
557-604

Video Processing Pipeline

The main processing pipeline handles both real-time visualization and batch data extraction through two primary functions: process_video_with_yolo() and extract_gaps_from_video().

Real-time Processing

The real-time pipeline provides interactive visualization with the following capabilities:

Feature	Controls	Functionality
Threshold Adjustment	+ / - keys	Modify detection sensitivity
Video Navigation	d key	Skip forward 10 seconds
Exit Control	q key	Terminate processing
Visual Feedback	Color-coded boxes	Team identification confidence
Batch Data Extraction

The batch processing system samples video at configurable intervals (default 10 seconds) to extract structured gap data:

Output

Data Structure

Processing Loop

Input Configuration

Yes

video_path

sample_interval_seconds = 10

output_csv path

Read video frame

timestamp = frame / fps

Is sample frame?

YOLO inference

Calculate gaps

frame, timestamp
car1_id, car2_id
car1_team, car2_team
distance_meters, gap_seconds

CSV file with
structured gap data

Gap statistics
and summary

scripts/gap_calculation.ipynb
815-1207
 
scripts/gap_calculation.ipynb
1216-1248

Data Output Format

The system exports gap measurements in a structured CSV format designed for integration with the expert system and further analysis.

CSV Schema
Column	Data Type	Description	Example
frame	Integer	Video frame number	1245
timestamp	Float	Time in seconds from video start	62.25
car1_id	Integer	Unique identifier for leading car	3
car2_id	Integer	Unique identifier for following car	7
car1_team	String	Team name or "F1 Car" if uncertain	"Ferrari"
car2_team	String	Team name or "F1 Car" if uncertain	"Mercedes"
distance_meters	Float	Physical gap in meters	45.2
gap_seconds	Float	Time gap at 300km/h	0.54
Integration Points

The CSV output integrates with the broader F1 Strategy Manager system through several pathways:

Expert System Facts: Gap data transforms into GapFact objects for rule evaluation
Strategic Analysis: Time gaps inform undercut/overcut opportunity detection
Dashboard Visualization: Real-time gap trends in the Streamlit interface
Historical Analysis: Long-term gap pattern analysis for strategy optimization

scripts/gap_calculation.ipynb
1272-1299
 
scripts/gap_calculation.ipynb
1185-1207

Performance Characteristics

The system achieves real-time processing performance suitable for live race analysis while maintaining accuracy for strategic decision-making.

Computational Requirements
Metric	GPU (CUDA)	CPU Only	Notes
Inference Time	~36ms/frame	~150ms/frame	YOLOv8 model performance
Processing FPS	~25-30 FPS	~6-8 FPS	Including visualization overhead
Memory Usage	~2GB VRAM	~1GB RAM	Model and frame buffers
Detection Accuracy	mAP50: 0.815	Same	Model-dependent, not hardware
Accuracy Metrics

The YOLO model performance varies significantly by F1 team due to livery distinctiveness:

Team	mAP50	Precision	Recall	Notes
Haas	0.995	High	High	Distinctive white livery
Racing Bulls	0.995	High	High	Clear visual features
Mercedes	0.995	High	High	Silver distinctive
McLaren	0.775	Medium	Medium	Orange/blue challenging
Alpine	0.811	Medium	High	Blue sometimes confused
Williams	0.450	Low	High	Most challenging to classify

scripts/YOLO_fine_tune.ipynb
304-320
 
scripts/gap_calculation.ipynb
702-706

Configuration and Deployment

The system provides flexible configuration options for different deployment scenarios, from development testing to production race analysis.

Key Configuration Parameters
# Detection sensitivity
GAP_DETECTION_THRESHOLD = 0.25  # Low for maximum car detection

# Visual processing
FRAME_WIDTH = 1280              # Balance of speed and accuracy
class_colors = {                # Team-specific visualization
    'Ferrari': (0, 0, 255),     # Red in BGR format
    'Mercedes': (200, 200, 200), # Silver
    # ... other teams
}

# Physical constants
CAR_LENGTH_METERS = 5.63        # F1 car reference dimension
speed_mps = 83.33               # 300km/h reference speed
Deployment Considerations
GPU Acceleration: Strongly recommended for real-time processing
Model Weights: Requires access to trained YOLO checkpoint files
Video Input: Supports standard MP4 formats with configurable resolution
Output Storage: Configurable CSV export with automatic directory creation

scripts/gap_calculation.ipynb
381-402
 
scripts/gap_calculation.ipynb
1190-1200

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Vision-based Gap Calculation
System Overview
Core Capabilities
Architecture Overview
YOLO Model Configuration
Model Loading and Device Configuration
Gap Calculation Algorithm
Distance and Time Conversion
Object Tracking and Classification
Tracking Algorithm
Video Processing Pipeline
Real-time Processing
Batch Data Extraction
Data Output Format
CSV Schema
Integration Points
Performance Characteristics
Computational Requirements
Accuracy Metrics
Configuration and Deployment
Key Configuration Parameters
Deployment Considerations
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## NLP Pipeline | {#4-nlp-pipeline}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
NLP Pipeline
The NLP Pipeline is a comprehensive natural language processing system designed to analyze Formula 1 team radio communications. It transforms raw radio messages (text or audio) into structured data containing sentiment, intent, and named entities that can be consumed by the F1 strategy decision engine.

For information about the Expert System that consumes NLP pipeline outputs, see Expert System. For details about radio data collection and preprocessing, see Developer Guide.

System Architecture

The NLP Pipeline implements a four-stage processing workflow that converts unstructured radio communications into structured JSON data:

Configuration

CONFIG Dictionary

sentiment_model_path
intent_model_path
ner_model_path

sentiment_labels
intent_labels
entity_mapping

Model Loading

load_sentiment_model()

load_intent_model()

load_bert_ner_model()

Audio Files (.mp3)

transcribe_audio()

Text Messages

predict_sentiment()

predict_intent()

analyze_f1_radio()

Structured JSON Output

NLP Pipeline Architecture

The system uses three specialized transformer models that process radio messages sequentially, with a unified configuration system managing model paths and label mappings.

scripts/NLP_radio_processing/N06_model_merging.ipynb
82-118
 
scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
82-118

Model Components and Data Flow

Output Processing

Model Inference

Input Processing

Radio Message Text

RobertaTokenizer

RobertaTokenizer

BertTokenizer

RobertaForSequenceClassification
(sentiment)

RobertaForSequenceClassification
(intent)

BertForTokenClassification
(NER)

Sentiment:
positive|neutral|negative

Intent:
INFORMATION|PROBLEM|ORDER
WARNING|QUESTION

Entities:
ACTION|SITUATION|INCIDENT
STRATEGY_INSTRUCTION|etc.

analyze_radio_message()

Model Processing Workflow

Each model processes the same input text independently using different tokenizers and architectures, producing complementary analysis outputs that are combined into structured JSON.

scripts/NLP_radio_processing/N06_model_merging.ipynb
125-258
 
scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
125-258

Audio Transcription

The pipeline supports direct audio input through Whisper-based transcription:

Component	Implementation	Purpose
Model	Whisper "turbo"	Convert MP3 radio files to text
Function	transcribe_audio()	Audio processing entry point
Input Format	MP3 files	Team radio recordings
Output	Raw text string	Transcribed message content

The transcribe_audio() function loads the Whisper model and processes audio files to extract text for downstream NLP analysis.

scripts/NLP_radio_processing/N06_model_merging.ipynb
678-700
 
scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
413-431

Sentiment Analysis

Sentiment analysis uses a fine-tuned RoBERTa-base model to classify radio message emotional tone:

Model Configuration
Base Model: roberta-base
Training Data: 530 labeled F1 radio messages
Classes: positive (0), neutral (1), negative (2)
Performance: 87.50% test accuracy, 87.46% weighted F1-score
Implementation Details

The predict_sentiment() function tokenizes input text with a maximum length of 128 tokens and returns predictions with confidence scores.

Label Mapping

0: positive

1: neutral

2: negative

Radio Message

tokenizer(text, max_length=128)

model(input_ids, attention_mask)

torch.nn.functional.softmax()

sentiment + confidence

Sentiment Analysis Processing Flow

scripts/NLP_radio_processing/N06_model_merging.ipynb
244-289
 
scripts/NLP_radio_processing/NLP_utils/N03_bert_sentiment.py
917-939

Intent Classification

Intent classification identifies the purpose of radio communications using a fine-tuned RoBERTa-large model:

Intent Categories
Intent	Description	Example
INFORMATION	Factual updates about race conditions	"Hamilton is 2 seconds behind"
PROBLEM	Driver-reported issues	"Losing grip on the rear"
ORDER	Direct instructions requiring action	"Box this lap"
WARNING	Alerts about potential issues	"Watch your fuel consumption"
QUESTION	Queries requiring driver input	"How are the tyres feeling?"
Implementation

The predict_intent() function uses the same tokenization approach as sentiment analysis but with RoBERTa-large for improved contextual understanding of F1-specific terminology.

scripts/NLP_radio_processing/N04_radio_info.ipynb
15-26
 
scripts/NLP_radio_processing/N06_model_merging.ipynb
295-340

Named Entity Recognition

The NER system extracts F1-specific entities using a fine-tuned BERT-large model with BIO tagging:

Entity Types
Entity	Description	Example Phrases
ACTION	Direct commands or actions	"follow my instruction"
SITUATION	Racing context descriptions	"yellows in turn 7"
INCIDENT	Accidents or on-track events	"Ferrari in the wall"
STRATEGY_INSTRUCTION	Strategic directives	"Plan B"
POSITION_CHANGE	References to overtakes	"Hamilton catching up"
PIT_CALL	Specific pit stop calls	"Box this lap"
TRACK_CONDITION	Track state mentions	"DRS enabled"
TECHNICAL_ISSUE	Mechanical problems	"brake failure"
WEATHER	Weather conditions	"rain incoming"
BIO Tagging Format

The system converts character-level entity spans to token-level BIO (Beginning-Inside-Outside) format:

BIO Format

B-ENTITY: Beginning

I-ENTITY: Inside

O: Outside

Character-level Entity Spans

create_ner_tags()

BIO Tagged Tokens

F1RadioNERDataset

BertForTokenClassification

analyze_f1_radio()

NER Processing Pipeline

scripts/NLP_radio_processing/N05_ner_models.ipynb
336-366
 
scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py
208-246

Integrated Pipeline

The analyze_radio_message() function orchestrates all three models to produce comprehensive analysis:

Processing Flow
Model Loading: Load all three pre-trained models using configuration paths
Parallel Processing: Execute sentiment, intent, and NER analysis independently
Result Aggregation: Combine outputs into structured JSON format
File Output: Save timestamped analysis results
JSON Output Format
{
  "message": "Box this lap for softs, Hamilton is catching up",
  "analysis": {
    "sentiment": "neutral",
    "intent": "ORDER",
    "entities": {
      "action": ["Box this lap"],
      "situation": ["Hamilton is catching up"]
    }
  }
}
Configuration Management

The CONFIG dictionary centralizes model paths, label mappings, and entity configurations:

Configuration Key	Purpose	Example Value
sentiment_model_path	Sentiment model location	"../../outputs/week4/models/best_roberta_sentiment_model.pt"
intent_model_path	Intent model location	"../../outputs/week4/models/best_roberta_large_intent_model.pt"
ner_model_path	NER model location	"../../outputs/week4/models/best_focused_bert_model.pt"
sentiment_labels	Sentiment class names	["positive", "negative", "neutral"]
intent_labels	Intent class names	["INFORMATION", "PROBLEM", "ORDER", "WARNING", "QUESTION"]
entity_mapping	BIO tag to entity mapping	{"B-ACTION": "action", "I-ACTION": "action", ...}

scripts/NLP_radio_processing/N06_model_merging.ipynb
343-410
 
scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
82-118

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
NLP Pipeline
System Architecture
Model Components and Data Flow
Audio Transcription
Sentiment Analysis
Model Configuration
Implementation Details
Intent Classification
Intent Categories
Implementation
Named Entity Recognition
Entity Types
BIO Tagging Format
Integrated Pipeline
Processing Flow
JSON Output Format
Configuration Management
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Radio Transcription | {#4-1-radio-transcription}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Radio Transcription
This document provides a technical overview of the Radio Transcription component within the F1 Strategy Manager's NLP pipeline. The system is responsible for converting Formula 1 team radio audio messages into text transcriptions, which serve as the foundation for downstream NLP analysis including sentiment analysis, intent classification, and named entity recognition (for more information on these components, see Sentiment and Intent Analysis and Named Entity Recognition).

The radio transcription module processes raw audio files from race communications and produces structured text data that becomes a critical input for the strategy engine's radio-based rules.

scripts/NLP_radio_processing/N01_radio_transcription.ipynb
1-1741

System Architecture

The radio transcription system processes audio files extracted by the data extraction pipeline and transforms them into structured text data for downstream NLP analysis. The system leverages OpenAI's Whisper speech recognition model to handle the challenges of F1 team radio communications including background noise, varying accents, and radio transmission quality.

Transcription Pipeline Architecture

Output Files

Processing Libraries

N01_radio_transcription.ipynb

Data Input

f1-strategy/data/audio/driver_*/
.mp3 Files from OpenF1 API

load_audio_files()
Directory Traversal

transcribe_audio_files()
Whisper Processing

whisper.load_model()
Model: turbo/medium/small

librosa.load()
16kHz Audio Loading

torch.cuda.is_available()
GPU Detection

outputs/week4/radios_raw.csv
Structured Transcriptions

Integration with NLP Pipeline

NLP Analysis

Data Preparation

Radio Transcription

Data Extraction

extract_radios.ipynb
OpenF1 API → MP3 Files

N01_radio_transcription.ipynb
Whisper → radios_raw.csv

N00_data_labeling.ipynb
Manual Labeling → Clean Dataset

N02_sentiment_analysis.ipynb
RoBERTa Models

N03_ner_analysis.ipynb
BERT NER

Intent Classification
Pipeline Integration

scripts/NLP_radio_processing/N01_radio_transcription.ipynb
92-139
 
scripts/NLP_radio_processing/N01_radio_transcription.ipynb
196-251
 
scripts/data_extraction/extract_radios.ipynb
95-119

Audio File Management

The transcription process begins with loading and organizing audio files from a directory structure. The system is designed to work with F1 team radio files organized by driver.

File Loading Implementation

The load_audio_files() function in 
scripts/NLP_radio_processing/N01_radio_transcription.ipynb
92-139
 systematically processes the directory structure created by the data extraction pipeline.

Directory Structure Processing

load_audio_files() Processing

Audio Directory Structure

f1-strategy/data/audio/

driver_(1,)/
Max Verstappen

driver_(11,)/
Sergio Perez

driver_(N,)/
Other Drivers

*.mp3 files

*.mp3 files

*.mp3 files

glob.glob(driver_*)
Directory Discovery

driver_num = basename.replace()
Number Extraction

glob.glob(*.mp3, *.wav, *.m4a, *.ogg)
Multi-format Support

audio_files.append({
driver, file_path, filename})

Audio File Metadata Structure

The function returns a list of dictionaries with this exact structure:

driver: Driver number extracted from directory name using os.path.basename(driver_dir).replace('driver_(', '').replace(',)', '')
file_path: Full path to audio file for librosa.load()
filename: Base filename for tracking and output naming

This metadata structure enables systematic batch processing while maintaining traceability between transcriptions and their audio sources.

scripts/NLP_radio_processing/N01_radio_transcription.ipynb
92-139

Whisper Transcription Process
Model Selection

The system uses OpenAI's Whisper model for audio transcription. The implementation allows for different model sizes to be selected based on available computational resources and accuracy requirements.

Model	Size (GB)	Parameters	VRAM Required	Speed	Use Case
tiny	~0.07 GB	39M	~1 GB	Fastest	Quick testing, resource-constrained environments
base	~0.14 GB	74M	~1.5 GB	Very Fast	Basic transcription needs
small	~0.46 GB	244M	~2.5 GB	Fast	Better accuracy with reasonable resources
medium	~1.5 GB	769M	~5 GB	Moderate	Good accuracy-resource balance
turbo	~2.9 GB	809M	~6 GB	~8x faster than large	Optimized performance, preferred for this system
large-v1	~2.9 GB	1550M	~10 GB	Slow	Highest accuracy, resource intensive
large-v2	~2.9 GB	1550M	~12 GB	Slow	Latest high-accuracy model

For the F1 Strategy Manager's implementation, the turbo model is used as the primary choice, optimizing for both accuracy and speed with consideration for typical GPU memory constraints.

scripts/NLP_radio_processing/N01_radio_transcription.ipynb
59-74

Transcription Process
Transcription Implementation Details

The transcribe_audio_files() function in 
scripts/NLP_radio_processing/N01_radio_transcription.ipynb
196-251
 implements the core transcription logic with specific parameter configurations.

Transcription Workflow
"df.to_csv(output_csv, index=False)"
"pd.DataFrame(results)"
"results.append({driver, filename, file_path, text, duration})"
"' '.join([segment['text'].strip() for segment in result['segments']])"
"model.transcribe(audio, task='transcribe', language='en', fp16=torch.cuda.is_available())"
"librosa.get_duration(y=audio, sr=sr)"
"librosa.load(file_path, sr=16000, mono=True)"
"audio_files list"
"df.to_csv(output_csv, index=False)"
"pd.DataFrame(results)"
"results.append({driver, filename, file_path, text, duration})"
"' '.join([segment['text'].strip() for segment in result['segments']])"
"model.transcribe(audio, task='transcribe', language='en', fp16=torch.cuda.is_available())"
"librosa.get_duration(y=audio, sr=sr)"
"librosa.load(file_path, sr=16000, mono=True)"
"audio_files list"
Process each audio file
Calculate duration
Pass audio array
Extract segments
Combine full text
Build results list
Export structured data
Key Implementation Parameters
Parameter	Value	Purpose
sr=16000	16kHz sampling rate	Whisper's expected input format
mono=True	Single channel audio	Reduces processing complexity
task="transcribe"	Transcription mode	As opposed to translation
language="en"	English language	F1 radio communications language
fp16=torch.cuda.is_available()	Half-precision when GPU available	Memory optimization
Output CSV Structure

The transcribe_audio_files() function produces a CSV with these exact columns:

driver: Driver number from directory structure
filename: Original MP3 filename for tracking
file_path: Full path for audio source reference
text: Combined transcription from all Whisper segments
duration: Audio length in seconds from librosa.get_duration()

This structured output becomes the input for N00_data_labeling.ipynb where post-race messages are filtered and sentiment labels are applied.

scripts/NLP_radio_processing/N01_radio_transcription.ipynb
196-251
 
scripts/NLP_radio_processing/N01_radio_transcription.ipynb
217-235

Performance Optimizations
GPU Acceleration

The system is designed to utilize GPU acceleration through PyTorch's CUDA support. Before processing, it verifies CUDA availability and selects the appropriate device.

# CUDA verification code
if torch.cuda.is_available():
    gpu_name = torch.cuda.get_device_name(0)
    print(f"✅ GPU available: {gpu_name}")
    print(f"CUDA version: {torch.version.cuda}")
    use_gpu = True
else:
    print("❌ No GPU detected. Using CPU (will be much slower)")
    use_gpu = False
Mixed Precision

To optimize GPU memory usage, the system employs FP16 (half-precision) when running on GPU. This is implemented via the fp16=torch.cuda.is_available() parameter in the Whisper transcription call, which:

Reduces VRAM requirements by approximately 50%
Speeds up computation with minimal impact on transcription quality
Allows for larger batch sizes or models on the same hardware

scripts/NLP_radio_processing/N01_radio_transcription.ipynb
313-326
 
scripts/NLP_radio_processing/N01_radio_transcription.ipynb
223

Output Format and Integration
Transcription Output Structure

The transcribe_audio_files() function outputs to outputs/week4/radios_raw.csv with this exact structure:

Column	Data Type	Source	Example
driver	int	Directory name parsing	1 (Max Verstappen)
filename	string	Original MP3 file	driver_(1,)_belgium_radio_39.mp3
file_path	string	Full file path	../../f1-strategy/data/audio/driver_(1,)/...
text	string	Whisper transcription	"So don't forget Max, use your head please..."
duration	float	librosa.get_duration()	15.168 seconds
Data Flow Through NLP Pipeline

Expert System Integration

NLP Analysis Stage

Data Preparation Stage

Transcription Stage

684 MP3 Files
(6 Grand Prix)

N01_radio_transcription.ipynb
whisper.load_model('turbo')

outputs/week4/radios_raw.csv
684 transcribed messages

N00_data_labeling.ipynb
Post-race message filtering

Manual sentiment labeling
530 clean messages

radio_labeled_data.csv
Sentiment labels applied

RoBERTa sentiment model
Positive/Negative/Neutral

BERT NER model
F1-specific entities

Intent classification
Strategy-relevant intents

RadioFact instances
Structured radio data

F1RadioRules engine
Strategy recommendations

Integration with Expert System

The transcribed radio data eventually becomes RadioFact instances in the expert system, containing:

sentiment: Emotional tone classification
intent: Strategic intent detection
entities: F1-specific named entities
driver_number: Source driver identification
message_text: Original transcribed text

These facts trigger rules in the F1RadioRules engine for weather adjustments, incident reactions, and grip issue responses.

scripts/NLP_radio_processing/N01_radio_transcription.ipynb
244-248
 
scripts/NLP_radio_processing/N00_data_labeling.ipynb
232-238
 
scripts/data_extraction/extract_radios.ipynb
78-85

Limitations and Future Enhancements

The current implementation has several limitations and potential areas for improvement:

Audio Quality Variations: F1 team radios often contain background noise, engine sounds, and transmission artifacts that can impact transcription quality.

Terminology and Jargon: Specialized F1 terminology may not be well-represented in the base Whisper model's training data.

Processing Time: Transcribing large volumes of audio files can be time-consuming, especially without GPU acceleration.

Potential enhancements could include:

Fine-tuning the Whisper model on F1-specific audio data
Implementing post-processing to correct common F1 terminology errors
Adding batch processing for parallel transcription of multiple files
Creating a custom vocabulary for F1-specific terms and driver/team names

scripts/NLP_radio_processing/N01_radio_transcription.ipynb
1-1741

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Radio Transcription
Purpose and Scope
System Architecture
Transcription Pipeline Architecture
Integration with NLP Pipeline
Audio File Management
File Loading Implementation
Directory Structure Processing
Audio File Metadata Structure
Whisper Transcription Process
Model Selection
Transcription Process
Transcription Implementation Details
Transcription Workflow
Key Implementation Parameters
Output CSV Structure
Performance Optimizations
GPU Acceleration
Mixed Precision
Output Format and Integration
Transcription Output Structure
Data Flow Through NLP Pipeline
Integration with Expert System
Limitations and Future Enhancements
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Sentiment and Intent Analysis | {#4-2-sentiment-and-intent-analysis}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Sentiment and Intent Analysis
This page explains the sentiment analysis system for F1 team radio communications, focusing on the RoBERTa-based model implementation and its comparison to VADER baseline analysis. The system classifies radio messages into sentiment categories to provide emotional context for strategic decision-making. For information about the full NLP pipeline including radio transcription and named entity recognition, see NLP Pipeline.

Overview

The sentiment analysis system processes F1 team radio messages to classify their emotional tone, providing context for strategic decision-making. The implementation compares a fine-tuned RoBERTa-base model against VADER baseline analysis to determine the most effective approach for motorsport communications.

Sentiment Analysis Pipeline

Sentiment Analysis Comparison

Raw Radio Message

VADER Sentiment
(Baseline)

RoBERTa-base
(Fine-tuned)

VADER Results
(pos/neu/neg scores)

RoBERTa Classification
(positive/neutral/negative)

Performance Comparison

Expert System Integration

scripts/NLP_radio_processing/N02_sentiment_analysis_vader.ipynb
257-266
scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
166-175
RoBERTa Sentiment Model

The system implements a fine-tuned RoBERTa-base model for classifying F1 radio messages into three sentiment categories. RoBERTa was selected for its superior contextual understanding and improved training methodology compared to BERT.

Model Architecture and Implementation

Label Mapping

positive: 0

neutral: 1

negative: 2

RoBERTaForSequenceClassification

radio_message

RobertaTokenizer.from_pretrained
('roberta-base')

input_ids, attention_mask

RobertaForSequenceClassification
(num_labels=3)

logits

CrossEntropyLoss
(with class_weights)

loss.backward()

The model uses RobertaForSequenceClassification with 3 output classes and implements class weighting to handle dataset imbalance.

scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
166-175
scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
284-292
Dataset and Training Configuration
Dataset Distribution

The model was trained on 530 manually labeled F1 radio messages from radio_labeled_data.csv:

Sentiment	Label	Count	Percentage
Positive	0	50	9.4%
Neutral	1	379	71.5%
Negative	2	101	19.1%

scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
249-261
Training Process

Training Setup

AdamW optimizer
(lr=2e-5, weight_decay=0.01)

get_linear_schedule_with_warmup
(warmup_steps=0)

CrossEntropyLoss
(class_weights)

Model Configuration

RobertaTokenizer
(max_length=128)

TensorDataset
(input_ids, attention_mask, labels)

DataLoader
(batch_size=16)

Data Preparation

radio_labeled_data.csv
(530 samples)

train_test_split
(test_size=0.3, stratify=labels)

train: 371 samples
val: 79 samples
test: 80 samples

Key training parameters:

Epochs: 6
Learning rate: 2e-5
Batch size: 16
Max sequence length: 128 tokens
Class weights: [3.5333, 0.4667, 1.7418] for [positive, neutral, negative]

scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
321-336
scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
654-658
scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
792-805
Training Loop Implementation

The training process implements class-weighted loss and validation monitoring:

Validation Loop

model.eval()

torch.no_grad()

flat_accuracy(predictions, labels)

Training Epoch Loop

model.train()

for batch in train_dataloader

b_input_ids, b_attention_mask, b_labels

model.zero_grad()

outputs = model(b_input_ids, attention_mask)

loss = loss_fn(logits, b_labels)

loss.backward()

torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)

optimizer.step()

scheduler.step()

The training uses gradient clipping and implements class weights through compute_class_weight('balanced') to address dataset imbalance.

scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
885-942
scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
708-716
VADER Baseline Analysis

The system implements VADER (Valence Aware Dictionary and sEntiment Reasoner) as a baseline comparison for the RoBERTa model. VADER provides rule-based sentiment analysis optimized for social media text.

VADER Implementation

SentimentIntensityAnalyzer

radio_message

sid.polarity_scores(text)

{'neg': score, 'neu': score, 'pos': score, 'compound': score}

categorize_sentiment(compound)

positive: compound >= 0.05
neutral: -0.05 < compound < 0.05
negative: compound <= -0.05

The get_sentiment_scores() function handles edge cases for empty or null radio messages, returning zero scores for invalid inputs.

scripts/NLP_radio_processing/N02_sentiment_analysis_vader.ipynb
257-266
scripts/NLP_radio_processing/N02_sentiment_analysis_vader.ipynb
324-331
VADER Results Analysis

VADER analysis of the F1 radio dataset revealed significant limitations for motorsport communications:

Sentiment	Count	Percentage
Positive	231	43.67%
Neutral	175	33.08%
Negative	123	23.25%
VADER Limitations in F1 Context

Key observations from VADER analysis indicate domain-specific challenges:

Overestimation of Positive Sentiment: 43.67% positive classification seems high for primarily technical communications
Misclassification of Technical Terms: Racing terminology like "push now" registers as positive encouragement rather than neutral instruction
Context Insensitivity: Acknowledgments like "copy that, understood" classified as positive instead of neutral

These limitations motivated the development of the domain-specific RoBERTa model for more accurate F1 radio sentiment analysis.

scripts/NLP_radio_processing/N02_sentiment_analysis_vader.ipynb
585-591
scripts/NLP_radio_processing/N02_sentiment_analysis_vader.ipynb
598-617
Model Performance and Comparison
Training Metrics

The RoBERTa sentiment model demonstrates effective learning with decreasing training loss over epochs:

Epoch	Training Loss
1/6	1.1074
2/6	1.0646
3/6	0.8629
4/6	0.5280
5/6	0.3271
6/6	0.2314

The model shows consistent improvement with training loss decreasing from 1.1074 to 0.2314, indicating successful adaptation to F1 radio communication patterns.

scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
858-880
Model Architecture Comparison

RoBERTa (Fine-tuned)

VADER (Baseline)

Rule-based lexicon

Sentiment intensity scores

Compound score thresholding

pos/neu/neg classification

Pre-trained roberta-base

Domain-specific fine-tuning

Contextual embeddings

Classification head with softmax

Performance Comparison

The RoBERTa approach provides contextual understanding of F1-specific terminology, while VADER relies on general sentiment lexicons that may misinterpret technical racing communications.

scripts/NLP_radio_processing/N03_bert_sentiment.ipynb
23-98
scripts/NLP_radio_processing/N02_sentiment_analysis_vader.ipynb
11-40
Integration with Strategy Engine

The sentiment and intent analysis system feeds directly into the F1 Strategy Engine, providing critical context for strategic decision-making during races.

Expert System

NLP Pipeline

Data Sources

Radio Transcription
(Whisper)

Telemetry Data
(FastF1 API)

Gap Data
(YOLO Vision)

Sentiment Analysis
(RoBERTa-base)

Intent Classification
(RoBERTa-large)

Named Entity Recognition
(BERT-large)

RadioAnalysisPipeline

RadioFact

TelemetryFact

GapFact

F1RadioRules

F1LapTimeRules

F1GapRules

F1CompleteStrategyEngine

Strategy Recommendations

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
436-476
Key Use Cases

Radio analysis enhances strategic decision-making in several key ways:

Driver Mood Detection: Sentiment analysis identifies driver stress or confidence levels, allowing appropriate strategy adjustments

Action Prioritization: Intent classification distinguishes between urgent orders and routine information

Information Extraction: Entity recognition pulls out specific information like track conditions or technical issues

Competitor Intelligence: Analysis of team radio from other drivers can reveal strategy intentions

scripts/NLP_radio_processing/NLP_utils/N04_radio_info.py
15-35
Model Loading and Inference

The system defines utility functions to load and run inference with the trained models:

Model Loading

The load_sentiment_model(), load_intent_model(), and load_bert_ner_model() functions handle model loading with appropriate configurations:

load_sentiment_model()

Load RoBERTa-base Tokenizer

Initialize Model with 3 Classes

Load Trained Weights

Move to GPU/CPU

Return Model + Tokenizer

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
125-162
scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
169-206
scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
213-238
Prediction Process

The overall prediction process is streamlined through the analyze_radio_message() function:

analyze_radio_message(radio_message)

Load All Models

Get Sentiment Prediction

Get Intent Prediction

Get NER Entities

Structure as JSON

Save to File

Return Filename

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
343-411
Audio Transcription Integration

For live audio feeds, the system can directly transcribe radio messages using Whisper before performing analysis:

Audio File

transcribe_audio()

Whisper Turbo Model

Transcribed Text

analyze_radio_message()

Structured JSON

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
413-432

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Sentiment and Intent Analysis
Overview
Sentiment Analysis Pipeline
RoBERTa Sentiment Model
Model Architecture and Implementation
Dataset and Training Configuration
Dataset Distribution
Training Process
Training Loop Implementation
VADER Baseline Analysis
VADER Implementation
VADER Results Analysis
VADER Limitations in F1 Context
Model Performance and Comparison
Training Metrics
Model Architecture Comparison
Integration with Strategy Engine
Key Use Cases
Model Loading and Inference
Model Loading
Prediction Process
Audio Transcription Integration
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Named Entity Recognition | {#4-3-named-entity-recognition}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Named Entity Recognition
The Named Entity Recognition (NER) system extracts structured F1-specific entities from team radio communications to support strategic decision-making. This system identifies and classifies racing-specific terms, actions, and situations mentioned in radio messages between drivers and race engineers.

For information about sentiment analysis and intent classification of radio messages, see Sentiment and Intent Analysis. For the complete integrated NLP pipeline, see Integrated NLP Pipeline.

System Architecture

The NER system operates as a token classification pipeline that processes F1 radio messages and identifies domain-specific entities using BERT-based transformer models.

Integration

Entity Extraction

Model Architecture

Input Processing

Radio Message Text

BERT Tokenizer

BIO Tag Conversion

BertForTokenClassification

Classification Head (19 labels)

Entity Decoder

F1-Specific Entities

analyze_radio_message()

Structured JSON Output

NER System Data Flow

scripts/NLP_radio_processing/N05_ner_models.ipynb
1-100
 
scripts/NLP_radio_processing/N06_model_merging.ipynb
280-305

F1-Specific Entity Types

The system recognizes nine specialized entity types tailored for Formula 1 racing contexts:

Entity Type	Description	Example Phrases
ACTION	Direct commands or actions	"Box this lap", "Push now", "Keep to your protocol"
SITUATION	Racing context descriptions	"We've got yellows in turn 7", "Expecting aborted start"
INCIDENT	Accidents or on-track events	"Ferrari in the wall", "Charles stopped"
STRATEGY_INSTRUCTION	Strategic directives	"Plan B", "Target plus 5 on tyre management"
POSITION_CHANGE	Overtakes or position references	"Hamilton is catching up", "You're P4"
PIT_CALL	Specific pit stop calls	"Box for softs", "Stay out"
TRACK_CONDITION	Track state mentions	"DRS enabled", "Track is drying"
TECHNICAL_ISSUE	Mechanical problems	"Losing grip on rear", "My tires are dead"
WEATHER	Weather conditions	"Rain expected", "Track is wet"

scripts/NLP_radio_processing/N05_ner_models.ipynb
120-149

BIO Tagging Format

The system uses the Beginning-Inside-Outside (BIO) tagging scheme to handle multi-token entities:

BIO Tags

Token Sequence

keep

to

your

protocol

at

the

moment

B-ACTION

I-ACTION

I-ACTION

I-ACTION

I-ACTION

I-ACTION

I-ACTION

BIO Tagging Example for Multi-Token Entity

The tagging format includes:

B-{ENTITY}: Beginning of an entity
I-{ENTITY}: Inside/continuation of an entity
O: Outside any entity (not part of named entities)

This results in 19 total labels: 9 B-tags, 9 I-tags, and 1 O-tag.

scripts/NLP_radio_processing/N05_ner_models.ipynb
418-459
 
scripts/NLP_radio_processing/N05_ner_models.ipynb
608-659

Model Architecture and Training
Core Model Components

The NER system is built on BertForTokenClassification with the following configuration:

Model Artifacts

Training Configuration

Model Training

F1RadioNERDataset

Token Alignment

tag2id mapping

dbmdz/bert-large-cased-finetuned-conll03-english

WeightedCrossEntropyLoss

compute_class_weight()

AdamW optimizer

get_linear_schedule_with_warmup()

clip_grad_norm_()

best_focused_bert_model.pt

BertConfig (19 labels)

NER Model Training Pipeline

Key Training Features
Class Weighting: Uses compute_class_weight('balanced') to handle entity class imbalance
Custom Dataset: F1RadioNERDataset class handles tokenization and label alignment
Gradient Clipping: Prevents exploding gradients with torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
Learning Rate Scheduling: Linear warmup with decay using get_linear_schedule_with_warmup()

scripts/NLP_radio_processing/N05_ner_models.ipynb
823-922
 
scripts/NLP_radio_processing/N05_ner_models.ipynb
1149-1248

Data Processing Pipeline
Text to BIO Conversion

The create_ner_tags() function converts character-based entity spans to token-based BIO tags:

Character-to-Word Mapping: Maps character positions to word indices
Entity Span Processing: Converts entity character spans to word-level tags
BIO Tag Assignment: Assigns B-tags to entity starts, I-tags to continuations
Dataset Preparation

The prepare_datasets() function creates train/validation/test splits:

Training: 319 examples (80%)
Validation: 40 examples (10%)
Test: 40 examples (10%)

scripts/NLP_radio_processing/N05_ner_models.ipynb
418-502
 
scripts/NLP_radio_processing/N05_ner_models.ipynb
692-737

Model Loading and Prediction
Model Loading Function

The load_bert_ner_model() function initializes the trained NER model:

def load_bert_ner_model(CONFIG, device="cuda"):
    config = BertConfig.from_pretrained(
        "dbmdz/bert-large-cased-finetuned-conll03-english",
        num_labels=len(CONFIG["entity_mapping"])
    )
    model = BertForTokenClassification(config)
    model.load_state_dict(torch.load(CONFIG["ner_model_path"], map_location=device))
Entity Extraction

The analyze_f1_radio() function processes radio messages and extracts entities, returning structured output with entity types and text spans.

scripts/NLP_radio_processing/N06_model_merging.ipynb
281-304
 
scripts/NLP_radio_processing/N06_model_merging.ipynb
636-645

Integration with NLP Pipeline

The NER system integrates with the broader radio analysis pipeline through the analyze_radio_message() function, which combines:

Sentiment Analysis: predict_sentiment() using RoBERTa-base
Intent Classification: predict_intent() using RoBERTa-large
Entity Recognition: analyze_f1_radio() using BERT-large

The output follows this JSON structure:

{
  "message": "Box this lap for softs, Hamilton is catching up",
  "analysis": {
    "sentiment": "neutral",
    "intent": "order", 
    "entities": {
      "action": "box",
      "situation": "catching up"
    }
  }
}

scripts/NLP_radio_processing/N06_model_merging.ipynb
604-670
 
scripts/NLP_radio_processing/N04_radio_info.ipynb
44-71

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Named Entity Recognition
System Architecture
F1-Specific Entity Types
BIO Tagging Format
Model Architecture and Training
Core Model Components
Key Training Features
Data Processing Pipeline
Text to BIO Conversion
Dataset Preparation
Model Loading and Prediction
Model Loading Function
Entity Extraction
Integration with NLP Pipeline
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Integrated NLP Pipeline | {#4-4-integrated-nlp-pipeline}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Integrated NLP Pipeline
The Integrated NLP Pipeline combines multiple specialized machine learning models to transform F1 team radio communications into structured, actionable data. This system processes raw radio messages through sentiment analysis, intent classification, and named entity recognition to extract strategic insights for the expert system.

For individual NLP model components, see Sentiment and Intent Analysis and Named Entity Recognition. For audio transcription capabilities, see Radio Transcription.

Pipeline Architecture

The integrated pipeline orchestrates three distinct transformer models to provide comprehensive analysis of radio communications:

Integration Layer

Prediction Layer

Model Loading Layer

Transcription Layer

Input Layer

Audio File (MP3)

Text Message

whisper.load_model('turbo')

transcribe_audio()

load_sentiment_model()

load_intent_model()

load_bert_ner_model()

RoBERTa-base + fine-tuned weights

RoBERTa-large + fine-tuned weights

BERT-large + CoNLL-03 + fine-tuned weights

predict_sentiment()

predict_intent()

analyze_f1_radio()

analyze_radio_message()

Structured JSON Output

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
17-477

Model Components and Configuration

The pipeline configuration defines the three core models and their label mappings:

Model Loading Functions

CONFIG Dictionary

sentiment_model_path: best_roberta_sentiment_model.pt

intent_model_path: best_roberta_large_intent_model.pt

ner_model_path: best_focused_bert_model.pt

whisper_model_size: turbo

sentiment_labels: [positive, negative, neutral]

intent_labels: [INFORMATION, PROBLEM, ORDER, WARNING, QUESTION]

entity_mapping: B-ACTION, I-ACTION, B-INCIDENT, etc.

load_sentiment_model()

load_intent_model()

load_bert_ner_model()

Model Specifications
Model Type	Base Architecture	Fine-tuned Weights	Output Classes
Sentiment	roberta-base	best_roberta_sentiment_model.pt	positive, negative, neutral
Intent	roberta-large	best_roberta_large_intent_model.pt	INFORMATION, PROBLEM, ORDER, WARNING, QUESTION
NER	dbmdz/bert-large-cased-finetuned-conll03-english	best_focused_bert_model.pt	9 F1-specific entity types

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
82-118

Core Integration Function

The analyze_radio_message function serves as the primary entry point, orchestrating all three models:

def analyze_radio_message(radio_message):
    """
    Analyzes a radio message using sentiment, intent, and NER models.
    Returns the path to the generated JSON file.
    """
Processing Flow
"JSON Output"
"analyze_f1_radio()"
"predict_intent()"
"predict_sentiment()"
"analyze_radio_message()"
"JSON Output"
"analyze_f1_radio()"
"predict_intent()"
"predict_sentiment()"
"analyze_radio_message()"
radio_message + sentiment_model
{"sentiment": "positive", "confidence": 85.2}
radio_message + intent_model
{"intent": "ORDER", "confidence": 92.1}
radio_message + ner_model
{"ACTION": ["box this lap"], "STRATEGY_INSTRUCTION": ["for softs"]}
Structured response dictionary
JSON file path with timestamp

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
343-411

Entity Recognition Integration

The NER component uses the specialized extract_entities_from_radio function and analyze_f1_radio wrapper:

Entity Extraction Process

Entity Categories

extract_entities_from_radio()

Radio Message Text

tokens = radio_message.split()

tokenizer(tokens, is_split_into_words=True)

model(**inputs)

BIO tag processing

Entity reconstruction

ACTION: 'box this lap'

STRATEGY_INSTRUCTION: 'change to softs'

INCIDENT: 'car ahead crashed'

TECHNICAL_ISSUE: 'engine overheating'

scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py
1910-2029
 
scripts/NLP_radio_processing/NLP_utils/N05_ner_models.py
2031-2091

Output Format

The integrated pipeline produces structured JSON containing all analysis results:

{
  "message": "Box this lap for softs, Hamilton is catching up",
  "analysis": {
    "sentiment": "neutral",
    "intent": "ORDER", 
    "entities": {
      "ACTION": ["Box this lap"],
      "STRATEGY_INSTRUCTION": ["for softs"],
      "POSITION_CHANGE": ["Hamilton is catching up"]
    }
  }
}
File Output Management

The system generates timestamped JSON files using the pattern:

Output directory: ../../outputs/week4/json/
Filename format: radio_analysis_{YYYYMMDD_HHMMSS}.json
Function: os.makedirs(os.path.dirname(json_filename), exist_ok=True)

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
387-410

Audio Transcription Integration

The pipeline supports direct audio input through Whisper integration:

def transcribe_audio(audio_path):
    """
    Transcribe F1 team radio audio using the Whisper model.
    Returns transcribed text for further NLP processing.
    """
    model = whisper.load_model("turbo")
    result = model.transcribe(audio_path)
    return result["text"]
Complete Audio-to-Analysis Workflow

team_radio.mp3

transcribe_audio()

Transcribed Text

analyze_radio_message()

JSON Analysis Results

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
413-432

Usage in Expert System Integration

The structured JSON output directly feeds into the expert system's radio analysis rules through the transform_radio_analysis function, enabling automated strategic decision-making based on communication analysis.

For expert system integration details, see Radio Message Rules and Facts and Data Transformation.

scripts/NLP_radio_processing/NLP_utils/N06_model_merging.py
474-477

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Integrated NLP Pipeline
Pipeline Architecture
Model Components and Configuration
Model Specifications
Core Integration Function
Processing Flow
Entity Recognition Integration
Entity Extraction Process
Output Format
File Output Management
Audio Transcription Integration
Complete Audio-to-Analysis Workflow
Usage in Expert System Integration
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Expert System | {#5-expert-system}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Expert System
The Expert System is an Experta-based rule engine that processes machine learning predictions and race data to generate strategic recommendations for Formula 1 racing. Built on the RETE algorithm, it combines tire degradation analysis, lap time predictions, gap analysis, and NLP-processed radio communications into coherent strategy advice.

The system implements a declarative programming paradigm where F1 strategy knowledge is encoded as production rules that pattern-match against a dynamic fact base. This approach provides explainable AI decisions that can integrate diverse data sources while maintaining clear reasoning chains.

For detailed implementations, see Facts and Data Transformation, Degradation Rules, Gap Analysis Rules, Radio Message Rules, and Integrated Rule Engine.

System Architecture

The Expert System follows a modular inheritance hierarchy built on Experta's KnowledgeEngine. The F1CompleteStrategyEngine class inherits from multiple specialized rule engines, combining domain-specific rules into a unified decision-making system.

Class Hierarchy and Multiple Inheritance

scripts/IS_agent/N06_rule_merging.ipynb
127-282
scripts/IS_agent/utils/N06_rule_merging.py
78-235
Data Processing Pipeline

The Expert System processes ML predictions and race data through a structured pipeline that transforms raw data into fact objects, applies rules, and resolves conflicts to generate prioritized recommendations.

Strategic Output

F1CompleteStrategyEngine

Fact Base (Working Memory)

Data Transformation Layer

ML Predictions & Data

tire_predictions
(DataFrame)

lap_predictions
(DataFrame)

gap_data
(DataFrame)

radio_json_path
(JSON file)

transform_all_facts()

transform_tire_predictions()

transform_lap_time_predictions()

transform_gap_data_with_consistency()

transform_radio_analysis()

TelemetryFact

DegradationFact

GapFact

RadioFact

RaceStatusFact

Rule Evaluation
(RETE Algorithm)

_resolve_conflicts()

StrategyRecommendation[]
(Sorted by priority)

scripts/IS_agent/N06_rule_merging.ipynb
514-679
scripts/IS_agent/utils/N06_rule_merging.py
238-431
scripts/IS_agent/utils/N01_agent_setup.py
156-636
Knowledge Base Facts

The Expert System operates on typed fact objects that represent different aspects of race state. Each fact class inherits from Experta's Fact base class and defines fields using the Field() constructor with type validation.

Fact Class	Description	Primary Fields
TelemetryFact	Car performance metrics	lap_time, predicted_lap_time, tire_age, compound_id, position, driver_number
DegradationFact	Tire degradation analysis	degradation_rate, predicted_rates, fuel_adjusted_deg_percent
GapFact	Inter-car gap analysis	gap_ahead, gap_behind, in_undercut_window, consistent_gap_ahead_laps
RadioFact	NLP-processed team radio	sentiment, intent, entities
RaceStatusFact	Current race context	lap, total_laps, race_phase, track_status
StrategyRecommendation	System output	action, confidence, explanation, priority, lap_issued
Fact Schema Definition

The fact objects serve as the working memory for the RETE algorithm, with rules pattern-matching against fact attributes to determine applicable strategic actions.

scripts/IS_agent/N01_agent_setup.ipynb
252-417
scripts/IS_agent/utils/N01_agent_setup.py
14-101
scripts/app/app_modules/agent/N01_agent_setup.py
14-101
Specialized Rule Engines

The Expert System is implemented as four domain-specific rule engines that inherit from F1StrategyEngine. Each engine focuses on a specific aspect of F1 strategy and contains rules decorated with Experta's @Rule decorator.

Rule Engine Overview

Data Inputs

F1GapRules

F1RadioRules

F1LapTimeRules

F1DegradationRules

Tire Degradation Rules
• high_degradation_pit_stop
• stint_extension_recommendation
• early_degradation_warning

Performance Rules
• optimal_performance_window
• performance_cliff_detection
• post_traffic_recovery

NLP-driven Rules
• grip_issue_response
• weather_information_adjustment
• incident_reaction

Strategic Gap Rules
• undercut_opportunity
• defensive_pit_stop
• strategic_overcut

DegradationFact
TelemetryFact

TelemetryFact
RaceStatusFact

RadioFact
RaceStatusFact

GapFact
RaceStatusFact

StrategyRecommendation

Each rule engine operates independently but can be combined in the F1CompleteStrategyEngine for comprehensive strategy analysis. The engines use pattern matching against fact attributes to determine when rules should fire and generate StrategyRecommendation facts.

Rule System Architecture
Engine Class	Input Facts	Strategic Focus	Key Actions
F1DegradationRules	DegradationFact, TelemetryFact	Tire management	pit_stop, extend_stint, prepare_pit
F1LapTimeRules	TelemetryFact, RaceStatusFact	Performance optimization	push_strategy, recovery_push
F1RadioRules	RadioFact, RaceStatusFact	Communication-driven decisions	prioritize_pit, prepare_rain_tires
F1GapRules	GapFact, RaceStatusFact	Positional strategy	perform_undercut, defensive_pit, perform_overcut

scripts/IS_agent/N06_rule_merging.ipynb
64-75
scripts/IS_agent/utils/N06_rule_merging.py
37-48
scripts/IS_agent/N02_degradation_time_rules.ipynb
14-30
F1CompleteStrategyEngine Integration

The F1CompleteStrategyEngine uses Python's multiple inheritance to combine all specialized rule engines into a unified strategy system. This design allows all domain-specific rules to be evaluated simultaneously while providing conflict resolution for contradictory recommendations.

Multiple Inheritance Structure

Output Generation

Input Processing

Integration Layer

Specialized Rule Engines

F1DegradationRules

F1LapTimeRules

F1RadioRules

F1GapRules

F1CompleteStrategyEngine
Multiple Inheritance

active_systems: dict
{'degradation': bool,
'lap_time': bool,
'radio': bool,
'gap': bool}

_resolve_conflicts()
Priority-based selection

transform_all_facts()
Data to Facts conversion

engine.declare(fact)
Working memory population

get_recommendations()
Sorted by priority

StrategyRecommendation[]
Conflict-resolved

Active System Tracking

The integrated engine maintains state about which rule systems have fired during execution:

# From F1CompleteStrategyEngine.__init__()
self.active_systems = {
    'degradation': False,
    'lap_time': False, 
    'radio': False,
    'gap': False
}

This tracking is updated in the record_rule_fired() method based on rule name prefixes, enabling analysis of which strategic domains are most influential for a given race situation.

scripts/IS_agent/N06_rule_merging.ipynb
127-282
scripts/IS_agent/utils/N06_rule_merging.py
78-235
scripts/app/app_modules/agent/N06_rule_merging.py
78-235
Conflict Resolution System

The F1CompleteStrategyEngine implements a sophisticated conflict resolution mechanism in the _resolve_conflicts() method. When multiple rules fire contradictory recommendations for the same driver, the system uses priority and confidence values to select optimal strategies.

Conflict Resolution Algorithm

Output Enhancement

Resolution Logic

Predefined Conflicts

Conflict Detection

get_recommendations()
All fired rules

Group by driver_number

Check conflicting_pairs[]
action incompatibilities

extend_stint vs pit_stop

prepare_pit vs pit_stop

perform_undercut vs perform_overcut

Compare priority values

Compare confidence values

max(priority, confidence)

Add to excluded_recommendations

Append conflict resolution note

Sort by (priority, confidence)

Conflict-resolved recommendations

Conflict Pairs Definition

The system defines logical conflicts between strategy actions:

conflicting_pairs = [
    ('extend_stint', 'pit_stop'),
    ('extend_stint', 'prioritize_pit'), 
    ('extend_stint', 'defensive_pit'),
    ('extend_stint', 'consider_pit'),
    ('prepare_pit', 'pit_stop'),
    ('prepare_pit', 'prioritize_pit'),
    ('perform_undercut', 'perform_overcut')
]

This ensures that the system never recommends contradictory actions like extending a stint while simultaneously calling for a pit stop.

scripts/IS_agent/N06_rule_merging.ipynb
143-215
scripts/IS_agent/utils/N06_rule_merging.py
143-215
Strategy Analysis Pipeline

The Expert System provides an end-to-end analysis pipeline through the analyze_strategy() function, which orchestrates data loading, transformation, rule execution, and recommendation generation.

Complete Analysis Workflow
"_resolve_conflicts()"
"Rule Engines"
"F1CompleteStrategyEngine"
"transform_all_facts()"
"load_all_data()"
"analyze_strategy()"
"_resolve_conflicts()"
"Rule Engines"
"F1CompleteStrategyEngine"
"transform_all_facts()"
"load_all_data()"
"analyze_strategy()"
Load race data, models, radio
data dict
Convert to facts
transform_tire_predictions()
transform_lap_time_predictions()
transform_gap_data_with_consistency()
transform_radio_analysis()
facts dict
engine.reset()
declare(fact) for each fact
engine.run()
Evaluate all rules (RETE)
Pattern matching
StrategyRecommendation facts
get_recommendations()
_resolve_conflicts()
Resolved recommendations
Sorted recommendations
Data Source Integration

The load_all_data() function handles multiple data sources:

Data Source	Function	Output Type
Tire predictions	load_tire_predictions()	DataFrame with degradation rates
Lap time predictions	predict_lap_times()	DataFrame with future lap times
Gap analysis	CSV or calculated	DataFrame with inter-car gaps
Radio messages	process_radio_message()	JSON path to NLP analysis

Each data source is optional, allowing the system to operate with partial information when some data sources are unavailable.

scripts/IS_agent/utils/N06_rule_merging.py
522-639
scripts/IS_agent/utils/N06_rule_merging.py
434-519
Strategic Actions and Output Format

The Expert System generates StrategyRecommendation facts with standardized action types, confidence levels, and explanations. The recommendations are prioritized and sorted to present the most critical strategic decisions first.

Recommendation Structure

Each StrategyRecommendation contains:

Field	Type	Description
action	str	Specific strategic action to take
confidence	float	System confidence in recommendation (0.0-1.0)
explanation	str	Human-readable justification for the action
priority	int	Urgency level (higher = more urgent)
lap_issued	int	Race lap when recommendation was generated
Standard Strategic Actions

The system generates recommendations with these action types:

Strategic Actions
Pit Stop Actions
Stint Management
Positional Strategy
Weather & Conditions
pit_stop
prioritize_pit
defensive_pit
prepare_pit
consider_pit
extend_stint
push_strategy
recovery_push
perform_undercut
perform_overcut
defensive_position
prepare_rain_tires
adjust_for_weather
incident_response

The get_recommendations() method returns recommendations sorted by (priority, confidence) in descending order, ensuring the most critical and confident recommendations appear first in the output.

scripts/IS_agent/N01_agent_setup.ipynb
407-417
scripts/IS_agent/utils/N01_agent_setup.py
88-101
scripts/IS_agent/utils/N01_agent_setup.py
113-133
Implementation Architecture

The Expert System is implemented in a modular structure that separates concerns and enables independent development of rule domains. The codebase follows a clear separation between notebook prototypes and production modules.

File Organization

Application Integration

Specialized Rule Modules

Core Implementation

utils/N01_agent_setup.py
Fact classes & base engine

utils/N06_rule_merging.py
F1CompleteStrategyEngine

utils/N02_degradation_time_rules.py
F1DegradationRules

utils/N03_lap_time_rules.py
F1LapTimeRules

utils/N04_nlp_rules.py
F1RadioRules

utils/N05_gap_rules.py
F1GapRules

app_modules/agent/
Streamlit integration

IS_agent/*.ipynb
Development prototypes

Integration Points

The Expert System integrates with other components through well-defined interfaces:

ML Models: Consumes predictions via transform functions
NLP Pipeline: Processes radio analysis JSON files
Streamlit Dashboard: Provides strategic recommendations to UI
Data Processing: Uses utility functions for gap analysis and consistency calculations

The modular design allows each rule system to be developed, tested, and maintained independently while providing a unified interface through the F1CompleteStrategyEngine.

scripts/IS_agent/utils/N06_rule_merging.py
1-11
scripts/app/app_modules/agent/N06_rule_merging.py
1-11
scripts/IS_agent/N01_agent_setup.ipynb
1-20
RETE Algorithm and Experta Foundation

The Expert System is built on Experta, a Python implementation of the RETE algorithm designed for production rule systems. RETE provides efficient pattern matching by building a discrimination network that avoids re-evaluating all rules when facts change.

RETE Algorithm Benefits

RETE Algorithm

Facts

Discrimination Network
Pre-compiled patterns

Incremental Updates
Only affected nodes

Efficient Matching

Traditional Rule Evaluation

Facts

Evaluate All Rules
O(n × m)

Find Matches

Execution Cycle

The Experta engine follows a standard recognize-act cycle:

Match: Identify rules whose conditions match current facts
Conflict Resolution: Select which rule to fire when multiple match
Act: Execute the selected rule's action (declare new facts)
Repeat: Continue until no more rules can fire

This cycle enables the Expert System to reason incrementally, building up strategic knowledge as new facts are declared and rules fire in response to changing race conditions.

Declarative Rule Definition

Rules are defined declaratively using Experta's @Rule decorator with pattern matching syntax:

@Rule(
    DegradationFact(degradation_rate=MATCH.degradation_rate),
    TelemetryFact(tire_age=MATCH.tire_age),
    TEST(lambda degradation_rate, tire_age: degradation_rate > 0.15 and tire_age > 10)
)
def high_degradation_pit_stop(self, degradation_rate, tire_age):
    # Rule action: declare StrategyRecommendation

This approach allows F1 strategy knowledge to be expressed naturally while leveraging RETE's efficient execution.

scripts/IS_agent/N01_agent_setup.ipynb
58-91
scripts/IS_agent/N01_agent_setup.ipynb
120-131
scripts/IS_agent/N02_degradation_time_rules.ipynb
10-30
Benefits of the Expert System Approach

The Expert System offers several advantages for F1 strategy management:

Explainability: Rules provide clear explanations for recommendations
Integration of Diverse Inputs: Combines numerical data with natural language information
Domain Knowledge Encoding: Captures F1 strategic expertise in explicit rules
Conflict Management: Resolves contradictory advice through principled prioritization
Modularity: Specialized rule systems can be developed and maintained independently

These characteristics make the Expert System an ideal complement to the machine learning models, combining data-driven predictions with expert knowledge.

scripts/IS_agent/N01_agent_setup.ipynb
120-131

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Expert System
System Architecture
Class Hierarchy and Multiple Inheritance
Data Processing Pipeline
Knowledge Base Facts
Fact Schema Definition
Specialized Rule Engines
Rule Engine Overview
Rule System Architecture
F1CompleteStrategyEngine Integration
Multiple Inheritance Structure
Active System Tracking
Conflict Resolution System
Conflict Resolution Algorithm
Conflict Pairs Definition
Strategy Analysis Pipeline
Complete Analysis Workflow
Data Source Integration
Strategic Actions and Output Format
Recommendation Structure
Standard Strategic Actions
Implementation Architecture
File Organization
Integration Points
RETE Algorithm and Experta Foundation
RETE Algorithm Benefits
Execution Cycle
Declarative Rule Definition
Benefits of the Expert System Approach
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research
Syntax error in text
mermaid version 11.6.0
Syntax error in text
mermaid version 11.6.0

---

## Facts and Data Transformation | {#5-1-facts-and-data-transformation}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Facts and Data Transformation
This document covers the core fact definitions and data transformation functions that form the foundation of the F1 Strategy Expert System. These components convert machine learning model outputs, telemetry data, and race information into structured facts that the rule engine can process to generate strategic recommendations.

For information about the specific rule implementations that process these facts, see Degradation Rules, Gap Analysis Rules, and Radio Message Rules. For details about the integrated rule engine that combines all fact types, see Integrated Rule Engine.

Fact Class Hierarchy

The expert system uses six core fact classes to represent different aspects of F1 race state and strategy information. Each fact class inherits from the Experta Fact base class and defines specific fields for structured data representation.

Core Fact Classes Overview

lap_time
predicted_lap_time
tire_age
compound_id
position
driver_number

degradation_rate
previous_rates
fuel_adjusted_deg_percent
predicted_rates

driver_number
gap_ahead
gap_behind
gap_trends
undercut_window

sentiment
intent
entities
timestamp

lap
total_laps
race_phase
track_status

action
confidence
explanation
priority
lap_issued

experta.Fact

TelemetryFact

DegradationFact

GapFact

RadioFact

RaceStatusFact

StrategyRecommendation

Field Definitions

Field Definitions

Field Definitions

Field Definitions

Field Definitions

Field Definitions

scripts/IS_agent/utils/N01_agent_setup.py
14-102

Detailed Fact Definitions
Fact Class	Purpose	Key Fields	Mandatory Fields
TelemetryFact	Car performance data	lap_time, predicted_lap_time, tire_age, compound_id, position, driver_number	None
DegradationFact	Tire wear information	degradation_rate, predicted_rates, previous_rates, fuel_adjusted_deg_percent	None
GapFact	Inter-car timing gaps	gap_ahead, gap_behind, in_undercut_window, in_drs_window, car_ahead, car_behind	driver_number
RadioFact	Communication analysis	sentiment, intent, entities, timestamp	None
RaceStatusFact	Race state information	lap, total_laps, race_phase, track_status	lap, total_laps
StrategyRecommendation	System outputs	action, confidence, explanation, priority, lap_issued	action, confidence, explanation, lap_issued

scripts/IS_agent/utils/N01_agent_setup.py
14-102

Data Transformation Pipeline

The transformation pipeline converts raw ML model outputs and race data into structured facts through a series of specialized transformation functions. Each transformation function handles a specific data type and ensures proper format conversion and validation.

Transformation Flow Architecture

F1StrategyEngine

Fact Instances

Transformation Functions

ML Model Outputs

tire_degradation_predictions.csv

lap_time_predictions.csv

radio_analysis.json

gap_analysis.csv

transform_tire_predictions()

transform_lap_time_predictions()

transform_radio_analysis()

calculate_gap_consistency()

TelemetryFact

DegradationFact

RadioFact

GapFact

RaceStatusFact

F1StrategyEngine.declare()

Facts Database

scripts/IS_agent/utils/N01_agent_setup.py
156-542
 
scripts/IS_agent/N01_agent_setup.ipynb
504-637

Tire Degradation Transformation

The transform_tire_predictions() function processes ML tire degradation model outputs and creates both DegradationFact and TelemetryFact instances. This function handles intelligent data filtering based on current race lap and stint information.

predictions_df
driver_number
current_lap

Filter by DriverNumber

Filter by current_lap
using RaceLap or CurrentTyreAge

Sort by LapsAheadPred

Extract PredictedDegradationRate

DegradationFact
degradation_rate
predicted_rates

TelemetryFact
tire_age
compound_id
driver_number
position

{'degradation': DegradationFact,
'telemetry': TelemetryFact}

scripts/IS_agent/utils/N01_agent_setup.py
156-271

The function includes sophisticated lap filtering logic:

Uses RaceLap column when available for direct lap matching
Falls back to CurrentTyreAge estimation for stint-based filtering
Implements closest-match algorithm for data selection
Handles edge cases with fallback to most recent data
Radio Analysis Transformation

The radio transformation pipeline processes NLP analysis results from team radio communications into structured RadioFact instances.

Fact Creation

NLP Analysis

Input Processing

radio_audio.mp3

text_message

radio_nlp.transcribe_audio()

radio_nlp.analyze_radio_message()

analysis.json
{sentiment, intent, entities}

json.load()

RadioFact
sentiment
intent
entities
timestamp

F1StrategyEngine

scripts/IS_agent/utils/N01_agent_setup.py
412-499

Gap Analysis Enhancement

The gap transformation includes consistency tracking to identify persistent strategic opportunities through the calculate_gap_consistency() function.

gaps_df
GapToCarAhead
GapToCarBehind
LapNumber

Classify into windows:
undercut_window (< 2.0s)
overcut_window (2.0-3.5s)
defensive_window (< 2.0s)
safe_window (> 2.0s)

Initialize consistency counters:
consistent_gap_ahead_laps = 1
consistent_gap_behind_laps = 1

For each driver:
Sort by LapNumber
Compare consecutive windows

Update counters:
If same window: increment
If different window: reset to 1

Enhanced DataFrame with
consistency metrics

transform_gap_data_with_consistency()

GapFact with consistency data

scripts/IS_agent/utils/N01_agent_setup.py
501-542
 
scripts/IS_agent/N01_agent_setup.ipynb
951-1082

F1StrategyEngine Integration

The F1StrategyEngine class serves as the central fact management system, inheriting from Experta's KnowledgeEngine and providing specialized methods for F1 strategy processing.

Engine Architecture

Recommendation Retrieval

Fact Declaration Flow

F1StrategyEngine Class

init()
rules_fired = []

get_recommendations()
Sort by priority & confidence

record_rule_fired()
Track rule execution

self.facts
Experta fact storage

declare(fact)

Field validation
Type checking

Store in facts database

Filter StrategyRecommendation facts

Sort by (priority, confidence)
descending order

Return recommendation list

Rule execution history
with timestamps

scripts/IS_agent/utils/N01_agent_setup.py
104-154

Fact Management Methods

The engine provides specialized methods for fact management:

Method	Purpose	Return Type
get_recommendations()	Retrieve sorted strategy recommendations	list[dict]
record_rule_fired(rule_name)	Track rule execution with timestamps	None
declare(fact)	Add fact to engine (inherited from Experta)	None

The get_recommendations() method implements a priority-based sorting system where recommendations are ordered by (priority, confidence) in descending order, ensuring the most urgent and confident recommendations appear first.

scripts/IS_agent/utils/N01_agent_setup.py
113-154

Data Loading and Preprocessing

The system includes specialized loader functions that interface with ML model prediction modules and handle data preprocessing before fact transformation.

ML Model Integration Points

Configuration

Loader Functions

External ML Modules

ML_tyre_pred.ML_utils.N02_model_tire_predictions

ML_tyre_pred.ML_utils.N00_model_lap_prediction

NLP_radio_processing.NLP_utils.N06_model_merging

load_tire_predictions()

load_lap_time_predictions()

process_radio_message()

compound_thresholds
{1: 6, 2: 12, 3: 25}

models_path
model artifacts

transform_tire_predictions()

transform_lap_time_predictions()

transform_radio_analysis()

scripts/IS_agent/utils/N01_agent_setup.py
273-410
 
scripts/IS_agent/utils/N01_agent_setup.py
438-477

Compound Threshold Configuration

The tire prediction loader uses compound-specific thresholds to determine when degradation monitoring should begin:

Compound ID	Tire Type	Monitoring Start Lap
1	Soft	Lap 6
2	Medium	Lap 12
3	Hard	Lap 25

These thresholds reflect real F1 tire degradation patterns where softer compounds degrade faster and require earlier monitoring.

scripts/IS_agent/utils/N01_agent_setup.py
290-297

Race Phase Calculation

The system includes utility functions for contextual race analysis, including race phase determination based on completion percentage.

True

False

True

False

current_lap

total_laps

percentage = (current_lap / total_laps) * 100

percentage < 25%

'start'

percentage > 75%

'end'

'mid'

RaceStatusFact.race_phase

scripts/IS_agent/N01_agent_setup.ipynb
1199-1212

This race phase information enables the rule engine to apply different strategic logic based on race progression, such as more conservative strategies during the start phase and aggressive strategies during the end phase.

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Facts and Data Transformation
Purpose and Scope
Fact Class Hierarchy
Core Fact Classes Overview
Detailed Fact Definitions
Data Transformation Pipeline
Transformation Flow Architecture
Tire Degradation Transformation
Radio Analysis Transformation
Gap Analysis Enhancement
F1StrategyEngine Integration
Engine Architecture
Fact Management Methods
Data Loading and Preprocessing
ML Model Integration Points
Compound Threshold Configuration
Race Phase Calculation
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Degradation Rules | {#5-2-degradation-rules}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Degradation Rules
This document covers the tire degradation-based rule engine that analyzes tire performance data and generates strategic pit stop recommendations. The F1DegradationRules class implements four core rules that detect high degradation scenarios, stint extension opportunities, early warning signals, and predictive degradation alerts.

For information about gap-based strategic rules, see Gap Analysis Rules. For radio message-driven rules, see Radio Message Rules.

Rule Engine Architecture

The degradation rules system processes tire degradation data and ML predictions to generate strategic recommendations through an Experta-based rule engine.

Output

F1DegradationRules Engine

Fact Base

Data Processing

Input Data

Raw Tire Data
CSV Files

ML Tire Predictions
load_tire_predictions()

load_degradation_data()

transform_tire_predictions()

analyze_degradation_rate()

DegradationFact
degradation_rate
predicted_rates
previous_rates

TelemetryFact
tire_age
position
driver_number

RaceStatusFact
lap
total_laps
race_phase

high_degradation_pit_stop
@Rule(DegradationFact, TelemetryFact)

stint_extension_recommendation
@Rule(DegradationFact, TelemetryFact)

early_degradation_warning
@Rule(DegradationFact)

predicted_high_degradation_alert
@Rule(DegradationFact, TelemetryFact)

StrategyRecommendation
action, confidence
explanation, priority

scripts/IS_agent/utils/N02_degradation_time_rules.py
253-413

Core Degradation Rules

The F1DegradationRules class implements four strategic rules using the Experta framework with specific degradation thresholds derived from data analysis.

Rule 1: High Degradation Pit Stop

This rule triggers immediate pit stop recommendations when tire degradation reaches critical levels.

Rule Action

Rule Conditions

degradation_rate > 0.3
TEST(lambda deg_rate: float(deg_rate) > 0.3)

tire_age > 10
TEST(lambda age: int(age) > 10)

StrategyRecommendation
action='pit_stop'
confidence=0.8
priority=2

Implementation: The rule uses MATCH and TEST operators to capture degradation rate and tire age values, then evaluates them against thresholds of 0.3 seconds/lap and 10 laps respectively.

scripts/IS_agent/utils/N02_degradation_time_rules.py
259-293

Rule 2: Stint Extension Recommendation

This rule identifies opportunities to extend current stints when tires are performing well despite age.

Condition	Threshold	Purpose
degradation_rate	< 0.15 s/lap	Current performance is good
predicted_rates[0]	< 0.20 s/lap	Future performance remains acceptable
tire_age	> 12 laps	Tires have significant age

scripts/IS_agent/utils/N02_degradation_time_rules.py
295-338

Rule 3: Early Degradation Warning

This rule detects rapidly increasing degradation trends over consecutive laps to provide advance warning.

TEST(lambda rates: rates is not None and
     len(rates) >= 3 and
     (rates[-1] - rates[-3]) > 0.03)

The rule triggers when degradation rate increases by more than 0.03 seconds/lap over 3 consecutive laps, recommending prepare_pit action with medium priority.

scripts/IS_agent/utils/N02_degradation_time_rules.py
340-373

Rule 4: Predicted High Degradation Alert

This rule uses ML model predictions to anticipate future degradation issues before they occur.

predicted_rates[0] > 0.2
Future degradation critical

tire_age > 8
Sufficient tire usage

StrategyRecommendation
action='consider_pit'
confidence=0.8
priority=2

scripts/IS_agent/utils/N02_degradation_time_rules.py
375-412

Data Analysis and Thresholds

The degradation rules are based on empirical analysis of real F1 tire degradation data to establish appropriate thresholds.

Threshold Determination

The analyze_degradation_rate() function processes historical degradation data to establish rule thresholds:

Metric	Value	Usage
High degradation threshold	0.3 s/lap	75th percentile of positive degradation rates
Low degradation threshold	0.15 s/lap	25th percentile of positive degradation rates
Rapid increase threshold	0.03 s/lap	Change over 3-lap window
Predicted threshold	0.2 s/lap	Model prediction trigger point

scripts/IS_agent/utils/N02_degradation_time_rules.py
145-190

Data Processing Pipeline

Analysis Functions

Data Transformation

Data Loading

tire_degradation_fuel_adjusted.csv

load_degradation_data()

Calculate RaceLap
stint_lengths + TyreAge

Calculate previous_rates
get_previous_rates(n=3)

Convert integer columns
Position, TyreAge, DriverNumber

analyze_degradation_rate()
Calculate percentiles

plot_driver_degradation_profile()
Visualize patterns

scripts/IS_agent/utils/N02_degradation_time_rules.py
50-133

Testing Infrastructure

The degradation rules system includes comprehensive testing capabilities for validation with real race data.

Single Driver Testing

The test_with_real_data() function validates rules against historical race data:

def test_with_real_data(race_data_path, models_path):
    # Load race data and generate predictions
    race_data = pd.read_csv(race_data_path)
    predictions = load_tire_predictions(race_data, models_path)
    
    # Transform predictions to facts
    facts = transform_tire_predictions(predictions, test_driver)
    
    # Initialize and run engine
    engine = F1DegradationRules()
    engine.declare(facts['degradation'])
    engine.declare(facts['telemetry'])
    engine.run()

scripts/IS_agent/utils/N02_degradation_time_rules.py
421-539

Multi-Driver Testing

The test_multiple_drivers() function enables comparative analysis across multiple drivers:

Function Component	Purpose
Driver iteration	Test rules across all available drivers
Fact correction	Adjust degradation_rate from predicted_rates[0] if needed
Rule tracking	Monitor which rules fire for each driver
Results storage	Collect recommendations and triggered rules

scripts/IS_agent/utils/N02_degradation_time_rules.py
548-666

Integration with Expert System

The degradation rules integrate with the complete F1 strategy engine through inheritance and fact sharing.

Integration Points

Degradation System

Base Classes

F1StrategyEngine
Base rule engine functionality

experta.KnowledgeEngine
Core rule processing

F1DegradationRules
Inherits from F1StrategyEngine

record_rule_fired()
Track activated rules

get_recommendations()
Retrieve strategy suggestions

F1CompleteStrategyEngine
Multiple inheritance

Conflict resolution
Priority-based filtering

scripts/IS_agent/utils/N02_degradation_time_rules.py
253-257
 
scripts/IS_agent/utils/N01_agent_setup.py
4-11

Rule Output Format

Each degradation rule generates standardized StrategyRecommendation objects with the following structure:

Field	Type	Purpose
action	string	Recommended action (pit_stop, extend_stint, prepare_pit, consider_pit)
confidence	float	Rule confidence level (0.7-0.85)
explanation	string	Human-readable justification with specific values
priority	int	Recommendation priority (1-3, higher is more urgent)
lap_issued	int	Lap number when recommendation was generated

scripts/IS_agent/utils/N02_degradation_time_rules.py
283-289
 
scripts/IS_agent/utils/N01_agent_setup.py
8

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Degradation Rules
Rule Engine Architecture
Core Degradation Rules
Rule 1: High Degradation Pit Stop
Rule 2: Stint Extension Recommendation
Rule 3: Early Degradation Warning
Rule 4: Predicted High Degradation Alert
Data Analysis and Thresholds
Threshold Determination
Data Processing Pipeline
Testing Infrastructure
Single Driver Testing
Multi-Driver Testing
Integration with Expert System
Rule Output Format
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Gap Analysis Rules | {#5-3-gap-analysis-rules}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Gap Analysis Rules
This document covers the gap analysis rules component of the F1 Strategy Manager's expert system. Gap analysis rules generate strategic recommendations based on time differences between cars during races, focusing on undercut opportunities, defensive strategies, overcut timing, and traffic management. These rules operate on GapFact objects and integrate with other strategy components through the F1CompleteStrategyEngine.

For tire degradation-based strategic decisions, see Degradation Rules. For radio communication-driven rules, see Radio Message Rules. For the complete integrated rule engine, see Integrated Rule Engine.

Gap Rule Engine Architecture

The gap analysis system is built around the F1GapRules class, which inherits from F1StrategyEngine and implements four core strategic rules. The engine processes gap data calculated from FastF1 timing information and generates strategic recommendations with confidence scores and priority levels.

Strategic Output

F1GapRules Engine

Fact Transformation

Gap Calculation

Data Input

FastF1 Race Data

race.laps DataFrame

calculate_all_gaps()

Gap Results DataFrame

calculate_gap_consistency()

transform_gap_data_with_consistency()

GapFact objects

TelemetryFact objects

RaceStatusFact objects

undercut_opportunity()

defensive_pit_stop()

strategic_overcut()

traffic_management()

StrategyRecommendation

Actions: perform_undercut, defensive_pit, perform_overcut, adjust_pit_window

scripts/IS_agent/N05_gap_rules.ipynb
807-1025
 
scripts/IS_agent/utils/N05_gap_rules.py
193-301

Strategic Rules Implementation

The F1GapRules class implements four strategic rules using the Experta framework. Each rule uses @Rule decorators with pattern matching conditions and generates StrategyRecommendation objects with specific actions, confidence levels, and explanations.

Rule Conditions and Actions Matrix
Rule	Gap Condition	Consistency Requirement	Lap Window	Action	Confidence
undercut_opportunity	gap_ahead < 2.0s	≥3 consecutive laps	6-26, 27-48	perform_undercut	0.85
defensive_pit_stop	gap_behind < 2.0s	≥3 consecutive laps	6-26, 27-48	defensive_pit	0.80
strategic_overcut	2.0s < gap_ahead < 3.5s	≥4 consecutive laps	6-26, 27-48	perform_overcut	0.80
traffic_management	position > 10 AND gap_to_leader > 30.0s	N/A	6-26, 27-48	adjust_pit_window	0.70
Undercut Opportunity Detection

The undercut rule identifies situations where a car has been consistently close to the car ahead, suggesting on-track overtaking difficulty and potential for pit strategy advantage.

Action Generation

Rule Logic

Rule Conditions

gap_ahead < 2.0s

consistent_gap_ahead_laps ≥ 3

lap ∈ [6-26] ∪ [27-48]

MATCH driver_number, gap_ahead, consistent_laps, lap

TEST gap conditions AND consistency AND lap window

action: perform_undercut

confidence: 0.85

priority: 2

explanation: Strong undercut opportunity...

scripts/IS_agent/N05_gap_rules.ipynb
816-866
 
scripts/IS_agent/utils/N05_gap_rules.py
194-219

Defensive and Overcut Strategies

The defensive pit stop rule responds to persistent pressure from behind, while the overcut rule identifies opportunities to extend stint length in clean air. Both rules use similar pattern matching but with different gap thresholds and consistency requirements.

Overcut Rule Pattern

Defensive Rule Pattern

gap_behind < 2.0s

consistent_gap_behind_laps ≥ 3

defensive_pit

2.0s < gap_ahead < 3.5s

consistent_gap_ahead_laps ≥ 4

perform_overcut

lap ∈ [6-26] ∪ [27-48]

GapFact + RaceStatusFact

scripts/IS_agent/N05_gap_rules.ipynb
868-970
 
scripts/IS_agent/utils/N05_gap_rules.py
221-273

Gap Data Processing Pipeline

Gap calculation transforms FastF1 lap timing data into structured gap metrics with consistency tracking. The calculate_all_gaps function processes race data to determine relative positions and time differences between cars at each lap completion.

Gap Calculation Workflow

Output Structure

Relative Gap Metrics

Position Calculation

Input Processing

race.laps DataFrame

Identify driver_column: 'Driver' or 'DriverNumber'

Identify lap_column: 'LapNumber' or 'TyreAge'

For each lap_num in lap_numbers

Calculate leader time: min(Time) for lap

Calculate gap_to_leader for each driver

Sort drivers by gap_to_leader

gap_ahead = current_gap - previous_driver_gap

gap_behind = next_driver_gap - current_gap

in_undercut_window = gap_ahead < 2.5s

in_drs_window = gap_ahead < 1.0s

Gap Results DataFrame

LapNumber, Driver, DriverNumber, Position, GapToLeader, GapToCarAhead, GapToCarBehind, InUndercutWindow, InDRSWindow

scripts/IS_agent/N05_gap_rules.ipynb
326-470
 
scripts/IS_agent/utils/N05_gap_rules.py
47-190

Gap Consistency Tracking

The system tracks gap consistency over multiple laps using calculate_gap_consistency, which identifies periods where cars maintain similar relative positions. This enables rules to distinguish between temporary proximity and sustained strategic opportunities.

Consistency Metric	Purpose	Threshold
consistent_gap_ahead_laps	Track sustained following distance	Used in undercut/overcut rules
consistent_gap_behind_laps	Track sustained pressure from behind	Used in defensive rules
undercut_window	Quick proximity check	gap_ahead < 2.5s
drs_window	DRS eligibility tracking	gap_ahead < 1.0s

scripts/IS_agent/utils/N01_agent_setup.py
 
scripts/IS_agent/N05_gap_rules.ipynb
1710-1712

Testing and Validation Framework

The gap rules system includes comprehensive testing infrastructure through the test_gap_rules function, which enables scenario-based validation of rule behavior with controlled gap conditions.

Testing Architecture

Result Analysis

Engine Execution

Fact Creation

Test Input

scenario_name

driver_number

gap_data dict

current_lap

additional_facts

GapFact from gap_data

TelemetryFact with position

RaceStatusFact with lap info

F1GapRules engine

engine.reset()

engine.declare(facts)

engine.run()

engine.get_recommendations()

engine.rules_fired

Test results display

Example Test Scenarios

The testing framework includes predefined scenarios for each rule type:

# Undercut scenario
undercut_scenario = {
    'gap_ahead': 1.8,              # Close to car ahead (< 2.0s)
    'consistent_gap_ahead_laps': 4, # Consistently close for 4 laps
    'gap_behind': 3.5,             # Safe from behind
}

# Defensive scenario  
defensive_scenario = {
    'gap_behind': 1.5,             # Car close behind (< 2.0s)
    'consistent_gap_behind_laps': 3, # Consistently threatened for 3 laps
    'gap_ahead': 5.2,              # Far from car ahead
}

scripts/IS_agent/N05_gap_rules.ipynb
1051-1172
 
scripts/IS_agent/utils/N05_gap_rules.py
303-397

Integration with Race Analysis

The analyze_race_gaps function provides the complete pipeline for processing race data and generating strategic recommendations. It implements sophisticated filtering to prevent recommendation spam while maintaining strategic relevance.

Race Analysis Pipeline

Output

Recommendation Generation

Strategic Analysis

Gap Processing

Data Loading

fastf1.get_session()

race.load()

race.laps

calculate_all_gaps()

calculate_gap_consistency()

Map driver metadata

Strategic windows: [6-26], [27-48]

Strategic lap sampling (every 4th lap)

Gap change threshold: 0.4s

F1GapRules.run() per lap

Action limits per driver per window

Add driver/lap metadata

Final recommendations DataFrame

Optional CSV export

Recommendation Filtering Strategy

The system implements intelligent filtering to prevent excessive recommendations while preserving strategic insights:

Filter Type	Purpose	Implementation
Action Limits	Prevent spam	Max 3 undercut/defensive/overcut, max 5 traffic per driver per window
Gap Change Detection	Focus on significant changes	Minimum 0.4s gap change between analyzed laps
Strategic Sampling	Reduce computational load	Analyze every 4th lap plus window boundaries
Lap Windows	Focus strategic phases	Only analyze laps 6-26 (early) and 27-48 (mid)

scripts/IS_agent/N05_gap_rules.ipynb
1615-1962
 
scripts/IS_agent/utils/N05_gap_rules.py
400-619

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Gap Analysis Rules
Purpose and Scope
Gap Rule Engine Architecture
Strategic Rules Implementation
Rule Conditions and Actions Matrix
Undercut Opportunity Detection
Defensive and Overcut Strategies
Gap Data Processing Pipeline
Gap Calculation Workflow
Gap Consistency Tracking
Testing and Validation Framework
Testing Architecture
Example Test Scenarios
Integration with Race Analysis
Race Analysis Pipeline
Recommendation Filtering Strategy
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Radio Message Rules | {#5-4-radio-message-rules}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Radio Message Rules
The Radio Message Rules system processes Formula 1 team radio communications using Natural Language Processing (NLP) to generate strategic recommendations. This system transforms qualitative information from driver and team communications into actionable strategic insights that complement the quantitative data from telemetry and tire degradation analysis.

For tire degradation-based strategic decisions, see Degradation Rules. For gap-based strategic decisions, see Gap Analysis Rules. For the complete integrated strategy engine, see Integrated Rule Engine.

System Architecture

The Radio Message Rules system operates as part of the expert system framework, processing radio communications through a multi-stage pipeline that converts natural language into structured strategic recommendations.

Radio Processing Pipeline

Raw Radio Message

process_radio_message()

NLP Analysis Pipeline

JSON Analysis Output

transform_radio_analysis()

RadioFact Object

F1RadioRules Engine

StrategyRecommendation Objects

Sentiment Analysis

Intent Classification

Named Entity Recognition

JSON Structure

sentiment: negative/neutral/positive

intent: PROBLEM/INFORMATION/WARNING

entities: WEATHER/TECHNICAL_ISSUE/INCIDENT/etc

Radio Message Processing Flow

scripts/IS_agent/N04_nlp_rules.ipynb
114-123
 
scripts/IS_agent/utils/N04_nlp_rules.py
128-146

Rule Engine Class Hierarchy

"processes"

"generates"

F1StrategyEngine

+rules_fired: list

+declare(fact)

+run()

+get_recommendations()

+record_rule_fired(rule_name)

F1RadioRules

+grip_issue_response(entities, lap)

+weather_information_adjustment(entities, lap)

+incident_reaction(entities, lap)

RadioFact

+sentiment: str

+intent: str

+entities: dict

+message: str

+timestamp: str

StrategyRecommendation

+action: str

+confidence: float

+explanation: str

+priority: int

+lap_issued: int

Rule Engine Class Structure

scripts/IS_agent/utils/N04_nlp_rules.py
41-125
 
scripts/IS_agent/utils/N01_agent_setup.py
1-10

Core Rule Implementations

The F1RadioRules class implements three primary strategic rules that analyze different aspects of radio communications.

Rule 1: Grip Issue Response

This rule detects when drivers report tire or grip-related problems and recommends prioritizing pit stops.

Rule Conditions:

RadioFact(sentiment="negative")
Entities containing 'grip', 'struggle', or TECHNICAL_ISSUE categories
Active RaceStatusFact for lap context

Rule Implementation:

@Rule(
    RadioFact(sentiment="negative"),
    RadioFact(entities=MATCH.entities),
    TEST(lambda entities: 
         any('grip' in str(value).lower() for category, values in entities.items() for value in values) or
         any('struggle' in str(value).lower() for category, values in entities.items() for value in values) or
         len(entities.get('TECHNICAL_ISSUE', [])) > 0),
    RaceStatusFact(lap=MATCH.lap)
)
def grip_issue_response(self, entities, lap):

Generated Recommendation:

Action: prioritize_pit
Confidence: 0.85
Priority: 2 (Medium-high)
Explanation: Driver reports degradation issues with telemetry confirmation recommendation

scripts/IS_agent/N04_nlp_rules.ipynb
333-403
 
scripts/IS_agent/utils/N04_nlp_rules.py
45-75

Rule 2: Weather Information Adjustment

This rule responds to weather-related communications and recommends preparing for tire strategy changes.

Rule Conditions:

Entities containing WEATHER categories or 'wet' in TRACK_CONDITION entities
Active RaceStatusFact for lap context

Rule Implementation:

@Rule(
    RadioFact(entities=MATCH.entities),
    TEST(lambda entities: 
         len(entities.get('WEATHER', [])) > 0 or
         any('wet' in condition.lower() for condition in entities.get('TRACK_CONDITION', []))),
    RaceStatusFact(lap=MATCH.lap)
)
def weather_information_adjustment(self, entities, lap):

Generated Recommendation:

Action: prepare_rain_tires
Confidence: 0.9
Priority: 3 (High)
Explanation: Weather change detection with rain tire preparation strategy

scripts/IS_agent/N04_nlp_rules.ipynb
405-457
 
scripts/IS_agent/utils/N04_nlp_rules.py
77-99

Rule 3: Incident Reaction

This rule identifies safety car deployments or yellow flag situations and recommends strategic pit window evaluation.

Rule Conditions:

Entities containing 'safety' in INCIDENT categories or 'yellow' in SITUATION entities
Active RaceStatusFact for lap context

Rule Implementation:

@Rule(
    RadioFact(entities=MATCH.entities),
    TEST(lambda entities: 
         any('safety' in incident.lower() for incident in entities.get('INCIDENT', [])) or
         any('yellow' in situation.lower() for situation in entities.get('SITUATION', []))),
    RaceStatusFact(lap=MATCH.lap)
)
def incident_reaction(self, entities, lap):

Generated Recommendation:

Action: reevaluate_pit_window
Confidence: 0.85
Priority: 3 (High)
Explanation: Race incident detection with strategic pit opportunity identification

scripts/IS_agent/N04_nlp_rules.ipynb
459-512
 
scripts/IS_agent/utils/N04_nlp_rules.py
101-125

Data Transformation Pipeline
NLP Analysis to RadioFact Conversion

RadioFact Fields

JSON Structure

NLP JSON Output

transform_radio_analysis()

message: string

analysis.sentiment: string

analysis.intent: string

analysis.entities: dict

RadioFact Object

sentiment

intent

entities

message

timestamp

NLP to RadioFact Transformation

Entity Categories and Strategic Mapping
Entity Category	Strategic Relevance	Triggering Rules
TECHNICAL_ISSUE	Tire/car problems	Grip Issue Response
WEATHER	Weather changes	Weather Information Adjustment
TRACK_CONDITION	Track surface changes	Weather Information Adjustment
INCIDENT	Safety car situations	Incident Reaction
SITUATION	Race status changes	Incident Reaction
PIT_CALL	Pit strategy context	All rules (contextual)

scripts/IS_agent/N04_nlp_rules.ipynb
240-266
 
scripts/IS_agent/utils/N01_agent_setup.py
1-10

Rule Testing and Validation
Test Framework

The system includes comprehensive testing capabilities through the test_radio_rules() function, which processes real radio messages and validates rule activation.

Test Scenarios:

Scenario	Message Example	Expected Rule	Recommendation Action
Grip Issues	"I'm struggling with grip, rear feels terrible"	grip_issue_response	prioritize_pit
Weather Change	"Rain starting at turn 4, track getting wet"	weather_information_adjustment	prepare_rain_tires
Safety Car	"Safety car deployed, box box box"	incident_reaction	reevaluate_pit_window

Testing Results:

Total Rules Tested: 3
Rules Successfully Triggered: 3/3 (100%)
All test scenarios generate appropriate strategic recommendations

scripts/IS_agent/N04_nlp_rules.ipynb
533-630
 
scripts/IS_agent/N04_nlp_rules.ipynb
877-888

Integration Points
Expert System Integration

The Radio Message Rules integrate with the broader expert system through:

Fact Sharing: RadioFact objects work alongside TelemetryFact, DegradationFact, and RaceStatusFact
Recommendation Synthesis: Generated StrategyRecommendation objects merge with recommendations from other rule engines
Conflict Resolution: Priority levels coordinate with other strategic recommendations
NLP Pipeline Dependencies

The system requires:

NLP_radio_processing.NLP_utils.N06_model_merging module for radio analysis
process_radio_message() function for message processing
transform_radio_analysis() function for fact conversion

scripts/IS_agent/utils/N04_nlp_rules.py
31-34
 
scripts/IS_agent/N04_nlp_rules.ipynb
82-85

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Radio Message Rules
Purpose and Scope
System Architecture
Radio Processing Pipeline
Rule Engine Class Hierarchy
Core Rule Implementations
Rule 1: Grip Issue Response
Rule 2: Weather Information Adjustment
Rule 3: Incident Reaction
Data Transformation Pipeline
NLP Analysis to RadioFact Conversion
Entity Categories and Strategic Mapping
Rule Testing and Validation
Test Framework
Integration Points
Expert System Integration
NLP Pipeline Dependencies
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Integrated Rule Engine | {#5-5-integrated-rule-engine}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Integrated Rule Engine
The Integrated Rule Engine is the central component of the F1 Strategy Manager that combines all specialized rule systems into a unified decision-making framework. It integrates separate rule engines for tire degradation, lap time prediction, gap analysis, and radio communication analysis, while providing sophisticated conflict resolution capabilities to ensure consistent and coherent strategy recommendations.

For information about specific rule systems, see Degradation Rules, Gap Analysis Rules, and Radio Message Rules.

Architecture Overview

The Integrated Rule Engine follows a multiple inheritance pattern where the main F1CompleteStrategyEngine class inherits from all specialized rule engines. This allows the integrated engine to access and utilize rules from all domains while providing enhanced coordination and conflict resolution.

KnowledgeEngine

+reset()

+declare(fact)

+run()

F1StrategyEngine

+get_recommendations()

+record_rule_fired()

F1DegradationRules

+high_degradation_pit_stop()

+stint_extension_recommendation()

+early_degradation_warning()

F1LapTimeRules

+optimal_performance_window()

+performance_cliff_detection()

+post_traffic_recovery()

F1RadioRules

+grip_issue_response()

+weather_information_adjustment()

+incident_reaction()

F1GapRules

+undercut_opportunity()

+defensive_pit_stop()

+strategic_overcut()

F1CompleteStrategyEngine

+active_systems

+get_recommendations()

+_resolve_conflicts()

+record_rule_fired()

scripts/IS_agent/N06_rule_merging.ipynb
127-150
scripts/app/app_modules/agent/N06_rule_merging.py
78-101
scripts/IS_agent/utils/N06_rule_merging.py
78-101
Fact Types and Knowledge Representation

The rule engine operates on various fact types that represent different aspects of race strategy. These facts are created from raw data and serve as the input to the rule engine.

Output

Integrated Engine

Rule Engines

Structured Facts

Fact Transformation

Raw Data

FastF1 Telemetry

Tire Degradation Models

Lap Time Predictions

Gap Analysis

Radio Communications

transform_all_facts() Function

TelemetryFact

DegradationFact

GapFact

RadioFact

RaceStatusFact

F1DegradationRules

F1LapTimeRules

F1GapRules

F1RadioRules

F1CompleteStrategyEngine

StrategyRecommendation

scripts/app/app_modules/agent/N01_agent_setup.py
14-102
scripts/app/app_modules/agent/N06_rule_merging.py
238-431
scripts/IS_agent/N06_rule_merging.ipynb
513-680
Core Components
F1CompleteStrategyEngine Class

The F1CompleteStrategyEngine class is the central component that inherits from all specialized rule engines and adds conflict resolution capabilities.

Key features:

Multiple Inheritance: Inherits all rules from specialized engines
Active Systems Tracking: Monitors which rule systems have fired rules
Enhanced Recommendation Processing: Adds conflict resolution to recommendations

The F1CompleteStrategyEngine class implementation demonstrates multiple inheritance from all specialized rule engines:

class F1CompleteStrategyEngine(F1DegradationRules, F1LapTimeRules, F1RadioRules, F1GapRules):
    def __init__(self):
        super().__init__()
        self.active_systems = {
            'degradation': False,
            'lap_time': False,
            'radio': False,
            'gap': False
        }

scripts/app/app_modules/agent/N06_rule_merging.py
78-101
scripts/IS_agent/utils/N06_rule_merging.py
78-101
scripts/IS_agent/N06_rule_merging.ipynb
127-150
Active Systems Tracking

The integrated engine tracks which specialized rule systems have fired rules. This information is valuable for:

Debugging which parts of the system are active
Providing context for recommendations
Understanding the basis for strategic decisions

The record_rule_fired method tracks which rule systems are active based on rule name patterns:

def record_rule_fired(self, rule_name):
    super().record_rule_fired(rule_name)
    
    # Track which system the rule belongs to
    if rule_name.startswith(('high_degradation', 'stint_extension', 'early_degradation')):
        self.active_systems['degradation'] = True
    elif rule_name.startswith(('optimal_performance', 'performance_cliff', 'post_traffic')):
        self.active_systems['lap_time'] = True
    elif rule_name.startswith(('grip_issue', 'weather_information', 'incident_reaction')):
        self.active_systems['radio'] = True
    elif rule_name.startswith(('undercut_opportunity', 'defensive_pit', 'strategic_overcut')):
        self.active_systems['gap'] = True

scripts/app/app_modules/agent/N06_rule_merging.py
217-235
scripts/IS_agent/utils/N06_rule_merging.py
217-235
scripts/IS_agent/N06_rule_merging.ipynb
263-281
Conflict Resolution Mechanism

A key feature of the integrated engine is its ability to resolve conflicting recommendations. This is critical in F1 strategy where different data sources might suggest contradictory actions.

Conflict Resolution Process

Yes

No

Get All Recommendations

Group by Driver

Multiple Recommendations
for Same Driver?

Apply Conflict Resolution

Keep as-is

Identify Conflicting Action Pairs

Determine Best Recommendation per Action

Compare and Select Best Recommendations

Enhance Explanation with Conflict Info

Sort by Priority and Confidence

Return Final Recommendations

scripts/app/app_modules/agent/N06_rule_merging.py
102-141
scripts/IS_agent/utils/N06_rule_merging.py
102-141
scripts/IS_agent/N06_rule_merging.ipynb
151-189
Conflicting Action Pairs

The engine defines specific pairs of actions that are considered mutually exclusive:

Action Pair	Conflict Reason
extend_stint + pit_stop	Cannot extend stint and pit at the same time
extend_stint + prioritize_pit	Cannot extend stint and prioritize pitting
extend_stint + defensive_pit	Cannot extend stint and make a defensive pit
extend_stint + consider_pit	Cannot extend stint and consider pitting
prepare_pit + pit_stop	No need to prepare if immediate pit is recommended
prepare_pit + prioritize_pit	No need to prepare if prioritized pit is recommended
perform_undercut + perform_overcut	Cannot do undercut and overcut simultaneously

When conflicting recommendations are detected, the engine selects the one with higher priority and confidence.

scripts/app/app_modules/agent/N06_rule_merging.py
164-178
scripts/IS_agent/utils/N06_rule_merging.py
164-178
scripts/IS_agent/N06_rule_merging.ipynb
212-226
Fact Transformation Pipeline

The integrated engine requires properly formatted facts. The transform_all_facts function serves as a comprehensive pipeline for converting raw data into facts.

Output Facts

Fact Validation

Transformation Functions

Input Data Sources

tire_predictions

lap_predictions

gap_data

radio_json_path

current_lap & total_laps

transform_tire_predictions()

transform_lap_time_predictions()

transform_gap_data_with_consistency()

transform_radio_analysis()

calculate_race_phase()

Handle null values

Type conversions

Default values

TelemetryFact

DegradationFact

GapFact

RadioFact

RaceStatusFact

scripts/app/app_modules/agent/N06_rule_merging.py
238-431
scripts/IS_agent/utils/N06_rule_merging.py
238-431
scripts/IS_agent/N06_rule_merging.ipynb
513-680
Complete Strategy Analysis Pipeline

The analyze_strategy function provides an end-to-end pipeline for F1 strategy analysis. It integrates all components of the system:

Data Loading: Loads data from various sources
Fact Transformation: Converts data into facts for the rule engine
Rule Execution: Runs the integrated rule engine
Recommendation Generation: Produces prioritized strategy recommendations

Result Processing

Rule Engine

Fact Transformation

Data Loading

Race Telemetry

Tire Prediction Models

Lap Time Prediction Model

Gap Data

Radio Messages

transform_all_facts()

Initialize F1CompleteStrategyEngine

Declare Facts

Run Engine

Get Recommendations

Priority Sorting

Conflict Resolution

Explanation Enhancement

scripts/app/app_modules/agent/N06_rule_merging.py
522-639
scripts/IS_agent/utils/N06_rule_merging.py
522-639
scripts/IS_agent/N06_rule_merging.ipynb
1054-1191
Example Usage

The Integrated Rule Engine can be used through the analyze_strategy function, which provides a complete pipeline from raw data to strategy recommendations:

recommendations = analyze_strategy(
    driver_number=44,  # Lewis Hamilton
    race_data_path="data/race_telemetry.csv",
    models_path="models/tire_models/",
    lap_model_path="models/lap_model.pkl",
    gap_data_path="data/gap_data.csv",
    radio_message="Box this lap, we're switching to plan B",
    current_lap=25,
    total_laps=66
)

The function also supports comprehensive analysis across all drivers using analyze_all_drivers_with_real_radios, which processes real radio communications from the 2023 Spanish GP and generates recommendations at strategic points throughout the race.

The output is a list of prioritized strategy recommendations that have been processed through the conflict resolution mechanism:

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

scripts/app/app_modules/agent/N06_rule_merging.py
522-639
scripts/IS_agent/utils/N06_rule_merging.py
910-1350
scripts/IS_agent/N06_rule_merging.ipynb
1054-1191
Integration with UI and Data Processing

The Integrated Rule Engine supports comprehensive data processing workflows, including real radio extraction and analysis:

Output Processing

Rule Engine Integration

Data Processing Pipeline

Data Sources

OpenF1 API

FastF1 Cache

Race Telemetry CSV

ML Model Artifacts

extract_spain_gp_radios()

process_spain_gp_radios()

map_radios_to_laps()

load_all_data()

transform_all_facts()

F1CompleteStrategyEngine

analyze_all_drivers_with_real_radios()

Conflict Resolution

CSV Results Export

Strategy Recommendations

The engine processes real radio communications from the 2023 Spanish GP, mapping them to specific race laps and generating contextual strategy recommendations. The analyze_all_drivers_with_real_radios function demonstrates end-to-end processing from raw data extraction to final recommendations.

scripts/app/app_modules/agent/N06_rule_merging.py
642-1366
scripts/IS_agent/utils/N06_rule_merging.py
642-1366
scripts/IS_agent/N06_rule_merging.ipynb
937-1350
Best Practices for Extending the Rule Engine

Maintaining Rule System Separation: Keep specialized rules in their respective classes to maintain modularity.

Naming Convention for Rules: Use consistent prefixes for rule names (e.g., high_degradation_*) to ensure proper rule system tracking.

Consistent Recommendation Structure: All recommendations should include action, confidence, explanation, and priority for proper conflict resolution.

Updating Conflict Pairs: When adding new action types, update the conflicting_pairs list in _resolve_conflicts to define their relationships with existing actions.

Fact Validation: Always validate facts before declaring them to the engine to avoid schema validation errors.

scripts/app/app_modules/agent/N06_rule_merging.py
143-215
scripts/IS_agent/utils/N06_rule_merging.py
143-215
scripts/IS_agent/N06_rule_merging.ipynb
191-281
Conclusion

The Integrated Rule Engine is the cornerstone of the F1 Strategy Manager, providing a unified framework for evaluating diverse sources of race information and generating coherent strategy recommendations. By combining specialized rule systems with sophisticated conflict resolution, it enables comprehensive strategy analysis that considers tire degradation, lap times, gaps between cars, and radio communications. The modular architecture allows for easy extension with new rule systems while maintaining a consistent recommendation framework.

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Integrated Rule Engine
Architecture Overview
Fact Types and Knowledge Representation
Core Components
F1CompleteStrategyEngine Class
Active Systems Tracking
Conflict Resolution Mechanism
Conflict Resolution Process
Conflicting Action Pairs
Fact Transformation Pipeline
Complete Strategy Analysis Pipeline
Example Usage
Integration with UI and Data Processing
Best Practices for Extending the Rule Engine
Conclusion
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Developer Guide | {#6-developer-guide}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Developer Guide
This document provides technical documentation for developers working on the F1 Strategy Manager codebase. It covers the core data processing utilities, component architecture, model integration patterns, and development environment setup required for extending and maintaining the system.

For information about the overall system architecture, see System Architecture. For details about specific ML models and their training, see Machine Learning Models. For expert system rule implementation, see Expert System.

Development Architecture Overview

The F1 Strategy Manager follows a modular architecture with clear separation between data processing, machine learning inference, expert system reasoning, and user interface components. The development workflow centers around utilities that transform raw race data into structured facts for the expert system and visualizations for the dashboard.

Expert System Integration

NLP Processing Modules

Streamlit Components

Core Processing Layer

processing.py
get_processed_race_data()

data_loader.py
load_race_data()

ML Model Transformers
predict_tire_degradation()
predict_lap_times()

radio_analysis_view.py
render_radio_analysis_view()

competitive_analysis_view.py
render_competitive_analysis_view()

time_predictions_view.py
render_time_predictions_view()

report_export.py
render_report_export_ui()

N04_radio_info.py
transcribe_audio()
analyze_radio_message()

N06_model_merging.py
NLP Pipeline Integration

N01_agent_setup.py
transform_gap_data_with_consistency()

Data → Facts Transformation

Core Data Processing Pipeline

The development workflow follows a consistent pattern where raw CSV data is loaded, processed through various transformation functions, enhanced with ML predictions, and finally converted into structured formats for both visualization and expert system reasoning.

scripts/app/utils/processing.py
1-475
 
scripts/app/components/radio_analysis_view.py
1-60
 
scripts/app/components/competitive_analysis_view.py
1-231

Data Processing Utilities

The processing.py module serves as the central hub for all data transformation operations, providing a standardized interface for loading, processing, and preparing race data for downstream analysis.

Core Processing Functions

Visualization Preparation

ML Model Integration

Primary Processing Functions

Raw Data Sources

race_data.csv

gap_data.csv

recommendations.csv

get_processed_race_data()
Add lap numbers & fuel adjustment

get_processed_recommendations()
Filter by driver

get_processed_gap_data()
Add consistency metrics

get_tire_degradation_predictions()
predict_tire_degradation()

get_lap_time_predictions()
predict_lap_times()

prepare_visualization_data()
Orchestrate all processing

The processing pipeline implements several key transformations:

Race Lap Calculation: The add_race_lap_column() function calculates real race lap numbers by tracking stint progression and tire age across drivers 
scripts/app/utils/processing.py
69-98

Gap Consistency Analysis: The calculate_gap_consistency() function computes how many consecutive laps a driver has maintained specific gap windows, essential for strategic opportunity detection 
scripts/app/utils/processing.py
273-344

Strategic Window Detection: The calculate_strategic_windows() function identifies undercut, overcut, and defensive opportunities based on gap thresholds and consistency metrics 
scripts/app/utils/processing.py
346-399

Model Integration Pattern

The processing utilities follow a consistent pattern for integrating ML models:

def get_tire_degradation_predictions(race_data, models_path, compound_start_laps=None):
    if predict_tire_degradation is None:
        raise ImportError("Could not import predict_tire_degradation")
    return predict_tire_degradation(race_data, models_path, compound_start_laps=compound_start_laps)

This pattern enables graceful degradation when models are unavailable while maintaining a consistent interface for all prediction functions 
scripts/app/utils/processing.py
142-160

scripts/app/utils/processing.py
1-475
 
scripts/app/utils/processing.py
69-98
 
scripts/app/utils/processing.py
273-344

Component Architecture

The Streamlit dashboard implements a modular component architecture where each analytical view is encapsulated in its own module with standardized rendering functions.

Component Interface Pattern

Specific Components

Component Interface Standard

render_*_view(data, selected_driver)
Main rendering function

Data validation & preprocessing

Plotly figure generation

Streamlit UI elements

Export-ready figure return

render_radio_analysis_view()
MP3 upload → transcription → NLP

render_competitive_analysis_view()
Position evolution & opponent tracking

render_time_predictions_view()
Real vs predicted lap times

Radio Analysis Component

The radio analysis component implements a complete audio processing pipeline within the Streamlit interface:

File Upload Handling: Temporary file management for MP3 uploads with automatic cleanup 
scripts/app/components/radio_analysis_view.py
24-29

Transcription Pipeline: Integration with Whisper-based transcription through the transcribe_audio() function 
scripts/app/components/radio_analysis_view.py
31-39

NLP Analysis Integration: Connection to the complete NLP pipeline via analyze_radio_message() for sentiment, intent, and entity extraction 
scripts/app/components/radio_analysis_view.py
41-54

Competitive Analysis Component

The competitive analysis component provides sophisticated position tracking and opponent strategy estimation:

Position Evolution Tracking: Multi-driver position comparison with customizable driver selection 
scripts/app/components/competitive_analysis_view.py
31-56

Stint Analysis: Extraction of tire compound changes and stint length estimation for pit window prediction 
scripts/app/components/competitive_analysis_view.py
58-92

Opponent Strategy Estimation: Real-time assessment of when rivals are likely to pit based on historical stint patterns 
scripts/app/components/competitive_analysis_view.py
134-174

scripts/app/components/radio_analysis_view.py
1-60
 
scripts/app/components/competitive_analysis_view.py
1-231
 
scripts/app/components/time_predictions_view.py
1-81

Model Artifacts and Integration

The system integrates multiple trained models through a standardized loading and inference pattern that supports graceful degradation and error handling.

Model Loading Architecture

Processing Integration

Import Pattern

Model Artifacts

xgb_sequential_model.pkl
Lap Time Prediction

tire_degradation_models/
LSTM/TCN Models

model_anti_alpine.pt
yolo11n.pt
Car Detection

best_roberta_sentiment_model.pt
best_bert_ner_model.pt
best_deberta_intention_model.pt

try:
    from ML_module import predict_function
except ImportError:
    predict_function = None

if predict_function is None:
    raise ImportError()

return predict_function(data, model_path)

get_*_predictions()
Standardized wrapper functions

Graceful degradation
when models unavailable

NLP Model Integration

The NLP pipeline demonstrates advanced model integration with multi-stage processing:

Intent Classification: DeBERTa-v3-large model for classifying radio messages into categories (INFORMATION, PROBLEM, ORDER, WARNING, QUESTION) with 76% accuracy 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
404-416

Sentiment Analysis: RoBERTa-based sentiment classification integrated into the complete NLP pipeline 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
380-401

Named Entity Recognition: Custom SpaCy model for F1-specific entity extraction including actions, situations, incidents, and technical issues 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
1019-1034

Model Performance Tracking

The system includes comprehensive model evaluation and comparison capabilities:

Training Metrics Storage: Structured tracking of validation accuracy, loss, and F1 scores across different model architectures 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
870-997

Confusion Matrix Analysis: Detailed class-level performance analysis with visualization support 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
853-867

scripts/app/utils/processing.py
32-66
 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
1-1096

Report Generation System

The report export system provides comprehensive document generation with LLM-enhanced narratives and multimodal content integration.

Report Architecture

HTML Export

Content Generation

Data Collection

collect_report_data()
Gather all visualizations & data

get_driver_info()
F1_2023_DRIVERS_BY_TEAM mapping

Race metadata & weather data

generate_llm_narrative()
Multimodal LLM integration

image_to_base64()
Plotly/Matplotlib conversion

stream_llm_response()
Chunk-based streaming

build_html_report()
Section-based assembly

User-configurable sections

Streamlit download integration

LLM Integration Pattern

The report system integrates local LLM capabilities through a sophisticated streaming interface:

Multimodal Message Construction: Support for both text and image content in LLM conversations 
scripts/app/components/report_export.py
139-157

Streaming Response Handling: Chunk-based response processing for real-time feedback during report generation 
scripts/app/components/report_export.py
158-163

Data Serialization: Intelligent summarization of DataFrames and large data structures for LLM consumption 
scripts/app/components/report_export.py
114-129

Export Configuration

The system provides flexible section-based report customization:

Section Management: Configurable inclusion/exclusion of report sections with default preferences 
scripts/app/components/report_export.py
422-453

Progress Tracking: Real-time progress indication during multi-section LLM narrative generation 
scripts/app/components/report_export.py
541-605

HTML Assembly: Structured HTML generation with embedded base64 images and markdown content processing 
scripts/app/components/report_export.py
249-396

scripts/app/components/report_export.py
1-617
 
scripts/app/components/report_export.py
103-164
 
scripts/app/components/report_export.py
171-247

Development Environment Setup

The development environment requires careful coordination between multiple ML frameworks, data processing libraries, and GPU-accelerated components.

Dependencies and Configuration

The system integrates several key technology stacks:

ML Framework Stack: PyTorch for deep learning models, XGBoost for gradient boosting, scikit-learn for preprocessing and evaluation metrics.

NLP Pipeline: Transformers library for BERT/RoBERTa models, SpaCy for custom NER, Whisper for audio transcription.

Visualization Stack: Plotly for interactive charts, Streamlit for dashboard interface, matplotlib for static plots.

Expert System: Experta framework for rule-based reasoning, pandas for data manipulation.

Model Training Environment

The development setup supports GPU-accelerated training across multiple model types:

CUDA Configuration: GPU preference detection for SpaCy and PyTorch training pipelines 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
1044-1048

Mixed Precision Training: Gradient scaling and automatic mixed precision support for memory efficiency 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
565-566

Model Checkpointing: Automatic best model saving based on validation metrics 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
744-750

Path Resolution and Module Loading

The system implements robust path resolution for cross-platform compatibility:

Project Structure Navigation: Dynamic path resolution from component files to project root and data directories 
scripts/app/utils/processing.py
13-28

Graceful Import Handling: Comprehensive try-catch blocks for optional dependencies and model modules 
scripts/app/utils/processing.py
32-66

Module Path Management: sys.path manipulation for proper module discovery across the project structure 
scripts/app/components/radio_analysis_view.py
7-9

scripts/app/utils/processing.py
13-28
 
scripts/app/app_modules/nlp_radio_processing/N04_radio_info.py
1044-1048
 
scripts/app/components/radio_analysis_view.py
7-9

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Developer Guide
Development Architecture Overview
Data Processing Utilities
Core Processing Functions
Model Integration Pattern
Component Architecture
Component Interface Pattern
Radio Analysis Component
Competitive Analysis Component
Model Artifacts and Integration
Model Loading Architecture
NLP Model Integration
Model Performance Tracking
Report Generation System
Report Architecture
LLM Integration Pattern
Export Configuration
Development Environment Setup
Dependencies and Configuration
Model Training Environment
Path Resolution and Module Loading
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Data Processing Utilities | {#6-1-data-processing-utilities}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Data Processing Utilities
This document covers the core data processing utilities that transform raw F1 race data into structured formats suitable for machine learning models, expert system analysis, and dashboard visualization. These utilities serve as the central data transformation layer between external data sources and the application's analytical components.

For information about the specific ML models that consume this processed data, see Lap Time Prediction, Tire Degradation Modeling, and Vision-based Gap Calculation. For details about how the expert system uses the transformed data, see Facts and Data Transformation.

Core Processing Architecture

The data processing utilities are organized around a central processing.py module that orchestrates data loading, transformation, and preparation across multiple data sources and analytical pipelines.

Data Processing Flow

Visualization Preparation

ML Model Integration

Transformation Functions

Core Processing Functions

Raw Data Sources

race_data.csv

gap_data.csv

recommendation_data.csv

MP3 Audio Files

get_processed_race_data()

get_processed_gap_data()

get_processed_recommendations()

transcribe_audio()

add_race_lap_column()

calculate_fuel_adjusted_metrics()

calculate_degradation_rate()

calculate_gap_consistency()

calculate_strategic_windows()

predict_tire_degradation()

predict_lap_times()

analyze_radio_message()

prepare_visualization_data()

Structured Data Dictionary

scripts/app/utils/processing.py
1-475

Race Data Processing Pipeline

The race data processing pipeline transforms raw telemetry data into analysis-ready formats with calculated metrics for strategic decision-making.

Primary Processing Functions
Function	Purpose	Key Transformations
get_processed_race_data()	Main race data processing	Adds lap numbers, fuel adjustment, degradation rates
add_race_lap_column()	Lap number calculation	Converts tire age to actual race lap numbers
add_lap_time_delta()	Performance tracking	Calculates lap-to-lap time differences
calculate_fuel_adjusted_metrics()	Fuel normalization	Applies 0.055s/lap fuel adjustment
calculate_degradation_rate()	Tire analysis	Computes tire degradation metrics
Race Data Transformation Flow

Calculated Fields

Raw Race Data

add_race_lap_column()

calculate_fuel_adjusted_metrics()

calculate_degradation_rate()

add_lap_time_delta()

Processed Race Data

LapNumber

FuelAdjustedLapTime

DegradationRate

LapTime_Delta

scripts/app/utils/processing.py
69-130

Gap Analysis and Strategic Windows

The gap analysis system processes time intervals between cars to identify strategic opportunities for pit stops, undercuts, and defensive maneuvers.

Gap Processing Functions

The get_processed_gap_data() function loads gap data and applies consistency analysis, while calculate_gap_consistency() determines how long drivers maintain specific gap windows.

Strategic Opportunities

Consistency Metrics

Gap Window Classification

gap_data.csv

Load Gap Data

calculate_gap_consistency()

ahead_window classification

behind_window classification

undercut_window (< 2.0s)

overcut_window (2.0-3.5s)

defensive_window (< 2.0s)

consistent_gap_ahead_laps

consistent_gap_behind_laps

calculate_strategic_windows()

undercut_opportunity

overcut_opportunity

defensive_needed

Strategic Window Thresholds
Window Type	Threshold	Consistency Requirement
Undercut Opportunity	Gap < 2.0 seconds	≥3 consecutive laps
Overcut Opportunity	2.0s ≤ Gap < 3.5s	≥3 consecutive laps
Defensive Action	Gap behind < 2.0s	≥3 consecutive laps

scripts/app/utils/processing.py
173-399

ML Model Integration Interface

The processing utilities provide standardized interfaces to integrate with machine learning models for predictions and analysis.

Model Integration Functions

Model Outputs

External ML Modules

ML Model Interfaces

Input Data

Processed Race Data

Gap Data

Audio Files

get_tire_degradation_predictions()

get_lap_time_predictions()

transcribe_audio() + analyze_radio_message()

predict_tire_degradation

predict_lap_times

Whisper Transcription

NLP Analysis Pipeline

Tire Degradation Predictions

Lap Time Predictions

Structured Radio Analysis

Import Error Handling

The module uses defensive imports with fallback handling for missing ML dependencies:

try:
    from ML_tyre_pred.ML_utils.N01_tire_prediction import (
        calculate_fuel_adjusted_metrics,
        calculate_degradation_rate
    )
except ImportError:
    calculate_fuel_adjusted_metrics = None
    calculate_degradation_rate = None

scripts/app/utils/processing.py
32-65
 
scripts/app/components/radio_analysis_view.py
1-60

Visualization Data Preparation

The prepare_visualization_data() function orchestrates the loading and transformation of all data sources into a unified structure for dashboard consumption.

Data Preparation Orchestration
Data Type	Source Function	Purpose
Race Data	get_processed_race_data()	Core telemetry with calculated metrics
Recommendations	get_processed_recommendations()	Strategic recommendations from expert system
Tire Predictions	get_tire_degradation_predictions()	ML-based tire degradation forecasts
Lap Predictions	get_lap_time_predictions()	ML-based lap time forecasts
Gap Data	get_gap_data_with_consistency()	Strategic opportunity analysis
Output Data Structure

The function returns a dictionary with standardized keys for consumption by visualization components:

{
    "race_data": race_data,
    "recommendations": recommendations, 
    "tire_predictions": tire_preds,
    "lap_predictions": lap_preds,
    "gap_data": gap_data
}

scripts/app/utils/processing.py
401-428

File Organization and Dependencies
Module Structure

The processing utilities follow a hierarchical import structure with path resolution for cross-module dependencies:

NLP Dependencies

Expert System Dependencies

ML Module Dependencies

Data Loading Dependencies

Core Module

scripts/app/utils/processing.py

app/utils/data_loader.py

load_race_data()

load_recommendation_data()

ML_tyre_pred/ML_utils/N01_tire_prediction.py

ML_tyre_pred/ML_utils/N02_model_tire_predictions.py

ML_tyre_pred/ML_utils/N00_model_lap_prediction.py

IS_agent/utils/N01_agent_setup.py

IS_agent/utils/N03_lap_time_rules.py

transform_gap_data_with_consistency()

app_modules/nlp_radio_processing/N06_model_merging.py

transcribe_audio()

analyze_radio_message()

Path Resolution Logic

The module implements dynamic path resolution to handle different deployment scenarios:

FILE_PATH = Path(__file__).resolve()
PROJECT_ROOT = FILE_PATH.parents[2]
PARENT_DIR = PROJECT_ROOT.parent
if (PARENT_DIR / "outputs").exists():
    BASE_DIR = PARENT_DIR
else:
    BASE_DIR = PARENT_DIR

scripts/app/utils/processing.py
13-29
 
scripts/app/components/radio_analysis_view.py
7-9

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Data Processing Utilities
Core Processing Architecture
Data Processing Flow
Race Data Processing Pipeline
Primary Processing Functions
Race Data Transformation Flow
Gap Analysis and Strategic Windows
Gap Processing Functions
Strategic Window Thresholds
ML Model Integration Interface
Model Integration Functions
Import Error Handling
Visualization Data Preparation
Data Preparation Orchestration
Output Data Structure
File Organization and Dependencies
Module Structure
Path Resolution Logic
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Model Artifacts and Deployment | {#6-2-model-artifacts-and-deployment}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Model Artifacts and Deployment
This document covers the trained machine learning model artifacts, their organization, and deployment considerations within the F1 Strategy Manager system. Model artifacts include serialized models, weights files, and associated metadata required for inference in the production environment.

For information about model training processes and architectures, see Machine Learning Models. For details about the expert system that consumes model predictions, see Expert System.

Model Artifacts Overview

The F1 Strategy Manager maintains several categories of trained model artifacts that support different aspects of strategic decision-making:

Application Layer

Inference Pipeline

Model Artifacts Repository

Lap Time Prediction
xgb_sequential_model.pkl

Tire Degradation Models
tire_degradation_models/

Computer Vision
model_anti_alpine.pt
yolo11n.pt

NLP Pipeline
best_roberta_sentiment_model.pt
best_bert_ner_model.pt
best_intent_classification_model.pt

Model Loading
Initialization

Prediction Engine
Batch & Real-time

Expert System
Fact Generation

Streamlit Dashboard

Strategy Chat Interface

Lap Time Prediction Artifacts

The lap time prediction system uses XGBoost models serialized as pickle files. The primary artifact is xgb_sequential_model.pkl, which contains the trained model with sequential feature engineering capabilities.

Artifact	Type	Purpose	Input Features
xgb_sequential_model.pkl	XGBoost Pickle	Lap time prediction	5-lap sequential windows, fuel-adjusted metrics

The model achieves a Mean Absolute Error (MAE) of 0.09 seconds and supports both batch and real-time inference modes. Feature preprocessing includes fuel weight adjustments (0.055s per lap) and sequential windowing for temporal patterns.

Tire Degradation Artifacts

Tire degradation models are organized in a dedicated directory structure supporting multiple model architectures and tire compounds:

Model Outputs

tire_degradation_models/

TCN Models
Temporal Convolutional Networks

LSTM Models
Long Short-Term Memory

Compound-Specific
Soft/Medium/Hard variants

Degradation Rate
per lap

Uncertainty Quantification
Confidence intervals

Stint Performance
Multi-lap forecasting

The tire degradation artifacts support compound-specific modeling with uncertainty quantification for strategic decision-making under varying track conditions.

Computer Vision Artifacts

YOLO model weights support gap calculation through F1 car detection in video footage:

Artifact	Model Type	Purpose	Performance
model_anti_alpine.pt	YOLOv8 Custom	F1 car detection	mAP50 >90%
yolo11n.pt	YOLO11 Nano	Lightweight detection	Optimized inference

The computer vision pipeline processes video frames from race footage to calculate precise time and distance gaps between cars, supporting undercut and overcut opportunity detection.

Integration

Vision Pipeline

Video Frames
Race Footage

YOLO Detection
model_anti_alpine.pt
yolo11n.pt

Gap Calculation
Time & Distance

GapFact Generation
Expert System

Gap Analysis Rules
Undercut/Overcut detection

NLP Model Artifacts

The Natural Language Processing pipeline maintains multiple specialized model artifacts for radio communication analysis:

Artifact	Model Type	Purpose	Task
best_roberta_sentiment_model.pt	RoBERTa	Sentiment analysis	Emotion classification
best_bert_ner_model.pt	BERT	Named Entity Recognition	F1-specific entity extraction
best_intent_classification_model.pt	Transformer	Intent classification	Radio message categorization

These models process team radio transcriptions to extract strategic insights, driver concerns, and track condition information for integration with the expert system.

Model Loading and Inference Pipeline

The system implements a centralized model loading strategy that initializes all artifacts during application startup:

Inference Services

Model Memory

Initialization Phase

Application Startup

Model Registry
Configuration

Artifact Loader
File System Access

XGBoost Instance
Lap Time Predictor

Tire Model Instances
TCN/LSTM variants

YOLO Instance
Computer Vision

NLP Model Instances
RoBERTa/BERT pipeline

Prediction Service
Unified Interface

Batch Processor
Historical Analysis

Real-time Processor
Live Strategy

Deployment Considerations
Memory Management

Model artifacts require careful memory management due to the diverse model types and sizes:

XGBoost models: Lightweight, fast loading (~10MB)
Tire degradation models: Multiple instances for different compounds (~50MB total)
YOLO weights: Larger computer vision models (~100MB+)
NLP models: Transformer-based models with significant memory footprint (~500MB+)
Performance Optimization

The deployment strategy prioritizes inference speed through:

Model pre-loading: All models initialized at startup
Batch processing: Computer vision models process video frames in batches
Caching: Prediction results cached for repeated queries
Lazy evaluation: NLP models only activated when radio analysis is requested
Scalability Patterns

The artifact management system supports horizontal scaling through:

Model versioning: Artifact files include version metadata
Hot-swapping: Models can be updated without full application restart
Distributed inference: Models can be deployed across multiple instances
Resource allocation: Memory and compute resources allocated based on usage patterns

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Model Artifacts and Deployment
Purpose and Scope
Model Artifacts Overview
Lap Time Prediction Artifacts
Tire Degradation Artifacts
Computer Vision Artifacts
NLP Model Artifacts
Model Loading and Inference Pipeline
Deployment Considerations
Memory Management
Performance Optimization
Scalability Patterns
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## Development Environment | {#6-3-development-environment}

VforVitorio/F1_Strat_Manager

Devin
Overview
System Architecture
Installation and Setup
Documentation Workflow
Streamlit Dashboard
Strategy Recommendations View
Gap Analysis View
Radio Analysis View
Time Predictions View
Strategy Chat Interface
Machine Learning Models
Lap Time Prediction
Tire Degradation Modeling
Vision-based Gap Calculation
NLP Pipeline
Radio Transcription
Sentiment and Intent Analysis
Named Entity Recognition
Integrated NLP Pipeline
Expert System
Facts and Data Transformation
Degradation Rules
Gap Analysis Rules
Radio Message Rules
Integrated Rule Engine
Developer Guide
Data Processing Utilities
Model Artifacts and Deployment
Development Environment
Development Environment
This document covers the local development environment setup for the F1 Strategy Manager, including VS Code configuration, editor associations, and LM Studio integration for AI-powered development assistance. This page focuses on the IDE setup and development workflow configuration.

For information about model artifacts and deployment considerations, see Model Artifacts and Deployment. For details about data processing utilities and core development tools, see Data Processing Utilities.

VS Code Configuration

The project includes a comprehensive VS Code configuration that optimizes the development experience for the multi-modal F1 Strategy Manager codebase. The configuration handles various file types used throughout the ML pipeline, data processing, and application development.

Editor Associations

The VS Code settings define specific editor associations for different file types encountered in the F1 strategy system:

File Type	Association	Purpose
*.copilotmd	vscode.markdown.preview.editor	Markdown preview for documentation
*.xls	default	Excel files for race data
*.parquet	jupyter-data-wrangler	Telemetry data files
Git-related files	default	Version control file handling

VS Code Settings Structure

.vscode/settings.json

workbench.editorAssociations

CodeGPT.apiKey

*.copilotmd → markdown.preview

*.xls → default

*.parquet → jupyter-data-wrangler

git files → default

LM Studio

.vscode/settings.json
1-9

LM Studio Integration

The development environment integrates with LM Studio for local AI assistance through the CodeGPT extension. This setup enables developers to access AI-powered code completion and analysis without relying on external services.

CodeGPT Configuration

The CodeGPT extension is configured to use LM Studio as the API provider, enabling local LLM integration for development assistance. This aligns with the project's Strategy Chat Interface component that also utilizes local LLM capabilities.

LM Studio Development Integration

Development Assistance

Developer

VS Code

CodeGPT Extension

CodeGPT.apiKey: LM Studio

LM Studio

Local LLM Models

Code Completion

Code Explanation

Refactoring Assistance

.vscode/settings.json
8

File Type Handling

The development environment is optimized for handling the diverse file types used throughout the F1 Strategy Manager system, from ML model artifacts to race data formats.

Data File Associations

The configuration specifically handles data-intensive file formats commonly used in the F1 analysis pipeline:

Parquet files: Associated with jupyter-data-wrangler for efficient telemetry data exploration
Excel files: Set to default handling for race data imports
Markdown files: Configured for enhanced preview capabilities
Version Control Integration

Git-related files are configured with default associations to ensure proper version control workflow integration across the various data science and application development components.

Development File Ecosystem

VS Code Handling

Documentation

Data Files

Code Files

*.py
ML Models & Expert System

*.ipynb
Data Processing

*.json
Configuration

*.parquet
Telemetry Data

*.xls
Race Data

*.csv
Processed Data

*.md
Documentation

*.copilotmd
AI-Generated Docs

jupyter-data-wrangler

default

markdown.preview.editor

.vscode/settings.json
2-7

Development Workflow

The development environment supports the complex workflow requirements of the F1 Strategy Manager, which spans data science, machine learning, expert systems, and web application development.

Multi-Modal Development Support

The VS Code configuration accommodates the diverse development activities within the project:

Data Analysis: Jupyter Data Wrangler integration for parquet file exploration
ML Development: Standard Python environment for model development
Documentation: Enhanced markdown preview for technical documentation
AI Assistance: Local LLM integration for development support
Local Development Stack

The development environment emphasizes local-first development with offline capabilities:

Local LLM: LM Studio integration eliminates dependency on external AI services
Data Processing: Local handling of telemetry and race data files
Model Development: Local training and inference capabilities
Documentation: Local markdown rendering and preview

This setup aligns with the project's architecture that includes local model inference and expert system execution, ensuring developers can work effectively in offline environments while maintaining full system functionality.

.vscode/settings.json
1-9

 This wiki is featured in the repository

Dismiss

Refresh this wiki

This wiki was recently refreshed. Please wait 5 days to refresh again.

On this page
Development Environment
VS Code Configuration
Editor Associations
LM Studio Integration
CodeGPT Configuration
File Type Handling
Data File Associations
Version Control Integration
Development Workflow
Multi-Modal Development Support
Local Development Stack
Ask Devin about VforVitorio/F1_Strat_Manager
Deep Research

---

## F1_Strat_Manager/README.md at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub {#blob-0638ba56-readme-md}

VforVitorio
/
F1_Strat_Manager
Public
Notifications
Fork 0
 Star 3
Code
Issues
4
Pull requests
Discussions
Actions
Projects
Wiki
Security
Insights
Files
 0638ba5
.github
.vscode
documents
scripts
.gitignore
LICENSE
README.md
requirements.txt
Breadcrumbs
F1_Strat_Manager
/README.md
Latest commit
VforVitorio
readded readme
623a9f6
 · 
History
History
File metadata and controls
Preview
Code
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
Sources : FastF1, OpenF1, Roboflow
Data Types :
Weather data
Track and race conditions
Team radio communications
Video frames (used for computer vision models)
Augmentation & Labelling :
Enhanced image dataset using flips, rotation, blur, etc.
Manual labelling of radios (sentiment, intent, NER)
Pipeline :
All data merged into a single structured DataFrame
Generated synthetic variables and filtered irrelevant ones
Divided data by stint and lap sequences
🎯 Machine Learning Models
XGBoost : Lap time prediction with MAE = 0.09s and RMSE = 0.15s
TCN (Temporal Convolutional Networks) : For tire degradation modeling
YOLOv8 : Team identification from race footage with >90% mAP50
Whisper Turbo + BERT : NLP pipeline for radio communication analysis
🧠 Expert System
Developed using the Experta framework.
Integrates all processed data and model results for strategy suggestion.
📊 App Interface
Built using Streamlit .
Allows:
Model interaction per section (Vision, NLP, ML)
Visual exploration and graphing
Chatbot Q&A via LLM for post-race reports and image analysis using Llama3.2-vision
🖥️ Environment Setup & Usage
⚙️ Requirements
Python 3.10+
CUDA-compatible GPU (for local training and video inference)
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

## F1_Strat_Manager/documents/F1-Strat-Manager_presentation.pdf at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub {#blob-0638ba56-documents-f1-strat-manager-presentation-pdf}

VforVitorio
/
F1_Strat_Manager
Public
Notifications
Fork 0
 Star 3
Code
Issues
4
Pull requests
Discussions
Actions
Projects
Wiki
Security
Insights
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
LICENSE
README.md
requirements.txt
Breadcrumbs
F1_Strat_Manager/documents
/F1-Strat-Manager_presentation.pdf
Latest commit
VforVitorio
added banner and changed documents to a document directory
fab06fd
 · 
History
History
File metadata and controls
10.6 MB

---

## F1_Strat_Manager/documents/F1_Strategy_Manager_AI.pdf at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub {#blob-0638ba56-documents-f1-strategy-manager-ai-pdf}

VforVitorio
/
F1_Strat_Manager
Public
Notifications
Fork 0
 Star 3
Code
Issues
4
Pull requests
Discussions
Actions
Projects
Wiki
Security
Insights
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
LICENSE
README.md
requirements.txt
Breadcrumbs
F1_Strat_Manager/documents
/F1_Strategy_Manager_AI.pdf
Latest commit
VforVitorio
added banner and changed documents to a document directory
fab06fd
 · 
History
History
File metadata and controls
2.37 MB

---

## F1_Strat_Manager/documents/banner/f1_strat_manager_banner.jpeg at 0638ba56ff6c91480d16cf4baa086363605f7c18 ·  · GitHub {#blob-0638ba56-documents-banner-f1-strat-manager-banner-jpeg}

VforVitorio
/
F1_Strat_Manager
Public
Notifications
Fork 0
 Star 3
Code
Issues
4
Pull requests
Discussions
Actions
Projects
Wiki
Security
Insights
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
LICENSE
README.md
requirements.txt
Breadcrumbs
F1_Strat_Manager/documents/banner
/f1_strat_manager_banner.jpeg
Latest commit
VforVitorio
added banner and changed documents to a document directory
fab06fd
 · 
History
History
File metadata and controls
81.7 KB

---

## F1_Strat_Manager/README.md at main ·  · GitHub {#blob-main-readme-md}

VforVitorio
/
F1_Strat_Manager
Public
Notifications
Fork 0
 Star 3
Code
Issues
4
Pull requests
Discussions
Actions
Projects
Wiki
Security
Insights
Files
 main
.github
.vscode
documents
scripts
.gitignore
LICENSE
README.md
requirements.txt
Breadcrumbs
F1_Strat_Manager
/README.md
Latest commit
VforVitorio
Update README.md
b0bb19f
 · 
History
History
File metadata and controls
Preview
Code
Blame
125 lines (85 loc) · 3.37 KB
Raw
🏎️ F1 Strategy Manager

Revolutionizing strategic decision-making in Formula 1 through AI-powered models, computer vision, and expert systems. For a deeper insight, see the project's paper here.

🚀 Project Overview

In Formula 1, strategic decisions must be made within seconds while considering complex, dynamic variables like weather, tire wear, track position, and fuel. The F1 Strategy Manager project proposes a solution by integrating advanced predictive models and expert systems to support real-time strategy recommendations.

🧠 Main Objective

Develop an intelligent strategy recommender that, based on processed race data, can offer optimized strategic decisions to the team in real time.

🧩 Project Structure
📦 Data Extraction & Preparation
Sources : FastF1, OpenF1, Roboflow
Data Types :
Weather data
Track and race conditions
Team radio communications
Video frames (used for computer vision models)
Augmentation & Labelling :
Enhanced image dataset using flips, rotation, blur, etc.
Manual labelling of radios (sentiment, intent, NER)
Pipeline :
All data merged into a single structured DataFrame
Generated synthetic variables and filtered irrelevant ones
Divided data by stint and lap sequences
🎯 Machine Learning Models
XGBoost : Lap time prediction with MAE = 0.09s and RMSE = 0.15s
TCN (Temporal Convolutional Networks) : For tire degradation modeling
YOLOv8 : Team identification from race footage with >90% mAP50
Whisper Turbo + BERT : NLP pipeline for radio communication analysis
🧠 Expert System
Developed using the Experta framework.
Integrates all processed data and model results for strategy suggestion.
📊 App Interface
Built using Streamlit .
Allows:
Model interaction per section (Vision, NLP, ML)
Visual exploration and graphing
Chatbot Q&A via LLM for post-race reports and image analysis using Llama3.2-vision
🖥️ Environment Setup & Usage
⚙️ Requirements
Python 3.10+
CUDA-compatible GPU (for local training and video inference)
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
---

## Links & Resources

- **GitHub Repository**: [VforVitorio/F1_Strat_Manager](https://github.com/VforVitorio/F1_Strat_Manager)
- **DeepWiki Documentation**: [deepwiki.com/VforVitorio/F1_Strat_Manager](https://deepwiki.com/VforVitorio/F1_Strat_Manager)
- **Project Wiki**: [GitHub Wiki](https://github.com/VforVitorio/F1_Strat_Manager/wiki)

---

*This documentation is automatically generated using browser automation to extract real content from DeepWiki after JavaScript execution.*

*Last updated: $(date '+%Y-%m-%d %H:%M:%S UTC')*

*Extraction method: Puppeteer with JavaScript execution*
