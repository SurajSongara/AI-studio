# AI Studio

A concept for an AI development environment for prototyping, testing, and evaluating LLM-powered applications.

> **Status: concept and roadmap only.** The public repository currently contains this README. No application code, runnable demo, or evaluation results have been published here.

## Vision

The proposed workspace would support:

- Experiment with LLM prompts and model configurations
- Evaluate and compare model outputs across providers
- Build and test agentic workflows
- Iterate on RAG pipelines with real-time feedback
- Monitor token usage, latency, and cost

## Status

The features and stack below are plans, not implemented capabilities. For an implementation-focused document retrieval project, see [RAGent](https://github.com/SurajSongara/RAGent), which documents its own working features and remaining work.

## Planned Features

- Multi-model playground (OpenAI, Anthropic, open-source)
- Prompt versioning and diffing
- Evaluation harness with custom metrics
- Agent workflow builder
- RAG pipeline testing
- Cost and latency tracking

## Tech Stack (Planned)

- Python 3.12+
- FastAPI
- LangChain / LangGraph
- Streamlit or React frontend
- Vector database (Qdrant / Chroma)
- Docker

## Author

[Suraj Songara](https://github.com/SurajSongara)
