# Impactora — Intelligent Codebase Investigator

**An AI-powered codebase intelligence engine for repository understanding, dependency analysis, semantic code search, and intelligent change-impact detection.**

## Overview

Impactora is an AI-powered codebase investigation platform designed to help developers understand unfamiliar Python projects, explore code relationships, identify dependencies, and assess the potential impact of code changes.

It combines static code analysis, Abstract Syntax Trees (AST), dependency analysis, keyword search, semantic retrieval, and Retrieval-Augmented Generation (RAG) to provide intelligent assistance for navigating and understanding software repositories.

By integrating hybrid search with optional local LLM generation, Impactora retrieves relevant code context and generates grounded explanations. It also identifies potentially affected files and recommends relevant tests when code changes are introduced.

## Problem Statement

Understanding an unfamiliar codebase can be time-consuming and challenging.

Developers often need to:
- Locate relevant functions and code segments.
- Understand relationships between different files.
- Trace dependencies across a repository.
- Identify files potentially affected by code changes.
- Find relevant tests before modifying existing functionality.

Impactora addresses these challenges by combining static code analysis with AI-powered retrieval and intelligent repository investigation.

## Key Features

- **Repository Scanning:** Discovers Python files across a repository for indexing.
- **AST-Based Code Analysis:** Extracts structured information from Python source code.
- **Dependency Analysis:** Identifies relationships between files using local import statements.
- **Keyword Search:** Finds relevant code using keywords and identifiers.
- **Semantic Search:** Retrieves code based on the meaning and context of natural-language queries.
- **Hybrid Search:** Combines keyword and semantic search results using Reciprocal Rank Fusion (RRF).
- **RAG Pipeline:** Retrieves relevant code and constructs grounded prompts for LLM-based responses.
- **Local LLM Integration:** Generates contextual answers using Ollama when a compatible model is available.
- **Change-Impact Analysis:** Identifies potentially affected files when code changes are introduced.
- **Test Recommendations:** Ranks potentially relevant tests using dependency relationships and heuristics.
- **Retrieval Evaluation:** Measures retrieval performance using Hit Rate@K, Recall@K, and Mean Reciprocal Rank (MRR).
- **Interactive Dashboard:** Provides a Streamlit interface for code search, impact analysis, and test recommendations.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Code Parsing | Python AST |
| Machine Learning | Sentence Transformers |
| Embeddings | Vector Embeddings |
| Information Retrieval | Keyword and Semantic Search |
| Hybrid Retrieval | Reciprocal Rank Fusion (RRF) |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| LLM Integration | Ollama |
| Frontend | Streamlit |
| Testing | Pytest |
| Evaluation | Hit Rate@K, Recall@K, MRR |

## System Architecture

Impactora follows a modular architecture that combines repository indexing, code analysis, retrieval, and AI-powered reasoning.

### 1. Repository Understanding and Retrieval

```text
             Python Repository
                    |
                    v
             Repository Scanner
                    |
                    v
             File Index & AST Parser
                    |
          +---------+---------+
          |                   |
          v                   v
     Keyword Search     Semantic Search
          |                   |
          +---------+---------+
                    |
                    v
               Hybrid Search
                    |
                    v
             Relevant Code Chunks
                    |
                    v
                 RAG Prompt
                    |
                    v
              Local Ollama LLM
                    |
                    v
            Evidence-Based Answer
```

### 2. Change-Impact Analysis

```text
          Repository Source Code
                    |
                    v
             AST Analysis
                    |
                    v
             Dependency Graph
                    |
                    v
            Change Identification
                    |
                    v
             Impact Analysis
                    |
                    v
           Affected File Detection
                    |
                    v
           Test Recommendations
```

### 3. Retrieval Evaluation

Impactora includes an evaluation workflow to measure retrieval effectiveness and check citation-path consistency.

## Project Structure

```text
Impactora/
│
├── src/
│   └── reporadar/
│       ├── scanner.py
│       ├── indexer.py
│       ├── parser.py
│       ├── dependencies.py
│       ├── search.py
│       ├── chunker.py
│       ├── embeddings.py
│       ├── semantic_search.py
│       ├── hybrid_search.py
│       ├── rag.py
│       ├── llm.py
│       ├── impact.py
│       ├── test_recommender.py
│       ├── evaluation.py
│       └── reliability.py
│
├── tests/
├── data/
│
├── streamlit_app.py
├── demo_semantic_search.py
├── demo_hybrid_search.py
├── demo_rag.py
├── demo_impact.py
├── demo_real_impact.py
├── demo_test_recommendations.py
├── demo_evaluation.py
│
├── requirements.txt
├── .gitignore
└── README.md
```

*Note: The internal Python package directory remains `reporadar` unless it has also been renamed in the source code.*

## Installation and Setup

### Prerequisites

- Python 3.11 or a compatible version supported by the dependencies.
- pip package manager.
- Ollama (optional, required for local LLM-generated answers).
- A compatible local language model.

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Impactora
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

If activation is restricted, use the virtual environment's Python executable directly.

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure Ollama (Optional)

Install Ollama and download the model:

```bash
ollama pull llama3.2
```

Ensure Ollama is running before requesting AI-generated answers.

Code indexing, retrieval, and search-only functionality should be tested independently of LLM generation.

### 5. Launch the Application

From the project root, execute:

```bash
python -m streamlit run streamlit_app.py
```

Open the local URL displayed in the terminal to access the Impactora interface.

**Note:** The application expects a compatible repository index at `data/index.json`. Generate or refresh this index using the project's indexing workflow before analyzing another repository.

## Running Tests

Run the complete test suite:

```bash
python -m pytest -v
```

Run an individual test module:

```bash
python -m pytest tests/test_impact.py -v
```

## Retrieval Evaluation

Impactora includes an evaluation workflow to assess the effectiveness of its retrieval pipeline.

The following metrics are used:

| Metric | Description |
|---|---|
| Hit Rate@K | Checks whether at least one expected relevant file appears in the top K results. |
| Recall@K | Measures the proportion of expected relevant files retrieved in the top K results. |
| Mean Reciprocal Rank (MRR) | Measures how highly the first relevant result is ranked. |

Evaluation results depend on the dataset, test queries, expected relevant files, and retrieval configuration.

## Reliability and Limitations

- Static import analysis may not capture dynamic imports, runtime dependencies, or every indirect relationship.
- Test recommendations are heuristic suggestions and do not guarantee complete test coverage.
- Retrieval quality depends on indexing, chunking, embedding models, and search configuration.
- LLM-generated answers may contain incorrect or incomplete information.
- Retrieved source code should be verified before acting on recommendations.
- Citation-path consistency checks do not guarantee that every generated claim is factually correct.
- Local LLM performance depends on available hardware and model configuration.

## Future Enhancements

- Support for additional programming languages.
- Improved symbol-level dependency tracking.
- Advanced function-level impact analysis.
- Stronger retrieval evaluation datasets.
- Improved semantic ranking and test recommendations.
- Automated repository indexing and refresh.
- Enhanced answer-quality and reliability checks.
- Optional hosted LLM integration.

## Learning Outcomes

Impactora demonstrates practical implementation of:

- Python programming and software engineering.
- Abstract Syntax Tree (AST) parsing.
- Code dependency analysis and graph-based reasoning.
- Machine learning embeddings and semantic retrieval.
- Hybrid information retrieval techniques.
- Reciprocal Rank Fusion.
- Retrieval-Augmented Generation (RAG).
- Local Large Language Model integration.
- Automated testing and retrieval evaluation.
- AI-powered developer tooling.

## License

Choose and add an appropriate open-source license before distributing this project.

---

**Impactora — Intelligent Codebase Investigator**

*Making software repositories easier to understand, analyze, and maintain through AI-powered code intelligence.*
