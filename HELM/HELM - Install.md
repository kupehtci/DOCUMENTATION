#HELM #KUBERNETES

# HELM Install

Helm is a single client binary. It uses the same **kubeconfig** as `kubectl` (`~/.kube/config` or `$KUBECONFIG`) and acts on the current context.

### macOS

```bash
brew install helm
```

### Linux

Using the official script:

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

Or with the package manager:

```bash
# Debian / Ubuntu (snap)
sudo snap install helm --classic
```

### Windows

```powershell
choco install kubernetes-helm
# or
winget install Helm.Helm
```

### Verify

```bash
helm version
```

### Shell autocompletion

```bash
# zsh
echo 'source <(helm completion zsh)' >> ~/.zshrc

# bash
echo 'source <(helm completion bash)' >> ~/.bashrc
```

### Useful global flags

| Flag | Description |
| --- | --- |
| `--kube-context <ctx>` | Use a specific kubeconfig context. |
| `--kubeconfig <path>` | Use a specific kubeconfig file. |
| `-n, --namespace <ns>` | Namespace of the release. |
| `--debug` | Verbose output. |

Back to [[HELM]]
