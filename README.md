# LangGraph Specialist Swarm

A multi-agent content-creation workflow built with **LangGraph** and **Ollama** (`llama3.2`) using a cyclic Supervisor-routed state graph.

## Project Structure

```text
langgraph-specialist-swarm/
└── langgraph-swarm/
    ├── README.md           # Detailed architecture & Mermaid diagram
    ├── requirements.txt    # Core dependencies
    ├── run.py              # Interactive CLI entry point
    ├── visualize.py        # Outputs a Mermaid diagram of the compiled graph
    └── src/
        ├── state.py        # WorkflowState Pydantic schema
        ├── nodes.py        # supervisor_node, researcher_node, writer_node, qa_node
        └── graph_build.py  # Compiles the StateGraph and conditional routing
```

## How It Works

1. **`supervisor`** inspects `WorkflowState` (`topic`, `research`, `draft`, `review`) and routes to the next missing stage (`researcher` -> `writer` -> `qa` -> `end`).
2. **`researcher`** queries `ChatOllama(model="llama3.2")` for 3 key bullet points on `topic`.
3. **`writer`** drafts a short paragraph from the research notes.
4. **`qa`** reviews the draft and outputs `APPROVED` or a short critique.

## Setup & Usage

1. Ensure [Ollama](https://ollama.com/) is running locally with `llama3.2` pulled:
   ```bash
   ollama pull llama3.2
   ```
2. Install dependencies from `langgraph-swarm/`:
   ```bash
   cd langgraph-swarm
   pip install -r requirements.txt
   pip install langchain-ollama
   ```
3. Run the workflow or generate the graph diagram:
   ```bash
   python run.py
   python visualize.py
   ```
