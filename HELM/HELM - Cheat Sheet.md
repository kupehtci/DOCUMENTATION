#HELM #KUBERNETES

# HELM Cheat Sheet

### Repositories — [[HELM - Repositories]]

```bash
helm repo add <name> <url>
helm repo update
helm repo list
helm repo remove <name>
helm search repo <keyword> [--versions]
helm search hub <keyword>
helm show values <chart>
helm pull <chart> [--untar] [--version x.y.z]
```

### Releases — [[HELM - Releases]]

```bash
helm install <release> <chart> -n <ns> --create-namespace -f values.yaml
helm upgrade --install <release> <chart> -n <ns> -f values.yaml --atomic --wait
helm list [-A] [--all]
helm status <release> -n <ns>
helm history <release> -n <ns>
helm rollback <release> [revision] -n <ns>
helm uninstall <release> -n <ns> [--keep-history]
```

### Inspect a release — [[HELM - Debugging]]

```bash
helm get values   <release> -n <ns> [--all]
helm get manifest <release> -n <ns>
helm get notes    <release> -n <ns>
helm get all      <release> -n <ns>
```

### Develop a chart — [[HELM - Chart Structure]]

```bash
helm create <name>
helm lint ./<chart> [--strict]
helm template <release> ./<chart> -f values.yaml [--debug] [-s templates/x.yaml]
helm install <release> ./<chart> --dry-run --debug
helm dependency update ./<chart>
helm dependency build  ./<chart>
helm test <release> -n <ns> --logs
```

### Package and publish — [[HELM - Package and Publish]]

```bash
helm package ./<chart> [--version x] [--app-version y]
helm registry login <registry>
helm push <chart>-x.y.z.tgz oci://<registry>/<path>
helm repo index ./repo --url <url>
```

### Plugins

```bash
helm plugin list
helm plugin install https://github.com/databus23/helm-diff
helm diff upgrade <release> <chart> -f values.yaml
```

### Environment

```bash
helm version
helm env                  # Helm paths (cache, config, data)
helm completion zsh
```

Back to [[HELM]]
