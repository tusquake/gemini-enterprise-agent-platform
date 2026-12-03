# Production Deployment Targets: Agent Runtime, Cloud Run, GKE

**One line:** Choose where the agent runs based on how much control vs. how little ops work you want.

## Why It Matters in GEAP
The same ADK agent can run in three homes. Picking wrongly means either over-engineering (GKE for a simple agent) or hitting limits (Runtime when you need custom networking/sidecars).

## How It Works (Simple Mental Model)
| Target | You manage | Best when |
|---|---|---|
| **Agent Runtime** | Just the agent code | Default choice; fastest path, native sessions/Memory/tracing |
| **Cloud Run** | A container image (serverless) | Need custom HTTP API, own container, scale-to-zero, VPC options |
| **GKE** | Cluster, pods, networking | Need full control, existing platform standards, co-location with workloads, sidecars/mesh |

```
Need least ops?          --> Agent Runtime
Need custom container?   --> Cloud Run
Need full k8s control?   --> GKE
```

Cloud Run example:
```bash
gcloud run deploy <SERVICE_NAME> \
  --source . --region <REGION> --project <YOUR_PROJECT_ID> \
  --no-allow-unauthenticated \
  --service-account <AGENT_SA>@<YOUR_PROJECT_ID>.iam.gserviceaccount.com
```
GKE example (after building an image to Artifact Registry):
```bash
kubectl apply -f k8s/deployment.yaml -f k8s/service.yaml
```

## Key Terms & Concepts
- **Serverless:** Platform scales instances (including to zero) for you.
- **Artifact Registry:** Stores container images.
- **Workload Identity:** Maps a Kubernetes ServiceAccount to a Google identity (GKE) with no key files.
- **Autopilot vs Standard (GKE):** Google-managed nodes vs. you-managed nodes.

## Common Mistakes / Gotchas
- `--allow-unauthenticated` on Cloud Run "just to test" and forgetting it. See the perimeter-security README.
- Running the ADK Dev UI as the container entrypoint.
- GKE: no resource requests/limits -> noisy neighbor and cost surprises.
- Using JSON key files instead of Workload Identity.
- Picking GKE because it feels "more production" without needing its control.

## Quick Self-Check
1. Which target is the default for least ops?
2. When would you pick Cloud Run over Runtime?
3. What replaces key files for GKE workloads calling Google APIs?

<details>
<summary>Show answers</summary>

1. Agent Runtime.
2. When you need a custom container or HTTP API, scale-to-zero serverless, or VPC options that Runtime doesn't give you.
3. Workload Identity, which maps a Kubernetes ServiceAccount to a Google identity.

</details>
