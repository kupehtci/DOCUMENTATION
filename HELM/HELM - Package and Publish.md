#HELM #KUBERNETES

# HELM Package and Publish

### Versioning

In [[HELM - Chart.yaml]]:

* `version`: version of the **chart**. Must be SemVer and should be bumped on every change of the chart.
* `appVersion`: version of the **application** deployed (usually the image tag). Informative.

### Package

```bash
helm dependency build ./my-app
helm package ./my-app                                # → my-app-0.1.0.tgz
helm package ./my-app --version 0.2.0 --app-version 1.4.2
helm package ./my-app -d ./dist                      # output directory
```

### Publish to an OCI registry (recommended)

```bash
helm registry login registry.example.com -u <user> --password-stdin
helm push my-app-0.1.0.tgz oci://registry.example.com/charts
```

The chart will be available at `oci://registry.example.com/charts/my-app` with tag `0.1.0`:

```bash
helm show chart oci://registry.example.com/charts/my-app --version 0.1.0
helm install my-app oci://registry.example.com/charts/my-app --version 0.1.0
```

Examples of OCI registries: AWS ECR, Azure ACR, GitHub GHCR, Harbor, Docker Hub, [[Nexus]].

AWS ECR login:

```bash
aws ecr get-login-password --region eu-west-1 | \
  helm registry login --username AWS --password-stdin <account>.dkr.ecr.eu-west-1.amazonaws.com
```

### Publish to a classic HTTP repository

A repo is just a static folder with the `.tgz` files and an `index.yaml`:

```bash
helm package ./my-app -d ./repo
helm repo index ./repo --url https://charts.example.com
# upload ./repo to any static web server (S3, GitHub Pages, Nginx...)
```

When adding new charts, merge the existing index:

```bash
helm repo index ./repo --url https://charts.example.com --merge ./old-index.yaml
```

### Sign and verify (optional)

```bash
helm package ./my-app --sign --key 'Me' --keyring ~/.gnupg/secring.gpg
helm verify my-app-0.1.0.tgz
helm install my-app ./my-app-0.1.0.tgz --verify
```

Back to [[HELM]]
