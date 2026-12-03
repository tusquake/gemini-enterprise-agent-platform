# Agents CLI Setup & Local Workflows

**One line:** The Agents CLI is the command-line tool that scaffolds, runs, evaluates, and deploys agents so you don't hand-wire boilerplate.

> **Note:** Command names below reflect the typical workflow. CLI flags evolve, so confirm with `agents-cli --help` and the current GEAP docs before relying on exact syntax.

## Why It Matters in GEAP
It is the single front door for the whole lifecycle: create -> run locally -> evaluate -> deploy. Using it keeps project layout, config, and deploy steps consistent across a team.

## How It Works (Simple Mental Model)
1. **Authenticate** to Google Cloud (`gcloud auth login`, `gcloud auth application-default login`).
2. **Select a project** and enable required APIs (Vertex AI / Agent Platform, Cloud Logging, etc.).
3. **Scaffold** an agent project from a template.
4. **Run locally** to chat with it and iterate on the prompt/tools.
5. Later: **eval** and **deploy** from the same CLI.

```
gcloud auth --> agents-cli create --> run locally --> eval --> deploy
```

Typical flow:
```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project <YOUR_PROJECT_ID>
gcloud services enable aiplatform.googleapis.com logging.googleapis.com
agents-cli --help
agents-cli create <AGENT_NAME>
cd <AGENT_NAME> && agents-cli run      # local interactive session
```

## Key Terms & Concepts
- **ADC (Application Default Credentials):** Local credentials your code uses to call Google APIs.
- **Scaffold / template:** Generated starter project (agent code, config, tests).
- **Local workflow:** Run and test on your laptop before spending on cloud deploys.
- **Region:** Pick one and keep it consistent (`<REGION>`), models and runtimes are regional.

## Common Mistakes / Gotchas
- Logged in with `gcloud auth login` but not ADC -> "credentials not found" at runtime.
- Wrong active project -> resources created in the wrong (billable) place. Check `gcloud config get project`.
- APIs not enabled -> confusing 403/404 errors.
- Mixing regions between model, runtime, and bucket.

## Quick Self-Check
1. What's the difference between `gcloud auth login` and ADC?
2. Name the four lifecycle stages the CLI covers.
3. How do you confirm which project commands will hit?

<details>
<summary>Show answers</summary>

1. `gcloud auth login` signs in the gcloud CLI itself. ADC (`gcloud auth application-default login`) provides the credentials your code and SDKs use to call Google APIs.
2. Create (scaffold), run locally, evaluate, deploy.
3. `gcloud config get project` (and check the region setting too).

</details>
