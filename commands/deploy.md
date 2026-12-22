---
name: deploy
description: "Deploy the intended revision through Encore Platform to AWS or Google Cloud, or build a self-hosted image."
---

# Deploy a Cloud SDK app

Run `encore test` and verify a route locally. Review the intended revision, target environment, cloud account and expected resource changes. Keep existing infrastructure under its current management unless a migration is part of the task.

## Encore Platform

1. Check `encore auth whoami`. If needed, use `encore auth login`. For an unlinked app, run `encore platform link --name <app-name>` to add the Encore Git remote, or `encore platform link --attach <app-id-or-slug>` for an existing Platform app. Include the updated `encore.app.json` in the reviewed commit.
2. Use `encore env list` and check the Platform Dashboard. For a new environment, connect [AWS or Google Cloud](https://encore.dev/docs/platform/deploy/own-cloud) under **App Settings → Integrations → Connect Cloud**. Choose the connected account or project, region and deploy branch under **Environments → Create environment**. Managed deployments there require a [paid plan](https://encore.dev/pricing) after any trial, plus provider charges.
3. Verify secrets and configuration for that environment. Check the branch trigger and remote before pushing. For a new app using Encore Git, the first push can trigger a default staging deployment. Review that trigger even if targeting a different environment. For an authorized deploy using Encore Git, push the reviewed branch with `git push encore <branch>`. For a GitHub integration, follow the repository's existing release workflow.
4. Look for a deploy URL. If the environment is manual, deploy the reviewed commit after pushing with `encore deploy new --env <environment> --commit HEAD --wait`. Use `encore deploy list` to identify a rollout. Follow the rollout with `encore deploy wait <deploy-id> --logs`. Flag any pending infrastructure approvals. Verify a known safe route on the environment's gateway URL.

## Self-hosting

Build with `encore build docker --tag 'my-app-{name}:latest' --metadata-out ./meta`. Use `encore build infracfg ./meta` to generate the infrastructure configuration template. Supply deployment-specific resources and credentials through the operator's secure configuration process.

[Cloud SDK reference](https://github.com/encoredev/skills/tree/main/skills/encore-deploy)
