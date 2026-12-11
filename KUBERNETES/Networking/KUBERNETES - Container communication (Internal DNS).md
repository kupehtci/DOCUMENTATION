#KUBERNETES #NETWORKING

# KUBERNETES - Container communication (Internal DNS)

In Kubernetes, Pods are ephemeral and their IPs change every time they are recreated, so applications communicate through **Services**[^1] and the **cluster DNS** (CoreDNS) instead of Pod IPs.

## Communication levels

| From → To | How | Example |
| --- | --- | --- |
| Container → container in the **same Pod** | `localhost` (they share the network namespace) | `http://localhost:9090` |
| Pod → Service in the **same namespace** | Service name | `http://api:8080` |
| Pod → Service in **another namespace** | `<service>.<namespace>` | `http://api.backend:8080` |
| Pod → specific Pod of a StatefulSet | `<pod>.<headless-service>.<namespace>` | `postgres-0.postgres.db` |
| Pod → external service | Public DNS / `ExternalName` Service | `https://api.github.com` |

## CoreDNS

* CoreDNS runs as a Deployment in `kube-system` and is exposed by the Service `kube-dns`.
* The kubelet writes its ClusterIP in the `/etc/resolv.conf` of every Pod:

```
nameserver 10.96.0.10
search my-namespace.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

* The `search` domains are what allow short names: `api` is expanded to `api.my-namespace.svc.cluster.local`.
* `cluster.local` is the default cluster domain (it can be changed in the kubelet configuration).

```mermaid
flowchart LR
    P[Pod frontend] -- "1. api.backend?" --> DNS[(CoreDNS<br/>kube-dns)]
    DNS -- "2. ClusterIP 10.96.12.4" --> P
    P -- "3. TCP 8080" --> S[Service api<br/>10.96.12.4]
    S -- kube-proxy --> P1[Pod api-1]
    S -- kube-proxy --> P2[Pod api-2]
```

## Service DNS records

The fully qualified domain name (FQDN) of a Service is:

```
<service-name>.<namespace>.svc.<cluster-domain>
```

All these names are valid from a Pod in namespace `frontend` to the Service `api` in namespace `backend`:

```
api.backend
api.backend.svc
api.backend.svc.cluster.local
api.backend.svc.cluster.local.   # trailing dot = absolute name, skips the search list
```

Records created per Service type:

| Service type | DNS record | Resolves to |
| --- | --- | --- |
| `ClusterIP` | `A` / `AAAA` | The Service ClusterIP (load balanced by kube-proxy) |
| Headless (`clusterIP: None`) | `A` / `AAAA` | The IPs of **all** ready Pods behind the Service |
| `ExternalName` | `CNAME` | The external hostname set in `externalName` |
| Named ports | `SRV` | `_<port-name>._<protocol>.<service>.<namespace>.svc.cluster.local` |

## URL format

```
<protocol>://<service>[.<namespace>[.svc.cluster.local]]:<SERVICE_PORT>/<path>
```

> [!important] Use the Service `port`, not the `targetPort`
> The client connects to `port`; the Service forwards the traffic to the `targetPort` of the container.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: backend
spec:
  selector:
    app: api
  ports:
    - name: http
      port: 80          # <-- used in the URL: http://api.backend:80 (or http://api.backend)
      targetPort: 8080  # port where the container listens
```

Consuming it from another Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: my-frontend:latest
          env:
            - name: API_URL
              value: "http://api.backend.svc.cluster.local"
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:            # credentials always in a Secret
                  name: db-credentials
                  key: url               # e.g. postgres://[USER]:[PASSWORD]@postgres.db:5432/app
```

> [!tip] Inside the same namespace use the short name (`api`) so the manifests can be reused in other namespaces. Across namespaces, use at least `<service>.<namespace>`; the full FQDN avoids extra DNS lookups (see `ndots` below).

## Headless Services and StatefulSets

A headless Service doesn't get a ClusterIP; DNS returns the Pod IPs directly. Combined with a StatefulSet[^2] each Pod gets a **stable DNS name**:

```
<pod-name>.<headless-service>.<namespace>.svc.cluster.local
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: db
spec:
  clusterIP: None        # headless
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: db
spec:
  serviceName: postgres  # must match the headless Service
  replicas: 3
  # ...
```

Resulting names: `postgres-0.postgres.db.svc.cluster.local`, `postgres-1.postgres.db...`, useful to point to the primary node or for peer discovery (Cassandra, Kafka, Elasticsearch, RabbitMQ...).

## ExternalName Services

Give an internal name to an external dependency, so Pods don't hard-code it:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments
  namespace: backend
spec:
  type: ExternalName
  externalName: payments.example.com
```

`payments.backend` → `CNAME payments.example.com`. No proxying is done and ports are not remapped.

## Pod DNS policy

`spec.dnsPolicy` defines which resolver a Pod uses:

| Policy | Behaviour |
| --- | --- |
| `ClusterFirst` (default) | Cluster names via CoreDNS, the rest forwarded to upstream DNS |
| `ClusterFirstWithHostNet` | Required for Pods with `hostNetwork: true` that need cluster DNS |
| `Default` | Inherits the node's `/etc/resolv.conf` (no cluster names) |
| `None` | Ignores everything; you must define `dnsConfig` |

```yaml
spec:
  dnsPolicy: ClusterFirst
  dnsConfig:
    options:
      - name: ndots
        value: "2"
```

> [!note] `ndots:5`
> A name with less than 5 dots is tried first with every `search` domain. So `api.github.com` generates up to 4 failing lookups before the real one. Lowering `ndots` or using FQDNs with a trailing dot reduces DNS traffic in chatty applications.

## Things that can break communication

* **NetworkPolicies**: if a default-deny policy exists, traffic must be explicitly allowed, **including egress to `kube-dns` on port 53 UDP/TCP**.
* **Selector mismatch**: the Service has no endpoints (`kubectl get endpointslices`[^3]); DNS resolves but the connection fails.
* **Pod not Ready**: Pods failing the readiness probe[^4] are removed from the endpoints (and from headless DNS answers).
* **App listening on `127.0.0.1`**: it must listen on `0.0.0.0` to receive traffic from the Service.

## Debugging

```bash
# Temporary debug pod
kubectl run dns-test -it --rm --image=busybox:1.36 --restart=Never -- sh
  nslookup api.backend
  cat /etc/resolv.conf
  wget -qO- http://api.backend/health

# Or with a full toolbox
kubectl run netshoot -it --rm --image=nicolaka/netshoot -- bash
  dig api.backend.svc.cluster.local
  dig SRV _http._tcp.api.backend.svc.cluster.local

# Check Service and endpoints
kubectl get svc,endpointslices -n backend
kubectl describe svc api -n backend

# Check CoreDNS
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns
kubectl get configmap coredns -n kube-system -o yaml
```

See also: [[DOCKER - Container communication (Internal DNS)]] for the Docker / Compose equivalent, and [[KUBERNETES - Ingress]] / [[KUBERNETES - NGINX Ingress Controller]] for traffic coming from outside the cluster.

[^1]: Kubernetes Services [[KUBERNETES - Services]]
[^2]: StatefulSet [[KUBERNETES - StatefulSet]]
[^3]: EndpointSlice [[KUBERNETES - EndpointSlice]]
[^4]: Probes [[KUBERNETES - Probes]]
