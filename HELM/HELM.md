#HELM #KUBERNETES

# HELM

Helm is the **package manager for Kubernetes**. Instead of applying dozens of YAML manifests by hand, Helm packages them into a **Chart**, fills them with configurable values and installs them as a versioned **Release** that can be upgraded or rolled back.

### Key concepts

| Concept | Description |
| --- | --- |
| **Chart** | A package: a directory (or `.tgz`) with templates, default values and metadata ([[HELM - Chart.yaml]]). |
| **Values** | Configuration injected into the templates (`values.yaml`, `-f`, `--set`). |
| **Release** | A running instance of a chart in a cluster. The same chart can be installed many times with different release names. |
| **Revision** | Every install / upgrade / rollback creates a new numbered revision of a release. |
| **Repository** | A place where packaged charts are stored and shared (HTTP repo or OCI registry). |

Release information is stored by Helm 3 as **Secrets** in the release namespace (`sh.helm.release.v1.<release>.v<revision>`).

### How it works

```txt
Chart (templates + values.yaml)  +  user values (-f / --set)
                    │
                    ▼
           Template engine (Go templates)
                    │
                    ▼
        Kubernetes manifests ──► kubectl API ──► Release (revision N)
```

### Typical workflow

```bash
# 1. Add a repository and look for a chart
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx

# 2. Check the configurable values
helm show values bitnami/nginx > my-values.yaml

# 3. Install it as a release
helm install my-nginx bitnami/nginx -n web --create-namespace -f my-values.yaml

# 4. Upgrade / rollback
helm upgrade my-nginx bitnami/nginx -n web -f my-values.yaml
helm rollback my-nginx 1 -n web
```

### Index

**Basics**
* [[HELM - Install]]: installing the Helm CLI.
* [[HELM - Repositories]]: adding, searching and updating chart repositories.
* [[HELM - Releases]]: install, upgrade, rollback, uninstall, history and status.
* [[HELM - Create Namespace]]: create the target namespace during install.

**Creating charts**
* [[HELM - Chart Structure]]: `helm create` and the files of a chart.
* [[HELM - Chart.yaml]]: chart metadata.
* [[HELM - Values]]: `values.yaml`, overrides and precedence.
* [[HELM - Templates]]: Go templating, built-in objects, functions and helpers.
* [[HELM - Dependencies]]: subcharts.
* [[HELM - Hooks]]: run jobs at specific points of the release lifecycle.

**Operations**
* [[HELM - Debugging]]: `lint`, `template`, `--dry-run`, `get`.
* [[HELM - Package and Publish]]: packaging and pushing charts (HTTP repo / OCI).
* [[HELM - Cheat Sheet]]: quick reference of commands.

**Related**
* [[KUBERNETES - Helm]]
* [[TERRAFORM - HELM Release]]
* [[TERRAFORM - Import Helm Release]]

Official documentation: [Helm Docs](https://helm.sh/docs/)
