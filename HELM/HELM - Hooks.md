#HELM #KUBERNETES

# HELM Hooks

Hooks allow running resources (usually a [[KUBERNETES - Job]]) at specific moments of the release lifecycle, for example a database migration before an upgrade.

A hook is a normal template with the `helm.sh/hook` annotation.

### Hook types

| Hook | When |
| --- | --- |
| `pre-install` | After rendering, before creating any resource. |
| `post-install` | After all resources are created. |
| `pre-upgrade` | Before upgrading resources. |
| `post-upgrade` | After upgrading resources. |
| `pre-rollback` / `post-rollback` | Around a rollback. |
| `pre-delete` / `post-delete` | Around an uninstall. |
| `test` | When running `helm test <release>`. |

Several hooks can be combined: `"pre-install,pre-upgrade"`.

### Example: DB migration before install/upgrade

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "my-app.fullname" . }}-migrate
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          command: ["./migrate", "up"]
```

### Annotations

* **`helm.sh/hook-weight`**: order of execution among hooks of the same type (string number, ascending, can be negative).
* **`helm.sh/hook-delete-policy`**:
  * `before-hook-creation` (default): delete the previous resource before creating the new one.
  * `hook-succeeded`: delete after it succeeds.
  * `hook-failed`: delete if it fails.

### Behaviour to take into account

* Helm **waits** for Jobs and Pods hooks to complete. If the hook fails, the release fails.
* Hook resources are **not** part of the release: they are not deleted with `helm uninstall` and not tracked in upgrades (use a delete policy).
* A `pre-install` hook can't use resources of the chart (e.g. a ConfigMap) because they don't exist yet; make them hooks too with a lower weight.

### Chart tests

Tests are hooks with `"helm.sh/hook": test`, usually in `templates/tests/`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "my-app.fullname" . }}-test-connection"
  annotations:
    "helm.sh/hook": test
spec:
  restartPolicy: Never
  containers:
    - name: wget
      image: busybox
      command: ['wget']
      args: ['{{ include "my-app.fullname" . }}:{{ .Values.service.port }}']
```

```bash
helm test my-app -n ns --logs
```

### Resource policy

To keep a resource when the release is uninstalled (e.g. a PVC):

```yaml
metadata:
  annotations:
    "helm.sh/resource-policy": keep
```

Back to [[HELM]]
