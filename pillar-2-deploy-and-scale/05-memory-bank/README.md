# Memory Bank: Cross-Session Agent Memory

**One line:** Memory Bank stores durable facts the agent learns about a user or environment so it can recall them in future sessions.

## Why It Matters in GEAP
Sessions end; knowledge shouldn't. Example: "The `payments` namespace OOMs every month-end" or "This team prefers brief summaries." Memory saves repeated re-explaining and speeds investigations.

## How It Works (Simple Mental Model)
1. **Session** = short-term memory of one conversation.
2. At/after a session, the agent **generates memories** (extracted facts) tied to a **scope** (e.g. user ID).
3. At the start of a new session, the agent **retrieves** relevant memories (similarity search) and adds them to context.
4. Memories can be listed, updated, and deleted.

```
Session 1 --extract--> Memory Bank <--retrieve-- Session 2 (days later)
```

Sketch:
```python
# store from a finished session, then retrieve in a new one (API names may vary by version)
memory_service.add_session_to_memory(session)
hits = memory_service.search_memory(app_name="k8s_investigator", user_id="<USER_ID>", query="payments namespace OOM")
```

## Key Terms & Concepts
- **Session vs Memory:** Session = one conversation; Memory = long-lived facts across sessions.
- **Scope/user ID:** Partition key so memories don't leak between users.
- **Memory generation:** Model-driven extraction of what's worth keeping.
- **Retrieval:** Fetching only relevant memories to keep context small.
- **TTL/deletion:** Retention controls.

## Common Mistakes / Gotchas
- Storing secrets, tokens, or PII in memory.
- Not scoping per user/team -> cross-user leakage.
- Trusting stale memories as live truth. Cluster state must be re-checked with tools.
- Never pruning, so wrong "facts" accumulate.
- Memory poisoning: a malicious log line becomes a "remembered" instruction.

## Quick Self-Check
1. Difference between a session and a memory?
2. Why must the agent still call live tools even if memory says "pod X is fine"?
3. What should the scope key protect against?

<details>
<summary>Show answers</summary>

1. A session is one conversation's short-term state. A memory is a durable fact kept across sessions.
2. Memories can be stale or wrong; live tools show the cluster's current state.
3. One user's or team's memories leaking into another's sessions.

</details>
