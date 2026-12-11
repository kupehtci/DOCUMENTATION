#HELM #KUBERNETES

# HELM Values

Values are the configuration of a chart. They are accessed inside the templates through the `.Values` object.

### values.yaml

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: "1.27"
  pullPolicy: IfNotPresent

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  hosts:
    - host: app.local
      paths: ["/"]

resources:
  limits:
    cpu: 500m
    memory: 256Mi

env:
  LOG_LEVEL: info
```

Used in a template:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

### Overriding values

**With a file** (`-f` / `--values`, can be repeated, the last one wins):

```bash
helm install my-app ./my-app -f values-common.yaml -f values-prod.yaml
```

**With `--set`**:

```bash
helm install my-app ./my-app \
  --set replicaCount=3 \
  --set image.tag=1.28 \
  --set ingress.enabled=true
```

`--set` syntax:

| Syntax | Result |
| --- | --- |
| `--set a=b,c=d` | `a: b` and `c: d` |
| `--set outer.inner=value` | Nested key |
| `--set list={a,b,c}` | `list: [a, b, c]` |
| `--set servers[0].port=80` | Element of a list |
| `--set name=value1\,value2` | Escaped comma |
| `--set "annotations.kubernetes\.io/role=x"` | Escaped dot in a key |
| `--set key=null` | Removes a key from the defaults |

Variants:

* `--set-string key=0123`: force string type (avoid it becoming a number).
* `--set-file key=./config.txt`: the value is the content of a file.
* `--set-json 'key={"a":1}'`: value in JSON.

### Precedence (lowest → highest)

1. `values.yaml` of the chart (and of its subcharts).
2. `values.yaml` of the parent chart for subcharts.
3. `-f` files, in the order they are given.
4. `--set` / `--set-string` / `--set-file` / `--set-json`.

### Check the values

```bash
helm show values bitnami/nginx          # defaults of a chart
helm get values my-app -n ns            # user supplied values of a release
helm get values my-app -n ns --all      # all computed values
helm get values my-app -n ns --revision 2
```

### Global values

Values under `global` are accessible from the parent chart and **all** its subcharts as `.Values.global.*`:

```yaml
global:
  imageRegistry: registry.example.com
  storageClass: gp3
```

### Subchart values

Values for a dependency go under a key with the subchart name (or its `alias`):

```yaml
postgresql:
  auth:
    database: app
    username: app
```

See [[HELM - Dependencies]].

### Secrets in values

Avoid storing secrets in `values.yaml` committed to git. Options:

* Pass them in the pipeline with `--set` from a secret variable.
* Reference an existing Kubernetes Secret (`existingSecret` pattern used by many charts).
* Use tools like [helm-secrets](https://github.com/jkroepke/helm-secrets) (SOPS) or External Secrets / [[Hashicorp Vault]].

Back to [[HELM]]
