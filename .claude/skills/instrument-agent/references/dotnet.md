# .NET — `Progress.Observability.Instrumentation`

Verified against `Progress.Observability.Instrumentation` 1.2.2 on NuGet, as
wired (and proven to build and trace) in
[`observability-oss/dotnet-agent-starter`](https://github.com/observability-oss/dotnet-agent-starter)
— that repo is the canonical example; when in doubt, read its `Program.cs`
rather than reconstructing.

```bash
dotnet add package Progress.Observability.Instrumentation
```

(Installs the latest by default.) Current published versions:
`https://api.nuget.org/v3-flatcontainer/progress.observability.instrumentation/index.json`.

## Wiring — two touch points

**1. Initialize the tracer before the agent/client pipeline is built, and shut
it down in `finally` to flush:**

```csharp
using Progress.Observability.Extensions.AI;

var observabilityKey = config["Progress:Observability:ApiKey"];   // Integration key, ac_p_…
var tracing = !string.IsNullOrWhiteSpace(observabilityKey);

if (tracing)
{
    ObservabilityTracer.Initialize(new ObservabilityOptions
    {
        AppName = appName,            // the platform identity — short stable slug
        ApiKey = observabilityKey!,
    });
}
// … app runs …
finally
{
    if (tracing) ObservabilityTracer.Shutdown();   // flushes pending spans
}
```

Make tracing optional like this (warn loudly when the key is absent) so the app
still runs before observability is configured — but never silently.

**2. Attach to the `IChatClient` chain** — this is the proven capture point for
LLM calls and every `AIFunction` (tool) invocation:

```csharp
var agent = azureClient
    .GetChatClient(deployment)
    .AsIChatClient()
    .AddObservability()               // ← the instrumentation
    .AsAIAgent(instructions: instructions, name: appName, tools: tools);
```

For apps using `IChatClient` directly (no agent framework), `.AddObservability()`
goes in the same place — on the chat-client builder chain, before use.

## Configuration

Unlike the Python/TS SDKs, this package does **not** read env vars itself — the
key reaches `ObservabilityOptions.ApiKey` however the app's config does. Two
CI-verified patterns:

**Plain env (matches the other languages — simplest for new wiring):**

```csharp
var key = Environment.GetEnvironmentVariable("OBSERVABILITY_API_KEY");
```

**The app's config layering** (what the starter does — user secrets in dev,
env vars in prod) reading `Progress:Observability:ApiKey`:

```bash
# dev
dotnet user-secrets set "Progress:Observability:ApiKey" "ac_p_001_..."
# prod (double underscore = nested key)
export PROGRESS__OBSERVABILITY__APIKEY="ac_p_001_..."
```

Content capture (prompts/completions) is on by default —
`RecordInputs`/`RecordOutputs` on `ObservabilityOptions` are the off-switches
for sensitive systems; metadata keeps flowing either way.

## Verified against the platform

- `.AddObservability()` captures calls through **any** `IChatClient`
  implementation — including custom/test ones — so a stub client is a valid
  way to prove the pipeline before real model credentials exist (CI-verified).
- Spans arrive with kind `llm_call`, and `AIFunction` invocations through the
  agent pipeline (`AsAIAgent`) arrive with kind `tool` — a single
  `.AddObservability()` between `AsIChatClient()` and `AsAIAgent()` captures
  both (CI-verified). Verify by **kind**, not by span name — exact .NET span
  names are SDK-version-dependent and unpinned.
- The OpenAI client with a custom `Endpoint` (e.g. OpenRouter) traces
  identically to Azure OpenAI (CI-verified).

## Common failure modes

1. **No `Shutdown()` on exit** — console apps exit before the exporter flushes;
   the session's spans vanish. Also make Ctrl+C cancel gracefully instead of
   hard-killing (`Console.CancelKeyPress` + `e.Cancel = true`) so `finally`
   runs.
2. **Wrong key type** — `acm_…` (MCP, read) instead of `ac_p_…` (Integration).
3. **`AddObservability()` missing from a second client** — apps that build more
   than one `IChatClient` must attach it to each chain.
4. **Framework-level alternatives** — only the `IChatClient` path above is
   verified end-to-end; if the user wants instrumentation at a different layer,
   test against the platform before declaring success.
