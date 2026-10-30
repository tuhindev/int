# Agentic AI Interview Handbook

## Table of Contents

1. [Agent Architectures](#1-agent-architectures)
2. [Design Patterns](#2-design-patterns)
3. [Tool Use](#3-tool-use)
4. [Function Calling in Agents](#4-function-calling-in-agents)
5. [Planning, Reasoning](#5-planning-reasoning)
6. [Decomposition](#6-decomposition)
7. [Memory Systems for Agents](#7-memory-systems-for-agents)
8. [Multi-Agent Coordination](#8-multi-agent-coordination)
9. [Communication](#9-communication)
10. [Cross-Reference Index](#cross-reference-index)
11. [Library Quick-Reference](#library-quick-reference)
12. [Interview Prep Cheat Sheet](#interview-prep-cheat-sheet)

## How to Read This Handbook

Each topic follows the same arc: Problem → Concept → Libraries → Code → Scenario → Interview Answer → Traps → Related Concepts. It's written for a senior engineer refreshing on agentic AI systems — fundamentals are assumed, and every pattern shown reflects current production practice, not a historical survey.

---

## 1. Agent Architectures

### The Problem (Why This Exists)

A support-ticket triage system starts as a single prompt: "classify this ticket and draft a reply." It works until tickets require checking order status, refund eligibility, and shipping SLAs before answering. Bolting all of that into one giant prompt with inline `if/else` string matching turns into an unmaintainable wall of instructions — the model ignores half of it, latency balloons because every call carries the full context, and one bad edit to the prompt silently breaks three unrelated behaviors. There's no clean seam between "decide what to do" and "do it." Without an explicit architecture, the system has no place to hang retries, tool boundaries, or state — every fix is a prompt patch on top of another prompt patch.

### Core Concept

An agent architecture is the control loop that wires together *perception* (input + tool results), *reasoning* (an LLM call that decides the next action), and *action* (tool execution or a final response). The mental model: an agent is not a smarter prompt, it's a loop with a stopping condition.

```
        ┌─────────────────────────────────────────┐
        │                 Orchestrator              │
        │                                            │
 input →│  ┌───────┐   act   ┌────────┐   result     │
        │  │  LLM   │───────▶│  Tool  │──────┐      │
        │  │(reason)│         │executor│      │      │
        │  └───┬───┘         └────────┘      │      │
        │      │  ▲───────────────────────────┘      │
        │      │  observe (append result to context)  │
        │      ▼                                       │
        │  done? ──no──▶ loop back to LLM              │
        │      │yes                                    │
        └──────┼─────────────────────────────────────┘
               ▼
           final answer
```

The three architecture families she'll be asked to compare:

- **Reactive / single-shot**: one LLM call, no loop, no memory of its own actions. Fine for classification or extraction.
- **ReAct-style loop** (reason → act → observe, repeat): the LLM interleaves a thought, a tool call, and an observation until it decides it's done. This is the default for most production agents today.
- **Plan-and-execute**: a planner LLM call produces a multi-step plan up front; an executor (often a simpler loop or even non-LLM code) works through the steps, only calling back to the LLM for re-planning when a step fails or returns unexpected data. This trades some flexibility for lower cost and more predictable execution order.

The architecture choice is really a question of *how much autonomy per token you're willing to pay for* — a plan-and-execute agent is cheaper and more auditable; a tight ReAct loop is more adaptive to surprises.

### Relevant Libraries

| Purpose | Python Library | C# Library | One-Line Description |
|---------|---------------|-------------|----------------------|
| Direct model calls (build your own loop) | `anthropic` (`from anthropic import Anthropic`) | `Anthropic.SDK` (`using Anthropic.SDK;`) | Lowest-level building block — full control over the loop, no framework overhead. |
| Agentic loop with built-in tool-execution | `anthropic` `client.beta.messages.tool_runner` | — | Runs the reason→act→observe loop for you against a set of local tool functions. |
| Graph-based agent orchestration | `langgraph` (`from langgraph.graph import StateGraph`) — `pip install langgraph` | `Microsoft.SemanticKernel.Agents` (`using Microsoft.SemanticKernel.Agents;`) — `dotnet add package Microsoft.SemanticKernel.Agents.Core` | Explicit state machine for the agent loop when branching/looping logic gets complex. |
| Agent framework with planners | `pydantic-ai` (`from pydantic_ai import Agent`) — `pip install pydantic-ai` | `Microsoft.SemanticKernel.Planning` (`using Microsoft.SemanticKernel.Planning;`) | Typed, validated agent definitions with structured output. |

### Code Examples

**❌ The Wrong Way (Python)**
```python
# One giant prompt trying to do routing, tool selection, and reply generation at once
def handle_ticket(ticket_text):
    prompt = f"""
    Here's a support ticket: {ticket_text}
    If it's about a refund, check eligibility somehow, then check shipping status,
    then decide if we owe an apology, then write a reply, and also decide the
    subject line, and also flag if it needs escalation, and use the customer's tone.
    """
    return llm_call(prompt)  # single shot, no tool calls, no loop
```
**Why this breaks:** There's no mechanism for the model to actually *check* refund eligibility or shipping status — it can only hallucinate plausible-sounding values, and there's no stopping condition or intermediate observation, so failures surface only after the reply is already sent to the customer.

**✅ The Right Way (Python)**
```python
from anthropic import Anthropic

client = Anthropic()
tools = [check_refund_eligibility, get_shipping_status]  # local tool functions

def handle_ticket(ticket_text: str) -> str:
    messages = [{"role": "user", "content": ticket_text}]
    for _ in range(5):  # bounded loop, not infinite
        response = client.messages.create(
            model="claude-sonnet-5",
            max_tokens=1024,
            tools=tool_schemas,
            messages=messages,
        )
        if response.stop_reason != "tool_use":
            return response.content[0].text  # agent decided it's done
        messages.append({"role": "assistant", "content": response.content})
        tool_results = [run_tool(block) for block in response.content if block.type == "tool_use"]
        messages.append({"role": "user", "content": tool_results})
    raise RuntimeError("Agent did not converge within step budget")
```

**✅ The Right Way (C#)**
```csharp
using Anthropic.SDK;
using Anthropic.SDK.Messaging;

var client = new AnthropicClient();
var messages = new List<Message> { new(RoleType.User, ticketText) };

for (int step = 0; step < 5; step++)
{
    var response = await client.Messages.GetClaudeMessageAsync(new MessageParameters
    {
        Model = "claude-sonnet-5",
        MaxTokens = 1024,
        Tools = toolDefinitions,
        Messages = messages
    });

    if (response.StopReason != "tool_use")
        return response.Content.OfType<TextContent>().First().Text;

    messages.Add(new Message(RoleType.Assistant, response.Content));
    var toolResults = await RunToolsAsync(response.Content);
    messages.Add(new Message(RoleType.User, toolResults));
}
throw new InvalidOperationException("Agent did not converge within step budget");
```

**Why this works:** The loop gives the model a real chance to observe actual refund/shipping data before writing the reply, and the bounded step count turns an open-ended risk (infinite loop, runaway cost) into a controlled failure mode.

### Real-World Scenario

**Situation:** An e-commerce support platform handling ~15K tickets/day routes tickets through a single-shot classifier prompt.
**Problem:** Refund and shipping questions required live data the single prompt couldn't fetch, so ~30% of auto-replies contained fabricated order details.
**Solution:** Replaced the single-shot call with a bounded ReAct loop with two tools (order lookup, shipping-carrier API) and a 4-step cap.
**Result:** Fabricated-detail rate dropped to near zero, and average handling cost per ticket rose only modestly since most tickets converge in 1-2 tool calls.

### Interview-Ready Answer

```
🎤 INTERVIEW ANSWER: Agent Architectures

"An agent architecture is really about turning a single LLM call into a loop with
a stopping condition — reason about what to do, act on it via a tool, observe the
result, and repeat until the model decides it's done or you hit a step budget.
The design choice is how much of that loop you front-load: a plan-and-execute
architecture has the model draft the whole plan up front and only re-plans on
failure, which is cheaper and easier to audit, while a tight ReAct loop re-reasons
every step, which adapts better to surprises but costs more tokens."
```

**Follow-up questions an interviewer might ask:**
- How do you prevent an agent from looping forever?
- What's the difference between an agent and a chain (like a fixed pipeline)?
- How do you decide between ReAct and plan-and-execute for a given task?

**One-line answers:**
- Cap the number of loop iterations and treat exceeding it as a hard failure, not a retry.
- A chain executes a fixed sequence regardless of intermediate results; an agent's next step depends on what the previous step actually returned.
- Use plan-and-execute when steps are largely known in advance and cost/predictability matter; use ReAct when the task is exploratory and each step genuinely depends on the last.

### Common Interview Traps

- **Trap:** "An agent is just a chatbot with more tools."
  **Reality:** The defining feature is the control loop and the fact that its next action is *conditioned on observed tool output*, not just conversation history — that's what separates it from a chained pipeline.
- **Trap:** "More autonomy is always better."
  **Reality:** Unbounded autonomy trades predictability and cost control for flexibility; production systems almost always cap steps, tools, and scope deliberately.

### Related Concepts

- [Design Patterns](#2-design-patterns) — architectural styles (ReAct, Reflexion, etc.) are specific instances of the general control-loop shape described here.
- [Planning, Reasoning](#5-planning-reasoning) — the "reason" step in the loop is where planning strategies actually plug in.
- [Multi-Agent Coordination](#8-multi-agent-coordination) — extends a single control loop into several cooperating loops.

---

## 2. Design Patterns

### The Problem (Why This Exists)

Once you've built one working agent loop, the next five feel like they should reuse the same shape — but without named patterns, every team reinvents its own variant of "let the model retry when it's wrong" or "let the model check its own work," each with subtly different bugs. A fraud-review agent that lets the model self-correct without any check ends up rubber-stamping its own mistakes; one that always retries from scratch burns tokens re-deriving context it already had. Without a shared vocabulary of patterns, code reviews turn into re-litigating the same architecture decisions project after project.

### Core Concept

Agent design patterns are named, reusable shapes for the reasoning loop — think of them the way GoF patterns named reusable shapes for object composition. The ones that matter in interviews:

- **ReAct (Reason + Act):** interleave a thought, a tool call, and an observation each step. Simple, general-purpose, the default starting point.
- **Reflexion / Self-Refine:** after producing an output, the agent (or a second call) critiques it against explicit criteria and revises — a *verification* step distinct from the generation step.
- **Plan-and-Execute:** separate the "what are the steps" call from the "do the steps" execution, re-planning only on failure.
- **Orchestrator-Worker:** a coordinating agent decomposes a task and dispatches sub-tasks to specialized worker agents/tools, then synthesizes their outputs.
- **Evaluator-Optimizer:** one call generates, a separate call scores against a rubric, and the loop repeats until the score passes a threshold — useful when quality is measurable but hard to get right in one pass.

```
ReAct:                Reflexion:                Evaluator-Optimizer:
Thought → Act          Generate                  Generate
   ↑        │             │                         │
   └─Observe┘          Critique ──fail──┐          Evaluate ──below bar──┐
                           │            │             │                  │
                        pass│           │          above bar│            │
                           ▼            ▼             ▼                  │
                        Output    Revise & retry    Output          Optimize ┘
```

The mental model: pick the pattern based on *where quality risk lives*. If the risk is "doesn't know what to do next," use ReAct. If the risk is "produces a plausible-but-wrong first draft," use Reflexion or Evaluator-Optimizer. If the risk is "task is too broad for one context window," use Orchestrator-Worker.

### Relevant Libraries

| Purpose | Python Library | C# Library | One-Line Description |
|---------|---------------|-------------|----------------------|
| Hand-rolled patterns (no framework) | `anthropic` (`from anthropic import Anthropic`) | `Anthropic.SDK` (`using Anthropic.SDK;`) | Most production agent patterns are a few dozen lines — frameworks are optional, not required. |
| Graph-based pattern composition | `langgraph` (`from langgraph.graph import StateGraph`) — `pip install langgraph` | `Microsoft.SemanticKernel.Agents` — `dotnet add package Microsoft.SemanticKernel.Agents.Core` | Encodes patterns like Evaluator-Optimizer as explicit graph nodes/edges with conditional routing. |
| Structured multi-agent patterns | `crewai` (`from crewai import Agent, Crew`) — `pip install crewai` | — | Higher-level abstraction for orchestrator-worker style patterns with role definitions. |

### Code Examples

**❌ The Wrong Way (Python)**
```python
# "Self-correction" that never actually checks anything — just asks the model to
# "double check" in the same call, which doesn't add real verification
def generate_sql(question):
    prompt = f"Write SQL for: {question}. Please double check your work carefully."
    return llm_call(prompt)  # no separate critique step, no execution against real schema
```
**Why this breaks:** Asking a single generation call to "double check" itself doesn't introduce new information or a different vantage point — the model tends to just restate its first answer with added confidence, so errors (wrong column names, missing joins) pass straight through.

**✅ The Right Way (Python)**
```python
def generate_sql_with_evaluator(question: str, schema: str, max_rounds: int = 3) -> str:
    sql = generate(question, schema)
    for _ in range(max_rounds):
        critique = evaluate(sql, schema, question)  # separate call, separate prompt
        if critique.passes:
            return sql
        sql = revise(sql, critique.feedback)
    raise RuntimeError(f"SQL failed evaluation after {max_rounds} rounds")

def evaluate(sql, schema, question):
    prompt = f"Schema:\n{schema}\nQuestion: {question}\nSQL:\n{sql}\n" \
             "Check: do all columns/tables exist in the schema? Does it answer the question? " \
             "Respond with PASS or FAIL and specific feedback."
    return parse_critique(llm_call(prompt))
```

**✅ The Right Way (C#)**
```csharp
public async Task<string> GenerateSqlWithEvaluatorAsync(string question, string schema, int maxRounds = 3)
{
    var sql = await GenerateAsync(question, schema);
    for (int round = 0; round < maxRounds; round++)
    {
        var critique = await EvaluateAsync(sql, schema, question); // separate call
        if (critique.Passes) return sql;
        sql = await ReviseAsync(sql, critique.Feedback);
    }
    throw new InvalidOperationException($"SQL failed evaluation after {maxRounds} rounds");
}
```

**Why this works:** The evaluator call has its own prompt focused purely on checking against the schema, giving it a genuinely different vantage point than the generator — that separation is what catches column/table mismatches the generator's own restatement would miss.

### Real-World Scenario

**Situation:** A natural-language-to-SQL feature on an analytics platform serving internal dashboards.
**Problem:** Generated queries referenced non-existent columns roughly 1 in 8 times, silently returning empty or wrong dashboards.
**Solution:** Added an Evaluator-Optimizer loop — a second call validates generated SQL against the actual schema and known join keys before execution, feeding failures back for revision.
**Result:** Invalid-query rate dropped from ~12% to under 2%, at the cost of one extra LLM call on the ~12% of queries that needed revision — a net win on both reliability and total cost since bad queries previously required manual follow-up.

### Interview-Ready Answer

```
🎤 INTERVIEW ANSWER: Design Patterns (for agents)

"Agent design patterns are reusable shapes for where you put quality control in
the loop. ReAct interleaves reasoning and tool calls for open-ended tasks.
Reflexion or Evaluator-Optimizer add a genuinely separate critique step when the
risk is a plausible-but-wrong first draft — like a text-to-SQL feature where a
second call validates the query against the real schema before running it.
Orchestrator-Worker splits a task too big for one context into sub-tasks handled
by specialized workers. Picking the right pattern is about knowing where the
quality risk actually lives."
```

**Follow-up questions an interviewer might ask:**
- Why not just ask the model to self-check in the same completion?
- When would Orchestrator-Worker be worse than a single agent?
- How do you decide when to stop retrying in an Evaluator-Optimizer loop?

**One-line answers:**
- A single completion tends to restate its own answer with more confidence rather than genuinely re-examining it; a separate call with a different prompt gives real independent scrutiny.
- When sub-tasks are tightly coupled and splitting them loses shared context that all of them need — coordination overhead exceeds the benefit.
- Cap by round count and/or a critique score threshold, and treat exhausting the budget as a hard failure surfaced to a human, not a silent pass-through.

### Common Interview Traps

- **Trap:** "Reflexion means the model corrects itself in one shot."
  **Reality:** Reflexion requires an actual separate evaluation pass with distinct criteria — without that separation it's just re-prompting, which doesn't reliably catch errors.
- **Trap:** "Orchestrator-Worker is always better for complex tasks."
  **Reality:** It adds coordination and synthesis overhead; for tasks under one context window with no natural parallelism, a single well-structured ReAct loop is simpler and cheaper.

### Related Concepts

- [Agent Architectures](#1-agent-architectures) — patterns are specific implementations of the general control-loop shape.
- [Decomposition](#6-decomposition) — Orchestrator-Worker relies on decomposition to split the task.
- [Planning, Reasoning](#5-planning-reasoning) — Plan-and-Execute pattern is essentially planning applied at the architecture level.

---

## 3. Tool Use

### The Problem (Why This Exists)

An inventory-management agent needs to check stock levels, but "checking stock" means hitting a live database — something the model cannot do on its own no matter how well it's prompted. Without a formal tool-use mechanism, teams resort to having the model *generate* a plausible stock number from context, or worse, generate a shell command as free text that a downstream script naively `eval`s. Both routes produce answers that look confident and are frequently wrong or dangerous. Tool use exists to give the model a bounded, structured way to reach outside its own weights for real data or real effects, with a clear contract at the boundary.

### Core Concept

Tool use is the mechanism by which an LLM requests that *external code* run on its behalf, with the results fed back into its context. The model doesn't execute anything — it emits a structured request (name + arguments matching a schema), and your code is the one that actually runs it, checks permissions, and returns a result.

```
 Model                         Your Code                   External System
   │                               │                              │
   │  "I need stock_level(sku=X)"  │                              │
   ├──────────────────────────────▶│                              │
   │                               │  validate args against schema │
   │                               ├─────────────────────────────▶│
   │                               │         query DB              │
   │                               │◀─────────────────────────────┤
   │◀──────────────────────────────┤   result: {qty: 42}           │
   │  continues reasoning with      │                              │
   │  real data in context          │                              │
```

Key mental shift: the tool boundary is a *trust boundary*, not just a data-fetch mechanism. The model chooses to call a tool and with what arguments; your code decides whether that call is safe to actually execute (auth, rate limits, argument sanitization) before it touches anything real.

### Relevant Libraries

| Purpose | Python Library | C# Library | One-Line Description |
|---------|---------------|-------------|----------------------|
| Tool schema + execution loop | `anthropic` (`from anthropic import Anthropic`) | `Anthropic.SDK` (`using Anthropic.SDK;`) | Native tool-use support: pass JSON-schema tool defs, get back structured `tool_use` blocks. |
| Schema validation for tool args | `pydantic` (`from pydantic import BaseModel`) — `pip install pydantic` | built-in `System.Text.Json` + `System.ComponentModel.DataAnnotations` | Validate/coerce model-supplied arguments before they touch real systems. |
| Standardized tool/resource exposure | `mcp` (`from mcp.server import Server`) — `pip install mcp` | `ModelContextProtocol` — `dotnet add package ModelContextProtocol` | Model Context Protocol — expose tools/data sources in a standard, host-agnostic way. |
| Sandboxed code-execution tool | Anthropic code execution tool (server-side, via `anthropic` client) | Anthropic code execution tool (via `Anthropic.SDK`) | Lets the model run Python in a sandbox as a tool, for data analysis tasks. |

### Code Examples

**❌ The Wrong Way (Python)**
```python
# Letting the model's tool call args flow straight into a shell command
import subprocess

def run_tool(tool_call):
    if tool_call.name == "get_disk_usage":
        path = tool_call.input["path"]
        # No validation — model-controlled string goes straight into a shell
        result = subprocess.run(f"du -sh {path}", shell=True, capture_output=True)
        return result.stdout.decode()
```
**Why this breaks:** `path` is attacker/model-controlled input concatenated into a shell string — a value like `. ; rm -rf /` executes arbitrary commands (classic command injection), and `shell=True` makes it worse by invoking a real shell.

**✅ The Right Way (Python)**
```python
import subprocess
from pathlib import Path

ALLOWED_ROOT = Path("/var/app/data").resolve()

def run_tool(tool_call):
    if tool_call.name == "get_disk_usage":
        requested = Path(tool_call.input["path"]).resolve()
        if not requested.is_relative_to(ALLOWED_ROOT):
            return {"error": "path outside allowed root"}
        result = subprocess.run(
            ["du", "-sh", str(requested)], shell=False, capture_output=True, text=True
        )
        return {"output": result.stdout}
```

**✅ The Right Way (C#)**
```csharp
using System.Diagnostics;

private static readonly string AllowedRoot = Path.GetFullPath("/var/app/data");

public ToolResult RunTool(ToolCall toolCall)
{
    if (toolCall.Name == "get_disk_usage")
    {
        var requested = Path.GetFullPath((string)toolCall.Input["path"]);
        if (!requested.StartsWith(AllowedRoot))
            return ToolResult.Error("path outside allowed root");

        var psi = new ProcessStartInfo("du", $"-sh \"{requested}\"")
        {
            UseShellExecute = false, RedirectStandardOutput = true
        };
        using var process = Process.Start(psi);
        return ToolResult.Ok(process!.StandardOutput.ReadToEnd());
    }
    return ToolResult.Error("unknown tool");
}
```

**Why this works:** Arguments are validated against an allow-listed root *before* touching the filesystem, and the command is invoked as an argument array with `shell=False`/`UseShellExecute = false` so there's no shell to inject into — the trust boundary between "model requested this" and "system executed this" is enforced in code, not in the prompt.

### Real-World Scenario

**Situation:** An internal DevOps agent for a platform team, given a `run_diagnostic_command` tool to help debug production incidents.
**Problem:** Early version passed model-generated command strings straight to a shell for "flexibility," and a prompt-injected log line once caused the model to attempt a destructive cleanup command.
**Solution:** Replaced the free-text shell tool with a fixed set of narrowly-scoped tools (`get_disk_usage`, `tail_logs`, `restart_service`), each with strict argument schemas and an allow-listed target list.
**Result:** Eliminated the injection class of risk entirely, and diagnostic sessions actually got faster since the model reliably picked the right narrow tool instead of composing ad hoc shell pipelines.

### Interview-Ready Answer

```
🎤 INTERVIEW ANSWER: Tool Use

"The model can't touch anything outside its own context — tool use is the
contract that lets it ask your code to do that on its behalf. It emits a
structured call, name plus arguments matching a schema, and your code decides
whether to actually run it. The important part interviewers care about is that
the tool boundary is a trust boundary: you validate and sandbox the arguments
before they hit a real system, the same way you'd treat any external input,
because the model choosing to call something isn't the same as it being safe
to execute."
```

**Follow-up questions an interviewer might ask:**
- How do you decide how many tools to expose to an agent?
- What happens if the model hallucinates a tool name or malformed arguments?
- How is this different from a plain REST API call?

**One-line answers:**
- Keep the tool count and scope narrow and non-overlapping — too many similar tools increases misselection, not capability.
- Schema validation should reject the call and return a structured error back into context rather than crashing, so the model can retry correctly.
- It's not different mechanically, but the *caller* is a probabilistic model rather than deterministic code, so you validate inputs you'd otherwise trust.

### Common Interview Traps

- **Trap:** "Tool use means giving the model code execution."
  **Reality:** The model never executes anything itself — it requests a call; your infrastructure is what actually runs it, which is exactly the point of the trust boundary.
- **Trap:** "More tools = more capable agent."
  **Reality:** Beyond a certain count, overlapping tools increase misselection and latency; narrow, well-differentiated tool sets consistently outperform broad ones.

### Related Concepts

- [Function Calling in Agents](#4-function-calling-in-agents) — the schema/protocol mechanics underlying tool use.
- [Agent Architectures](#1-agent-architectures) — tool calls are the "act" step of the control loop.
- [Communication](#9-communication) — MCP standardizes tool exposure the same way it standardizes agent-to-agent messaging.

---

## 4. Function Calling in Agents

### The Problem (Why This Exists)

A billing agent needs to call `apply_refund(order_id, amount)` — but if the model is only told about this function via a paragraph of prose ("you can issue refunds by writing REFUND: order_id, amount"), you end up parsing free text with regex, and every model phrasing variance breaks the parser. Amounts get misplaced, order IDs get transposed, and there's no way to guarantee the model's output is even syntactically valid before you act on it. Function calling exists to turn "the model wants to do X" into a machine-parseable, schema-validated event instead of a string you have to guess at.

### Core Concept

Function calling is the structured-output layer beneath tool use: you declare functions with a name, description, and JSON Schema for parameters; the model's response comes back as a typed, parseable object rather than free text. The mental model: you're giving the model a strongly-typed API surface and trusting the provider's constrained decoding to keep its output conformant — your job is just validation and dispatch after that.

```
Function/Tool Declaration (JSON Schema)
        │
        ▼
   Model reasons about which function (if any) to call
        │
        ▼
Structured call: { name: "apply_refund",
                    arguments: { order_id: "A123", amount: 42.50 } }
        │
        ▼
  Your dispatcher: validate → authorize → execute → return result
```

Two things distinguish good function-calling design from bad: (1) descriptions that disambiguate *when* to call a function, not just *what* it does, and (2) parameter schemas tight enough (enums, required fields, formats) that malformed calls are rare rather than something you clean up downstream.

### Relevant Libraries

| Purpose | Python Library | C# Library | One-Line Description |
|---------|---------------|-------------|----------------------|
| Native function/tool calling | `anthropic` (`from anthropic import Anthropic`) | `Anthropic.SDK` (`using Anthropic.SDK;`) | First-class `tools` parameter with JSON Schema, returns typed `tool_use` content blocks. |
| Schema definition & validation | `pydantic` (`from pydantic import BaseModel, Field`) — `pip install pydantic` | `System.ComponentModel.DataAnnotations` (built-in) | Define function parameter schemas as typed models, auto-generate JSON Schema. |
| Auto-generate tool schemas from Python functions | `pydantic` + `inspect` (standard library) | `System.Reflection` (built-in) | Derive JSON Schema directly from function signatures/docstrings to avoid schema drift. |

### Code Examples

**❌ The Wrong Way (Python)**
```python
# Asking the model to "just write the function call as text" and regex-parsing it
def get_refund_request(model_output: str):
    import re
    match = re.search(r"REFUND:\s*(\w+),\s*([\d.]+)", model_output)
    if match:
        order_id, amount = match.groups()
        return order_id, float(amount)  # breaks on any phrasing drift
```
**Why this breaks:** The regex is coupled to one exact phrasing the model happens to produce today; a slightly different wording ("Refund $42.50 for order A123") silently fails to match, and there's no validation that `order_id` actually refers to a real order before parsing succeeds.

**✅ The Right Way (Python)**
```python
from anthropic import Anthropic
from pydantic import BaseModel

class RefundArgs(BaseModel):
    order_id: str
    amount: float

tools = [{
    "name": "apply_refund",
    "description": "Issue a refund for a specific order. Call this only after "
                    "confirming refund eligibility via check_refund_eligibility.",
    "input_schema": RefundArgs.model_json_schema(),
}]

def handle_response(response):
    for block in response.content:
        if block.type == "tool_use" and block.name == "apply_refund":
            args = RefundArgs.model_validate(block.input)  # raises on malformed input
            return apply_refund(args.order_id, args.amount)
```

**✅ The Right Way (C#)**
```csharp
public record RefundArgs(string OrderId, decimal Amount);

var refundTool = new Tool
{
    Name = "apply_refund",
    Description = "Issue a refund for a specific order. Call this only after " +
                   "confirming refund eligibility via check_refund_eligibility.",
    InputSchema = JsonSchemaGenerator.Generate<RefundArgs>()
};

public async Task<RefundResult> HandleResponseAsync(MessageResponse response)
{
    foreach (var block in response.Content.OfType<ToolUseContent>())
    {
        if (block.Name == "apply_refund")
        {
            var args = block.Input.Deserialize<RefundArgs>()
                ?? throw new InvalidOperationException("Malformed refund arguments");
            return await ApplyRefundAsync(args.OrderId, args.Amount);
        }
    }
    return RefundResult.None;
}
```

**Why this works:** The schema makes malformed arguments a validation error you catch explicitly (and can feed back to the model) rather than a silent parsing failure, and the description tells the model the *precondition* for calling it, reducing premature or unauthorized refund calls.

### Real-World Scenario

**Situation:** A billing support agent for a subscription SaaS product, handling refund and credit requests.
**Problem:** An early text-parsing approach let a phrasing shift after a prompt update cause ~5% of refund requests to silently fail to execute, with no error surfaced to the customer or support team.
**Solution:** Migrated to native function calling with a strict Pydantic schema for `apply_refund`, plus a required `check_refund_eligibility` call enforced via description and a pre-execution guard in the dispatcher.
**Result:** Silent-failure rate dropped to zero (malformed calls now raise a validation error surfaced back into the loop), and unauthorized refund attempts dropped because eligibility became a hard precondition rather than a suggestion in prose.

### Interview-Ready Answer

```
🎤 INTERVIEW ANSWER: Function Calling in Agents

"Function calling is what turns 'the model wants to do something' into a typed,
validatable event instead of a string you have to regex-parse. You declare a
function's name, description, and JSON Schema for its parameters, and the
model's response comes back as a structured call you can validate before
executing — like a refund tool where the schema itself rejects a malformed
amount instead of that failure surfacing downstream as a silent bug. Good
descriptions do double duty: they tell the model not just what the function
does, but when it's appropriate to call it."
```

**Follow-up questions an interviewer might ask:**
- How is function calling different from tool use?
- What do you do if the model calls a function with the wrong arguments?
- How do you handle a function the model shouldn't call without human approval?

**One-line answers:**
- Function calling is the structured-schema mechanism; tool use is the broader loop of dispatching and executing those calls against real systems.
- Validate against the schema, return a structured error as the tool result so the model can self-correct on the next turn rather than crashing the process.
- Gate it behind an explicit human-approval step in your dispatcher before execution — the model can still request it, but your code holds the actual authorization.

### Common Interview Traps

- **Trap:** "The model executes the function."
  **Reality:** The model only ever produces a structured *request*; your application code is solely responsible for execution, which is what makes validation and authorization possible at all.
- **Trap:** "A good description just needs to explain what the function does."
  **Reality:** The description also needs to convey *preconditions and disambiguation* from similar functions — that's what actually reduces misselection in practice.

### Related Concepts

- [Tool Use](#3-tool-use) — function calling is the schema/protocol layer; tool use is the execution and trust-boundary layer around it.
- [Design Patterns](#2-design-patterns) — Evaluator-Optimizer loops often validate function-call arguments as part of the critique step.
- [Communication](#9-communication) — MCP builds a standardized transport on top of function-calling schemas.

---

## 5. Planning, Reasoning

### The Problem (Why This Exists)

A trip-booking agent asked to "book a flight and hotel that fit a $2,000 budget" can't just react turn-by-turn — if it books the flight first without reasoning about how much budget remains, it may blow past the budget on the hotel with no way to undo the booking. Pure reactive tool-calling has no concept of a goal decomposed into ordered, budget-aware steps; it discovers constraints only after violating them. Planning and reasoning exist to make the agent think through dependencies and constraints *before* taking irreversible actions, not just after each observation.

### Core Concept

Planning is the process of producing an ordered (or partially ordered) sequence of steps toward a goal *before* executing them, and reasoning is the broader capability of working through intermediate logical steps to get there. The mental model: reasoning is the "thinking," planning is one specific *output* of reasoning — a committed sequence of intended actions with explicit dependencies.

```
Goal: "Book flight + hotel under $2,000"

Reasoning trace (chain-of-thought):
  "Flight prices vary more than hotel — check flight first,
   reserve remaining budget for hotel, leave 10% buffer"

Plan (structured output of that reasoning):
  1. search_flights(constraints) → pick cheapest matching
  2. compute remaining_budget = 2000 - flight_price
  3. search_hotels(budget=remaining_budget * 0.9)
  4. if no hotel fits → replan step 1 with cheaper flight
```

Two reasoning styles matter for interviews: **chain-of-thought** (the model reasons in natural language before answering — improves quality on multi-step problems) and **extended/interleaved thinking** (the model reasons between tool calls, reassessing after each observation, not just once up front). Planning sits on top of either: a plan can be produced once (plan-and-execute) or continuously revised after each new observation (a rolling plan).

### Relevant Libraries

| Purpose | Python Library | C# Library | One-Line Description |
|---------|---------------|-------------|----------------------|
| Extended thinking / reasoning traces | `anthropic` (`from anthropic import Anthropic`, `thinking` param) | `Anthropic.SDK` (`using Anthropic.SDK;`, `Thinking` param) | Native extended-thinking mode that reasons before producing tool calls or final answers. |
| Structured plan output | `pydantic` (`from pydantic import BaseModel`) — `pip install pydantic` | `System.ComponentModel.DataAnnotations` (built-in) | Force a plan into a typed list-of-steps object rather than free-form prose. |
| Graph-based planning/re-planning | `langgraph` (`from langgraph.graph import StateGraph`) — `pip install langgraph` | `Microsoft.SemanticKernel.Planning` — `dotnet add package Microsoft.SemanticKernel.Planning` | Explicit re-planning nodes triggered on step failure or constraint violation. |

### Code Examples

**❌ The Wrong Way (Python)**
```python
# Booking greedily, step by step, with no upfront budget reasoning
def book_trip(budget):
    flight = search_flights()[0]          # picks first result, no budget awareness
    book_flight(flight)                    # irreversible action taken immediately
    hotel = search_hotels()[0]
    book_hotel(hotel)                      # may blow the budget with no way to undo
    return flight, hotel
```
**Why this breaks:** There's no reasoning step connecting the flight cost to the remaining hotel budget, so the two bookings are made independently and irreversibly — the total can exceed budget with no recovery path once the flight is already booked.

**✅ The Right Way (Python)**
```python
from pydantic import BaseModel

class TripPlan(BaseModel):
    max_flight_price: float
    max_hotel_price: float
    reasoning: str

def plan_trip(total_budget: float) -> TripPlan:
    prompt = f"Budget: ${total_budget}. Reason step by step about how to split " \
             f"this between flight and hotel, leaving a 10% buffer, then return " \
             f"max_flight_price and max_hotel_price."
    return llm_call_structured(prompt, response_model=TripPlan)

def book_trip(total_budget: float):
    plan = plan_trip(total_budget)
    flight = search_flights(max_price=plan.max_flight_price)
    if not flight:
        plan = plan_trip(total_budget)  # replan with adjusted split if none found
    booked_flight = book_flight(flight)
    hotel = search_hotels(max_price=total_budget - booked_flight.price)
    return booked_flight, book_hotel(hotel)
```

**✅ The Right Way (C#)**
```csharp
public record TripPlan(decimal MaxFlightPrice, decimal MaxHotelPrice, string Reasoning);

public async Task<TripPlan> PlanTripAsync(decimal totalBudget)
{
    var prompt = $"Budget: ${totalBudget}. Reason step by step about how to split " +
                 "this between flight and hotel, leaving a 10% buffer.";
    return await LlmCallStructuredAsync<TripPlan>(prompt);
}

public async Task<(Booking Flight, Booking Hotel)> BookTripAsync(decimal totalBudget)
{
    var plan = await PlanTripAsync(totalBudget);
    var flight = await SearchFlightsAsync(maxPrice: plan.MaxFlightPrice);
    var bookedFlight = await BookFlightAsync(flight);
    var hotel = await SearchHotelsAsync(maxPrice: totalBudget - bookedFlight.Price);
    return (bookedFlight, await BookHotelAsync(hotel));
}
```

**Why this works:** The budget split is computed *before* any irreversible booking happens, and the actual flight price (not the estimate) is used to compute the real remaining hotel budget — reasoning informs the plan, and the plan is re-derived from ground truth as new information arrives.

### Real-World Scenario

**Situation:** A corporate travel-booking assistant used by a mid-size company for employee trip planning, handling ~200 bookings/week.
**Problem:** Greedy step-by-step booking occasionally exceeded per-trip budget caps because hotel availability/pricing wasn't reasoned about until after the flight was already booked, triggering manual finance review and refund requests.
**Solution:** Added an explicit planning step producing a structured budget split with reasoning, plus a re-planning branch triggered when actual flight cost deviated from the estimate.
**Result:** Budget-cap violations dropped by roughly 90%, and manual finance interventions fell proportionally, freeing up review time for genuinely exceptional trips.

### Interview-Ready Answer

```
🎤 INTERVIEW ANSWER: Planning, Reasoning

"Reasoning is the model working through intermediate logic before it commits to
an answer — chain-of-thought, or extended thinking that happens between tool
calls. Planning is a specific product of that reasoning: an ordered sequence of
steps toward a goal, worked out before you take irreversible actions. The
practical reason this matters is constraint propagation — like a trip-booking
agent that has to reason about remaining budget before booking a flight,
otherwise it can commit to something irreversible and only discover the
constraint violation afterward. Good agents replan when reality — like an
actual flight price — deviates from the plan's assumptions."
```

**Follow-up questions an interviewer might ask:**
- What's the difference between chain-of-thought and a formal plan?
- When would you NOT want the model to produce an explicit upfront plan?
- How do you handle a plan that becomes invalid mid-execution?

**One-line answers:**
- Chain-of-thought is unstructured reasoning text; a plan is a structured, typically ordered set of intended actions derived from that reasoning.
- When the task is short (1-2 steps) or highly exploratory, where upfront planning overhead exceeds its benefit versus just reacting.
- Trigger an explicit re-plan step using the new information, rather than continuing to execute a plan built on now-stale assumptions.

### Common Interview Traps

- **Trap:** "Chain-of-thought and planning are the same thing."
  **Reality:** Chain-of-thought is free-form reasoning text; planning is a structured, often typed artifact — you can have one without producing the other.
- **Trap:** "A good plan means you never need to replan."
  **Reality:** Production agents assume plans go stale as new information arrives (e.g., actual prices, failed steps) and build re-planning as a first-class path, not an exception handler bolted on.

### Related Concepts

- [Decomposition](#6-decomposition) — planning determines *order and dependencies*; decomposition determines *how the goal splits into sub-tasks* in the first place.
- [Agent Architectures](#1-agent-architectures) — Plan-and-Execute is planning applied at the architecture level.
- [Design Patterns](#2-design-patterns) — Evaluator-Optimizer often critiques a plan itself, not just a final output.

---

## 6. Decomposition

### The Problem (Why This Exists)

A quarterly-report-generation agent asked to "produce the Q3 financial summary" faces a goal too broad to execute as one action and too broad to even reason about coherently in one pass — it spans data pulls from three systems, calculations, narrative writing, and chart generation. Treating it as a single opaque task means the model either produces something shallow and generic, or attempts everything in one context window and loses track of intermediate correctness. Decomposition exists to break an ambiguous, large goal into sub-tasks small enough to execute, verify, and retry independently.

### Core Concept

Decomposition is the act of splitting a high-level goal into smaller, more concrete sub-tasks — distinct from planning in that planning orders *already-identified* steps, while decomposition is about identifying what the steps even are. The mental model: good decomposition finds sub-tasks that are independently *verifiable* — each one should have a checkable success condition, not just be "a smaller piece of the prompt."

```
Goal: "Produce Q3 financial summary"
             │
   ┌─────────┼─────────────┬──────────────┐
   ▼         ▼              ▼              ▼
Pull revenue Pull expense  Compute        Write narrative
  data         data          variance       summary
   │            │              │              │
   ▼            ▼              ▼              ▼
verifiable:  verifiable:    verifiable:    verifiable:
numbers      numbers        matches        cites correct
match ERP    match AP       formula        numbers from
                                            above steps
```

Two decomposition strategies to be able to name: **static decomposition** (a fixed template of sub-tasks known in advance, e.g., "always pull revenue, then expenses, then compute variance") and **dynamic decomposition** (the model itself figures out the sub-tasks at runtime based on the specific goal, useful when the shape of the work varies). Static decomposition is more predictable and testable; dynamic decomposition handles novel or variable-shaped requests.

### Relevant Libraries

| Purpose | Python Library | C# Library | One-Line Description |
|---------|---------------|-------------|----------------------|
| Structured sub-task output | `pydantic` (`from pydantic import BaseModel`) — `pip install pydantic` | `System.ComponentModel.DataAnnotations` (built-in) | Force decomposition output into a typed list of sub-tasks with explicit success criteria. |
| Static task-graph execution | `prefect` (`from prefect import flow, task`) — `pip install prefect` | — | Define fixed sub-task DAGs when decomposition is known in advance and needs reliable orchestration/retries. |
| Dynamic sub-task orchestration | `langgraph` (`from langgraph.graph import StateGraph`) — `pip install langgraph` | `Microsoft.SemanticKernel.Agents` — `dotnet add package Microsoft.SemanticKernel.Agents.Core` | Model-driven decomposition where sub-task graph shape isn't fixed ahead of time. |

### Code Examples

**❌ The Wrong Way (Python)**
```python
# Treating a large, multi-part goal as one opaque call
def generate_quarterly_report(quarter):
    prompt = f"Generate the complete Q{quarter} financial summary report, " \
             f"including revenue, expenses, variance analysis, and narrative."
    return llm_call(prompt)  # one shot — nothing here is independently checkable
```
**Why this breaks:** There's no way to verify that the revenue figure is correct without re-reading the entire narrative output, and a single error anywhere (a miscalculated variance, a wrong expense number) is invisible until a human reads the whole document — there's no sub-task boundary where correctness could be caught early.

**✅ The Right Way (Python)**
```python
from pydantic import BaseModel
from typing import Literal

class SubTask(BaseModel):
    name: str
    tool: Literal["pull_revenue", "pull_expenses", "compute_variance", "write_narrative"]
    success_criteria: str

def decompose_report_goal(quarter: str) -> list[SubTask]:
    prompt = f"Break down generating the Q{quarter} financial summary into " \
             f"sub-tasks, each with a checkable success criteria."
    return llm_call_structured(prompt, response_model=list[SubTask])

def generate_quarterly_report(quarter: str):
    subtasks = decompose_report_goal(quarter)
    results = {}
    for task in subtasks:
        result = execute_subtask(task, context=results)
        if not verify(result, task.success_criteria):
            result = execute_subtask(task, context=results, retry=True)
        results[task.name] = result
    return results
```

**✅ The Right Way (C#)**
```csharp
public record SubTask(string Name, string Tool, string SuccessCriteria);

public async Task<List<SubTask>> DecomposeReportGoalAsync(string quarter)
{
    var prompt = $"Break down generating the Q{quarter} financial summary into " +
                 "sub-tasks, each with a checkable success criteria.";
    return await LlmCallStructuredAsync<List<SubTask>>(prompt);
}

public async Task<Dictionary<string, object>> GenerateQuarterlyReportAsync(string quarter)
{
    var subtasks = await DecomposeReportGoalAsync(quarter);
    var results = new Dictionary<string, object>();
    foreach (var task in subtasks)
    {
        var result = await ExecuteSubtaskAsync(task, results);
        if (!Verify(result, task.SuccessCriteria))
            result = await ExecuteSubtaskAsync(task, results, retry: true);
        results[task.Name] = result;
    }
    return results;
}
```

**Why this works:** Each sub-task carries its own checkable success criteria, so a wrong revenue figure is caught and retried right where it happens instead of surfacing as a vague error in a 2-page narrative — decomposition turns one unverifiable task into several verifiable ones.

### Real-World Scenario

**Situation:** A finance-ops team's automated quarterly-reporting agent for an internal analytics platform.
**Problem:** The single-prompt version produced reports where variance figures occasionally didn't match the underlying revenue/expense numbers cited earlier in the same document — errors only caught during manual proofreading, adding ~2 hours of review per report.
**Solution:** Decomposed the goal into four verifiable sub-tasks (pull revenue, pull expenses, compute variance, write narrative), each checked against its own success criteria before the narrative sub-task consumed the verified numbers.
**Result:** Cross-figure inconsistencies dropped to effectively zero, and manual review time fell from ~2 hours to under 20 minutes per report, since reviewers only needed to check narrative tone, not arithmetic.

### Interview-Ready Answer

```
🎤 INTERVIEW ANSWER: Decomposition

"Decomposition is about breaking a big, fuzzy goal into sub-tasks small enough
to actually verify independently. It's distinct from planning — planning orders
steps you've already identified, decomposition figures out what those steps even
are. The thing that makes decomposition useful isn't just making pieces smaller,
it's making each piece checkable — like splitting a financial report into
'pull revenue,' 'pull expenses,' 'compute variance,' each with its own success
criteria, instead of one call that produces a whole document you can only verify
by reading it end to end."
```

**Follow-up questions an interviewer might ask:**
- How is decomposition different from planning?
- When would you use static vs. dynamic decomposition?
- What makes a sub-task "verifiable"?

**One-line answers:**
- Decomposition identifies the sub-tasks; planning determines their order and dependencies once identified.
- Use static decomposition when the task shape is known and repeatable (compliance reports); use dynamic when the request's structure genuinely varies request to request.
- It has an explicit, checkable success condition — a comparison against ground truth, a schema match, or a pass/fail rubric — not just "looks plausible."

### Common Interview Traps

- **Trap:** "Decomposition just means splitting the prompt into shorter pieces."
  **Reality:** The point isn't length, it's verifiability — a decomposition that produces pieces you still can't check independently hasn't actually solved the underlying problem.
- **Trap:** "Dynamic decomposition is always more robust than static."
  **Reality:** Dynamic decomposition trades predictability for flexibility; for well-understood, repeatable workflows, static decomposition is more testable and cheaper to run.

### Related Concepts

- [Planning, Reasoning](#5-planning-reasoning) — planning sequences and adds dependencies to the sub-tasks decomposition identifies.
- [Design Patterns](#2-design-patterns) — Orchestrator-Worker is decomposition applied as an execution pattern, with workers handling each sub-task.
- [Multi-Agent Coordination](#8-multi-agent-coordination) — decomposed sub-tasks are frequently assigned to distinct specialized agents.

---

## 7. Memory Systems for Agents

### The Problem (Why This Exists)

A customer-success agent that talks to the same account across multiple sessions has no way to recall that this customer already reported a billing issue last week, or that they explicitly asked not to be upsold — because an LLM's context window resets between calls (or fills up and truncates within a long one). Every conversation restarts from zero, forcing the customer to re-explain context, and the agent repeats mistakes it has no way of knowing it already made. Memory systems exist to persist relevant state *outside* the model's context window and selectively reload only what's relevant to the current turn.

### Core Concept

Agent memory is externalized state that outlives a single context window — the mental model is a cache hierarchy, not "the model remembering things." Context window = registers (fast, tiny, gone on reset); memory store = disk (persistent, larger, requires an explicit fetch to bring back into "registers").

```
┌─────────────────────────────────────────────────────┐
│                  Working memory                       │
│         (current context window — ephemeral)           │
└───────────────────────┬───────────────────────────────┘
                         │ write (summarize/extract)
                         ▼
┌─────────────────────────────────────────────────────┐
│                 Persistent memory store                │
│  ┌───────────────┐ ┌────────────────┐ ┌─────────────┐│
│  │ Episodic       │ │ Semantic        │ │ Procedural  ││
│  │ (past events,  │ │ (facts, entity  │ │ (learned    ││
│  │  conversations)│ │  knowledge)     │ │  strategies)││
│  └───────────────┘ └────────────────┘ └─────────────┘│
└───────────────────────┬───────────────────────────────┘
                         │ read (retrieve relevant subset)
                         ▼
              back into working memory for this turn
```

The retrieval side matters as much as the write side: naive "dump everything back into context" defeats the purpose (you're back to a context-limit problem) and buries relevant facts in noise. Production memory systems score relevance (recency, semantic similarity, explicit tags) and inject only the top-k relevant items per turn — this is the same retrieval problem as RAG, just applied to the agent's own history instead of a document corpus.

### Relevant Libraries

| Purpose | Python Library | C# Library | One-Line Description |
|---------|---------------|-------------|----------------------|
| Simple key-value persistent state | `sqlite3` (standard library) | `Microsoft.Data.Sqlite` (built-in with EF Core) | Lowest-friction persistent store for structured agent state between sessions. |
| Vector store for semantic memory retrieval | `chromadb` (`import chromadb`) — `pip install chromadb` | `Microsoft.SemanticKernel.Connectors.Chroma` — `dotnet add package Microsoft.SemanticKernel.Connectors.Chroma` | Embedding-based similarity search to retrieve relevant past memories by meaning, not keyword. |
| Purpose-built agent memory framework | `mem0` (`from mem0 import Memory`) — `pip install mem0ai` | — | Handles extraction, scoring, and retrieval of agent memories with built-in recency/relevance logic. |
| Managed retrieval-augmented context | Anthropic `contextual embeddings` guidance + `voyageai` (`import voyageai`) — `pip install voyageai` | `VoyageAI` client via REST (no dedicated SDK — use `HttpClient`) | Embeddings tuned for retrieval quality when building a custom memory store. |

### Code Examples

**❌ The Wrong Way (Python)**
```python
# "Memory" implemented as just appending every past message into the next prompt
conversation_log = []

def chat(user_message):
    conversation_log.append(user_message)
    full_context = "\n".join(conversation_log)  # grows unbounded
    return llm_call(f"Conversation so far:\n{full_context}\nRespond to the last message.")
```
**Why this breaks:** The context grows without bound across sessions, eventually exceeding the model's context window and getting silently truncated from the *oldest* end — exactly the important early facts (account history, prior complaints) are the first to be dropped, while irrelevant recent chit-chat stays.

**✅ The Right Way (Python)**
```python
import chromadb

client = chromadb.PersistentClient(path="./agent_memory")
collection = client.get_or_create_collection("customer_memory")

def store_memory(customer_id: str, fact: str):
    collection.add(
        documents=[fact],
        metadatas=[{"customer_id": customer_id, "timestamp": time.time()}],
        ids=[f"{customer_id}-{time.time()}"],
    )

def retrieve_relevant_memories(customer_id: str, current_message: str, k: int = 5):
    results = collection.query(
        query_texts=[current_message],
        where={"customer_id": customer_id},
        n_results=k,
    )
    return results["documents"][0]

def chat(customer_id: str, user_message: str):
    relevant = retrieve_relevant_memories(customer_id, user_message)
    prompt = f"Relevant history:\n{relevant}\nCustomer says: {user_message}"
    response = llm_call(prompt)
    store_memory(customer_id, f"Customer said: {user_message}")
    return response
```

**✅ The Right Way (C#)**
```csharp
public async Task StoreMemoryAsync(string customerId, string fact)
{
    await _memoryStore.UpsertAsync("customer_memory", new MemoryRecord
    {
        Id = $"{customerId}-{DateTimeOffset.UtcNow.Ticks}",
        Text = fact,
        Metadata = new() { ["customer_id"] = customerId }
    });
}

public async Task<List<string>> RetrieveRelevantMemoriesAsync(string customerId, string currentMessage, int k = 5)
{
    var results = await _memoryStore.SearchAsync("customer_memory", currentMessage,
        filter: m => m.Metadata["customer_id"] == customerId, limit: k);
    return results.Select(r => r.Text).ToList();
}

public async Task<string> ChatAsync(string customerId, string userMessage)
{
    var relevant = await RetrieveRelevantMemoriesAsync(customerId, userMessage);
    var prompt = $"Relevant history:\n{string.Join("\n", relevant)}\nCustomer says: {userMessage}";
    var response = await LlmCallAsync(prompt);
    await StoreMemoryAsync(customerId, $"Customer said: {userMessage}");
    return response;
}
```

**Why this works:** Memories are stored once, outside the context window, and only the top-k semantically relevant items are pulled back in per turn — so context size stays bounded regardless of how long the customer relationship has been going, and truncation never silently drops the specific fact that matters right now.

### Real-World Scenario

**Situation:** A customer-success chat agent for a B2B SaaS product, handling recurring conversations with the same accounts over months.
**Problem:** Because each session started from scratch, agents (and the AI) re-asked customers questions already answered, and repeatedly suggested upsells to accounts that had explicitly opted out — a top complaint in customer satisfaction surveys.
**Solution:** Added a vector-backed memory store keyed by customer ID, writing structured facts (preferences, prior issues, opt-outs) after each session and retrieving the top-5 relevant memories per new conversation.
**Result:** Repeated-question complaints dropped substantially in the following quarter's CSAT survey, and opt-out violations went to zero since "no upsell" became a retrievable, injected fact rather than something living only in a stale session transcript.

### Interview-Ready Answer

```
🎤 INTERVIEW ANSWER: Memory Systems for Agents

"Agent memory is about persisting state outside the context window, because the
context resets or fills up — think of it like a cache hierarchy, where the
context window is fast but ephemeral, and a memory store is the disk you write
to and selectively read back from. The part people miss is that retrieval
matters as much as storage — you don't want to dump the entire history back into
context, you want to score relevance and inject only the top few relevant facts,
which is really the same retrieval problem as RAG, just applied to an agent's
own history instead of a document corpus."
```

**Follow-up questions an interviewer might ask:**
- What's the difference between episodic and semantic memory for an agent?
- How do you decide what's worth writing to memory vs. discarding?
- How does agent memory relate to RAG?

**One-line answers:**
- Episodic memory is specific past events/conversations; semantic memory is generalized facts or entity knowledge distilled from them.
- Write things with durable relevance (preferences, decisions, facts about entities) and skip transient conversational filler that has no future retrieval value.
- Agent memory is RAG applied to the agent's own history/state instead of an external document corpus — same retrieval-then-inject pattern.

### Common Interview Traps

- **Trap:** "Memory just means a bigger context window."
  **Reality:** A bigger context window still resets between sessions and still has a limit; memory is about externalizing state so it survives resets and scales past any single window's limit.
- **Trap:** "You should store everything so nothing gets lost."
  **Reality:** Storing everything just moves the "too much irrelevant context" problem to retrieval time — the value is in selective relevance scoring, not exhaustive capture.

### Related Concepts

- [Multi-Agent Coordination](#8-multi-agent-coordination) — shared memory stores are one mechanism multiple agents use to stay in sync.
- [Tool Use](#3-tool-use) — retrieving from a memory store is itself typically implemented as a tool call.
- [Communication](#9-communication) — some architectures pass memory context through the same channel as agent-to-agent messages.

---

## 8. Multi-Agent Coordination

### The Problem (Why This Exists)

A research-report agent tasked with "analyze this company's competitive position" needs deep expertise in market research, financial analysis, and writing — cramming all three into one agent's system prompt produces a jack-of-all-trades that's mediocre at each, and its context fills up fast juggling unrelated concerns simultaneously. Splitting into separate agents solves the specialization problem, but introduces a new one: how do they hand off work, avoid duplicating effort, and reconcile conflicting outputs (the financial analyst says "buy," the market analyst says "declining sector") without a human manually stitching every step together. Multi-agent coordination exists to let specialized agents collaborate with defined protocols instead of either one overloaded generalist or an unmanaged free-for-all.

### Core Concept

Multi-agent coordination is about *topology* (who talks to whom) and *protocol* (how they hand off, resolve conflicts, and know when the joint task is done). The mental model: it's a distributed-systems problem wearing an AI costume — the same issues (coordination overhead, conflicting state, deadlock, single point of failure) apply.

```
Orchestrator-Worker (hub-and-spoke):        Peer-to-peer (hand-off chain):

        ┌─────────────┐                    Researcher → Analyst → Writer
        │ Orchestrator │                        (each hands off when
        └──┬────┬────┬─┘                     its sub-task is complete)
           │    │    │
      ┌────▼┐ ┌─▼──┐ ┌▼───┐
      │Mkt  │ │Fin │ │Write│
      │agent│ │agent│ │agent│
      └─────┘ └────┘ └─────┘
     (workers report back to
      orchestrator, which synthesizes)
```

- **Orchestrator-Worker (hub-and-spoke):** a central agent dispatches sub-tasks and synthesizes results — simplest to reason about, but the orchestrator is a bottleneck and single point of failure.
- **Peer-to-peer hand-off:** agents pass the task directly to the next specialist in a chain — no central bottleneck, but harder to recover from a mid-chain failure since no one has the full picture.
- **Debate/critique:** multiple agents produce independent answers and a judge (another agent or a rubric) reconciles disagreements — useful specifically when conflicting outputs (like the buy/sell disagreement above) are expected and need explicit resolution rather than silent averaging.

The design question that actually matters in interviews: coordination overhead is real cost (extra LLM calls, extra failure modes, extra latency) — multi-agent should be justified by genuine specialization or parallelism needs, not used by default.

### Relevant Libraries

| Purpose | Python Library | C# Library | One-Line Description |
|---------|---------------|-------------|----------------------|
| Hand-rolled orchestration | `anthropic` (`from anthropic import Anthropic`) | `Anthropic.SDK` (`using Anthropic.SDK;`) | Most orchestrator-worker setups are just one agent calling others as tools. |
| Graph-based multi-agent orchestration | `langgraph` (`from langgraph.graph import StateGraph`) — `pip install langgraph` | `Microsoft.SemanticKernel.Agents` — `dotnet add package Microsoft.SemanticKernel.Agents.Core` | Explicit nodes/edges for hand-offs, shared state, and conditional routing between agents. |
| Role-based multi-agent framework | `crewai` (`from crewai import Agent, Crew, Task`) — `pip install crewai` | `AutoGen for .NET` (`Microsoft.AutoGen`) — `dotnet add package Microsoft.AutoGen` | Declarative role/task definitions for orchestrator-worker or hand-off topologies. |
| Conversational multi-agent framework | `autogen` (`from autogen import ConversableAgent`) — `pip install pyautogen` | `Microsoft.AutoGen` — `dotnet add package Microsoft.AutoGen` | Agents converse with each other directly, useful for debate/critique topologies. |

### Code Examples

**❌ The Wrong Way (Python)**
```python
# Three agents run independently with no synthesis step and no conflict resolution
def analyze_company(company):
    market_view = market_agent(company)     # says "declining sector"
    financial_view = financial_agent(company)  # says "strong buy"
    # Just concatenated and shown to the user — no reconciliation
    return f"Market: {market_view}\nFinancial: {financial_view}"
```
**Why this breaks:** The two views can directly contradict each other with no mechanism to reconcile or weigh them, leaving the end user (or a downstream automated decision) to somehow resolve a conflict the system itself never attempted to resolve.

**✅ The Right Way (Python)**
```python
def analyze_company(company: str) -> str:
    market_view = market_agent(company)
    financial_view = financial_agent(company)

    synthesis_prompt = f"""
    Market analysis: {market_view}
    Financial analysis: {financial_view}
    These may disagree. Reconcile them into one recommendation, explicitly
    stating which factors dominate and why, and flag remaining uncertainty.
    """
    return orchestrator_agent(synthesis_prompt)  # explicit reconciliation step
```

**✅ The Right Way (C#)**
```csharp
public async Task<string> AnalyzeCompanyAsync(string company)
{
    var marketView = await MarketAgentAsync(company);
    var financialView = await FinancialAgentAsync(company);

    var synthesisPrompt = $"""
        Market analysis: {marketView}
        Financial analysis: {financialView}
        These may disagree. Reconcile them into one recommendation, explicitly
        stating which factors dominate and why, and flag remaining uncertainty.
        """;
    return await OrchestratorAgentAsync(synthesisPrompt);
}
```

**Why this works:** A dedicated synthesis step forces explicit reconciliation of conflicting specialist outputs, surfacing *why* one view dominates rather than silently presenting contradictory conclusions side by side to whoever consumes the result.

### Real-World Scenario

**Situation:** An investment-research assistant at a mid-size asset-management firm, producing company briefs for analysts.
**Problem:** Early version ran market and financial analysis agents independently and concatenated outputs; analysts frequently received directly contradictory signals with no guidance on which to weight, undermining trust in the tool.
**Solution:** Added an orchestrator-synthesis step that explicitly reconciles conflicting specialist outputs into one recommendation with stated reasoning and flagged uncertainty.
**Result:** Analyst-reported trust in the tool's output rose significantly in internal surveys, and adoption increased since the tool now produced a decision-ready synthesis instead of raw, sometimes-conflicting fragments.

### Interview-Ready Answer

```
🎤 INTERVIEW ANSWER: Multi-Agent Coordination

"Multi-agent coordination is fundamentally a distributed-systems problem —
you're deciding topology, who talks to whom, and protocol, how they hand off and
resolve conflicts. Orchestrator-worker is hub-and-spoke, simple to reason about
but the orchestrator's a bottleneck. Peer-to-peer hand-off avoids that
bottleneck but makes mid-chain failures harder to recover from. The case that
actually needs a debate or critique topology is when you expect genuinely
conflicting outputs — like a market analyst and financial analyst disagreeing —
and you want that conflict explicitly reconciled rather than silently
concatenated for the end user to sort out."
```

**Follow-up questions an interviewer might ask:**
- When is a single agent better than a multi-agent system?
- How do you handle a failure in the middle of a peer-to-peer hand-off chain?
- How do you prevent redundant work between agents operating on overlapping sub-tasks?

**One-line answers:**
- When the task doesn't need genuine specialization or parallelism — the coordination overhead (extra calls, extra failure surface) isn't worth it for something one well-scoped agent handles fine.
- Give the orchestrator (or a supervisory process) visibility into hand-off state so it can detect a stalled chain and re-route or restart from the last completed hand-off, rather than the whole chain silently hanging.
- Give each agent a clearly scoped, non-overlapping responsibility up front, and route through a synthesis/orchestrator step rather than letting agents independently duplicate the same sub-task.

### Common Interview Traps

- **Trap:** "Multi-agent systems are always more capable than a single agent."
  **Reality:** Coordination overhead is real — extra LLM calls, extra latency, extra failure modes — and is only worth it when the task genuinely needs specialization or parallel work that a single agent's context can't hold well.
- **Trap:** "Agents just need to talk to each other and it works out."
  **Reality:** Without an explicit reconciliation/synthesis step, conflicting specialist outputs surface as unresolved contradictions rather than a usable answer — coordination requires a defined protocol, not just a channel.

### Related Concepts

- [Decomposition](#6-decomposition) — multi-agent systems typically execute against an already-decomposed set of sub-tasks.
- [Communication](#9-communication) — the protocol layer (message formats, hand-off signals) that makes coordination between agents actually work.
- [Memory Systems for Agents](#7-memory-systems-for-agents) — shared memory is one way agents stay synchronized without direct messaging.

---

## 9. Communication

### The Problem (Why This Exists)

Two agents in a pipeline — one that extracts structured order data, one that decides on fulfillment routing — need to hand off information reliably, but if that hand-off is just "concatenate the first agent's free-text output into the second agent's prompt," subtle formatting drift (a date written as "March 3rd" instead of an ISO string) silently corrupts the second agent's reasoning with no error raised anywhere. As the number of agents and tools grows, every pair needs its own ad hoc glue, and there's no shared way to know what other agents can even do or expect at a given hand-off. Communication protocols exist to give agent-to-agent (and agent-to-tool) messaging an explicit, checkable contract instead of implicit string concatenation.

### Core Concept

Communication, in the agent context, covers two related surfaces: the *content* contract (structured message formats agents exchange) and the *discovery* contract (how an agent learns what another agent or tool can do). The mental model: treat inter-agent messages the same way you'd treat a service-to-service API contract — versioned, typed, and validated, not just "whatever text came out of the last call."

```
Agent A                         Protocol layer                Agent B / Tool
   │                                  │                            │
   │  structured message              │                            │
   │  {type, schema-validated payload}│                            │
   ├─────────────────────────────────▶│                            │
   │                                  │  routes / validates         │
   │                                  ├───────────────────────────▶│
   │                                  │                            │
   │                                  │◀───────────────────────────┤
   │◀─────────────────────────────────┤   structured response       │
   │                                  │                            │
   Discovery: Agent B advertises its capabilities/schema up front,
   so Agent A doesn't need hardcoded knowledge of Agent B's internals.
```

MCP (Model Context Protocol) is the concrete instance of this worth knowing cold: it standardizes how an LLM application discovers and calls tools/resources exposed by a separate server, over a common transport, instead of every integration being a bespoke SDK. The same discipline (typed payloads, explicit versioning, standardized transport) applies whether the "other side" of the conversation is a tool server or another agent.

### Relevant Libraries

| Purpose | Python Library | C# Library | One-Line Description |
|---------|---------------|-------------|----------------------|
| Structured message schemas | `pydantic` (`from pydantic import BaseModel`) — `pip install pydantic` | `System.ComponentModel.DataAnnotations` (built-in) | Typed, validated payloads for agent-to-agent or agent-to-tool messages. |
| Standardized tool/agent discovery & transport | `mcp` (`from mcp.server import Server`, `from mcp.client import ClientSession`) — `pip install mcp` | `ModelContextProtocol` — `dotnet add package ModelContextProtocol` | Open protocol for exposing/discovering tools and resources across processes or services. |
| Async message passing between agent processes | `asyncio` (standard library, `asyncio.Queue`) | `System.Threading.Channels` (built-in) | In-process structured message queues for coordinating concurrent agent tasks. |
| Cross-agent conversational protocol | `autogen` (`from autogen import ConversableAgent`) — `pip install pyautogen` | `Microsoft.AutoGen` — `dotnet add package Microsoft.AutoGen` | Higher-level conventions for structured agent-to-agent conversation turns. |

### Code Examples

**❌ The Wrong Way (Python)**
```python
# Passing free-text output from one agent straight into the next agent's prompt
def extract_and_route(order_text):
    extraction = extraction_agent(order_text)  # returns unstructured prose
    routing_prompt = f"Given this order info: {extraction}, decide fulfillment routing."
    return routing_agent(routing_prompt)  # date/quantity formatting drift goes uncaught
```
**Why this breaks:** There's no schema between the two agents, so a format inconsistency (e.g., quantity written as "a dozen" instead of `12`) passes through as plausible-looking text and silently produces a wrong routing decision — nothing validates the hand-off before it's acted on.

**✅ The Right Way (Python)**
```python
from pydantic import BaseModel
from datetime import date

class OrderExtraction(BaseModel):
    order_id: str
    quantity: int
    ship_by: date
    destination_country: str

def extract_and_route(order_text: str) -> str:
    extraction = llm_call_structured(
        f"Extract order details from: {order_text}",
        response_model=OrderExtraction,  # validated at the hand-off boundary
    )
    routing_prompt = f"Route this order for fulfillment: {extraction.model_dump_json()}"
    return routing_agent(routing_prompt)
```

**✅ The Right Way (C#)**
```csharp
public record OrderExtraction(string OrderId, int Quantity, DateOnly ShipBy, string DestinationCountry);

public async Task<string> ExtractAndRouteAsync(string orderText)
{
    var extraction = await LlmCallStructuredAsync<OrderExtraction>(
        $"Extract order details from: {orderText}"); // validated at the hand-off boundary

    var routingPrompt = $"Route this order for fulfillment: {JsonSerializer.Serialize(extraction)}";
    return await RoutingAgentAsync(routingPrompt);
}
```

**Why this works:** The schema forces the extraction agent's output into typed, validated fields before the routing agent ever sees it — a malformed quantity or unparseable date raises a validation error at the hand-off, instead of silently corrupting downstream routing logic.

### Real-World Scenario

**Situation:** An order-fulfillment pipeline for a mid-size e-commerce platform, chaining an extraction agent and a routing agent across two separate services.
**Problem:** Free-text hand-off between the two agents caused occasional routing errors from date/quantity ambiguity (e.g., "next week" interpreted inconsistently), leading to misrouted shipments discovered only after dispatch.
**Solution:** Introduced a typed `OrderExtraction` schema as the mandatory hand-off contract between the two agents, validated before the routing agent's prompt was even constructed.
**Result:** Misrouted-shipment incidents traceable to hand-off ambiguity dropped to zero, and the two services could now be versioned and tested independently against the shared schema instead of against each other's prompt phrasing.

### Interview-Ready Answer

```
🎤 INTERVIEW ANSWER: Communication

"Communication between agents is really an API contract problem wearing an AI
costume. If Agent A just dumps free text into Agent B's prompt, any formatting
drift — a date written informally instead of as an ISO string — silently
corrupts Agent B's reasoning with no error anywhere. The fix is treating hand-offs
like service boundaries: typed, schema-validated payloads instead of string
concatenation. MCP is the concrete standard worth knowing — it standardizes how
an agent discovers and calls tools or other agents over a common transport, so
you're not writing bespoke integration glue for every pair."
```

**Follow-up questions an interviewer might ask:**
- How is MCP different from just using function calling directly?
- What happens when two agents built by different teams need to communicate but don't share a schema?
- How do you version a message contract between agents without breaking existing consumers?

**One-line answers:**
- Function calling is the schema mechanism itself; MCP standardizes the *transport and discovery* layer so that mechanism works consistently across different tool servers and clients.
- Establish (and version) a shared schema as the explicit contract at the boundary, the same way you'd introduce an API contract between two independently-deployed services.
- Use additive, backward-compatible schema changes (new optional fields) and version the contract explicitly, exactly as you would a REST or gRPC API.

### Common Interview Traps

- **Trap:** "Agents can just talk to each other in natural language, that's the whole point of using LLMs."
  **Reality:** Natural language hand-offs work for exploratory or low-stakes interactions, but production pipelines need schema-validated contracts at hand-off boundaries precisely because natural language tolerates the ambiguity that breaks downstream logic silently.
- **Trap:** "MCP is just another name for function calling."
  **Reality:** Function calling defines how a single model requests a call; MCP standardizes discovery and transport across separate processes/servers so different agents and tools can interoperate without bespoke integration per pair.

### Related Concepts

- [Tool Use](#3-tool-use) and [Function Calling in Agents](#4-function-calling-in-agents) — communication protocols like MCP build on the same schema/validation discipline.
- [Multi-Agent Coordination](#8-multi-agent-coordination) — communication protocol is the mechanism that makes coordination topologies actually work reliably.
- [Memory Systems for Agents](#7-memory-systems-for-agents) — some architectures route shared memory reads/writes through the same structured message layer.

---

## Cross-Reference Index

| If you need to explain... | Read these topics together |
|---------------------------|---------------------------|
| Why an agent doesn't just hallucinate everything | Tool Use, Function Calling in Agents |
| How an agent avoids infinite loops or runaway cost | Agent Architectures, Design Patterns |
| How an agent handles a task too big for one prompt | Decomposition, Planning Reasoning, Design Patterns (Orchestrator-Worker) |
| How an agent remembers a customer across sessions | Memory Systems for Agents, Communication |
| How to design a system with several specialized agents | Multi-Agent Coordination, Decomposition, Communication |
| Difference between self-correction approaches | Design Patterns (Reflexion vs. Evaluator-Optimizer), Planning Reasoning |
| Security concerns in agent design | Tool Use, Function Calling in Agents |
| Why one agent's output corrupts another's reasoning | Communication, Function Calling in Agents |
| Choosing ReAct vs. plan-and-execute for a project | Agent Architectures, Planning Reasoning, Design Patterns |

## Library Quick-Reference

| Library | Language | Topic | Install Command |
|---------|----------|-------|-----------------|
| `anthropic` | Python | Agent Architectures, Tool Use, Function Calling, Planning, Multi-Agent Coordination | `pip install anthropic` |
| `Anthropic.SDK` | C# | Agent Architectures, Tool Use, Function Calling, Planning, Multi-Agent Coordination | `dotnet add package Anthropic.SDK` |
| `langgraph` | Python | Agent Architectures, Design Patterns, Decomposition, Multi-Agent Coordination | `pip install langgraph` |
| `Microsoft.SemanticKernel.Agents` | C# | Agent Architectures, Multi-Agent Coordination | `dotnet add package Microsoft.SemanticKernel.Agents.Core` |
| `pydantic-ai` | Python | Agent Architectures | `pip install pydantic-ai` |
| `Microsoft.SemanticKernel.Planning` | C# | Agent Architectures, Planning Reasoning | `dotnet add package Microsoft.SemanticKernel.Planning` |
| `crewai` | Python | Design Patterns, Multi-Agent Coordination | `pip install crewai` |
| `pydantic` | Python | Tool Use, Function Calling, Planning, Decomposition, Communication | `pip install pydantic` |
| `mcp` | Python | Tool Use, Communication | `pip install mcp` |
| `ModelContextProtocol` | C# | Tool Use, Communication | `dotnet add package ModelContextProtocol` |
| `chromadb` | Python | Memory Systems | `pip install chromadb` |
| `Microsoft.SemanticKernel.Connectors.Chroma` | C# | Memory Systems | `dotnet add package Microsoft.SemanticKernel.Connectors.Chroma` |
| `mem0ai` | Python | Memory Systems | `pip install mem0ai` |
| `voyageai` | Python | Memory Systems | `pip install voyageai` |
| `prefect` | Python | Decomposition | `pip install prefect` |
| `autogen` (pyautogen) | Python | Multi-Agent Coordination, Communication | `pip install pyautogen` |
| `Microsoft.AutoGen` | C# | Multi-Agent Coordination, Communication | `dotnet add package Microsoft.AutoGen` |

## Interview Prep Cheat Sheet

**Agent Architectures:** "An agent architecture is really about turning a single LLM call into a loop with a stopping condition — reason about what to do, act on it via a tool, observe the result, and repeat until the model decides it's done or you hit a step budget. The design choice is how much of that loop you front-load: a plan-and-execute architecture has the model draft the whole plan up front and only re-plans on failure, which is cheaper and easier to audit, while a tight ReAct loop re-reasons every step, which adapts better to surprises but costs more tokens."

**Design Patterns:** "Agent design patterns are reusable shapes for where you put quality control in the loop. ReAct interleaves reasoning and tool calls for open-ended tasks. Reflexion or Evaluator-Optimizer add a genuinely separate critique step when the risk is a plausible-but-wrong first draft — like a text-to-SQL feature where a second call validates the query against the real schema before running it. Orchestrator-Worker splits a task too big for one context into sub-tasks handled by specialized workers. Picking the right pattern is about knowing where the quality risk actually lives."

**Tool Use:** "The model can't touch anything outside its own context — tool use is the contract that lets it ask your code to do that on its behalf. It emits a structured call, name plus arguments matching a schema, and your code decides whether to actually run it. The important part interviewers care about is that the tool boundary is a trust boundary: you validate and sandbox the arguments before they hit a real system, the same way you'd treat any external input, because the model choosing to call something isn't the same as it being safe to execute."

**Function Calling in Agents:** "Function calling is what turns 'the model wants to do something' into a typed, validatable event instead of a string you have to regex-parse. You declare a function's name, description, and JSON Schema for its parameters, and the model's response comes back as a structured call you can validate before executing — like a refund tool where the schema itself rejects a malformed amount instead of that failure surfacing downstream as a silent bug. Good descriptions do double duty: they tell the model not just what the function does, but when it's appropriate to call it."

**Planning, Reasoning:** "Reasoning is the model working through intermediate logic before it commits to an answer — chain-of-thought, or extended thinking that happens between tool calls. Planning is a specific product of that reasoning: an ordered sequence of steps toward a goal, worked out before you take irreversible actions. The practical reason this matters is constraint propagation — like a trip-booking agent that has to reason about remaining budget before booking a flight, otherwise it can commit to something irreversible and only discover the constraint violation afterward. Good agents replan when reality — like an actual flight price — deviates from the plan's assumptions."

**Decomposition:** "Decomposition is about breaking a big, fuzzy goal into sub-tasks small enough to actually verify independently. It's distinct from planning — planning orders steps you've already identified, decomposition figures out what those steps even are. The thing that makes decomposition useful isn't just making pieces smaller, it's making each piece checkable — like splitting a financial report into 'pull revenue,' 'pull expenses,' 'compute variance,' each with its own success criteria, instead of one call that produces a whole document you can only verify by reading it end to end."

**Memory Systems for Agents:** "Agent memory is about persisting state outside the context window, because the context resets or fills up — think of it like a cache hierarchy, where the context window is fast but ephemeral, and a memory store is the disk you write to and selectively read back from. The part people miss is that retrieval matters as much as storage — you don't want to dump the entire history back into context, you want to score relevance and inject only the top few relevant facts, which is really the same retrieval problem as RAG, just applied to an agent's own history instead of a document corpus."

**Multi-Agent Coordination:** "Multi-agent coordination is fundamentally a distributed-systems problem — you're deciding topology, who talks to whom, and protocol, how they hand off and resolve conflicts. Orchestrator-worker is hub-and-spoke, simple to reason about but the orchestrator's a bottleneck. Peer-to-peer hand-off avoids that bottleneck but makes mid-chain failures harder to recover from. The case that actually needs a debate or critique topology is when you expect genuinely conflicting outputs — like a market analyst and financial analyst disagreeing — and you want that conflict explicitly reconciled rather than silently concatenated for the end user to sort out."

**Communication:** "Communication between agents is really an API contract problem wearing an AI costume. If Agent A just dumps free text into Agent B's prompt, any formatting drift — a date written informally instead of as an ISO string — silently corrupts Agent B's reasoning with no error anywhere. The fix is treating hand-offs like service boundaries: typed, schema-validated payloads instead of string concatenation. MCP is the concrete standard worth knowing — it standardizes how an agent discovers and calls tools or other agents over a common transport, so you're not writing bespoke integration glue for every pair."
