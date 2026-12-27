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

---

## 5. Two Ways to Initialize a Chat Model in LangChain

Both ways call the **exact same model** on Google's servers and both use the `langchain-google-genai` wrapper under the hood:

1. **Universal way (`init_chat_model`) — Best for switching providers easily:**
   ```python
   from langchain.chat_models import init_chat_model
   model = init_chat_model("google_genai:gemini-3.5-flash-lite")
   ```
   *Switch between Gemini, OpenAI, or Groq by changing just the model string.*

2. **Provider-specific way (`ChatGoogleGenerativeAI`) — Best for Gemini-specific options:**
   ```python
   from langchain_google_genai import ChatGoogleGenerativeAI
   model = ChatGoogleGenerativeAI(model="gemini-3.5-flash-lite")
   ```
   *Gives direct IDE autocomplete for Gemini-only settings.*

**Note on `.env`:** `load_dotenv()` automatically puts `GOOGLE_API_KEY` into `os.environ`—you don't need to manually reassign `os.environ["GOOGLE_API_KEY"] = os.getenv("GOOGLE_API_KEY")`.

---

## 6. `bind_tools()` vs. `create_agent()` (Why `response.content` Can Be Empty)

- **`model.bind_tools([my_tool])`** only **tells the LLM** what tools exist. When you run `response = model.invoke(...)`, the LLM **does NOT execute the Python function**.
  - Instead, `response.content` is **empty (`""`)**, and `response.tool_calls` holds the tool request (a list of dicts with `name`, `args`, `id`).
- **`create_agent(model=..., tools=[my_tool])`** runs the full **ReAct loop**: it reads `response.tool_calls`, executes your Python function, feeds the result back to the LLM, and returns the final text answer.

```python
for tc in response.tool_calls:
    print("Tool Name:", tc["name"])
    print("Tool Args:", tc["args"])
```



---

## 5. Tool-Calling Agent in Action (Code, Message Trace & Graph Diagram)

### Plain-English Flow

First, we create a simple Python function called `get_weather(city: str) -> str` that takes a city name and returns a fixed string saying the weather in that city is sunny, and register it as a tool inside a LangChain agent powered by Gemini (`create_agent(model="google_genai:gemini-3.5-flash-lite", tools=[get_weather], system_prompt="You are a helpful assistant.")`). When we ask the agent `"What is the weather in Paris?"`, the model doesn't guess the answer—instead, it recognizes from the function's name, type hint, and docstring that `get_weather` can answer the question, so it requests a tool call with `city="Paris"`. LangChain then runs our Python function locally, grabs its returned data (`"The weather in Paris is sunny."`), and passes that result back to Gemini, which reads the tool's output and replies with the final answer: `"The weather in Paris is currently sunny."`

### What Happens Inside `agent.invoke(...)` (4 Messages)

1. **`HumanMessage`:** Your input question (`"What is the weather in Paris?"`).
2. **First `AIMessage` (Tool Call):** Instead of answering directly (`content=[]`), the model emits a structured `function_call` requesting `get_weather` with `{"city": "Paris"}`.
3. **`ToolMessage`:** LangChain executes `get_weather("Paris")` locally in Python and appends its return value (`"The weather in Paris is sunny."`) back into the conversation.
4. **Second `AIMessage` (Final Answer):** The model reads the `ToolMessage` result and writes the final natural-language reply: `"The weather in Paris is currently sunny."`

> **Quick Tip:** To grab only the final reply instead of the full trace, save the output as `res = agent.invoke(...)` and read `res["messages"][-1].content`.

### Reading the Agent Graph Diagram

- **`__start__` -> `model` (solid arrow):** Every user message always enters the graph at `__start__` and goes straight to the LLM (`model`).
- **`model` -> `tools` (dotted arrow):** A conditional branch. If the model decides it needs external data, it routes to the `tools` node (`__tools = get_weather`) to execute the Python function.
- **`tools` -> `model` (dotted arrow looping back):** Once the tool finishes running, its output (`ToolMessage`) is sent back to `model` so the LLM can read the result and decide whether to call another tool or write the final answer.
- **`model` -> `__end__` (dotted arrow):** Once the model has everything it needs and emits no more tool calls, it routes to `__end__` and returns the final answer to the user.

> **Easy way to remember:** Solid arrow = always happens. Dotted arrow = conditional decision made at runtime.

---

## 6. LLM Foundations (How LLMs Actually Work Under the Hood)

You do not need to train neural networks from scratch or master heavy math to build strong Agentic AI apps. Knowing these 6 core concepts in plain English removes the "black box" feeling and explains why tools, RAG, prompts, and context limits work the way they do.

- **1. Tokens & Context Window:** LLMs do not read full words—they chop text into small chunks called **tokens** (roughly 3–4 characters or ~3/4 of a word in English). Every request has a fixed **Context Window** (like a working desk): your system prompt, chat history, tool definitions, and tool outputs all have to fit on that desk at the same time.
- **2. How Data Is Fed In & Pretraining (Next-Token Prediction):** During pretraining, billions of web pages, books, and code files are converted into tokens and fed through a giant neural network. Its one job is simple: given the tokens so far, predict the most likely next token. By doing this trillions of times, the model learns grammar, facts, reasoning patterns, and code.
- **3. Transformers & Attention (High-Level):** Inside the model, the **Transformer** architecture uses a mechanism called **Attention**. Attention lets the model look back across the prompt and weigh which earlier words matter most for the word it is predicting right now (for example, figuring out what `"it"` refers to in a long sentence).
- **4. Post-Training (SFT & RLHF):** A raw pretrained model only knows how to autocomplete text like a giant autocomplete engine. Post-training—using **Supervised Fine-Tuning (SFT)** on example Q&A conversations and **Reinforcement Learning from Human Feedback (RLHF)**—turns it into a helpful chat assistant that follows system prompts and emits structured JSON tool calls.
- **5. Embeddings & Vectors:** An embedding model converts a piece of text into a list of numbers (a **vector**) that captures its meaning. Sentences with similar meaning end up mathematically close together, even if they use different words. This is the exact engine that powers semantic search and **RAG (Retrieval-Augmented Generation)**.
- **6. Temperature & Why Hallucinations Happen:** **Temperature** controls how creative or random the next-token choice is (`0` = focused/deterministic, higher = more varied). **Hallucinations** happen because an LLM is predicting plausible-sounding next tokens—not querying a verified database. That is exactly why Agentic AI gives the LLM **Tools** (live APIs/functions) and **RAG** (your real documents) to stay grounded in facts.

### Optional 1-Hour Side Watch

If you ever want a visual, zero-heavy-math walkthrough of all 6 concepts above, watch Andrej Karpathy's 1-hour YouTube talk **"Intro to Large Language Models"** alongside Krish Naik's course.

---

## 7. Executing `bind_tools()` Manually (Getting the Final Model Reply)

When using `model.bind_tools(...)` without `create_agent`, the model only returns a tool call request. To get the final natural-language answer from the model, you must run the tool with `.invoke(tc)` and send the resulting `ToolMessage` back to the model in a second `.invoke(messages)` call:

```python
from langchain_core.messages import HumanMessage

# 1. Send the user message
messages = [HumanMessage(content="What is the current weather in New York?")]
ai_msg = model_with_tools.invoke(messages)
messages.append(ai_msg)

# 2. Execute each requested tool call (passing `tc` returns a ToolMessage with tool_call_id)
for tc in ai_msg.tool_calls:
    tool_msg = get_current_weather.invoke(tc)
    messages.append(tool_msg)

# 3. Send the full history back to the model for the final answer
final_response = model_with_tools.invoke(messages)
print(final_response.content)
```

**Note on calling `@tool` functions:** `@tool` wraps your Python function into a `StructuredTool` object, so call it with `get_current_weather.invoke(tc)` (or `get_current_weather.invoke({"location": "New York"})`), not `get_current_weather("New York")`.

---

## 8. LangChain Messages (`role`, `content`, `metadata`)

Every message inside `messages = [...]` has 3 simple parts:

1. **`role` (Who is speaking?):**
   - `SystemMessage` (`system`): Rules/behavior for the model (e.g., *"You are a helpful assistant."*).
   - `HumanMessage` (`user`): The user's input question.
   - `AIMessage` (`assistant`): The model's reply (or its tool-call request).
   - `ToolMessage` (`tool`): The output returned by a Python tool function.
2. **`content` (What was said):**
   - The actual message payload—usually plain text (`"What is the weather in New York?"`), or a list of blocks when sending multimodal data (text + images/audio).
3. **`metadata` (Extra behind-the-scenes details):**
   - On `AIMessage`: `response_metadata` (model name, finish reason) and `usage_metadata` (input/output token counts for cost tracking).
   - On any message: optional fields like `id`, `name`, or custom tags you pass in for logging/tracking.

```python
from langchain_core.messages import SystemMessage, HumanMessage

messages = [
    SystemMessage(content="You are a concise weather assistant."),
    HumanMessage(content="What is the weather in New York?", name="rishab"),
]
response = model.invoke(messages)
print(response.content)         # The actual text reply
print(response.usage_metadata)  # Token counts (input, output, total)
```




