# Agent Identity Management & SPIFFE IDs

**One line:** Every agent gets its own verifiable, automatically-rotated identity (a SPIFFE ID) so it proves who it is without passwords, API keys, or key files.

## Why It Matters in GEAP
Static secrets get leaked, copied, and never rotated. If all agents share one credential, you can't tell which agent did what, or revoke just one. Per-agent identity enables zero-trust: *never trust, always verify, per agent.*

## How It Works (Simple Mental Model)
1. The platform assigns the agent a unique **SPIFFE ID**, e.g. `spiffe://<TRUST_DOMAIN>/agent/<AGENT_NAME>`.
2. The agent receives a short-lived, auto-rotated **credential** (SVID, a signed certificate/token) from the platform. Nothing is stored in your code.
3. When calling a tool server or gateway, the agent presents it; the receiver **verifies** it against the trust domain.
4. IAM policies grant permissions **to that identity** (least privilege). Audit logs record it.

```
Agent --(short-lived SPIFFE credential)--> Gateway / MCP server
                                              |
                                  verify identity -> check policy -> allow/deny -> log
```

Grant a role to the agent identity (principal format depends on your deployment, so confirm in docs):
```bash
gcloud projects add-iam-policy-binding <YOUR_PROJECT_ID> \
  --member="principal://<AGENT_PRINCIPAL_FROM_DEPLOYMENT>" \
  --role="roles/logging.logWriter"
```

## Key Terms & Concepts
- **SPIFFE:** Standard for naming and proving workload identity.
- **SPIFFE ID:** URI naming one workload.
- **SVID:** The short-lived credential proving that ID.
- **Trust domain:** Boundary within which IDs are trusted.
- **Zero-trust:** No implicit trust based on network location.
- **Static key:** Long-lived secret. The thing we are avoiding.

## Common Mistakes / Gotchas
- Downloading a service-account JSON key "temporarily." It becomes permanent.
- One shared identity for all agents, losing attribution.
- Granting `roles/editor` or `owner` to the agent identity.
- Putting API keys in env vars/config alongside the identity.
- Never reviewing which roles each agent identity holds.

## Quick Self-Check
1. Why is a short-lived credential safer than an API key?
2. What does the SPIFFE ID let your audit logs answer?
3. Whom do IAM roles get granted to in this model?

<details>
<summary>Show answers</summary>

1. It expires quickly and rotates automatically, so a leaked copy is useful only briefly. An API key stays valid until someone revokes it.
2. Exactly which agent performed each action, so you can attribute and revoke per agent.
3. To the agent's own identity (its SPIFFE-based principal or dedicated service account), not to people or a shared account.

</details>
