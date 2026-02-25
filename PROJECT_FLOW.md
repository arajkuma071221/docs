# LLM Compass: Project Flow Documentation

## 1. Overview
LLM Compass is a tool for developers to select Large Language Models (LLMs) based on empirical benchmark data. It emphasizes transparency, traceability, and data-driven decision-making.

## 2. Architecture

### a. Agentic Core (`src/llm_compass/agentic_core/`)
- **prompts.py**: Defines system prompts and personas (e.g., "The Benchmark Analyst") to ensure objective, cited, and structured responses.
- **graph.py, nodes.py, state.py, tools.py**: Implement the agentic workflow, managing information flow, state transitions, and tool integrations for querying and synthesizing benchmark data.

### b. Data Layer (`src/llm_compass/data/`)
- **database.py**: Handles storage and retrieval of benchmark data.
- **ingestion.py**: Imports and normalizes benchmark datasets.
- **models.py, normalizer.py**: Define data models and normalization logic for consistency across sources.

### c. UI Layer (`src/llm_compass/ui/`)
- **app.py**: Entry point for the user interface.
- **components/**: Modular UI elements (chat, sidebar, tables, traceability) for user interaction and result visualization.

## 3. User Flow

1. **User Query**: User submits a question (e.g., "Which LLM is best for summarizing legal documents?").
2. **Intent Validation**: System checks if the query is specific enough using the `INTENT_VALIDATOR_PROMPT`. If not, it requests clarification.
3. **Query Refinement**: The `QUERY_REFINER_PROMPT` estimates input/output ratios and generates semantic search queries for relevant benchmarks.
4. **Benchmark Search**: System searches the database for benchmarks matching the refined queries.
5. **Synthesis**: Using the `SYNTHESIS_PROMPT`, the system synthesizes a response, highlighting top and budget models, citing benchmarks, and noting data limitations.
6. **UI Presentation**: Results are displayed in the UI with clear traceability and citations.

## 4. Testing
- The `tests/` directory contains unit tests for core logic, data ingestion, and model handling.

## 5. Key Principles
- **No Guessing**: If data is missing, classify as "Insufficient Data".
- **Strict Citation**: Every claim must reference a specific benchmark.
- **Variant Awareness**: Tag inferred scores as `estimated: true`.
- **Structured Output**: All outputs must be valid JSON matching the UI schema.

---
This document provides a high-level understanding of the project flow and architecture. For further details, refer to the respective module files and in-code documentation.
