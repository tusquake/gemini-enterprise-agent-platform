# Agent Evaluation (LLM-as-Judge)

**One line:** Measure agent quality with a repeatable test set and automatic scoring, so every change is proven better or worse, not guessed.

## Why It Matters in GEAP
Agents are non-deterministic. "It worked when I tried it" is not evidence. Evaluation turns prompt/tool changes into measurable experiments, the same way CI tests protect code.

## How It Works (Simple Mental Model): the 5-step workflow
1. **Generate dataset:** Build test cases (question + expected behavior/outcome), e.g. "pod OOMKilled -> must identify memory limit".
2. **Analyze agent against dataset:** Run the agent on every case; capture answers, tool calls, traces.
3. **Update agent config:** Tweak prompt, tool descriptions, model, or limits based on failures.
4. **Grade/score:** An **LLM judge** compares results to expected outcomes using a rubric (correctness, tool use, grounding, safety).
5. **Compare versions:** Score v1 vs v2 side by side; keep the winner.

```
Dataset -> Run agent -> Judge scores -> Tune config -> Re-run -> Compare v1 vs v2
   ^______________________________________________________________|
```

Example case:
```json
{
  "id": "oom-01",
  "input": "Pod api-7d9 in namespace shop keeps restarting. Why?",
  "expected": "Identifies OOMKilled (exit 137) and the memory limit as cause",
  "expected_tools": ["describe_pod", "get_events"]
}
```
Example rubric: *"Score 1-5. 5 = names the true root cause, cites tool evidence, proposes only safe next steps. Penalize invented facts."*

## Key Terms & Concepts
- **Eval dataset / golden set:** Curated cases with expected outcomes.
- **LLM-as-judge:** A model scoring another model's output against a rubric.
- **Rubric:** Written scoring criteria; the judge is only as good as this.
- **Trajectory evaluation:** Judging *which tools were called and in what order*, not just the final text.
- **Regression:** A change that makes previously-passing cases fail.

## Common Mistakes / Gotchas
- Tiny datasets (3 cases) -> noisy conclusions. Aim for dozens, including edge and adversarial cases.
- Vague rubric -> inconsistent judge scores.
- Using the same model as agent and judge with no spot-checks. Sample-check judge outputs by hand.
- Changing several things at once, so you can't tell what helped.
- Evaluating only the final answer and ignoring unsafe tool calls.

## Quick Self-Check
1. List the 5 evaluation steps in order.
2. Why is trajectory evaluation useful for a K8s agent?
3. What makes an LLM-judge score trustworthy?

<details>
<summary>Show answers</summary>

1. Generate dataset, analyze agent against dataset, update agent config, grade/score, compare versions.
2. It checks which tools were called and in what order, catching unsafe or wasteful tool use even when the final answer looks right.
3. A clear written rubric, a decent-sized dataset, and manual spot-checks of the judge's outputs.

</details>
