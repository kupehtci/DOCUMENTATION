#HELM #KUBERNETES

# HELM Chart Structure

### Create a chart

```bash
helm create my-app
```

It generates a working chart (an NGINX deployment) that can be used as a starting point:

```txt
my-app/
├── Chart.yaml            # Chart metadata (name, version, dependencies...)
├── values.yaml           # Default configuration values
├── charts/               # Deps (subcharts) `helm dependency update`
├── templates/            # Kubernetes manifests with Go templating
│   ├── NOTES.txt         # Text printed after install/upgrade
│   ├── _helpers.tpl      # Named templates (helpers), not as a manifest
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── serviceaccount.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   └── tests/
│       └── test-connection.yaml   # Run with `helm test <release>`
└── .helmignore           # Files to exclude when packaging
```

### Optional files

| File / dir           | Description                                                                                                                      |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `crds/`              | CustomResourceDefinitions. Installed **before** the templates, are **not** templated and are never upgraded nor deleted by Helm. |
| `values.schema.json` | JSON Schema to validate the values (`helm install/lint/template` fail if they don't match).                                      |
| `README.md`          | Chart documentation (`helm show readme`).                                                                                        |
| `LICENSE`            | Chart license.                                                                                                                   |
| `Chart.lock`         | Exact versions of the resolved dependencies.                                                                                     |

### Files explained

* **[[HELM - Chart.yaml]]**: `apiVersion: v2` (Helm 3), `name`, `version` (chart version, SemVer) and `appVersion` (version of the application).
* **`values.yaml`**: see [[HELM - Values]].
* **`templates/`**: every file is rendered by the template engine and sent to Kubernetes. Files starting with `_` are not rendered as manifests. See [[HELM - Templates]].
* **`NOTES.txt`**: also a template, useful to show URLs or how to get credentials.

### Example values.schema.json

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["image"],
  "properties": {
    "replicaCount": { "type": "integer", "minimum": 1 },
    "image": {
      "type": "object",
      "required": ["repository"],
      "properties": {
        "repository": { "type": "string" },
        "tag": { "type": "string" }
      }
    }
  }
}
```

### .helmignore

Same syntax as `.gitignore`:

```txt
.git/
*.swp
*.tmp
.vscode/
tests/fixtures/
```

### Chart types

In `Chart.yaml`, `type` can be:

* `application` (default): deploys resources.
* `library`: only provides named templates to other charts, cannot be installed.

Back to [[HELM]]
