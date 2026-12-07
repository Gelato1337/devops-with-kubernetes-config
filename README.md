# DevOps with Kubernetes 2026 – configuration repository of the project

The deployment configuration of the course project (exercise 4.10). The code, the Dockerfiles and the workflow that
builds the images are in the **code repository**
[Gelato1337/devops-with-kubernetes](https://github.com/Gelato1337/devops-with-kubernetes) (`todo_app/`,
`todo_backend/`, `todo_cronjob/`, `broadcaster/`, `.github/workflows/project-gitops.yaml`). This repository only says
*what runs where*; ArgoCD in the cluster deploys it.

```
code repo: push to main ──> workflow: build 4 images ghcr.io/gelato1337/<image>:<sha> ──> commit to THIS repo:
                                                                                          overlays/staging (image tags)
code repo: push tag v1.2.3 ─> workflow: build 4 images :v1.2.3 ──> in THIS repo: tag main as v1.2.3, then commit
                                                                   overlays/production (image tags, base ?ref=v1.2.3)
ArgoCD (k3d cluster): project-staging    <── overlays/staging on main     ──> namespace staging
                      project-production <── overlays/production on main  ──> namespace production
```

Why two repositories ([ArgoCD best practices](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/#separating-config-vs-source-code-repositories)):
the history of this repository is the deployment history (every commit = a change in a cluster), a configuration
change (replicas, a ConfigMap value) does not run the code's CI, and access can differ: the code repository's
workflow may write here only through a **deploy key** for this one repository.

## Layout

| Path | What |
|---|---|
| `base/` | everything both environments run: todo app (ConfigMap, PVC, Deployment, Service, Ingress), todo backend, Postgres StatefulSet, Wikipedia CronJob, broadcaster. No namespace, no image tags |
| `overlays/staging/` | namespace `staging`, host `staging.todo.localhost`, broadcaster `BROADCAST_MODE: log` (only logs), NATS subject `todos.staging`, image tags `<commit sha>`; **no backup** |
| `overlays/production/` | namespace `production`, host `todo.localhost`, broadcaster sends to the chat, NATS subject `todos.production`, nightly `pg_dump` backup (CronJob + PVC); base **pinned to the release tag of this repository**, image tags `<release tag>` |
| `argocd/` | the two ArgoCD Applications (`project-staging`, `project-production`); both follow `main` here |
| `secrets/` | the database password of each environment, SOPS + age encrypted; applied by hand, not by ArgoCD |

The tags `v1.0.1`, `v1.1.0`, ... of this repository are made by the release workflow: "the configuration that was
released with code release vX". The tag `4.10` marks the exercise submission.

## Set up (once)

NATS (Helm, namespace `nats`) and ArgoCD itself are installed as described in the code repository
(`broadcaster/README.md`, `log_output/README.md`).

```sh
export SOPS_AGE_KEY_FILE=/path/to/key.txt
kubectl create namespace staging; kubectl create namespace production
sops --decrypt secrets/postgres-staging.enc.yaml | kubectl apply -f -
sops --decrypt secrets/postgres-production.enc.yaml | kubectl apply -f -
kubectl create secret generic broadcaster-webhook -n production --from-literal=WEBHOOK_URL='<chat webhook URL>'
kubectl apply -n argocd -f argocd/staging.yaml -f argocd/production.yaml
kubectl get application -n argocd                 # project-staging, project-production: Synced, Healthy
```

## Changing the configuration

Edit and push here; ArgoCD applies it within 3 minutes (no image build). A change in `base/` reaches staging at once
and production with the next release (production's base is pinned to a tag). A change in `overlays/production/`
reaches production directly.

```sh
kubectl kustomize overlays/staging         # what staging gets
kubectl kustomize overlays/production      # fetches base/ at the pinned tag from GitHub
```

## Test of the split (2026-12-08)

1. The ArgoCD Applications were re-pointed from the code repository's `project-gitops/overlays/*` to this
   repository (`kubectl apply -n argocd -f argocd/`): both stayed Synced/Healthy, no pod was restarted (same
   manifests and images). Production's base was pinned to `v1.0.1`, the tag made on the first commit here.
2. Code commit `4dbde8d` (the move itself) → workflow in the code repository → commit here
   "Release the project 4dbde8d to staging" (pushed with the deploy key) → staging runs `todo-app:4dbde8d...`.
3. Code commit `c685aef` (footer text) → "Release the project c685aef to staging" → staging shows the new footer,
   production unchanged (`todo-app:v1.0.1`).
4. Tag `v1.1.0` in the code repository → images `:v1.1.0`, this repository's `main` tagged `v1.1.0` (at `dd7b71f`),
   then "Release the project v1.1.0 to production" (base `?ref=v1.1.0`, images `v1.1.0`) → production runs
   `todo-app:v1.1.0`, shows the new footer, and a new todo reached the (mock) chat.
