# Kubernetes Investigation Tools

**One line:** Give the agent safe, read-only tools that query the *live* cluster so it investigates real state instead of reading stale pasted logs.

## Why It Matters in GEAP
Static log analysis can't answer "what is the pod doing *right now*?" Live tools let the agent follow evidence: pod status -> events -> logs -> node pressure -> root cause.

## How It Works (Simple Mental Model)
1. Wrap read-only Kubernetes API calls as ADK tools.
2. The agent picks tools based on symptoms ("CrashLoopBackOff" -> describe pod, get previous logs, get events).
3. Tool output is **trimmed** and returned as structured data.
4. The agent correlates results and produces a diagnosis with evidence.

```
Symptom --> list_pods --> describe_pod --> get_events --> get_logs
                                   \--> top_nodes  --> Root-cause report
```

Starter tool set (all **read-only**):
| Tool | Purpose |
|---|---|
| `list_pods(namespace)` | Phase, restarts, ready state |
| `describe_pod(namespace, pod)` | Spec, conditions, last state/exit code |
| `get_events(namespace)` | Scheduling failures, OOMKills, image pulls |
| `get_pod_logs(namespace, pod, previous, tail_lines)` | Recent/previous container logs |
| `get_node_status()` | Node pressure, capacity |

```python
from kubernetes import client, config
config.load_kube_config()   # in-cluster: config.load_incluster_config()
v1 = client.CoreV1Api()

def get_pod_logs(namespace: str, pod: str, tail_lines: int = 100, previous: bool = False) -> str:
    """Return the last N log lines of a pod (read-only). Max 500 lines."""
    tail_lines = min(tail_lines, 500)
    return v1.read_namespaced_pod_log(pod, namespace, tail_lines=tail_lines, previous=previous)
```

## Key Terms & Concepts
- **Read-only RBAC:** Kubernetes role granting only `get/list/watch`.
- **CrashLoopBackOff / OOMKilled / ImagePullBackOff:** Common failure states the agent should recognize.
- **Event:** Cluster-level record explaining why something happened.
- **Output truncation:** Cap lines/bytes returned to the model.

## Common Mistakes / Gotchas
- Giving the agent `kubectl exec` or delete rights "to be helpful." Investigation first; remediation is a separate, approved step.
- Returning raw 10 MB logs -> cost and confusion.
- Using your personal admin kubeconfig. Use a dedicated read-only ServiceAccount.
- Forgetting `previous=True` for crashed containers.
- Leaking secrets: never expose `get secret` or env-var dumps.

## Quick Self-Check
1. Why use `previous` logs for a CrashLoopBackOff?
2. Which RBAC verbs should the investigation role have?
3. Why trim tool output before the model sees it?

<details>
<summary>Show answers</summary>

1. The current container is often a fresh restart with no useful logs. The previous container's logs hold the crash evidence.
2. Only `get`, `list`, and `watch`.
3. Huge outputs raise cost and latency and bury the signal, so the model loses focus.

</details>
