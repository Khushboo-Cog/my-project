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

- ## System Architecture
  ┌─────────────────────┐
  │ Candidate Resume    │
  └──────────┬──────────┘
             │           ▼29┌─────────────────────┐30│ Resume Screening    │31│ Agent               │32└──────────┬──────────┘33           │34           ▼35┌─────────────────────┐36│ Question Generation │37│ Agent               │38└──────────┬──────────┘39           │40           ▼41┌─────────────────────┐42│ Interview           │43│ Conversation Agent  │44└──────────┬──────────┘45           │46           ▼47┌─────────────────────┐48│ Evaluation Agent    │49└──────────┬──────────┘50           │51           ▼52┌─────────────────────┐53│ Report Generation   │54│ Agent               │55└─────────────────────┘
