# Kubernetes1-config

The Kubernetes configuration of the project of the course DevOps with Kubernetes: the todo app, the todo backend with its database, the wiki todo CronJob, the database backup and the broadcaster.

The code of the project is in a separate repository, [Kubernetes1](https://github.com/11211Patrick/Kubernetes1). That repository builds the images; this repository describes what runs in the cluster. Argo CD reads only this repository.

```text
commit to main of Kubernetes1 → staging workflow builds the images, tagged with the commit SHA → commits the new tags in overlays/staging of this repository → Argo CD syncs staging
```

```text
push a tag to Kubernetes1 → production workflow builds the images of the tagged commit, tagged with the tag name → commits the new tags in overlays/production of this repository → Argo CD syncs production
```

## Structure

| Directory | Contents |
|---|---|
| `base/todo-app` | The todo app: ConfigMap, PVC, Deployment, Service, Gateway `project-gateway` (class `eg`) and HTTPRoute `todo-app-route` |
| `base/todo-backend` | The backend, Postgres (StatefulSet and headless Service) and the HTTPRoute `todo-backend-route` |
| `base/todo-cronjob` | The wiki todo CronJob |
| `base/todo-backup` | The database backup CronJob |
| `base/broadcaster` | The broadcaster, which handles the todo events from NATS |
| `overlays/staging` | The environment `staging` |
| `overlays/production` | The environment `production` |
| `overlays/gke` | The former environment in Google Kubernetes Engine, kept for reference |
| `namespaces` | The Namespace `project`, used only by `overlays/gke` |
| `argocd` | The Argo CD Applications `staging` and `production` |

Each directory under `base` has its own `kustomization.yaml`, so that an overlay can reference it. The base manifests set `namespace: project`; the field `namespace` of the overlays `staging` and `production` replaces it in every resource. The Service names in the configuration are short names, so each environment uses its own backend, database and NATS.

Preview the result of an overlay without applying it:

```bash
kubectl kustomize overlays/staging
kubectl kustomize overlays/production
```

## Environments

Both environments run in the same local k3d cluster, each in its own namespace:

| | Staging | Production |
|---|---|---|
| Namespace | `staging` | `production` |
| Deployed when | a commit is pushed to `main` of Kubernetes1 | a tag is pushed to Kubernetes1 |
| Image tags | the commit SHA | the name of the Git tag, for example `4.10` |
| Broadcaster | `log`: only writes the messages to the log | `forward`: sends them to the chat service |
| Database backup | no | yes, once a day at 00:00 UTC |
| Address | Gateway on port 8000, reached with a port-forward | Gateway on port 80, `http://localhost:8081/` |

The differences are in the overlays:

- `overlays/staging` patches the port of the Gateway to 8000, because only one Gateway can use port 80 of the k3d load balancer.
- `overlays/production` adds `base/todo-backup` and patches `BROADCASTER_MODE` in the ConfigMap `broadcaster-config` to `forward`. The base sets `log`, so that an environment sends messages to an external service only when it asks for it explicitly.

## How the image tags are updated

The `images` section of each overlay is written by the workflows of Kubernetes1, `.github/workflows/project-staging.yaml` and `.github/workflows/project-production.yaml`. Each workflow:

1. builds and pushes `patrick11211/todo-app`, `patrick11211/todo-backend` and `patrick11211/broadcaster` to Docker Hub
2. checks out this repository with a deploy key
3. runs `kustomize edit set image` in its overlay
4. commits the overlay as `github-actions` and pushes it to `main`, pulling with `--rebase --autostash` first, in case the other workflow has pushed in the meantime

The `GITHUB_TOKEN` of a workflow can only access the repository that the workflow belongs to, so it cannot push here. The deploy key `Kubernetes1 workflows` has write access to this repository only; its private key is stored in the secret `CONFIG_REPO_DEPLOY_KEY` of Kubernetes1.

In the history of this repository, commits by `github-actions` are releases of new images, and other commits are changes to the configuration.

## Changing the configuration

A commit to `main` of this repository is deployed by Argo CD:

- A change in `base` reaches both environments at the same time.
- A change in one overlay reaches only that environment. To try a change in staging first, make it in `overlays/staging`.

The workflows commit to `main` on every release, so pull before making a change:

```bash
git pull --rebase
```

To undo a change, revert its commit; Argo CD then deploys the previous state:

```bash
git revert <commit>
git push
```

Values that a container reads from a ConfigMap with `envFrom` are read only at startup, so after such a change, restart the Deployment:

```bash
kubectl rollout restart deployment/<name> -n <namespace>
```

## Argo CD Applications

`argocd/staging-application.yaml` and `argocd/production-application.yaml` define the Applications `staging` and `production` in the namespace `argocd`. Both follow the branch `main` of this repository, each with its own overlay, and use automated sync with `prune`, which deletes resources removed from the repository, and `selfHeal`, which reverts manual changes in the cluster, such as `kubectl scale`.

Argo CD checks the repository about every 3 minutes. **REFRESH** in the Argo CD UI checks it immediately, and so does this command:

```bash
kubectl annotate application staging -n argocd argocd.argoproj.io/refresh=normal --overwrite
```

To remove an Application without its resources, use `kubectl delete application <name> -n argocd`. The Applications have no `resources-finalizer`, so their resources are kept. Deleting an Application in the Argo CD UI with cascading deletion would also delete its resources, including the database.

## Set up by hand

The following are not managed by Argo CD:

- Envoy Gateway and the GatewayClass `eg`, and Argo CD itself; see the Log output README in Kubernetes1
- the namespaces `staging` and `production`; the overlays do not include them, so deleting an Application never deletes a namespace with its Secrets
- the Secrets
- NATS, installed with Helm in each namespace

| Secret | Staging | Production |
|---|---|---|
| `postgres-secret` | yes | yes |
| `broadcaster-secret` | no | yes |
| `storage-sa-key` | no | yes, for the database backup; see the todo backend README in Kubernetes1 |

## Deploy to k3d

Create the cluster, install Envoy Gateway, the GatewayClass and Argo CD as described in the Log output README of Kubernetes1. Store the repository secrets `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` and `CONFIG_REPO_DEPLOY_KEY` in Kubernetes1.

The deploy key is created once. `-N ""` creates it without a passphrase, because a workflow cannot enter one:

```bash
ssh-keygen -t ed25519 -N "" -C "Kubernetes1 workflows" -f /tmp/config_deploy_key
gh api repos/11211Patrick/Kubernetes1-config/keys -f title="Kubernetes1 workflows" -f key="$(cat /tmp/config_deploy_key.pub)" -F read_only=false
gh secret set CONFIG_REPO_DEPLOY_KEY --repo 11211Patrick/Kubernetes1 < /tmp/config_deploy_key
rm /tmp/config_deploy_key /tmp/config_deploy_key.pub
```

Create both namespaces and their Secrets. `read -rs` reads a value without showing it and without saving it in the shell history:

```bash
kubectl create namespace staging
kubectl create namespace production
read -rsp "Password: " PW && echo && kubectl create secret generic postgres-secret -n staging --from-literal=POSTGRES_PASSWORD="$PW" && unset PW
read -rsp "Password: " PW && echo && kubectl create secret generic postgres-secret -n production --from-literal=POSTGRES_PASSWORD="$PW" && unset PW
read -rsp "URL: " URL && echo && kubectl create secret generic broadcaster-secret -n production --from-literal=GENERIC_URL="$URL" && unset URL
```

Install NATS in both namespaces. The release name `nats` gives the Service `nats` in each namespace:

```bash
helm repo add nats https://nats-io.github.io/k8s/helm/charts/
helm repo update
helm install nats nats/nats -n staging
helm install nats nats/nats -n production
```

Create the Applications:

```bash
kubectl apply -f argocd/staging-application.yaml
kubectl apply -f argocd/production-application.yaml
kubectl get application -n argocd
```

Both Applications should become `Synced` and `Healthy`. Production is then at `http://localhost:8081/`.

Staging is reached through the Service that Envoy Gateway creates for the staging Gateway, in the namespace `envoy-gateway-system`. Find its name and forward a local port to it (in WSL, `--address 0.0.0.0` lets the browser in Windows connect):

```bash
kubectl get svc -n envoy-gateway-system -l gateway.envoyproxy.io/owning-gateway-namespace=staging
kubectl port-forward --address 0.0.0.0 -n envoy-gateway-system svc/<name> 9090:8000
```

Then open `http://localhost:9090/`. The port-forward goes to the Gateway and not to `todo-app-svc`, because the page sends `/todos` to its own address, and only the Gateway routes it to the backend.

On Windows with WSL, WinNAT reserves ranges of ports, which change after a restart. A reserved port cannot be used by k3d or by a port-forward. Check the ranges with `netsh interface ipv4 show excludedportrange protocol=tcp` in PowerShell. If a port in use is reserved, run `net stop winnat` and then `net start winnat` as an administrator, before Docker Desktop is started.

## Test

- Push a commit that changes the code of the project to `main` of Kubernetes1. The staging workflow commits new tags to `overlays/staging`, and Argo CD updates staging. Production keeps its images.
- Push a tag to Kubernetes1. The production workflow commits the tag to `overlays/production`, and Argo CD updates production.
- Change the configuration here, for example the replicas of a Deployment in one overlay, and push. Argo CD applies it to that environment only.
- Create a todo and mark it as done in each environment. The chat service receives two messages from production and none from staging, where the broadcaster logs them as `message_logged`.

```bash
kubectl get deploy -n staging -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'
kubectl get deploy -n production -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'
kubectl get cronjob -n staging
kubectl get cronjob -n production
```

## Remove the project

Delete the Applications first; otherwise `selfHeal` would recreate the resources. Then uninstall NATS and delete the namespaces, which also deletes the Secrets and the databases:

```bash
kubectl delete application staging production -n argocd
helm uninstall nats -n staging
helm uninstall nats -n production
kubectl delete namespace staging production
```

## Google Kubernetes Engine

`overlays/gke` is the configuration that was deployed to Google Kubernetes Engine in part 3 of the course: the base, the GKE HealthCheckPolicies and the database backup, with the Gateway patched to `gke-l7-global-external-managed`. The workflows that deployed it were removed from Kubernetes1 in exercise 4.10; they are kept in the tags `3.6` to `3.8` of Kubernetes1.
