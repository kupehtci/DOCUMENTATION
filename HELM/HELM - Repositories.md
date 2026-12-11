#HELM #KUBERNETES

# HELM Repositories

A chart repository is an HTTP server that hosts an `index.yaml` file plus the packaged charts (`.tgz`). Helm keeps a local list of repositories and a cached copy of their indexes.

### Add a repository

```bash
helm repo add <repo-name> <url>

# Examples
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add jetstack https://charts.jetstack.io
```

Private repositories with basic auth:

```bash
helm repo add my-repo https://charts.mycompany.com --username <user> --password-stdin
```

### List, update and remove

```bash
helm repo list                 # configured repos
helm repo update               # refresh the local index of every repo
helm repo update bitnami       # refresh only one
helm repo remove <repo-name>
```

> Always run `helm repo update` before installing/upgrading, otherwise you may get an old chart version.

### Search charts

```bash
helm search repo nginx                     # in the added repos
helm search repo bitnami/nginx --versions  # list all available versions
helm search hub nginx                      # in Artifact Hub (https://artifacthub.io)
```

### Inspect a chart before installing

```bash
helm show chart  bitnami/nginx     # Chart.yaml
helm show values bitnami/nginx     # default values.yaml
helm show readme bitnami/nginx
helm show all    bitnami/nginx
```

### Download a chart locally

```bash
helm pull bitnami/nginx                   # downloads nginx-x.y.z.tgz
helm pull bitnami/nginx --untar           # and extracts it
helm pull bitnami/nginx --version 15.0.0
```

### OCI registries

Charts can also be stored in OCI registries (Docker Hub, ECR, ACR, GHCR, Harbor...). OCI registries are **not** added with `helm repo add`; they are referenced directly with the `oci://` prefix:

```bash
helm registry login registry.example.com
helm install my-app oci://registry.example.com/charts/my-app --version 1.2.0
helm pull oci://registry.example.com/charts/my-app --version 1.2.0
```

See [[HELM - Package and Publish]].

Back to [[HELM]]
