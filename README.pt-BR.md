# Exemplo de Sidecar (Kubernetes + Go)

🇺🇸 [Read in English](README.md)

Um projeto pequeno para entender o **padrão Sidecar** no Kubernetes.

Uma API HTTP recebe uma string e devolve ela em **Base64**. A API não faz a conversão sozinha: ela chama um binário que um **contêiner sidecar** colocou numa pasta compartilhada.

📝 Quer a versão longa? Leia o artigo original em [`docs/article.pt-BR.md`](docs/article.pt-BR.md), também publicado no Medium.

---

## O conceito de sidecar em 30 segundos

- Um **Pod** é a menor unidade do Kubernetes. Ele pode ter **mais de um contêiner**.
- Contêineres no mesmo Pod compartilham a **rede** (`localhost`), podem compartilhar **volumes** e sobem/descem **juntos**.
- Um **sidecar** é um contêiner auxiliar que roda ao lado da aplicação principal, adicionando uma funcionalidade sem mexer no código dela.

```mermaid
flowchart LR
    subgraph Pod["Pod: base64-pod"]
        direction LR
        API["base64-http<br/>(app principal, :8080)"]
        SC["sidecar<br/>(auxiliar)"]
        VOL[("shared-bin<br/>volume emptyDir")]
        SC -- "1. copia o binário /sidecar" --> VOL
        API -- "3. executa /shared-bin/sidecar" --> VOL
    end
    User((Você)) -- "2. POST /encode" --> API
```

Sidecars comuns no mundo real: proxies (Envoy/Istio), coletores de logs, injetores de secrets. Aqui é só um binário compartilhado por um volume.

---

## Fluxo de uma requisição

```mermaid
sequenceDiagram
    participant U as Você (curl)
    participant A as base64-http
    participant B as /shared-bin/sidecar
    U->>A: POST /encode {"data":"hello-world"}
    A->>B: exec sidecar "hello-world"
    B-->>A: aGVsbG8td29ybGQ=
    A-->>U: {"encoded":"aGVsbG8td29ybGQ="}
```

---

## Estrutura do projeto

```
.
├── main.go          # API: POST /encode → chama /shared-bin/sidecar
├── dockerfile       # imagem: base64-http:latest
├── sidecar/
│   ├── main.go      # CLI: imprime o base64 do primeiro argumento
│   └── dockerfile   # imagem: sidecar:latest
├── pod.yaml         # Pod com os dois contêineres + volume compartilhado
└── makefile         # atalhos (build, up, logs, clean...)
```

### Partes importantes do `pod.yaml`

| Trecho | Por quê |
|---|---|
| volume `shared-bin` com `emptyDir: {}` | Pasta compartilhada pelos dois contêineres, existe enquanto o Pod existir |
| `imagePullPolicy: Never` | Usa as imagens carregadas no Minikube, sem baixar de um registry |
| `command: cp ... && tail -f /dev/null` do sidecar | Copia o binário para o volume e continua vivo (senão o Pod reinicia ele pra sempre → `CrashLoopBackOff`) |

---

## Requisitos

- [Go 1.23+](https://go.dev/dl/) (só para rodar sem contêineres)
- [Docker](https://docs.docker.com/get-docker/)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) + [kubectl](https://kubernetes.io/docs/tasks/tools/) (Kubernetes local)

---

## Rodando no Kubernetes (Minikube)

```sh
make build          # constrói as duas imagens docker
make up             # inicia o minikube, carrega as imagens e aplica o pod.yaml
make status         # espere o base64-pod ficar 2/2 Running
make port-forward   # expõe a porta 8080 do pod em localhost:8080 (deixe aberto)
```

Em outro terminal:

```sh
curl -X POST http://localhost:8080/encode \
  -H "Content-Type: application/json" \
  -d '{"data": "hello-world"}'
# {"encoded":"aGVsbG8td29ybGQ="}
```

### Cola do Makefile

| Comando | O que faz |
|---|---|
| `make build` | Constrói `base64-http:latest` e `sidecar:latest` |
| `make up` | Inicia o Minikube, carrega as imagens e cria o Pod |
| `make status` | `kubectl get pods` |
| `make logs` | Logs dos dois contêineres |
| `make port-forward` | `localhost:8080` → Pod |
| `make restart` | Apaga e recria o Pod (depois de `make build` + recarregar as imagens) |
| `make clean` | Apaga o Pod, o cluster Minikube e as imagens |

> Depois de mudar o código: `make build`, depois `minikube image load <imagem>` de novo (ou `make clean && make build && make up`), e então `make restart`.

---

## Rodando sem Kubernetes

### 1. Só o sidecar (teste mais rápido)

```sh
cd sidecar
go run . hello-world     # aGVsbG8td29ybGQ=
go run .                 # Usage: ./sidecar <string>  (exit 1)
```

### 2. Os dois contêineres com Docker puro

Mesma ideia do Pod, usando um volume Docker no lugar do `emptyDir`:

```mermaid
flowchart LR
    S[contêiner sidecar] -->|copia binário| V[(volume docker<br/>shared-bin)]
    A[contêiner api :8080] -->|exec| V
```

```sh
make build
docker volume create shared-bin

docker run -d --name sidecar -v shared-bin:/shared-bin sidecar:latest \
  sh -c "cp /sidecar /shared-bin/sidecar && chmod +x /shared-bin/sidecar && tail -f /dev/null"

docker run -d --name api -p 8080:8080 -v shared-bin:/shared-bin base64-http:latest

curl -X POST localhost:8080/encode -d '{"data":"hi"}'   # {"encoded":"aGk="}

# limpeza
docker rm -f api sidecar && docker volume rm shared-bin
```

---

## Para brincar

- **Quebre de propósito:** suba só o contêiner `api` (sem sidecar) e chame `/encode` → `500 Error executing sidecar`. É a dependência do sidecar ficando visível.
- **Entrada inválida:** `curl -X POST localhost:8080/encode -d 'not json'` → `400 Invalid request`.
- **Troque o sidecar:** mude `sidecar/main.go` para deixar maiúsculo, inverter ou gerar hash da string. A API não muda nada — essa é a graça do padrão.
- **Espie dentro do Pod:**
  ```sh
  kubectl exec -it base64-pod -c base64-http -- ls -l /shared-bin
  kubectl exec -it base64-pod -c base64-http -- /shared-bin/sidecar test
  ```
- **Sidecars nativos:** Kubernetes mais novo (1.29+) suporta sidecars como `initContainers` com `restartPolicy: Always`. Tente converter o `pod.yaml` para esse estilo.

---

## Problemas comuns

| Sintoma | Causa provável / solução |
|---|---|
| `ErrImageNeverPull` | Imagens não estão no Minikube → `minikube image load base64-http:latest` e `sidecar:latest` |
| `CrashLoopBackOff` no sidecar | O contêiner terminou; mantenha o `tail -f /dev/null` no comando |
| `500 Error executing sidecar` | Binário ainda não está em `/shared-bin` (sidecar subindo ou ausente) |
| `connection refused` na `:8080` | `make port-forward` não está rodando |
| `go run ./sidecar` falha na raiz | `sidecar/` é um módulo Go separado → `cd sidecar` antes |
