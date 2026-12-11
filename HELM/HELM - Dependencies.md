#HELM #KUBERNETES

# HELM Dependencies

A chart can depend on other charts (**subcharts**). They are declared in the `dependencies` section of [[HELM - Chart.yaml]] and downloaded into the `charts/` folder.

### Declare dependencies

```yaml
# Chart.yaml
apiVersion: v2
name: my-app
version: 0.1.0
dependencies:
  - name: postgresql
    version: "~15.5.0"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
  - name: redis
    version: "19.x.x"
    repository: "oci://registry-1.docker.io/bitnamicharts"
    condition: redis.enabled
    alias: cache
  - name: common
    version: "1.0.0"
    repository: "file://../common"   # local chart
```

| Field | Description |
| --- | --- |
| `version` | SemVer range (`~1.2.0`, `^1.2.0`, `1.x.x`, `>=1.0.0 <2.0.0`). |
| `repository` | HTTP repo URL, `oci://` URL, `@repo-alias` or `file://` path. |
| `condition` | Values path that enables/disables the subchart. |
| `tags` | Enable/disable groups of subcharts (`tags.<name>: false`). |
| `alias` | Install the subchart with another name (allows using the same chart twice). |
| `import-values` | Import values from the child into the parent. |

### Download / update

```bash
helm dependency update ./my-app   # resolves the ranges, writes Chart.lock and downloads to charts/
helm dependency build ./my-app    # downloads exactly what Chart.lock says
helm dependency list ./my-app     # shows the dependencies and their status
```

> Commit `Chart.lock` and use `helm dependency build` in CI for reproducible builds. Usually `charts/*.tgz` is ignored in git.

### Configure a subchart

Values for a subchart go under its name (or alias) in the parent `values.yaml`:

```yaml
postgresql:
  enabled: true
  auth:
    database: app
    username: app

cache:            # alias of redis
  enabled: false
```

* The subchart **cannot** see the parent values, only its own section and `global`.
* The parent can override any value of the subchart.

### Global values

```yaml
global:
  imageRegistry: registry.example.com
```

Available as `.Values.global.imageRegistry` both in the parent and in every subchart.

Back to [[HELM]]
