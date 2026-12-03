# Bare Local Agent Anatomy

**One line:** An agent is just a model + a system prompt + a loop that lets the model think, call tools, and look at results until it is done.

## Why It Matters in GEAP
Every later GEAP feature (ADK, Runtime, Gateway, evaluation) wraps this same core. If you understand the bare loop, you can debug *any* agent: "Did the model decide badly, did the tool fail, or did the loop stop too early?"

## How It Works (Simple Mental Model)
1. You give the model **instructions** (system prompt) and a **goal** (user message).
2. The model replies either with a **final answer** or a **tool request** ("run `get_pod_logs` on pod X").
3. Your code **executes** the tool and appends the result to the conversation.
4. The model reads the result and decides the next step. Repeat until it answers or a limit is hit.

```
 User goal
    |
    v
+---------+  tool request   +--------+
|  Model  | --------------> | Tools  |
| (Gemini)| <-------------- | (code) |
+---------+  tool result    +--------+
    |  (loop: reason -> act -> observe)
    v
 Final answer
```

Minimal pseudo-code:
```python
messages = [system_prompt, user_goal]
for step in range(MAX_STEPS):          # always cap the loop
    reply = model.generate(messages, tools=TOOLS)
    if reply.is_final: return reply.text
    result = run_tool(reply.tool_name, reply.tool_args)
    messages += [reply, result]
```

## Key Terms & Concepts
- **Model:** The LLM (e.g. Gemini) that reasons and picks actions.
- **System prompt:** Standing instructions: role, rules, output format, safety limits.
- **Tool / function call:** A function the model may *request*; your code actually runs it.
- **ReAct loop:** Reason -> Act -> Observe, repeated.
- **Context window:** Everything the model can "see"; grows each loop turn.
- **Static log analysis:** Model reads pasted logs only. No live access (the starting point of this course).

## Common Mistakes / Gotchas
- No `MAX_STEPS` -> runaway loops and surprise bills.
- Vague system prompt ("be helpful") -> inconsistent tool use. Be specific about *when* to call which tool.
- Assuming the model runs tools. It only *asks*; your code executes.
- Dumping huge logs into context -> slow, costly, and the model loses focus. Truncate/summarize tool output.

## Quick Self-Check
1. Who executes a tool: the model or your code?
2. What stops the loop besides a final answer?
3. Why is pasting a log file into a prompt not a real "investigation agent"?

<details>
<summary>Show answers</summary>

1. Your code. The model only *requests* a tool call; your code runs it and returns the result.
2. A step limit (`MAX_STEPS`), plus any token or time budget you enforce.
3. The model can only read what you pasted. It can't fetch fresh data or follow evidence, so it can't investigate live state.

</details>
