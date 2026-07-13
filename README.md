# AI Interview Panel Multi-Agent System
## Overview
The AI Interview Panel is a multi-agent system designed to automate the candidate interview lifecycle, from resume screening to final evaluation and reporting.

The solution leverages Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and workflow orchestration to conduct intelligent and consistent technical interviews while reducing interviewer effort.

## Objectives
- Automate Level-1 technical screening
- Improve interview consistency
- Reduce interviewer workload
- Generate objective evaluations
- Produce standardized interview reports
- Improve hiring decisions through AI-assisted assessments

## System Architecture
  ┌─────────────────────┐
  │ Candidate Resume    │
  └──────────┬──────────┘
             │
             ▼
  ┌─────────────────────┐
  │ Resume Screening    │
  │ Agent               │
  └──────────┬──────────┘
             │
             ▼
  ┌─────────────────────┐
  │ Question Generation │
  │ Agent               │
  └──────────┬──────────┘
             │
             ▼
  ┌─────────────────────┐
  │ Interview           │
  │ Conversation Agent  │
  └──────────┬──────────┘
             │
             ▼
  ┌─────────────────────┐
  │ Evaluation Agent    │
  └──────────┬──────────┘
             │
             ▼
  ┌─────────────────────┐
  │ Report Generation   │
  │ Agent               │
  └─────────────────────┘
  
  
