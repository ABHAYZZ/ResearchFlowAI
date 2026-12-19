<div align="center">

# ResearchFlowAI- Blog Writing Agent

**An autonomous, research-aware agent that turns a single topic into a complete, illustrated blog post.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-agent%20orchestration-1C3C3C)
![LangChain](https://img.shields.io/badge/LangChain-OpenAI-412991)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)

</div>

---

## Overview

Most "write me a blog" tools run one prompt and return one blob of text. This project is a **multi-step agentic workflow** built with LangGraph. It first decides *whether* a topic needs fresh research, gathers evidence from the web when it does, plans the post as a set of tasks, writes the sections **in parallel**, and finally stitches everything together and generates matching images.

You enter a topic in a Streamlit app. You get back a finished Markdown blog post, its images, and a full view of the plan and evidence behind it.



## Key features

- **Adaptive research routing:** an LLM router classifies each topic as `closed_book` (evergreen), `hybrid` (evergreen plus current examples), or `open_book` (news and "latest" topics), and only searches the web when needed.
- **Web research with Tavily:** generates targeted search queries and collects evidence, with the recency window adapting to the topic type.
- **Structured planning:** the orchestrator produces a typed plan (a list of tasks, one per section) using Pydantic structured output.
- **Parallel section writing:** a fan-out step dispatches each section to its own worker using LangGraph's `Send` API.
- **Reducer subgraph:** merges the sections, decides where images belong, generates them with Gemini, and places them in the final Markdown.
- **Transparent UI:** Streamlit tabs for the Plan, Evidence, Blog Preview, Images and Event Log, with downloads for the Markdown file and a ZIP bundle of Markdown plus images.

## Architecture

```mermaid
flowchart TD
    A([Topic]) --> B[Router]
    B -->|needs research| C[Research - Tavily]
    B -->|closed book| D[Orchestrator]
    C --> D
    D -->|fan-out per section| E1[Worker 1]
    D --> E2[Worker 2]
    D --> E3[Worker N]
    E1 --> F
    E2 --> F
    E3 --> F
    subgraph F[Reducer subgraph]
        direction TB
        G[Merge content] --> H[Decide images]
        H --> I[Generate and place images]
    end
    F --> J([Markdown blog and images])
```

| Node | Responsibility |
| --- | --- |
| `router` | Decides the research mode and generates search queries |
| `research` | Runs Tavily searches and builds an evidence pack |
| `orchestrator` | Builds the blog plan as structured tasks |
| `worker` | Writes one section, using evidence and citations where required |
| `reducer` | Merges sections, plans images, generates and inserts them |

## Tech stack

| Area | Tools |
| --- | --- |
| Orchestration | LangGraph, LangChain |
| LLM | OpenAI `gpt-4.1-mini` |
| Web search | Tavily |
| Image generation | Google Gemini (`gemini-2.5-flash-image`) |
| Data modeling | Pydantic |
| Frontend | Streamlit, pandas |

## Getting started

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/blog-writing-agent.git
cd blog-writing-agent

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Configuration

Copy `.env` and add your keys:

```
OPENAI_API_KEY=your_openai_key
TAVILY_API_KEY=your_tavily_key
GOOGLE_API_KEY=your_google_gemini_key
```

### Run

```bash
streamlit run bwa_frontend.py
```

## Project structure

```
.
├── bwa_backend.py                     # Final LangGraph agent (router, research, orchestrator, workers, reducer)
├── bwa_frontend.py                    # Streamlit app
├── 1_bwa_basic.ipynb                  # Stage 1: basic agent
├── 2_bwa_improved_prompting.ipynb     # Stage 2: improved prompting
├── 3_bwa_research.ipynb               # Stage 3: research step
├── 4_bwa_research_fine_tuned.ipynb    # Stage 4: refined research flow
├── 5_bwa_image.ipynb                  # Stage 5: image generation
├── tavily_test.ipynb                  # Tavily API test
├── requirements.txt
└── .env.example
```


## What I learned

- Designing stateful, branching workflows in LangGraph (conditional edges, subgraphs, shared state)
- Using structured output with Pydantic to make LLM decisions reliable and typed
- Running parallel LLM tasks with the `Send` fan-out pattern and merging the results
- Combining retrieval (web search) with generation, and deciding when retrieval is worth it
- Wrapping an agent in a usable Streamlit interface with downloadable outputs
