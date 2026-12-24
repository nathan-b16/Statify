# Running Statify on AWS

| Part | AWS service |
|---|---|
| The app (Docker image) | Amazon ECS Express Mode, image stored in Amazon ECR |
| Database and login sessions | Amazon RDS for MySQL |
| Passwords and API keys | AWS Secrets Manager |
| Build and deploy | GitHub Actions, signed in with OIDC (no stored AWS keys) |

The load balancer, the database and the running task cost money even with no visitors.

## One-time setup

Do everything in one region.

1. **Account.** Turn on MFA for the root user, then create a budget in **AWS Budgets** with an email alert.
2. **Security groups**, in the default VPC:
   - `statify-app`
   - `statify-db`: inbound MySQL (3306) **only from `statify-app`**
3. **RDS.** MySQL 8.4, the smallest instance class, one zone, 20 GB, public access **off**, security group `statify-db`, initial database name `music`.
4. **Secrets Manager.** One secret, type "Other", with the keys `DB_PASSWORD`, `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `GEMINI_API_KEY`.
5. **ECR.** A private repository named `statify`.
6. **IAM roles.**
   - Execution role: `AmazonECSTaskExecutionRolePolicy`, plus `secretsmanager:GetSecretValue` on the secret from step 4
   - Infrastructure role: `AmazonECSInfrastructureRoleforExpressGatewayServices`
   - Deploy role: trusts GitHub OIDC for this repository's `main` branch only. It needs ECR push and the permissions listed in the [deploy action's README](https://github.com/aws-actions/amazon-ecs-deploy-express-service#iam-permissions). Limit `iam:PassRole` to the two roles above.
7. **GitHub.** In **Settings → Secrets and variables → Actions → Variables**, add:

   | Variable | Value |
   |---|---|
   | `AWS_REGION` | for example `eu-central-1` |
   | `AWS_DEPLOY_ROLE_ARN` | the deploy role |
   | `ECS_EXECUTION_ROLE_ARN` | the execution role |
   | `ECS_INFRASTRUCTURE_ROLE_ARN` | the infrastructure role |
   | `APP_SECURITY_GROUP_ID` | the ID of `statify-app` |
   | `APP_SECRET_ARN` | the secret from step 4 |
   | `DB_HOST` | the RDS endpoint, without the port |
   | `DB_USER` | the RDS master username |
   | `SPOTIFY_REDIRECT_URI` | `https://example.com/callback` for the first deploy |

## Deploy

1. **Actions → Deploy to AWS → Run workflow.** The app's address appears in the run summary.
2. Set `SPOTIFY_REDIRECT_URI` to `https://<that address>/callback`, and add the same address to the app in the Spotify developer dashboard.
3. Run the workflow again.

The tables are created on the first start.

If the health check fails on the first deploy, look at the security group of the load balancer that ECS created: `statify-app` must accept TCP 8080 from it.

## Turning it off

Delete the ECS service, the RDS instance, the secret and the ECR images. Check the bill the next day.
