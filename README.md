# cosmic-quest

SuperPlane workflow that automatically deploys preview environments for every pull request opened on **SCEHACKS**.

**Live canvas:** [Open in SuperPlane](https://app.superplane.com/4218d7d0-0d01-4327-9700-7ba4d5d9fef8/canvases/a23f87a2-fb04-4e14-921f-53f49285232a?version=95f65311-734a-496c-a6f8-60ee357b795f)

## How it works

| Stage | What happens |
| --- | --- |
| **PR opened** | Groq AI risk analysis → set env vars → deploy to Render |
| **Deploy success** | Fetch service info → post preview URL + risk analysis to the PR |
| **Deploy failure** | Groq AI failure analysis → post fix recommendations → rollback |
| **PR closed** | Reset `BRANCH` → redeploy main → reset worker `ACTIVE_BRANCH` |

## Workflow nodes

- **On PR Opened** — GitHub trigger when a PR is opened on SCEHACKS
- **Analyze PR Risk** — Groq LLM assesses PR risk (HIGH / MEDIUM / LOW)
- **Set Worker REDIS_URL** — Updates `REDIS_URL` on the web service
- **Set Web DATABASE_URL** — Updates `DATABASE_URL` on the web service
- **Set Branch Env Var** — Sets `BRANCH` to the PR head branch
- **Deploy PR Branch** — Triggers a Render deployment for the PR branch
- **Get Service Info** — Fetches service info including the preview URL
- **Comment Preview + Risk** — Posts preview URL and AI risk analysis to the PR
- **Analyze Deploy Failure** — Groq LLM diagnoses failure and recommends fixes
- **On PR Closed** — GitHub trigger when a PR is closed or merged
- **Reset Worker ACTIVE_BRANCH** — Resets worker `ACTIVE_BRANCH` back to `main`

## Files

| File | Description |
| --- | --- |
| `cosmic-quest.yaml` | SuperPlane canvas workflow definition |
| `cosmic-quest-console.yaml` | Console dashboard (metrics, run history, rollback runbook) |

## Integrations

- **GitHub** — PR open/close triggers and PR comments
- **Render** — Env var updates and deployments
- **Groq** — AI-powered PR risk and failure analysis
