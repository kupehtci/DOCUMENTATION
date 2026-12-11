#HELM #KUBERNETES

# HELM Debugging

### Lint

Checks the chart structure and that templates render correctly.

```bash
helm lint ./my-app
helm lint ./my-app -f values-prod.yaml --strict   # warnings as errors
```

### Render templates locally

`helm template` renders the manifests **without contacting the cluster**.

```bash
helm template my-app ./my-app -f values-prod.yaml
helm template my-app ./my-app --set image.tag=1.2.3 > rendered.yaml
helm template my-app ./my-app -s templates/deployment.yaml   # only one template
helm template my-app ./my-app --debug                        # show the output even if the YAML is invalid
```

> `lookup` returns empty and `.Capabilities` uses default values in `helm template`. Use `--kube-version` / `--api-versions` to simulate a cluster.

Validate the result against the cluster API:

```bash
helm template my-app ./my-app | kubectl apply --dry-run=server -f -
```

### Dry run against the cluster

```bash
helm install my-app ./my-app --dry-run --debug
helm upgrade my-app ./my-app --dry-run=server     # renders using cluster info (lookup works)
```

### See what is deployed

```bash
helm get manifest my-app -n ns     # rendered manifests of the release
helm get values   my-app -n ns     # values used
helm get notes    my-app -n ns     # NOTES.txt output
helm get hooks    my-app -n ns
helm get all      my-app -n ns
helm get manifest my-app -n ns --revision 2
```

### Diff before upgrading

With the [helm-diff](https://github.com/databus23/helm-diff) plugin:

```bash
helm plugin install https://github.com/databus23/helm-diff
helm diff upgrade my-app ./my-app -n ns -f values-prod.yaml
```

### Common errors

| Error | Cause / Solution |
| --- | --- |
| `another operation (install/upgrade/rollback) is in progress` | Release stuck in `pending-*`. Rollback to last deployed revision ([[HELM - Releases]]). |
| `cannot re-use a name that is still in use` | A release with that name already exists. Use `helm upgrade --install`. |
| `rendered manifests contain a resource that already exists` | The resource was created outside Helm. Delete it or add the labels/annotations `app.kubernetes.io/managed-by: Helm`, `meta.helm.sh/release-name` and `meta.helm.sh/release-namespace`. |
| `YAML parse error ... did not find expected key` | Wrong indentation. Check `nindent` values with `helm template --debug`. |
| `UPGRADE FAILED: timed out waiting for the condition` | Pods not ready within `--timeout`. Check `kubectl get pods`/`describe`/`logs`. |
| `nil pointer evaluating interface {}.x` | Accessing a nested value whose parent doesn't exist. Use `with`, `default dict` or check with `if`. |

Back to [[HELM]]
