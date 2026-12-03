# Production Perimeter Security: IAM, IAP, Cloud Armor

**One line:** Put three locks on the front door of your agent endpoint: *who* may call (IAM), *which humans* may sign in (IAP), and *what traffic* is allowed (Cloud Armor).

## Why It Matters in GEAP
An agent endpoint can read clusters and spend tokens. An open URL is an open invitation to abuse and cost. Perimeter controls stop that before any agent logic runs.

## How It Works (Simple Mental Model)
1. **IAM:** Cloud Run invoker role (`roles/run.invoker`) decides which identities may call the service. No role -> 403.
2. **IAP (Identity-Aware Proxy):** Adds Google sign-in in front of a web app/load balancer; only listed users/groups get through.
3. **Cloud Armor:** WAF on the external load balancer: IP allow/deny lists, rate limiting, OWASP rules.

```
Internet -> Cloud Armor (WAF, rate limit) -> HTTPS LB -> IAP (user login)
         -> Cloud Run (IAM invoker check) -> Agent
```

Commands:
```bash
# Lock down the service
gcloud run services update <SERVICE_NAME> --no-allow-unauthenticated --region <REGION>

# Grant a specific caller
gcloud run services add-iam-policy-binding <SERVICE_NAME> \
  --member="group:<TEAM_GROUP_EMAIL>" --role="roles/run.invoker" --region <REGION>

# Restrict ingress so only the load balancer reaches it
gcloud run services update <SERVICE_NAME> --ingress internal-and-cloud-load-balancing --region <REGION>

# Cloud Armor rate limit
gcloud compute security-policies create <POLICY_NAME>
gcloud compute security-policies rules create 1000 --security-policy <POLICY_NAME> \
  --action throttle --rate-limit-threshold-count 100 --rate-limit-threshold-interval-sec 60 \
  --conform-action allow --exceed-action deny-429 --enforce-on-key ip \
  --src-ip-ranges "*"
```
*(Verify flags with `gcloud ... --help`; IAP also requires an OAuth consent screen and a load balancer backend.)*

## Key Terms & Concepts
- **Invoker role:** Permission to call a Cloud Run service.
- **IAP:** Identity-aware access for human users.
- **WAF:** Web application firewall.
- **Ingress setting:** Which network sources may reach the service.
- **Defense in depth:** Multiple independent layers.

## Common Mistakes / Gotchas
- Granting `allUsers` the invoker role.
- Default `*.run.app` URL still reachable, bypassing the load balancer (fix with ingress restriction).
- IAP enabled but IAM bindings (`roles/iap.httpsResourceAccessor`) missing -> everyone locked out.
- Rate limits set after an incident instead of before.

## Quick Self-Check
1. Which layer limits *who is a valid caller identity*?
2. Why restrict ingress when you already have a load balancer?
3. What does Cloud Armor protect against that IAM can't?

<details>
<summary>Show answers</summary>

1. IAM (the invoker role).
2. Otherwise the default `*.run.app` URL can be reached directly, bypassing the load balancer and its Armor and IAP protections.
3. Network-level threats: floods and rate abuse, bad IP ranges, and common web attacks (WAF rules).

</details>
