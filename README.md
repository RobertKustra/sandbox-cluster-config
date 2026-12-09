# sandbox-cluster-config

Flux GitOps configuration for the Sandbox cluster.

## Structure

```text
sandbox-cluster-config/
|-- apps/                          # HelmRelease bases and environment overlays
|   |-- sandbox-ai-consumer/
|   |-- sandbox-nginx/
|   `-- sandbox-redis/
|-- bootstrap/
|   `-- flux-system-template/      # Reference manifests for bootstrapping Flux
|-- cluster-components/            # Shared, cluster-level Flux stages and packages
|   |-- cert-manager/
|   |-- cert-manager-issuers/
|   |-- clickhouse-operator/
|   |-- langfuse/
|   |-- llm/
|   |-- monitoring/
|   `-- traefik/
|-- clusters/
|   |-- minikube/
|   |   |-- environments/          # Environment stages and workload composition
|   |   |   |-- dev/
|   |   |   |-- test/
|   |   |   `-- prod/
|   |   |-- flux-system/           # Active Flux bootstrap and automation manifests
|   |   `-- kustomization.yaml     # Minikube cluster entrypoint
|   `-- minikube-fancy3dbay/       # Separate entrypoint with only what Fancy3DBay needs
|-- postgres/                      # Shared PostgresCluster base and environment overlays
|   |-- base/
|   `-- overlays/
|-- scripts/                       # Flux SSH and local host configuration helpers
|-- sources/                       # External GitRepository and HelmRepository sources
`-- utils/operators/postgres/      # PostgreSQL operator installation resources
```

Each application under `apps/` has a shared `base/` and `overlays/dev`, `overlays/test`, and `overlays/prod`. The files `clusters/minikube/environments/<env>.yaml` define Flux Kustomization stages, while the matching directories compose the workloads deployed into each environment.

The active entrypoint is `clusters/minikube/kustomization.yaml`. It includes `sources/`, `flux-system/`, selected cluster components, and only the environment stages enabled in that file. The repository currently contains definitions for `dev`, `test`, and `prod`, but only `dev` is enabled. Files under `bootstrap/flux-system-template/` are reference templates and are not part of the active reconcile path.

Environment generation and synchronization tooling lives in the separate `sandbox-scaffolder` repository.

## Fancy3DBay entrypoint

`clusters/minikube-fancy3dbay` is a second Flux entrypoint for the same Minikube profile. It reuses `cluster-components/namespaces.yaml` and the PostgreSQL operator, cert-manager, issuer and Traefik stages from `clusters/minikube`, and leaves out the LLM, Langfuse, monitoring and ClickHouse stages. The namespace stages of those components still create empty namespaces. A cluster follows one entrypoint at a time, chosen by the `--path` given to `flux bootstrap`.

Unlike `clusters/minikube`, everything here follows the `development` branch of `sandbox-cluster-config`, `sandbox-helm-charts` and `sandbox-env-values`, so it has its own `sources.yaml` instead of the shared `sources/` (whose `sandbox-env-values` source tracks a feature branch used for LLM tests).

Its `flux-system/` folder follows the Flux [bootstrap customization](https://fluxcd.io/flux/installation/configuration/bootstrap-customization/) layout: a `kustomization.yaml` that lists `gotk-components.yaml` and `gotk-sync.yaml` (empty until bootstrap fills them) plus `helm-repos.yaml` with the Crunchy PostgreSQL operator and Traefik repositories.

The `dev` environment is `environments/dev.yaml` with the manifests in `environments/dev/`. Four Flux stages run in order, each waiting for the previous one to be healthy:

1. `fancy3dbay-values-dev` creates the Helm values ConfigMaps from `sandbox-env-values` (`fancy3dbay/dev`).
2. `fancy3dbay-database-dev` (`dev/database`) deploys the `fancy3dbay-postgres` PostgresCluster, with a `fancy3dbay` user and database for the API and a `keycloak` user and database for Keycloak. It is healthy once the init SQL has run and every instance is ready (a `healthCheckExprs` rule on the PostgresCluster).
3. `fancy3dbay-keycloak-dev` (`dev/keycloak`) deploys the `sandbox-fancy3dbay-keycloak` HelmRelease and its ingress `https://fancy3dbay-auth.dev.local`. It is healthy when the Keycloak Deployment has rolled out.
4. `fancy3dbay-apps-dev` (`dev/apps`) deploys the `sandbox-fancy3dbay-api` and `sandbox-fancy3dbay-web` HelmReleases, which also `dependsOn` the Keycloak HelmRelease, and the ingress `https://fancy3dbay.dev.local` (`/api` to the API, everything else to the web app). It is healthy when both Deployments have rolled out.

The ingresses use TLS from `sandbox-ca-issuer`. The stages check Deployments rather than ingresses, because an ingress has no readiness to wait for.

The manifests live in `environments/base/{database,keycloak,apps}`; `environments/dev/*` and `environments/qa/*` are overlays that set the namespace and the ingress hosts.

The `qa` environment (`environments/qa.yaml`) is a second, separate stack in the `qa` namespace for end-to-end tests: its own PostgreSQL, Keycloak, API and web app, at `https://fancy3dbay-qa.dev.local` and `https://fancy3dbay-qa-auth.dev.local`, with values from `sandbox-env-values` (`fancy3dbay/qa`). It has the same four stages (`fancy3dbay-*-qa`), and `fancy3dbay-database-qa` also depends on `fancy3dbay-apps-dev`, so QA deploys only after dev is healthy. The `qa` namespace needs its own `ghcr-pull-secret` and `fancy3dbay-operator` secrets, created like the ones in `dev`.

Before the first sync, create the GHCR pull secret `ghcr-pull-secret` in the `dev` namespace (step 3a in `sandbox-documentation`; the namespace exists after the first sync of `minikube-namespace-dev`), the secret `fancy3dbay-operator` with the first Keycloak operator (below), and run `scripts/update-hosts.sh` so that both host names resolve to Minikube. The images use the `development` tag with `pullPolicy: Always`, so a new image is picked up by restarting the Deployment (`kubectl rollout restart -n dev deploy/sandbox-fancy3dbay-api`); there is no image automation for them yet.

The `fancy3dbay-operator` secret holds the operator that the Keycloak realm creates when it is first imported; the operator must change the password at the first login:

```bash
read -rs OPERATOR_PASSWORD
kubectl -n dev create secret generic fancy3dbay-operator \
  --from-literal=OPERATOR_EMAIL=operator@fancy3dbay.local \
  --from-literal=OPERATOR_PASSWORD="$OPERATOR_PASSWORD"
unset OPERATOR_PASSWORD
```

Keycloak imports the realm only if it does not exist yet. On a cluster whose realm already exists, delete the realm `fancy3dbay` in the Keycloak admin console (this also deletes its users) and restart the Keycloak Deployment (`kubectl rollout restart -n dev deploy/sandbox-fancy3dbay-keycloak`) once the new image is available.

Start the profile without a GPU. Six CPUs and 12 GB of RAM leave room for PostgreSQL, Keycloak, the API and the web app:

```bash
minikube start \
  -p minikube \
  --driver=docker \
  --container-runtime=docker \
  --cpus=6 \
  --memory=12288mb
```

Then enable CSI Hostpath exactly as described under "Start Minikube" below, create the Flux SSH secret with `scripts/setup-flux-ssh.sh`, and bootstrap Flux with the Fancy3DBay path:

```bash
flux bootstrap github \
  --owner=RobertKustra \
  --repository=sandbox-cluster-config \
  --branch=development \
  --path=./clusters/minikube-fancy3dbay \
  --personal \
  --ssh-key-algorithm=rsa \
  --ssh-hostname=github.com
```

Bootstrap overwrites the empty `gotk-components.yaml` and `gotk-sync.yaml` in `clusters/minikube-fancy3dbay/flux-system/`; commit them.

Switching a cluster that already runs `clusters/minikube` to this entrypoint makes Flux prune everything the old entrypoint created, including the LLM workloads and their volumes. Recreate the profile (`minikube delete -p minikube`) for a clean start, or accept that the sandbox workloads are removed.

## Migration to sandbox-scaffolder

Environment scaffold tooling was moved out of this repository to the separate `sandbox-scaffolder` repo.

Current source of truth:

- scaffold code, templates, and tests: `sandbox-scaffolder`
- cluster manifests and overlays: `sandbox-cluster-config` and `sandbox-env-values`

Minimal workflow:

```bash
cd ../sandbox-scaffolder
make run HOST_REPOS_ROOT=/home/ziutek/sandbox/Repos
make run-sync HOST_REPOS_ROOT=/home/ziutek/sandbox/Repos
```

If you previously used local paths under `scripts/scaffold_envs`, replace them with `sandbox-scaffolder` Make targets.

## Flow

1. Flux reads the GitRepository sources from this repository.
2. The `minikube-namespace-<name>` stages create all platform and application namespaces from `namespaces/overlays/<name>`.
3. Namespace manifests have a single owner in the central `namespaces` module.
4. The `sandbox-<service>-values-<env>` stages depend on the matching namespace stage and generate application ConfigMaps.
5. Environment stages (`minikube-dev`, `minikube-test`, `minikube-prod`) deploy workloads after all required values stages succeed and wait for HelmRelease health checks.
6. The cluster entrypoint references only the environments and shared components that should exist on that cluster.

## Environment scaffold and sync

`clusters/minikube/kustomization.yaml` is the source of truth for enabled Minikube environments.

Scaffold operations are managed in the separate `sandbox-scaffolder` repository (Docker + Make workflow).

Regenerate Flux namespace and application values manifests from currently enabled entries:

```bash
cd ../sandbox-scaffolder
make run-sync HOST_REPOS_ROOT=/home/ziutek/sandbox/Repos
```

Apply a YAML scaffold config that declares the cluster, shared components, environments, enabled services, service tags, and per-environment image updater:

```bash
cd ../sandbox-scaffolder
make run CONFIG_FILE=/workspace/sandbox-scaffolder/cluster-config.yaml HOST_REPOS_ROOT=<place-of-your-repos>
```

Template files and `cluster-config.yaml` input schema now live in `sandbox-scaffolder`.

Example scaffold config:

```yaml
cluster: minikube
components:
  - llm
environments:
  - name: dev
    services:
      - name: sandbox-nginx
        tag: "1.25"
      - name: sandbox-redis
        tag: "7.2.5"
      - name: postgres
    image_updater: false
  - name: test
    services:
      - name: sandbox-nginx
        tag: "1.25"
      - name: sandbox-redis
        tag: "7.2.5"
      - name: sandbox-ai-consumer
        tag: "0.2.2"
        image_repository_prefix: dev
      - name: postgres
    image_updater: true
```

Service entry fields:

- `name`: service identifier used by the scaffold
- `tag`: image tag to write into the generated env values file
- `image_repository_prefix`: optional image path selector for services that support multiple registries or paths; for `sandbox-ai-consumer` this maps to `ghcr.io/robertkustra/<prefix>/sandbox-ai-consumer` and defaults to the environment name

Special service behavior:

- `components` is a top-level list of cluster-scoped installs managed by the scaffold. Today it supports `llm`, which toggles the `../../cluster-components/llm.yaml` entry in `clusters/<cluster>/kustomization.yaml`.
- `llm` can still be declared in the service list for backward compatibility. It only adds a `dependsOn` entry on `<cluster>-llm` and does not add a per-environment workload or env-values file.
- `sandbox-ai-consumer` always adds the same `<cluster>-llm` dependency because it requires the shared vLLM stack.

The YAML-driven scaffold command will:

- update `clusters/<cluster>/environments/<env>/kustomization.yaml` from the declared service list
- update `clusters/<cluster>/environments/<env>.yaml` with health checks only for selected Helm-based services
- update `sandbox-cluster-config/namespaces/overlays/<env>/kustomization.yaml`
- create missing values files in `sandbox-env-values/<service>/overlays/<env>/` and update managed `image` blocks from the declared service tags
- regenerate `clusters/<cluster>/flux-system/env-values-kustomizations.yaml`
- regenerate `clusters/<cluster>/flux-system/image-automation.yaml` only for environments that enable `image_updater` and only for services that support image automation; `sandbox-ai-consumer` uses the configured `image_repository_prefix`
- add or remove the `image-automation.yaml` reference in `clusters/<cluster>/flux-system/kustomization.yaml`

The scaffold workflow adds environment entries in `clusters/minikube/kustomization.yaml` based on the provided `cluster-config.yaml`.

## LLM deployment

The LLM environment deploys `sandbox-vllm` from the `charts/sandbox-vllm` chart.

- HelmRelease: `cluster-components/llm/sandbox-vllm.yaml`
- Ingress host: `sandbox-vllm.llm.local`
- Smoke test: Helm hook Job executed after install and upgrade

## Langfuse deployment

The Langfuse stack is split into ordered Flux stages for the namespace, PostgreSQL, and the application. PostgreSQL is managed by Crunchy PGO; the Langfuse chart deploys the remaining data stores and connects to the operator-managed database through its generated user Secret.

- Portable resources: `cluster-components/langfuse/base` and `cluster-components/langfuse-postgres/base`
- Minikube settings: `cluster-components/langfuse/overlays/minikube` and `cluster-components/langfuse-postgres/overlays/minikube`
- HelmRelease: `cluster-components/langfuse/base/helmrelease.yaml`
- PostgresCluster: `cluster-components/langfuse-postgres/base/postgres-cluster.yaml`
- Ingress host: `https://langfuse.local`
- ClickHouse operator: `cluster-components/clickhouse-operator/helmrelease.yaml`

Future clusters should add their own overlays for storage classes, resource sizing, ingress, TLS, and backup repositories without changing the shared bases.

## Bootstrap commands for Minikube + Flux

## GitHub + SSH access for Flux

## [Not-Ready] Secrets with SOPS + age

This repository uses Flux, so the simplest secrets workflow is to keep Kubernetes `Secret` manifests encrypted in Git with SOPS and decrypt them in-cluster with Flux.

### Why this approach
1. It works with public repositories.
2. It does not require GitHub Actions secrets as a runtime backend for the cluster.
3. It avoids the operational overhead of running Vault for a small Minikube-based GitOps setup.

### Recommended setup
1. Generate an age key pair locally.
2. Create a `sops-age` secret in the `flux-system` namespace from the private key.
3. Copy [clusters/minikube/.sops.yaml.example](clusters/minikube/.sops.yaml.example) to `clusters/minikube/.sops.yaml` and replace the placeholder recipient with your age public key.
4. Add `spec.decryption.provider: sops` and `spec.decryption.secretRef.name: sops-age` to the Flux Kustomization after the secret exists in the cluster.
5. Encrypt only `data` and `stringData` fields in Kubernetes `Secret` manifests.

### Example bootstrap

```bash
age-keygen -o age.agekey

cat age.agekey | kubectl create secret generic sops-age \
  --namespace=flux-system \
  --from-file=age.agekey=/dev/stdin
```

### Important note

Do not enable Flux decryption before the `sops-age` secret exists in the cluster. Otherwise the main Flux Kustomization will fail reconciliation.


This setup uses GitHub SSH for the Flux GitRepository sources and the ongoing Git sync. The bootstrap command itself still needs a GitHub token (PAT) for the GitHub API when creating or configuring the repository, but the later Flux sync uses the SSH key stored in the flux-system secret.

Run the helper script below to generate an SSH key, create the Kubernetes secret for Flux, and print the public key that must be added to GitHub.

```bash
chmod +x scripts/setup-flux-ssh.sh
./scripts/setup-flux-ssh.sh
```

The script will print the public key at the end. Copy it and add it to GitHub under Settings → SSH and GPG keys.

### Start Minikube

For the complete platform with the `dev`, `test`, and `prod` environments, allocate a total of at least 12 CPUs and 16 GB of RAM.

A smaller test profile has been verified with 5 CPUs and 6 GB of RAM. This configuration runs one application environment, such as `dev`, and uses the `tiny` LLM overlay. Treat these values as the tested minimum for this specific profile; other models or additional components may require more resources.

Single-node profile:

```bash
minikube start \
  -p minikube \
  --driver=docker \
  --container-runtime=docker \
  --gpus=all \
  --cpus=12 \
  --memory=16384mb
```

Two-node profile, with 6 CPUs and 8 GB of RAM per node:

```bash
minikube start \
  -p minikube \
  --nodes=2 \
  --driver=docker \
  --container-runtime=docker \
  --gpus=all \
  --cpus=6 \
  --memory=8192mb

kubectl label node minikube-m02 \
  sandbox.local/gpu=nvidia \
  --overwrite

kubectl patch daemonset nvidia-device-plugin-daemonset \
  -n kube-system \
  --type=merge \
  -p '{
    "spec": {
      "template": {
        "spec": {
          "nodeSelector": {
            "sandbox.local/gpu": "nvidia"
          }
        }
      }
    }
  }'
```

The label and DaemonSet patch make only `minikube-m02` advertise the GPU to the Kubernetes scheduler. GPU workloads use node affinity for `sandbox.local/gpu=nvidia` and are therefore scheduled on that node.

Enable CSI Hostpath for either profile before bootstrapping Flux:

```bash

minikube addons enable volumesnapshots -p minikube
minikube addons enable csi-hostpath-driver -p minikube

kubectl annotate storageclass standard \
  storageclass.kubernetes.io/is-default-class- \
  --overwrite

kubectl annotate storageclass csi-hostpath-sc \
  storageclass.kubernetes.io/is-default-class=true \
  --overwrite

kubectl config current-context
kubectl get storageclass
kubectl get csinode
```

The manifests use `csi-hostpath-sc` for persistent workloads. CSI Hostpath supports single-node and multi-node Minikube profiles by assigning each local volume to a specific node. It is not shared or replicated storage, and all data is disposable when the Minikube profile is deleted.

### 2. Install Flux CLI

```bash
curl -s https://fluxcd.io/install.sh | sudo bash
flux --version
```

### 3. Bootstrap Flux in the cluster

```bash
export GITHUB_TOKEN=<your-github-token>

flux bootstrap github \
  --owner=RobertKustra \
  --repository=sandbox-cluster-config \
  --branch=development \
  --path=./clusters/minikube \
  --components-extra=image-reflector-controller,image-automation-controller \
  --personal \
  --ssh-key-algorithm=rsa \
  --ssh-hostname=github.com
```

### 4. Verify Flux components

```bash
kubectl get pods -n flux-system
kubectl get kustomizations -A
```

### 4.1 Post-bootstrap quick checklist

Use this checklist right after bootstrap to catch missing Flux components (for example `ImagePolicy` CRD errors) early.

```bash
# 1) Confirm Flux controllers are running, including image automation components
kubectl get deploy -n flux-system

# 2) Confirm image toolkit CRDs exist
kubectl get crd | rg 'image.toolkit.fluxcd.io'

# 3) Confirm the flux-system Kustomization is Ready
flux get kustomizations -n flux-system
flux describe kustomization flux-system -n flux-system

# 4) Force one reconcile if bootstrap just finished
flux reconcile kustomization flux-system -n flux-system --with-source
```

### 5. Optional: check the deployed resources

```bash
kubectl get namespaces
kubectl get helmreleases -A
```

## PostgreSQL on Minikube

The Minikube cluster already includes the Crunchy Postgres Operator from `utils/operators/postgres/crunchy`. The PostgreSQL instances for `dev`, `test`, and `prod` are defined as `PostgresCluster` resources under the `postgres/overlays/<env>` paths.

### Validate manifests locally

```bash
kustomize build clusters/minikube/environments/dev
kustomize build clusters/minikube/environments/test
kustomize build clusters/minikube/environments/prod
kustomize build cluster-components/monitoring
kustomize build cluster-components/llm
kustomize build clusters/minikube
```

### Reconcile changes with Flux

```bash
flux reconcile source git sandbox-cluster-config -n flux-system
flux reconcile source git sandbox-helm-charts -n flux-system
flux reconcile source git sandbox-env-values -n flux-system
flux reconcile kustomization sandbox-cluster-config -n flux-system --with-source

# Core staged kustomizations
flux reconcile kustomization minikube-dev -n flux-system --with-source
flux reconcile kustomization minikube-test -n flux-system --with-source
flux reconcile kustomization minikube-prod -n flux-system --with-source

# Namespace and application values stages
for env in dev test prod; do
  flux reconcile kustomization "minikube-namespace-${env}" -n flux-system --with-source
  for service in sandbox-nginx sandbox-redis sandbox-ai-consumer; do
    flux reconcile kustomization "${service}-values-${env}" -n flux-system --with-source
  done
done
```

### Troubleshooting when changes are not applied

Use this checklist when reconcile succeeds but workloads still use old manifests.

```bash
# 1) Verify source revisions fetched by Flux
flux get sources git -n flux-system

# 2) Verify Kustomization readiness and last applied revision
flux get kustomizations -n flux-system
flux describe kustomization sandbox-cluster-config -n flux-system

# 3) Verify HelmRelease state and chart version in use
flux get helmreleases -A
flux describe helmrelease sandbox-ai-consumer -n dev
flux describe helmrelease sandbox-ai-consumer -n test
flux describe helmrelease sandbox-ai-consumer -n prod

# 4) Force re-fetch and reconcile if needed
flux reconcile source git sandbox-helm-charts -n flux-system
flux reconcile source git sandbox-cluster-config -n flux-system
flux reconcile kustomization sandbox-cluster-config -n flux-system --with-source

# 5) Inspect recent controller events/logs
kubectl get events -n flux-system --sort-by=.lastTimestamp | tail -n 40
flux logs -n flux-system --since=30m
```

If a chart template changed, ensure both are updated:

- chart version in `Chart.yaml` in the chart repository
- HelmRelease `spec.chart.spec.version` in the cluster configuration repository

### Verify operator and database pods

```bash
kubectl get pods -n postgres-operator
kubectl get postgresclusters.postgres-operator.crunchydata.com -A
kubectl get pods -n dev
kubectl get pods -n test
kubectl get pods -n prod
```

### Inspect PostgreSQL details

```bash
kubectl describe postgrescluster sandbox-postgres -n dev
kubectl describe postgrescluster sandbox-postgres -n test
kubectl describe postgrescluster sandbox-postgres -n prod
kubectl get secrets -n dev | grep sandbox-postgres
kubectl get secrets -n test | grep sandbox-postgres
kubectl get secrets -n prod | grep sandbox-postgres
```

> If you use SSH instead of HTTPS for GitHub, make sure the SSH private key and GitHub known_hosts entry are present in the flux-system secret. The helper script above creates both automatically.
