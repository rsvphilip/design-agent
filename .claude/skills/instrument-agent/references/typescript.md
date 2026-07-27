# TypeScript / JavaScript — `@progress/observability`

Verified against `@progress/observability` 2.1.2 on npm (wraps
`@traceloop/node-server-sdk`; OpenTelemetry underneath). Install the latest
version and skim its README if it has moved past 2.1.x — prefer the published
package over this file where they disagree.

```bash
npm install @progress/observability
```

Match the project's manager: `yarn add @progress/observability` ·
`pnpm add @progress/observability`. Current published version:
`https://registry.npmjs.org/@progress/observability` → `.dist-tags.latest`.

**First decision: module system.** Check `package.json` — `"type": "module"`
(ESM) needs loader hooks registered *before the app loads*; CommonJS is a plain
synchronous init. Getting this wrong is the #1 "no spans" cause in Node.

## ESM (`"type": "module"`) — bootstrap file (preferred)

Create `bootstrap.ts` next to the entry point; it becomes the new entry:

```typescript
import '@progress/observability/register/hooks';   // must be first
import 'dotenv/config';                            // if the app uses dotenv

import { Observability } from '@progress/observability';

await Observability.instrument({
  appName: 'my-app',                               // the platform identity
  apiKey: process.env.OBSERVABILITY_API_KEY,       // Integration key, ac_p_…
});

await import('./src/app.js');                      // load the real app AFTER init
```

Run with `tsx bootstrap.ts` (or node with a TS loader). Alternative without a
bootstrap file: put the hooks import at the very top of the entry point and
load instrumented libraries via *dynamic* import after `instrument()` —
**LangChain in particular must be dynamically imported after init**:

```typescript
const { AzureChatOpenAI } = await import('@langchain/openai');
```

## CommonJS — synchronous init at the top of the entry point

```typescript
import { Observability } from '@progress/observability';

Observability.instrument({
  appName: 'my-app',
  apiKey: process.env.OBSERVABILITY_API_KEY,
});
// app code follows — dependencies are instrumented from here on
```

## Env vars (same contract as Python)

`OBSERVABILITY_APP_NAME`, `OBSERVABILITY_API_KEY`, `OBSERVABILITY_ENDPOINT`
(has a default — usually omit), `OBSERVABILITY_TRACE_CONTENT=false` (stop
sending prompt/completion text; metadata still flows).

Useful `instrument()` options: `traceContent: false`, `additionalTags: […]`,
`instruments` / `blockInstruments` (a `Set` of `ObservabilityInstruments`),
`debug: true`.

## What auto-instruments

`ObservabilityInstruments` (from the package's types, v2.1.2): OPENAI,
ANTHROPIC, COHERE, BEDROCK, **AZURE_OPENAI**, VERTEXAI, SAGEMAKER, OLLAMA,
GROQ, MISTRAL, TOGETHER, REPLICATE, ALEPHALPHA, GOOGLE_GENERATIVEAI,
TRANSFORMERS, WATSONX, LANGCHAIN, LLAMA_INDEX, CREW, HAYSTACK, OPENAI_AGENTS,
MCP, PINECONE, CHROMA, WEAVIATE, QDRANT, MILVUS, LANCEDB, MARQO, REDIS, MYSQL,
REQUESTS, URLLIB.

## Structure without a framework — spans with no LLM call

`wrapFunctionWithSpan` gives explicit trace boundaries (also the fix for flat
traces from older LangChain 0.3.x):

```typescript
import { ObservabilitySpanKind, wrapFunctionWithSpan } from '@progress/observability';

const tracedRun = wrapFunctionWithSpan(runAgent, 'MyAgent',
  { spanKind: ObservabilitySpanKind.AGENT });
await tracedRun(input);
```

Class methods can use the `@workflow` / `@task` / `@agent` / `@tool`
decorators; scoped tags via
`propagateAttributes(['tenant:acme'], () => { … })`. Wrapped/decorated
functions emit spans even with **no LLM call** — the keyless way to prove the
pipeline before model credentials exist.

## Flush on exit

```typescript
await Observability.shutdown();
```

Call it before the process exits (`finally`, or a SIGINT handler) — short-lived
scripts lose their last spans without it, which looks exactly like
"instrumentation doesn't work".

## What arrives on the platform (verified)

JS span names are prefixed with their kind — `workflow <name>`, `chat <model>`
— unlike Python's `<name>` / `openai.chat`. When verifying, match on the
kind (`llm_call`, `workflow`) or a kind-safe substring, never on a model name.
LangChain under this SDK reports **full chain hierarchy** in a single trace
(`workflow RunnableSequence` → prompt/parser workflows + `chat <model>` with
provider, tokens, and cost) — report that depth; if you see flat LLM-only
spans instead, the callback wiring didn't attach (check the dynamic-import
rule below).

## Common failure modes

1. **ESM app, no hooks import** (or hooks imported after app modules) — nothing
   is patched. The hooks line must execute first.
2. **LangChain statically imported before init** in ESM — flat or missing
   spans; switch to dynamic import after `instrument()`.
3. **Both `openai` and `langchain` installed, only one used** — pass
   `instruments: new Set([ObservabilityInstruments.OPENAI])` explicitly.
4. **Wrong key type** — `acm_…` (MCP, read) in place of `ac_p_…` (Integration).
5. **Missing shutdown** — spans dropped on exit. Add `await
   Observability.shutdown()`.
