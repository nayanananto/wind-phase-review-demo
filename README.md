# Wind Phase Review Lab

An interactive wind forecasting application with retrieval-augmented generation
(RAG). It predicts wind patterns, finds similar past conditions, and uses a large
language model (LLM) to explain the results and answer follow-up questions.

[Try the live demo](https://wind-phase-review-demo.onrender.com/)

The public demo uses a fixed KBOS observation snapshot ending on 11 June 2026 at
05:54 UTC. It shows the software's workflow, not current weather forecasts.

## How it works

Each question goes through a controlled LangGraph state machine. The graph uses
a fixed set of nodes and tools, so the LLM cannot invent actions or change a
forecast. Requests may contain one task or several tasks in the same prompt.

<p align="center">
  <img src="docs/langgraph-workflow.png" alt="LangGraph workflow showing session memory, request rewriting, task planning, a controller and controlled-tool loop, response synthesis, checking, and finalization" width="55%">
</p>

### Step by step

**1. Session and memory.** The web server gives each user a session, and the
session ID is used as the conversation thread. The first step loads that
thread's past turns and last results from a small JSON memory file.

**2. Rewrite and plan.** `rewrite_request` resolves references to an earlier
answer, such as "why was this phase selected?". It marks whether a follow-up
should use results produced in the current prompt or evidence stored in session
memory. `plan_request` then creates an ordered task queue. A single request has
one task; a compound request can combine forecasting, retrieval, state
explanation, and follow-up analysis.

**3. Controller and controlled tools.** `task_controller` sends one queued task
at a time to `controlled_tool_node`. That node can run:

- **Forecaster:** predicts the next wind phase with a Markov chain. It counts
  which phase followed the current one in past data.
- **Retriever:** finds the nearest historical windows using cosine similarity on
  embeddings.
- **State explainer:** collects the current state and its regime profile.
- **Follow-up analyser:** answers from current-turn results or selected session
  memory without rerunning a forecast or retrieval unnecessarily.

After a task finishes, its structured result is stored and control returns to
the controller. The loop continues until the queue is empty. Scientific tools
run without the LLM and produce evidence that can be checked independently.

**4. Synthesize, check, and reply.** When new scientific tasks are complete,
`synthesize_response` uses LangChain (`ChatOpenAI`) to turn their collected
evidence into one grounded answer. A session-memory follow-up is answered from
its selected memory evidence inside the same controlled-tool path, without a
second LLM call. `critic_check` checks the result, and `finalize` stores the
answer and execution trace before returning it to the interface.

**LangGraph and LangChain.** LangGraph manages shared state, task planning, the
controller loop, tool execution, and follow-up handling. LangChain connects the
approved evidence to the LLM. The LLM produces grounded explanations and helps
resolve ambiguous requests, while its routing choices remain restricted to the
system's supported request types.

Built with Python, FastAPI, LangChain, LangGraph, scikit-learn, and Docker.

## Example questions

Start with `predict next phase`, `explain current live state`, or
`retrieve similar historical windows`.

After a forecast, ask `why was this phase selected?`. After retrieving past
windows, ask `what does d mean here?`. Use `Now answer it in bengali.` for a
Bengali answer. Suggested questions follow the current conversation.

The system can also handle prompts with multiple tasks, such as`retrieve similar historical windows and find the closest and the farthest`.

## Run locally

Use Python 3.10. Configure your LLM provider's API key and model name for
explanations and follow-up answers. From this folder, run in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:OPENAI_API_KEY = "your-api-key"
$env:SEMANTIC_LLM_MODEL = "your-model-id"
.\.venv\Scripts\python.exe deployment\server.py
```

Open [localhost:7860](http://127.0.0.1:7860). For an OpenAI-compatible provider,
also set `OPENAI_API_BASE` to its API URL before starting the server. Keep API
keys on the server and out of Git.

See [deployment setup](DEPLOYMENT.md) for hosting and [data provenance](DATA_CARD.md)
for the bundled observations. This is a research demo, not an operational weather
service. Code is available under the [MIT License](LICENSE).
