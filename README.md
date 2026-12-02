# go-java-python-Dockerfile

## Understanding Go Application Configuration Using Linux Commands

# Product Catalog Service (Go) — Containerization & Interview Guide

A secure, minimalist multi-stage Docker build for the **OpenTelemetry Demo `product-catalog` service** (`Go 1.26`), designed for **AWS EKS**, **ECR vulnerability scanning**, and **ArgoCD GitOps** deployments.

---

## Quick Summary (30-Second Pitch)

> I replaced the upstream Dockerfile with a **two-stage BuildKit build**. Stage 1 (`golang:1.26-alpine`) caches `go.mod`/`go.sum` first and compiles a static, stripped binary (`CGO_ENABLED=0`, `-ldflags="-s -w"`). Stage 2 copies only that binary into `gcr.io/distroless/static-debian12:nonroot` (UID `65532`), reducing image size from **~850 MB to ~18 MB** with zero shell or OS packages for attackers or CVEs.

---

## Dockerfile (`src/product-catalog/Dockerfile`)

```dockerfile
# syntax=docker/dockerfile:1.7

# Stage 1: Builder (Go 1.26 static binary)
FROM --platform=$BUILDPLATFORM golang:1.26-alpine AS builder

ARG TARGETOS=linux
ARG TARGETARCH=amd64

WORKDIR /app

# Cache dependencies separately from application source
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download && go mod verify

# Compile static, stripped binary
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} \
    go build -trimpath -ldflags="-s -w" -o /out/product-catalog .

# Stage 2: Runtime (Distroless & Non-Root)
FROM gcr.io/distroless/static-debian12:nonroot AS runtime

WORKDIR /app

COPY --from=builder --chown=nonroot:nonroot /out/product-catalog /app/product-catalog

ENV PRODUCT_CATALOG_PORT=8080

USER nonroot:nonroot

EXPOSE 8080

ENTRYPOINT ["/app/product-catalog"]
```

### `.dockerignore` (`src/product-catalog/.dockerignore`)

```gitignore
.git
.github
Dockerfile*
README.md
*.md
*.exe
*.bak
*_test.go
```

### Build & Verify

```bash
DOCKER_BUILDKIT=1 docker build -t product-catalog:dev .
docker images product-catalog:dev
```
Run it in PowerShell with:

```PowerShell
docker run -d --name product-catalog -p 8080:8080 `
  -e PRODUCT_CATALOG_PORT=8080 `
  -e DB_CONNECTION_STRING="postgres://user:password@host.docker.internal:5432/otel?sslmode=disable" `
  product-catalog:dev
```
### Basic test (without DB, just to verify the container starts):

```PowerShell
docker run --rm -p 8080:8080 product-catalog:dev
```
# (Note: Since your main.go connects to PostgreSQL on startup via DB_CONNECTION_STRING, it will log a DB connection error and exit if Postgres isn't running yet—that's expected.)

### Check logs / remove container:

```PowerShell
docker logs -f product-catalog
docker rm -f product-catalog
```
---

## Why & How It Was Built

| Choice | Implementation | Benefit |
| :--- | :--- | :--- |
| **Multi-stage build** | `builder` → `runtime` | Discards Go SDK & source (~850 MB → ~18 MB) |
| **Layer ordering** | `go.mod` / `go.sum` before `COPY . .` | Code edits skip re-downloading Go modules |
| **BuildKit cache mounts** | `--mount=type=cache` | Speeds up CI builds across runs |
| **`CGO_ENABLED=0`** | Pure-Go static binary (`lib/pq` needs no Cgo) | No `glibc` dependency; runs on `distroless/static` |
| **`-trimpath -ldflags="-s -w"`** | Strips debug symbols & local file paths | Smaller binary; hides CI workspace paths |
| **Distroless `:nonroot`** | `gcr.io/distroless/static-debian12:nonroot` | No shell, no `apk`/`apt`; runs as UID `65532` |
| **Multi-arch args** | `TARGETOS` / `TARGETARCH` | Supports both x86 (`amd64`) & AWS Graviton (`arm64`) |
| **`.dockerignore`** | Ignores `*.exe`, `*.bak`, `*_test.go` | Keeps build context small and cache clean |

---

## How It Fits the EKS + GitOps Architecture

- **CI/CD & ECR:** Near-zero OS CVEs in Trivy/ECR scans; tagged with immutable Git commit SHAs (never `:latest`).
- **EKS Pod Security:** Matches `runAsNonRoot: true`, `runAsUser: 65532`, `readOnlyRootFilesystem: true`, and `capabilities: { drop: ["ALL"] }`.
- **HPA & PDB:** ~18 MB image pulls in seconds when HPA scales `1 → 5` at 70% CPU or during rolling updates protected by a PodDisruptionBudget.
- **Graceful Shutdown:** Exec-form `ENTRYPOINT` keeps the Go binary as PID 1 so Kubernetes `SIGTERM` drains gRPC connections cleanly.

---

## Interview Cross-Questions (1-Hour Review)

### Dockerfile & Go
1. **Why Distroless instead of Alpine?**
   Alpine includes `sh` and `apk` (larger attack surface). Distroless has neither, so attackers cannot spawn a shell or download tools, and vulnerability scans stay clean.
2. **Why Distroless instead of `scratch`?**
   `scratch` lacks root CA certificates (TLS/HTTPS calls fail) and `/etc/passwd` non-root users. Distroless includes both.
3. **How do you debug a Distroless container without a shell?**
   Use Kubernetes ephemeral debug containers (`kubectl debug -it <pod> --image=busybox --target=product-catalog`) alongside OpenTelemetry logs, metrics, and traces in Grafana.
4. **What does `CGO_ENABLED=0` do, and when does it break?**
   It disables Cgo to produce a static binary with no `glibc` dependency. It breaks if a dependency uses C bindings (e.g., SQLite); here `github.com/lib/pq` is pure Go, so it works cleanly.
5. **Why use exec-form `ENTRYPOINT ["/app/product-catalog"]`?**
   It runs the binary as PID 1 so `SIGTERM` from Kubernetes goes directly to the app instead of being swallowed by a shell process.

### Security & CI/CD
6. **Why run as UID `65532` (`nonroot`)?**
   Containers share the host kernel; running non-root limits blast radius on container escape and satisfies Kubernetes `runAsNonRoot: true`.
7. **Does this work with `readOnlyRootFilesystem: true`?**
   Yes—`product-catalog` reads from PostgreSQL (`DB_CONNECTION_STRING`) and does not write to local disk.
8. **Why avoid `:latest` tags in ArgoCD?**
   `:latest` is mutable, so ArgoCD cannot reliably detect image updates or perform deterministic rollbacks. Immutable Git SHA tags solve both.




### Simple steps:

Stage 1 (Builder): Download Go packages (go mod download) and compile your code into a single binary file (go build).

Stage 2 (Runtime): Throw away the Go compiler and source code, copy only that one binary into a tiny, locked-down image (distroless), and run it.

The extra flags (--mount=type=cache, TARGETARCH, -ldflags="-s -w") are just optional polish to make CI builds faster, the binary smaller, and the image work on both x86 and AWS Graviton nodes.

If you want the bare-minimum version that is easiest to read and memorize:

```dockerfile
FROM golang:1.26-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /out/product-catalog .

FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /app
COPY --from=builder --chown=nonroot:nonroot /out/product-catalog /app/product-catalog
ENV PRODUCT_CATALOG_PORT=8080
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/app/product-catalog"]
```

### Both work the exact same way—the first one just adds build caching and multi-arch support for

### EKS & GitOps
9. **Why IRSA instead of AWS credentials in environment variables?**
   IRSA binds a Kubernetes `ServiceAccount` to an IAM Role via OIDC, issuing short-lived least-privilege STS tokens with zero hardcoded secrets.
10. **How does ArgoCD prevent configuration drift?**
    With automated self-heal enabled, ArgoCD continuously reconciles EKS state against Git and automatically reverts manual `kubectl` changes.
