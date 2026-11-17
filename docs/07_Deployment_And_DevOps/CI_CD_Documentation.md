# CI / CD Documentation

## Workflow

- File: `.github/workflows/deploy-aws-ecs.yml`
- Trigger: push to `main` (and `workflow_dispatch`)
- Actions: build/push backend + frontend images to ECR, deploy ECS services `qmis-backend` / `qmis-frontend`, smoke test ALB

## Remotes

- Production Git remote used by this project: `heuristic` → `https://github.com/Heuristic-Labs/QMIS.git`

Pushing to `main` **deploys to production**. Require explicit deployment approval before push.
