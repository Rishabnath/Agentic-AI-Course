# Agentic AI Course — Simple Study Notes

**Course:** Complete Agentic AI Course in 10 Hours (Krish Naik) — https://youtu.be/rV3HJ4LEZ7k  
**Rule for these notes:** Simple, plain-English theory + analogies + short code snippets for quick revision in free time.

---

## Course Progress Roadmap

- [x] Basics: LLM vs. AI Agent, Gen AI vs. Agentic AI, ReAct Architecture
- [ ] `00:02:31` LangChain Course (v1 `create_agent`, tools, middleware, structured output)
- [ ] `02:35:12` LangGraph Course (state, nodes, edges, loops, memory)
- [ ] `05:02:29` RAG Course (vector DB retrieval)
- [ ] `07:10:43` Vectorless RAG
- [ ] `08:02:11` Deep Agents
- [ ] `08:45:43` Guardrails
- [ ] `09:22:55` LLM Evaluation
- [ ] `10:30:25` LLM Gateways

---

## 1. LLM vs. AI Agent

- **LLM (Large Language Model):** The AI **brain** (like Gemini, GPT, Claude). You give it a prompt, it predicts the best text reply from its training, and it stops. It cannot check live data or take actions by itself.
- **AI Agent:** A **system built around an LLM** that gives the brain **hands and memory**. It can plan steps, call external tools (web search, APIs, code, files), read the result, and keep looping until your goal is done.

**Simple Analogy:** An LLM is a smart advisor who only answers questions. An AI Agent is an assistant who actually goes out, checks live info, and finishes the task.

| Feature | LLM | AI Agent |
| :--- | :--- | :--- |
| **Main Job** | Generate text/code | Complete multi-step tasks |
| **How it runs** | Single pass (Prompt -> Reply) | Loop (Plan -> Act -> Observe -> Repeat) |
| **Live data / tools** | None on its own | Uses APIs, web search, files, code |
| **Example** | Writing a sample travel plan | Checking live flights, checking your calendar, and booking |

---

## 2. Gen AI vs. Agentic AI (Gemini vs. Google Antigravity)

- **Generative AI (Gen AI):** AI that **creates new content** (text, code, images, audio, video). LLMs are part of Gen AI.
- **Agentic AI:** Built **on top of Gen AI**. It uses a Gen AI model as its brain to work with live data, use tools, and finish real tasks autonomously.

**How Gemini & Google Antigravity fit together:**
- **Gemini** = Google's **Gen AI model family** (the engine).
- **Google Antigravity** = Google's **Agentic AI platform** (desktop app, IDE, CLI, API) that runs Gemini (or other models) inside an agent loop to edit files, run commands, browse the web, and complete tasks.

> **Easy way to remember:** **Gemini is the engine; Antigravity is the self-driving car built around it.**

---

## 3. ReAct Architecture (Reason + Act)

**ReAct** is the core loop that powers most AI agents. Instead of guessing in one shot, the agent repeats 3 steps until it has enough info:

1. **Thought (Reason):** The LLM thinks about what it needs next.  
   *Example: "I don't know today's weather in Kochi, so I should call the weather tool."*
2. **Action (Act):** The LLM calls a tool with structured inputs.  
   *Example: `get_weather("Kochi")`*
3. **Observation:** The tool runs and sends the real result back to the LLM.  
   *Example: `"29°C, partly cloudy"`*
4. **Repeat or Finish:** If it needs more info, it goes back to **Thought**. Once it has enough, it gives the **Final Answer**.

---

## 4. How Modern LangChain Works (v1.0+ & LangGraph)

- **Old way (skip this):** Older tutorials used `AgentExecutor` or `create_react_agent` — those are legacy/deprecated (moved to `langchain-classic`).
- **Modern way (2025–2026):** LangChain and LangGraph work together as two layers:
  - **LangChain (`create_agent`):** The simple, high-level API you write. You pass a model, tools, system prompt, and optional **middleware** (for human approval, retries, PII masking, or chat trimming).
  - **LangGraph:** The **engine running underneath `create_agent`**. It manages the ReAct loop as a graph with persistent memory, streaming, error recovery, and human-in-the-loop pauses.
  - **LangSmith:** Tool for tracing/debugging every Thought/Action/Observation step and deploying agents.

### Minimal Modern LangChain Example

```python
from langchain.agents import create_agent

agent = create_agent(
    model="google_genai:gemini-3.5-flash-lite",
    tools=[get_weather],
    system_prompt="Help the user by checking live weather.",
)

result = agent.invoke({"messages": [("user", "What's the weather in Kochi?")]})
```

### When to Use Which

| Tool | Use it when... |
| :--- | :--- |
| **LangChain (`create_agent`)** | You want a standard tool-using ReAct agent fast |
| **LangGraph (`StateGraph`)** | You need custom branching, strict step-by-step control, or multi-agent workflows |
| **LangSmith** | You want to debug, evaluate, or deploy your agent |

### Quick Notebook Tip: Seeing the Agent Diagram

Assigning `agent = create_agent(...)` in a Jupyter cell creates the agent silently with no output. To display its graph diagram, put `agent` on the last line of the cell:

```python
agent = create_agent(
    model="gpt-4o",
    tools=[],
    system_prompt="You are a helpful assistant that translates English to French.",
)
agent  # displays the graph diagram in Jupyter
```

