#HELM #KUBERNETES

# HELM Templates

Files in `templates/` are rendered with the **Go template** language plus the [Sprig](https://masterminds.github.io/sprig/) function library and some Helm specific functions.

Everything between `{{ }}` is a template action. `{{-` and `-}}` trim the whitespace to the left / right.

### Built-in objects

| Object | Content |
| --- | --- |
| `.Values` | Values ([[HELM - Values]]). |
| `.Release.Name` | Release name. |
| `.Release.Namespace` | Release namespace. |
| `.Release.Revision` | Revision number. |
| `.Release.IsInstall` / `.Release.IsUpgrade` | Type of operation. |
| `.Chart.Name` / `.Chart.Version` / `.Chart.AppVersion` | Data from [[HELM - Chart.yaml]]. |
| `.Capabilities.KubeVersion` | Kubernetes version of the cluster. |
| `.Capabilities.APIVersions.Has "batch/v1"` | Check if an API exists. |
| `.Files` | Access to non-template files of the chart. |
| `.Template.Name` | Path of the current template. |

`.` is the current scope. `$` always points to the root scope (useful inside `range` / `with`).

### Basic example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
      annotations:
        # Restart pods when the configmap changes
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - containerPort: {{ .Values.service.port }}
          {{- with .Values.resources }}
          resources:
            {{- toYaml . | nindent 12 }}
          {{- end }}
```

### Pipelines and common functions

Functions can be chained with `|` (the output becomes the last argument of the next one).

```yaml
name: {{ .Values.name | lower | trunc 63 | trimSuffix "-" }}
tag: {{ .Values.image.tag | default "latest" | quote }}
```

| Function | Example | Description |
| --- | --- | --- |
| `default` | `{{ .Values.x \| default "a" }}` | Default value if empty. |
| `required` | `{{ required "image.tag is required" .Values.image.tag }}` | Fails the render if empty. |
| `quote` / `squote` | `{{ .Values.x \| quote }}` | Wrap in quotes. |
| `toYaml` | `{{ toYaml .Values.resources \| nindent 12 }}` | Dump an object as YAML. |
| `indent` / `nindent` | `nindent 4` | Indent (nindent adds a newline before). |
| `upper` / `lower` / `title` | | Case. |
| `trunc` / `trimSuffix` | `trunc 63` | Kubernetes names max 63 chars. |
| `b64enc` / `b64dec` | `{{ .Values.pass \| b64enc }}` | For Secrets. |
| `sha256sum` | | Hash, typical for checksum annotations. |
| `tpl` | `{{ tpl .Values.text . }}` | Render a string as a template. |
| `lookup` | `{{ lookup "v1" "Secret" .Release.Namespace "name" }}` | Read an existing resource from the cluster (empty in `helm template`). |
| `fail` | `{{ fail "message" }}` | Abort rendering. |

### Flow control

**if / else**

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
...
{{- end }}

{{- if and .Values.a (not .Values.b) }} ... {{- else if .Values.c }} ... {{- else }} ... {{- end }}
```

Comparison functions: `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `and`, `or`, `not`. A value is *false* if it is `false`, `0`, `""`, `nil` or an empty list/map.

**with** (changes the scope `.`)

```yaml
{{- with .Values.nodeSelector }}
nodeSelector:
  {{- toYaml . | nindent 2 }}
{{- end }}
```

**range** (loops)

```yaml
env:
{{- range $key, $value := .Values.env }}
  - name: {{ $key }}
    value: {{ $value | quote }}
{{- end }}

{{- range .Values.ingress.hosts }}
  - host: {{ .host }}
    # inside range use $ to access the root: {{ $.Release.Name }}
{{- end }}
```

### Variables

```yaml
{{- $fullName := include "my-app.fullname" . -}}
{{- $svcPort := .Values.service.port -}}
```

### Named templates (_helpers.tpl)

Reusable snippets are defined with `define` in files starting with `_`:

```yaml
{{/* templates/_helpers.tpl */}}
{{- define "my-app.fullname" -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "my-app.labels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}
```

Use `include` (and not `template`) to call them, because `include` can be piped:

```yaml
labels:
  {{- include "my-app.labels" . | nindent 4 }}
```

> Template names are global across the parent chart and subcharts: always prefix them with the chart name.

### Accessing files

```yaml
# ConfigMap from a file of the chart
data:
  app.conf: |-
{{ .Files.Get "files/app.conf" | indent 4 }}

# All the files of a folder
data:
{{ (.Files.Glob "files/*").AsConfig | indent 2 }}
```

### Comments

```yaml
{{/* This comment is not rendered */}}
# This YAML comment is rendered in the manifest
```

Check the result with `helm template` ([[HELM - Debugging]]).

Back to [[HELM]]
