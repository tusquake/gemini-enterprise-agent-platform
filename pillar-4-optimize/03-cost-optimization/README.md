# Cost Optimization: Token Budgets, Duration Budgets, Right-Sizing

**One line:** Cap how many tokens and how much time an agent can spend per request, and match model and runtime size to the job.

## Why It Matters in GEAP
Agent loops multiply cost: each step re-sends growing context. One runaway investigation can cost more than a thousand normal ones.

## How It Works (Simple Mental Model)
1. **Token budget:** max tokens (input+output) per request/session. Stop or summarize when reached.
2. **Duration budget:** max wall-clock time and max loop steps. Return partial findings when hit.
3. **Right-size the model:** a small/fast Gemini tier for triage and routing; a larger tier only for hard reasoning.
4. **Right-size the runtime:** set min/max instances, CPU/memory; scale to zero where acceptable.
5. **Shrink context:** truncate tool output, summarize history, retrieve only relevant memories.
6. **Measure:** track tokens per request in Monitoring and alert on spikes.

```
Request -> [step cap?] -> [token cap?] -> [time cap?] -> answer or graceful partial result
```

Sketch:
```python
MAX_STEPS, MAX_TOKENS, MAX_SECONDS = 15, <TOKEN_BUDGET>, 90
start, used = time.time(), 0
for step in range(MAX_STEPS):
    if used > MAX_TOKENS or time.time() - start > MAX_SECONDS:
        return partial_summary("Budget reached")
    reply = model.generate(...); used += reply.usage.total_tokens
```
Cloud Run sizing example:
```bash
gcloud run services update <SERVICE_NAME> --min-instances 0 --max-instances 5 \
  --cpu 1 --memory 1Gi --timeout 120 --region <REGION>
```

## Key Terms & Concepts
- **Token:** Unit of text the model bills on.
- **Context growth:** Each loop turn adds to cost.
- **Max instances:** Hard ceiling on scale-out spend.
- **Model tiering:** Cheap model by default, expensive by exception.
- **Budget alert:** Billing alert on project spend.

## Common Mistakes / Gotchas
- Limits only in the prompt ("be quick") rather than enforced in code/config.
- Largest model for every request.
- `min-instances` > 0 on idle dev services.
- No billing budget alert on the project.
- Optimizing cost without re-running evals, so quality silently drops.

## Quick Self-Check
1. Why does cost grow faster than linearly with loop steps?
2. What should the agent return when a budget is hit?
3. Why re-run evaluation after switching to a smaller model?

<details>
<summary>Show answers</summary>

1. Each step re-sends the growing context, so every extra step costs more than the one before.
2. A graceful partial result: findings so far, plus a clear "budget reached" note.
3. To confirm quality didn't silently drop. Cheaper only counts if the scores hold.

</details>
