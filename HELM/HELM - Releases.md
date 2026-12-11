#HELM #KUBERNETES

# HELM Releases

A **release** is an installed instance of a chart. Each change creates a new **revision**, which allows rollbacks.

### Install

```bash
helm install <release-name> <chart> [flags]

# From a repo
helm install my-nginx bitnami/nginx

# From a local directory
helm install my-app ./my-app

# From a packaged chart or OCI registry
helm install my-app ./my-app-0.1.0.tgz
helm install my-app oci://registry.example.com/charts/my-app --version 0.1.0

# Generate the release name automatically
helm install bitnami/nginx --generate-name
```

> In Helm 3 the release name is a positional argument. The `--name` flag belongs to Helm 2.

Common flags:

| Flag | Description |
| --- | --- |
| `-n, --namespace` | Target namespace. |
| `--create-namespace` | Create the namespace if it doesn't exist ([[HELM - Create Namespace]]). |
| `-f, --values <file>` | Values file (can be repeated). |
| `--set key=value` | Override a single value ([[HELM - Values]]). |
| `--version <v>` | Chart version to install. |
| `--wait` | Wait until all resources are ready. |
| `--timeout 10m` | Time to wait (default `5m0s`). |
| `--atomic` | If it fails, roll back automatically (implies `--wait`). |
| `--dry-run` | Simulate the install and print the manifests. |

### Upgrade

```bash
helm upgrade <release-name> <chart> [flags]

helm upgrade my-nginx bitnami/nginx -f values-prod.yaml
```

**Install or upgrade** in one command (idempotent, ideal for CI/CD):

```bash
helm upgrade --install my-nginx bitnami/nginx -n web --create-namespace -f values.yaml --atomic
```

Values on upgrade:

* `--reuse-values`: reuse the values of the last release and merge the new `--set`/`-f`.
* `--reset-values`: reset to the chart defaults (default behaviour when values are given).
* `--reset-then-reuse-values`: reset to the new chart defaults, then apply the previous release values.

### Status and listing

```bash
helm list                 # releases in the current namespace
helm list -A              # all namespaces
helm list --all           # include failed / pending / uninstalled
helm status my-nginx -n web
```

### History and rollback

```bash
helm history my-nginx -n web

REVISION  UPDATED                   STATUS      CHART         APP VERSION  DESCRIPTION
1         Mon Dec  1 10:00:00 2026  superseded  nginx-15.0.0  1.25.0       Install complete
2         Mon Dec  1 11:00:00 2026  deployed    nginx-15.1.0  1.25.1       Upgrade complete
```

```bash
helm rollback my-nginx 1 -n web      # go back to revision 1 (creates revision 3)
helm rollback my-nginx -n web        # go back to the previous revision
```

### Uninstall

```bash
helm uninstall my-nginx -n web
helm uninstall my-nginx -n web --keep-history   # keep the release history
```

> `helm uninstall` does **not** delete PersistentVolumeClaims created by StatefulSets nor CRDs installed from the `crds/` folder.

### Release states

| Status | Meaning |
| --- | --- |
| `deployed` | Current revision, applied successfully. |
| `superseded` | Older revision replaced by a newer one. |
| `failed` | The install/upgrade failed. |
| `pending-install` / `pending-upgrade` / `pending-rollback` | Operation in progress (or interrupted). |
| `uninstalled` | Uninstalled with `--keep-history`. |

A release stuck in `pending-*` blocks new upgrades (`another operation is in progress`). Usually fixed with a rollback to the last `deployed` revision:

```bash
helm history my-app -n ns
helm rollback my-app <last-deployed-revision> -n ns
```

Back to [[HELM]]
