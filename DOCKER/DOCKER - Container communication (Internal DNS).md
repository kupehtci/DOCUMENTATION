#DOCKER #NETWORKING

# DOCKER - Container communication (Internal DNS)

Containers should never talk to each other using hard-coded IPs, because a container gets a new IP every time it is recreated. Instead, Docker provides an **embedded DNS server** that resolves container names (and Compose service names) to their current IP inside the same network[^1].

## How the embedded DNS works

* The DNS server lives at `127.0.0.11` inside every container attached to a **user-defined network** (bridge, overlay...).
	* You can check it with `cat /etc/resolv.conf` inside the container.
* It resolves:
	* The container name (`--name`).
	* The network aliases (`--network-alias` / `aliases:` in Compose).
	* The Compose **service name**.
* Names that are not known by Docker (e.g. `google.com`) are forwarded to the DNS servers configured in the host.

> [!warning] Default bridge network
> The default `bridge` network (the one used when you don't specify `--network`) **does not** provide DNS resolution by name. Containers there can only reach each other by IP (or with the legacy `--link` option). Always create a user-defined network.

```mermaid
flowchart LR
    A[api container] -- "1. who is db?" --> DNS[(Docker DNS<br/>127.0.0.11)]
    DNS -- "2. 172.18.0.3" --> A
    A -- "3. TCP 5432" --> B[db container<br/>172.18.0.3]
```

## URL format

The URL used between containers follows this pattern:

```
<protocol>://<container-name | service-name | alias>:<CONTAINER_PORT>/<path>
```

Examples:

```
http://api:8080/health
postgres://[USER]:[PASSWORD]@db:5432/app
redis://cache:6379
amqp://rabbitmq:5672
```

> [!important] Use the container port, not the published port
> With `ports: "8081:8080"`, other containers must use `api:8080`. The `8081` port only exists on the **host**. Publishing ports (`-p` / `ports:`) is **not** needed for container-to-container communication.

> [!warning] `localhost` inside a container
> `localhost` refers to the container itself, not to the host nor to other containers. A frontend calling `http://localhost:8080` from inside a container will fail. Use the service name instead.
> Note that code running in the **browser** (React, Angular...) is executed in the user's machine, so it can't resolve internal Docker names; it needs the published port or a reverse proxy (see [[DockerFile - React + NGINX]]).

## Docker CLI example

```bash
# 1. Create a user-defined network
docker network create app-net

# 2. Run the containers inside it
docker run -d --name db    --network app-net -e POSTGRES_PASSWORD=[PASSWORD] postgres:16
docker run -d --name api   --network app-net -e DB_HOST=db -e DB_PORT=5432 my-api:latest

# 3. Test the resolution from the api container
docker exec -it api getent hosts db
docker exec -it api ping -c 2 db
```

A container can belong to several networks (`docker network connect <network> <container>`); it will only resolve the names of the containers that share at least one network with it.

## Docker Compose

Compose automatically creates a network called `<project>_default` and attaches every service to it, so **each service is reachable by its service name**[^2].

```yaml
services:
  frontend:
    image: nginx:alpine
    ports:
      - "80:80"                 # only the entry point is published
    depends_on:
      - api

  api:
    image: my-api:latest
    environment:
      DATABASE_URL: postgres://[USER]:[PASSWORD]@db:5432/app
      CACHE_URL: redis://cache:6379
    networks:
      - frontend-net
      - backend-net

  db:
    image: postgres:16
    networks:
      backend-net:
        aliases:
          - database            # db is also resolvable as "database"

  cache:
    image: redis:7
    networks:
      - backend-net

networks:
  frontend-net:
  backend-net:
```

In this example:

* `api` can reach `db`, `database` and `cache` (shared `backend-net`).
* `frontend` is not in `backend-net`, so it **cannot** resolve `db` → network segmentation.

> [!note] When `networks:` is declared in a service, it is no longer attached to `default` automatically. Add it explicitly if needed. In the example above `frontend` has no `networks:` key, so it is in `default`; to reach `api` it would need `frontend-net` too.

### Scaled services (replicas)

When a service has several replicas (`docker compose up --scale api=3`), the service name resolves to **all** the container IPs and Docker returns them in round-robin order (basic DNS load balancing). Many clients cache the first IP, so it is not a real load balancer.

### Communicating between different Compose projects

Each project has its own network, so names are not shared. Create an external network and attach both projects:

```bash
docker network create shared-net
```

```yaml
# In both docker-compose.yaml files
services:
  api:
    networks:
      - shared-net

networks:
  shared-net:
    external: true
```

## Reaching the host from a container

| Case | Hostname |
| --- | --- |
| Docker Desktop (Mac / Windows) | `host.docker.internal` |
| Linux | Add `extra_hosts: ["host.docker.internal:host-gateway"]` (or `--add-host=host.docker.internal:host-gateway`) |
| `network_mode: host` | `localhost` (no isolation and no Docker DNS) |

## Docker Swarm

In an overlay network of [[Docker Swarm]]:

* `<service-name>` resolves to a **Virtual IP (VIP)** that load balances between the tasks.
* `tasks.<service-name>` resolves to the IPs of every task (useful for clustered apps that need to discover peers).

## Debugging

```bash
docker network ls
docker network inspect app-net            # containers and IPs in the network
docker exec -it api cat /etc/resolv.conf  # should show nameserver 127.0.0.11
docker exec -it api nslookup db           # or getent hosts db (if nslookup is not installed)
docker run --rm -it --network app-net nicolaka/netshoot   # debugging toolbox image
```

Typical errors:

| Error | Cause |
| --- | --- |
| `Name or service not known` / `could not resolve host` | Containers are not in the same user-defined network, or using the default `bridge` |
| `Connection refused` | Name resolves but wrong port (using host port), or app listening on `127.0.0.1` instead of `0.0.0.0` |
| Works on startup but fails later | App cached an old IP after the target container was recreated |

See also: [[KUBERNETES - Container communication (Internal DNS)]] for the Kubernetes equivalent.

[^1]: Docker networking modes [[DOCKER - Networking]]
[^2]: Compose file reference [[Docker Compose File]]
