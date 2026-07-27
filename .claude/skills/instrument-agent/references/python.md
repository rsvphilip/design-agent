# Python — `progress-observability`

Verified against `progress-observability` 1.4.3 on PyPI (wraps
`traceloop-sdk`; OpenTelemetry underneath). Install the latest version and skim
its README/changelog if it has moved past 1.4.x — prefer the published package
over this file where they disagree.

```bash
pip install progress-observability        # requires Python >= 3.10
```

Match the project's manager: `uv add progress-observability` ·
`poetry add progress-observability` · `pipenv install progress-observability`.
Current published version:
`https://pypi.org/pypi/progress-observability/json` → `.info.version`.

## Init — once, at process start, before any LLM client is constructed

```python
from progress.observability import Observability

Observability.instrument(
    app_name="my-app",                    # the platform identity — short stable slug
    api_key=os.environ["OBSERVABILITY_API_KEY"],   # Integration key, ac_p_…
    # endpoint="https://collector.observability.progress.com:443",  # default — omit
)
```

Every option can instead come from the environment, which is often the smaller
diff — `Observability.instrument()` with no arguments plus:

| Env var | Meaning |
|---|---|
| `OBSERVABILITY_APP_NAME` | app name |
| `OBSERVABILITY_API_KEY` | Integration key (`ac_p_…`) |
| `OBSERVABILITY_ENDPOINT` | collector override (has a default — usually omit) |
| `OBSERVABILITY_TRACE_CONTENT` | `false` → stop sending prompt/completion text; metadata still flows |

Useful `instrument()` kwargs: `trace_content=False` (sensitive data),
`additional_tags=["release:2.4.1"]` (global tags, ≤200 chars each),
`instruments=` / `block_instruments=` (a `set` of `ObservabilityInstruments`,
see below), `debug=True` (verbose logging when nothing arrives).

## What auto-instruments

Anything in `ObservabilityInstruments` (maps 1:1 to Traceloop instruments) is
captured with no further code changes:

- **LLM providers:** OPENAI, ANTHROPIC, COHERE, BEDROCK, VERTEXAI, SAGEMAKER,
  OLLAMA, GROQ, MISTRAL, TOGETHER, REPLICATE, ALEPHALPHA, GOOGLE_GENERATIVEAI,
  TRANSFORMERS, WATSONX
- **Agent/chain frameworks:** LANGCHAIN, LLAMA_INDEX, CREW, HAYSTACK,
  OPENAI_AGENTS, MCP
- **Vector stores:** PINECONE, CHROMA, WEAVIATE, QDRANT, MILVUS, LANCEDB,
  MARQO, REDIS, PYMYSQL
- **HTTP:** REQUESTS, URLLIB3

A framework not on this list still gets structure via decorators (next
section) — say so instead of over-promising.

## Decorators — structure, and spans without an LLM

```python
from progress.observability import workflow, task, agent, tool

@workflow(name="handle_ticket")        # top-level unit — one per user request
def handle_ticket(text: str): ...

@task(name="summarize")                # steps inside a workflow
def summarize(text: str): ...

@agent(name="triage_agent")            # an autonomous sub-agent
@tool(name="kb_lookup")                # a callable tool
```

Decorated functions emit spans even with **no LLM call** — the keyless way to
prove the pipeline end-to-end before model credentials exist. Decorators accept
`tags=[…]`; scoped tags for a block:

```python
from progress.observability import propagate_attributes

with propagate_attributes(tags=["tenant:acme"]):
    my_agent_function()      # spans inside inherit the tags
```

## Flush on exit

Spans are sent eagerly by default (`disable_batch=True`), which suits
short-lived scripts. For servers/daemons where batching is enabled, or whenever
the process may exit quickly, flush before exit — a lost final span looks
exactly like "instrumentation doesn't work".

## Common failure modes

1. **Init after the LLM client import/construction** — clients created before
   `instrument()` may go untraced. Move init to the top of the entry point.
2. **Wrong key type** — `acm_…` (MCP, read) in place of `ac_p_…` (Integration,
   write). The app needs the Integration key.
3. **Both `openai` and `langchain` installed but only one used** — pass an
   explicit `instruments={ObservabilityInstruments.OPENAI}` set if spans don't
   appear; co-presence can confuse auto-detection.
   Conversely, a LangChain app may surface only `openai.chat` LLM spans (the
   client underneath) with no chain-level workflow/task spans — that's the
   openai instrumentation carrying the load. Report that depth honestly; add
   `@workflow`/`@task` decorators on the app's own entry points if the user
   wants chain structure.
4. **Silent misconfig** — re-run with `debug=True` (or
   `OBSERVABILITY_DEBUG=true`) to see exporter errors on stdout.
5. **`ModuleNotFoundError: No module named 'httpx'` at import** —
   `traceloop-sdk` (0.59.x) imports `httpx` without declaring it as a
   dependency. Add `httpx` to the project's dependencies alongside
   `progress-observability` (verified against 0.59.2; drop it once fixed
   upstream).
