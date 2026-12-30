<div align="center">

# OpsPilot
### AI-Powered Engineering Operations Copilot

Intelligent investigation. Connected workflows. Reliable operations.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Langflow](https://img.shields.io/badge/Langflow-625BF6?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## Overview
OpsPilot is an AI-powered engineering operations project designed to assist software teams with investigating incidents, understanding deployment failures, retrieving operational knowledge and coordinating troubleshooting workflows through intelligent agents.

## Problem Statement
Engineering teams often need to investigate failures across repositories, CI/CD pipelines, application logs and internal documentation. Finding relevant information manually can slow down troubleshooting and increase operational overhead. OpsPilot aims to bring these sources into a unified, context-aware investigation workflow.

## Objectives
- Simplify incident investigation and root-cause analysis.
- Connect engineering tools and operational knowledge through AI agents.
- Provide context-aware recommendations grounded in relevant evidence.
- Support controlled automation with human approval for consequential actions.

## Product Design
| Module | Purpose |
|---|---|
| 🤖 AI Agent Orchestration | Coordinate specialized agents for engineering tasks |
| 🔗 MCP Integration | Connect external tools and services through standardized interfaces |
| 📚 Retrieval-Augmented Generation | Retrieve relevant documentation, runbooks and engineering context |
| 🐙 GitHub Integration | Analyze repository information, commits, issues and pull requests |
| 🚨 Incident Investigation | Inspect logs and failures to identify possible causes |
| ⚙️ CI/CD Analysis | Investigate unsuccessful builds and deployments |
| 🧠 Troubleshooting Copilot | Generate evidence-based explanations and remediation suggestions |
| 🔍 Workflow Observability | Trace agent actions, tool responses and execution outcomes |
| ✅ Human-in-the-Loop | Require approval before executing consequential operations |

## System Design
The proposed architecture combines a visual workflow interface with Python-based agent orchestration. MCP tools and external APIs provide access to engineering systems, while a retrieval layer supplies relevant documentation to the language model. Agent responses include supporting evidence and suggested next steps, with human review before operational changes.

## Technology Stack
- **Frontend:** React, TypeScript
- **Backend and orchestration:** Python, Langflow
- **AI:** Large language models, AI agents, RAG
- **Tool integration:** MCP, GitHub APIs, REST APIs
- **Retrieval:** Embedding models, vector databases
- **Development and infrastructure:** Git, Docker

## Target Users
Software engineers, DevOps engineers, site reliability engineers and engineering operations teams.

---

## Source Attribution & License
Foundation: [Langflow](https://github.com/langflow-ai/langflow), by the Langflow contributors. Original copyright notices and MIT license are retained. See the [Langflow documentation](https://docs.langflow.org/) for starter setup.
