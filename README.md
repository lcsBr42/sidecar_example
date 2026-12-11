# Sidecar Example (Kubernetes + Go)

🇧🇷 [Leia em Português](README.pt-BR.md)

A tiny project to understand the **sidecar pattern** in Kubernetes.

An HTTP API receives a string and returns it in **Base64**. The API doesn't encode anything itself: it calls a binary that a **sidecar container** put in a shared folder.

📝 Want the long version? Read the original article (pt-BR) in [`docs/article.pt-BR.md`](docs/article.pt-BR.md), also posted on Medium.

---

## The sidecar concept in 30 seconds

- A **Pod** is the smallest unit in Kubernetes. It can hold **more than one container**.
- Containers in the same Pod share the **network** (`localhost`), can share **volumes**, and start/stop **together**.
- A **sidecar** is a helper container living next to the main app, adding a feature without touching the app's code.

```mermaid
flowchart LR
    subgraph Pod["Pod: base64-pod"]
        direction LR
        API["base64-http<br/>(main app, :8080)"]
        SC["sidecar<br/>(helper)"]
        VOL[("shared-bin<br/>emptyDir volume")]
        SC -- "1. copies /sidecar binary" --> VOL
        API -- "3. runs /shared-bin/sidecar" --> VOL
    end
    User((You)) -- "2. POST /encode" --> API
```

Common real-world sidecars: proxies (Envoy/Istio), log shippers, secret injectors. Here it's simply a binary shared through a volume.

---

## Request flow

```mermaid
sequenceDiagram
    participant U as You (curl)
    participant A as base64-http
    participant B as /shared-bin/sidecar
    U->>A: POST /encode {"data":"hello-world"}
    A->>B: exec sidecar "hello-world"
    B-->>A: aGVsbG8td29ybGQ=
    A-->>U: {"encoded":"aGVsbG8td29ybGQ="}
```

---

## Project layout

```
.
├── main.go          # API: POST /encode → calls /shared-bin/sidecar
├── dockerfile       # image: base64-http:latest
├── sidecar/
│   ├── main.go      # CLI: prints base64 of its first argument
│   └── dockerfile   # image: sidecar:latest
├── pod.yaml         # Pod with both containers + shared volume
└── makefile         # shortcuts (build, up, logs, clean...)
```

### Key bits of `pod.yaml`

| Piece | Why |
|---|---|
| `emptyDir: {}` volume `shared-bin` | Folder shared by both containers, lives as long as the Pod |
| `imagePullPolicy: Never` | Use the images loaded into Minikube, don't pull from a registry |
| sidecar `command: cp ... && tail -f /dev/null` | Copies its binary into the volume, then stays alive (otherwise the Pod restarts it forever → `CrashLoopBackOff`) |

---

## Requirements

- [Go 1.23+](https://go.dev/dl/) (only for running things without containers)
- [Docker](https://docs.docker.com/get-docker/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) + [kubectl](https://kubernetes.io/docs/tasks/tools/) (local Kubernetes)

---

## Run it on Kubernetes (Minikube)

```sh
make build          # build both docker images
make up             # start minikube, load images, apply pod.yaml
make status         # wait until base64-pod shows 2/2 Running
make port-forward   # expose pod port 8080 on localhost:8080 (keep it open)
```

In another terminal:

```sh
curl -X POST http://localhost:8080/encode \
  -H "Content-Type: application/json" \
  -d '{"data": "hello-world"}'
# {"encoded":"aGVsbG8td29ybGQ="}
```

### Makefile cheatsheet

| Command | What it does |
|---|---|
| `make build` | Build `base64-http:latest` and `sidecar:latest` |
| `make up` | Start Minikube, load images, create the Pod |
| `make status` | `kubectl get pods` |
| `make logs` | Logs of both containers |
| `make port-forward` | `localhost:8080` → Pod |
| `make restart` | Delete and recreate the Pod (after `make build` + reloading images) |
| `make clean` | Delete Pod, Minikube cluster and images |

> After changing code: `make build`, then `minikube image load <image>` again (or `make clean && make build && make up`), then `make restart`.

---

## Run it without Kubernetes

### 1. Just the sidecar (fastest check)

```sh
cd sidecar
go run . hello-world     # aGVsbG8td29ybGQ=
go run .                 # Usage: ./sidecar <string>  (exit 1)
```

### 2. Both containers with plain Docker

Same idea as the Pod, using a Docker volume instead of `emptyDir`:

```mermaid
flowchart LR
    S[sidecar container] -->|cp binary| V[(docker volume<br/>shared-bin)]
    A[api container :8080] -->|exec| V
```

```sh
make build
docker volume create shared-bin

docker run -d --name sidecar -v shared-bin:/shared-bin sidecar:latest \
  sh -c "cp /sidecar /shared-bin/sidecar && chmod +x /shared-bin/sidecar && tail -f /dev/null"

docker run -d --name api -p 8080:8080 -v shared-bin:/shared-bin base64-http:latest

curl -X POST localhost:8080/encode -d '{"data":"hi"}'   # {"encoded":"aGk="}

# cleanup
docker rm -f api sidecar && docker volume rm shared-bin
```

---

## Things to play with

- **Break it on purpose:** start only the `api` container (no sidecar) and call `/encode` → `500 Error executing sidecar`. That's the dependency on the sidecar, visible.
- **Bad input:** `curl -X POST localhost:8080/encode -d 'not json'` → `400 Invalid request`.
- **Swap the sidecar:** change `sidecar/main.go` to uppercase, reverse or hash the string. The API doesn't change at all — that's the point of the pattern.
- **Peek inside the Pod:**
  ```sh
  kubectl exec -it base64-pod -c base64-http -- ls -l /shared-bin
  kubectl exec -it base64-pod -c base64-http -- /shared-bin/sidecar test
  ```
- **Native sidecars:** newer Kubernetes (1.29+) supports sidecars as `initContainers` with `restartPolicy: Always`. Try converting `pod.yaml` to that style.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `ErrImageNeverPull` | Images not inside Minikube → `minikube image load base64-http:latest` and `sidecar:latest` |
| `CrashLoopBackOff` on sidecar | The container exited; keep the `tail -f /dev/null` in its command |
| `500 Error executing sidecar` | Binary not in `/shared-bin` yet (sidecar still starting or missing) |
| `connection refused` on `:8080` | `make port-forward` not running |
| `go run ./sidecar` fails from root | `sidecar/` is its own Go module → `cd sidecar` first |
