# Running Statify on AWS

| Part | AWS service |
|---|---|
| The app (Docker image) | Amazon ECS Express Mode, image stored in Amazon ECR |
| Database and login sessions | Amazon RDS for MySQL |
| Passwords and API keys | AWS Secrets Manager |
| Everything above except the app | One CloudFormation stack, `infra/statify.yaml` |
| Build and deploy | GitHub Actions, signed in with OIDC (no stored AWS keys) |

The load balancer, the database and the running app cost money even with no visitors. Set a budget alert in **AWS Budgets** first.

## One-time setup

1. **Create the stack.** In the AWS console choose the region (for example Frankfurt, `eu-central-1`), then **CloudFormation → Create stack → With new resources → Upload a template file** and pick `infra/statify.yaml`.
   - Stack name: `statify` (the deploy workflow looks for this name)
   - `VpcId`: the default VPC
   - Leave the rest as it is, and tick the box that allows IAM resources on the last page

   The database takes about ten minutes.
2. **Fill in the API keys.** **Secrets Manager → the Statify secret → Retrieve secret value → Edit.** Replace the three `REPLACE_ME` values. Leave `DB_PASSWORD` alone.
3. **Connect GitHub.** In the repository, **Settings → Secrets and variables → Actions → Variables**:

   | Variable | Value |
   |---|---|
   | `AWS_REGION` | the region from step 1, for example `eu-central-1` |
   | `AWS_DEPLOY_ROLE_ARN` | `DeployRoleArn` from the stack's **Outputs** tab |

## Deploy

1. **Actions → Deploy to AWS → Run workflow.** The app's address appears in the run summary.
2. Add `https://<that address>/callback` as a redirect URI in the Spotify developer dashboard, and save the same value in GitHub as the variable `SPOTIFY_REDIRECT_URI`.
3. Run the workflow again.

The tables are created on the first start.

The workflow ends green only after the site has answered. If it fails, the reason is in the app's log: **CloudWatch → Log groups → `/aws/ecs/default/statify-…`**.

## Turning it off

1. Delete the `statify` service in **ECS → Clusters → default**. This also removes the load balancer when nothing else uses it.
2. Delete the `statify` stack in CloudFormation. **This deletes the database and its data.**
3. Look at the bill the next day.
