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


### Pre-Build Source Code Checklist (Interview Question)

**Q: Before writing this Dockerfile, what information did you gather from the source code?**

> Before writing any Dockerfile, I inspect the source code for **6 things**: the exact language version, whether dependencies need C libraries (`CGO`), any pre-build code generation, what runtime files the binary reads on disk, what ports/env vars it requires, and what clutter to exclude in `.dockerignore`.

| What I Checked | Where in Source Code | Impact on the Dockerfile |
| :--- | :--- | :--- |
| **Go version** | `go.mod` (`go 1.26.0`) | Selected `golang:1.26-alpine` as the builder image |
| **Cgo vs. Pure Go** | `go.mod` (`lib/pq`, `grpc`, `otel`) | Pure-Go dependencies → safe to use `CGO_ENABLED=0` + `distroless/static` |
| **Generated code** | `genproto/` & `flags/` | Already committed → no `protoc` or codegen tools needed in Stage 1 |
| **Runtime assets** | `main.go` (`DB_CONNECTION_STRING`) | Reads products from PostgreSQL, not local JSON → only copy the compiled binary |
| **Ports & required envs** | `main.go` (`PRODUCT_CATALOG_PORT`) | Set `EXPOSE 8080` and default `ENV PRODUCT_CATALOG_PORT=8080` |
| **Build context clutter** | Folder tree (`*.exe`, `*.bak`) | Added `.dockerignore` to exclude Windows binaries, backups, and test files |










# Ad Service (`src/ad`) — Docker & Interview Guide

Optimized multi-stage `Dockerfile` for the Java 21 **Ad Service** (`oteldemo.AdService`), built for **AWS EKS**, **ECR + Trivy**, **HPA**, and **OpenTelemetry**.

---

## Why & How We Built It

- **Smaller & Safer Images:** Multi-stage build separates the heavy JDK/Gradle compiler from the runtime, cutting image size and removing OS packages that trigger Trivy/ECR CVEs.
- **Zero Root Privileges:** Runs on **Distroless (`nonroot`, UID `65532`)** with no shell or package manager—meeting Kubernetes `Restricted` Pod Security Standards.
- **Repo-Root Protobuf Support:** `build.gradle` pulls `.proto` files from `../../pb`, so the builder mirrors the repo layout (`pb/` + `src/ad/`).
- **EKS & HPA Ready:** Bundles the OpenTelemetry Java Agent (`v2.34.0`) and sets `-XX:MaxRAMPercentage=75.0` so the JVM respects Kubernetes memory limits.

---

## Dockerfiles

### 1. Production / CI-Ready `src/ad/Dockerfile` (Recommended)

Optimized for **CI/CD layer caching**, **Trivy/ECR security**, and **HPA stability**:

```dockerfile
# syntax=docker/dockerfile:1.7

FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /workspace/src/ad

# Copy Gradle metadata first to cache dependencies across code changes
COPY src/ad/gradlew src/ad/build.gradle src/ad/settings.gradle src/ad/gradle.lockfile ./
COPY src/ad/gradle ./gradle
RUN chmod +x gradlew

RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew --no-daemon downloadRepos

# Copy shared protos (../../pb) and service source
COPY pb /workspace/pb
COPY src/ad/src ./src

RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew --no-daemon installDist -x test

ARG OTEL_AGENT_VERSION=2.34.0
ADD --chmod=0644 \
    [https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v$](https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v$){OTEL_AGENT_VERSION}/opentelemetry-javaagent.jar \
    /workspace/opentelemetry-javaagent.jar

FROM gcr.io/distroless/java21-debian12:nonroot AS runtime
WORKDIR /app

COPY --from=builder --chown=nonroot:nonroot /workspace/src/ad/build/install/opentelemetry-demo-ad/lib ./lib
COPY --from=builder --chown=nonroot:nonroot /workspace/opentelemetry-javaagent.jar ./opentelemetry-javaagent.jar

ENV AD_PORT=8080 \
    JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0 -XX:+UseG1GC" \
    OTEL_INSTRUMENTATION_LOG4J_APPENDER_EXPERIMENTAL_MDC_ATTRIBUTES_INCLUDED=true

EXPOSE 8080
USER nonroot:nonroot
ENTRYPOINT ["java", "-javaagent:/app/opentelemetry-javaagent.jar", "-cp", "/app/lib/*", "oteldemo.AdService"]
```

### 2. Bare-Minimum `src/ad/Dockerfile` (Easy to Memorize)

Same Distroless non-root runtime, OTel agent, and JVM memory safety in 13 lines (trades off Gradle layer caching):

```dockerfile
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /workspace/src/ad
COPY pb /workspace/pb
COPY src/ad .
RUN chmod +x gradlew && ./gradlew --no-daemon installDist -x test
ADD [https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v2.34.0/opentelemetry-javaagent.jar](https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v2.34.0/opentelemetry-javaagent.jar) /opentelemetry-javaagent.jar

FROM gcr.io/distroless/java21-debian12:nonroot
WORKDIR /app
COPY --from=builder /workspace/src/ad/build/install/opentelemetry-demo-ad/lib ./lib
COPY --from=builder /opentelemetry-javaagent.jar ./opentelemetry-javaagent.jar
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0"
EXPOSE 8080
ENTRYPOINT ["java", "-javaagent:/app/opentelemetry-javaagent.jar", "-cp", "/app/lib/*", "oteldemo.AdService"]
```

# Recommended `.dockerignore` (Repo Root)

Prevents local `.gradle/` and `build/` folders from bloating the build context:

```text
**/.git
**/.gradle
**/build
.DS_Store
```

---

## Line-by-Line Cheat Sheet

| Line / Instruction | What It Does | Why It Matters |
| :--- | :--- | :--- |
| `FROM eclipse-temurin:21-jdk-jammy AS builder` | Uses Debian-based JDK 21 to compile | `protoc` needs `glibc` (fails on Alpine `musl`) |
| `COPY gradlew build.gradle ...` before `src/` | Separates dependency & code layers | Code commits reuse cached Gradle dependencies |
| `RUN --mount=type=cache,target=/root/.gradle` | Persists Gradle cache across CI builds | Speeds up pipeline builds before ECR push |
| `COPY pb /workspace/pb` | Copies shared `.proto` definitions | Lets `build.gradle` resolve `../../pb` |
| `./gradlew --no-daemon installDist -x test` | Builds app & bundles JARs into `lib/` | `-x test` keeps builds fast (tests run in CI) |
| `ADD .../opentelemetry-javaagent.jar` | Downloads OTel auto-instrumentation agent | Captures traces & Log4j MDC attributes |
| `FROM gcr.io/distroless/java21-debian12:nonroot` | Minimal Java 21 runtime, no shell, UID `65532` | Minimal Trivy CVEs + non-root EKS security |
| `COPY --chown=nonroot:nonroot .../lib ./lib` | Copies only compiled JARs owned by `65532` | Supports `readOnlyRootFilesystem: true` in EKS |
| `JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0 -XX:+UseG1GC"` | Caps JVM heap at 75% + predictable GC | Prevents `OOMKilled` & false 70% CPU HPA spikes |
| `ENTRYPOINT ["java", "-javaagent:...", "-cp", "/app/lib/*", "oteldemo.AdService"]` | Starts Java directly without `/bin/sh` | Distroless has no shell for Gradle's `bin/Ad` |

---

## Build & Run

Always run from the **repository root** (so `pb/` is in the build context):

```bash
# Build image
docker build -f ./src/ad/Dockerfile -t ad-service:latest .

# Run locally
docker run --rm -p 8080:8080 -e AD_PORT=8080 ad-service:latest
```

---

## Interview Cross-Questions & Quick Answers

**1. Why use a multi-stage build instead of a single JDK image?**
> A single JDK image ships compilers, Gradle, and source code to production (~450MB+ with many CVEs). Multi-stage keeps only the JRE and compiled JARs, shrinking the image and speeding up EKS pod pulls during HPA scaling.

**2. Why Distroless instead of Alpine or Ubuntu?**
> Distroless has no shell (`sh`/`bash`), `apt`, or `curl`. That eliminates most OS-level CVEs in Trivy/ECR scans and prevents attackers from running shell commands if the app is compromised.

**3. Why use `jammy` (Debian) in the builder stage instead of Alpine?**
> Gradle's `protobuf` plugin downloads a `protoc` binary compiled against `glibc`. Alpine uses `musl`, which causes `protoc` to fail unless extra compatibility libraries are installed.

**4. Why run `java -cp /app/lib/* oteldemo.AdService` instead of Gradle's `bin/Ad` script?**
> `bin/Ad` is a `#!/bin/sh` script. Because Distroless has no shell, invoking `java` directly with the exec-form `ENTRYPOINT` is required—and also ensures Kubernetes `SIGTERM` signals reach the Java process cleanly for zero-downtime rolling updates.

**5. Why run `docker build` from the repo root instead of `src/ad/`?**
> `src/ad/build.gradle` has a `copyProtos` task pointing to `../../pb`. Docker cannot access files outside its build context, so building from the root lets the builder copy both `pb/` and `src/ad/`.

**6. How does `-XX:MaxRAMPercentage=75.0 -XX:+UseG1GC` help with EKS and HPA?**
> Capping heap at 75% of the Pod's cgroup memory limit prevents `OOMKilled` restarts while leaving room for Metaspace, threads, and the OTel agent. `-XX:+UseG1GC` keeps GC CPU pauses predictable so GC churn doesn't falsely trigger the 70% CPU HPA threshold.

**7. Why skip tests (`-x test`) inside the Dockerfile?**
> Unit tests belong in the CI pipeline stage before `docker build`. Running them inside Docker slows down image builds and forces test dependencies into the build cache.

**8. How do you debug a Distroless container in EKS if there is no shell?**
> Use Kubernetes ephemeral debug containers (`kubectl debug -it <pod> --image=busybox --target=<container>`) to inspect processes or network traffic without weakening the production image.

**9. What is the difference between the Production and Bare-Minimum Dockerfiles?**
> Both produce the exact same Distroless runtime image. The Production version adds Gradle metadata layer-caching, BuildKit cache mounts (`--mount=type=cache`), explicit file ownership (`--chown=nonroot:nonroot`), and `-XX:+UseG1GC` for faster CI builds and stricter EKS hardening.

# Before writing src/ad/Dockerfile, I inspect the repository for 6 specific facts so the image matches the code and build system:

### Java Version (build.gradle / .java-version): sourceCompatibility and targetCompatibility are set to VERSION_21, which dictates JDK 21 in the builder and Java 21 in the runtime.

### Build Tool & Output Name (gradlew, settings.gradle, gradle.lockfile): Confirms Gradle Wrapper is used (no manual Gradle install needed), gradle.lockfile exists for deterministic dependency caching, and rootProject.name = 'opentelemetry-demo-ad' determines the installDist output folder (build/install/opentelemetry-demo-ad/).

### Cross-Directory Dependencies (build.gradle → copyProtos): copyProtos reads .proto files from ../../pb, which tells me the Docker build context must be the repo root (.) and pb/ must be copied into the builder.

### Native Build Plugins (build.gradle → com.google.protobuf): protoc downloads a glibc-linked binary, which tells me to use a Debian-based builder (jammy) rather than Alpine (musl) to avoid build failures.

### Main Class & Packaging (build.gradle → application plugin): installDist puts all JARs in lib/, and mainClass is oteldemo.AdService—allowing me to run java -cp "/app/lib/*" oteldemo.AdService directly in Distroless without needing a shell for bin/Ad.

### Runtime Port & Instrumentation (README.md + build.gradle): Confirms AD_PORT=8080 for EXPOSE/health probes and opentelemetryInstrumentationVersion = "2.34.0" so I bundle the matching opentelemetry-javaagent.jar and Log4j MDC env var.







# Recommendation Service — Containerization & Interview Notes

Optimized, production-ready containerization for the OpenTelemetry Demo `recommendation` microservice (**Java 21 / Gradle / Spring Boot 4 + Spring gRPC**), built for AWS EKS, ECR vulnerability scanning, and GitOps deployment.

## 1. Pre-Dockerfile Source Inspection Checklist

Before writing a Dockerfile, inspect these six items in the service repository rather than guessing:

1. **Runtime & build tool (`README.md`, `build.gradle`, `gradle-wrapper.properties`):** Confirms the actual stack (JDK 21+ with Gradle wrapper, not Python) so you choose the right builder (`eclipse-temurin:21-jdk-jammy`) and runtime (`java21` distroless) images.
2. **Packaging format & entrypoint (`build.gradle`, `settings.gradle`):** Determines whether Gradle produces a Spring Boot fat JAR (`bootJar` in `build/libs/`, plus an optional `*-plain.jar`) or an `installDist` bundle, which dictates the `COPY` path and `ENTRYPOINT`.
3. **Cross-directory dependencies (`build.gradle`):** Finding `../../pb/demo.proto` proves the service is not self-contained—the Docker build context **must** be the repository root so `pb/` is available during protobuf codegen.
4. **Telemetry mechanism (`build.gradle`, `README.md`):** Uses the **OpenTelemetry Spring Boot starter** compiled into the JAR rather than an external Java agent, so no `-javaagent:...` download or flag is needed.
5. **Ports, env vars & health checks (`application.yaml`, `README.md`):** Identifies the listening port (`8080`), config env vars (e.g., `RECOMMENDATION_CATALOG_TIMEOUT_MS`), and whether gRPC/HTTP probes allow a shell-less **distroless** image instead of `curl`.
6. **Native/OS dependencies & filesystem writes (`build.gradle`, app code):** Verifies `glibc` vs. `musl` compatibility (favoring Debian distroless over Alpine) and confirms no root-owned writes so the container can run as `nonroot` (`UID 65532`).

---

## 2. Why & How It Was Built

| Design Choice | Why It Matters in Production |
| :--- | :--- |
| **Multi-stage build** | Keeps JDK 21, Gradle, and source code out of the final image, cutting image size and build surface. |
| **Distroless (`java21-debian12:nonroot`)** | Removes shell, `curl`, and package managers—minimizing CVEs in ECR/Trivy scans and enforcing non-root (`UID 65532`). |
| **Repo-root build context** | Resolves `../../pb/demo.proto` cleanly without duplicating proto files inside `src/recommendation/`. |
| **Layer ordering + BuildKit cache** | Copies `gradle/` and `build.gradle` before `src/`, and mounts `/root/.gradle` so CI only re-downloads deps when lockfiles change. |
| **Container-aware JVM flags** | `-XX:MaxRAMPercentage=75.0` and `-XX:+ExitOnOutOfMemoryError` align JVM heap with EKS cgroup memory limits. |

---

## 3. Dockerfiles

### Option A: Production / CI-Optimized (`src/recommendation/Dockerfile`)

```dockerfile
# syntax=docker/dockerfile:1.7

# Stage 1: Dependency resolution & build (JDK 21)
# Build context MUST be the repository root so ../../pb/demo.proto resolves.
FROM eclipse-temurin:21-jdk-jammy AS builder

WORKDIR /workspace/src/recommendation

# Copy shared protobuf definitions expected at ../../pb/demo.proto
COPY pb/ /workspace/pb/

# Copy Gradle wrapper & build metadata first for optimal layer caching
COPY src/recommendation/gradle/ ./gradle/
COPY src/recommendation/gradlew \
     src/recommendation/build.gradle \
     src/recommendation/settings.gradle \
     src/recommendation/gradle.lockfile \
     ./

RUN chmod +x ./gradlew

# Download dependencies separately so source edits don't invalidate dependency cache
RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew --no-daemon dependencies --refresh-dependencies

# Copy application source and build the Spring Boot executable JAR
COPY src/recommendation/src/ ./src/

RUN --mount=type=cache,target=/root/.gradle \
    ./gradlew --no-daemon bootJar -x test && \
    mkdir -p /app && \
    find build/libs -maxdepth 1 -type f -name '*.jar' ! -name '*-plain.jar' -exec cp {} /app/app.jar \;

# Stage 2: Minimal distroless runtime (non-root, no shell/package manager)
FROM gcr.io/distroless/java21-debian12:nonroot AS runtime

WORKDIR /app

COPY --from=builder --chown=nonroot:nonroot /app/app.jar /app/app.jar

EXPOSE 8080

USER nonroot:nonroot

ENTRYPOINT ["java", \
  "-XX:+UseContainerSupport", \
  "-XX:MaxRAMPercentage=75.0", \
  "-XX:+ExitOnOutOfMemoryError", \
  "-jar", "/app/app.jar"]
```

### Option B: Bare-Minimum / Easy-to-Remember Version

```dockerfile
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /workspace/src/recommendation
COPY pb/ /workspace/pb/
COPY src/recommendation/ .
RUN chmod +x ./gradlew && ./gradlew --no-daemon bootJar -x test && rm -f build/libs/*-plain.jar

FROM gcr.io/distroless/java21-debian12:nonroot
COPY --from=builder /workspace/src/recommendation/build/libs/*.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

---

## 4. Build & Run Commands

**Build from repository root:**

```bash
docker build -f src/recommendation/Dockerfile -t recommendation:latest .
```

**Run locally (standard):**

```bash
docker run -d \
  --name recommendation \
  -p 8080:8080 \
  -e RECOMMENDATION_CATALOG_TIMEOUT_MS=2000 \
  -e OTEL_SERVICE_NAME=recommendation \
  -e OTEL_EXPORTER_OTLP_ENDPOINT=[http://host.docker.internal:4317](http://host.docker.internal:4317) \
  recommendation:latest
```

**Run locally (hardened to mirror EKS pod security):**

```bash
docker run -d \
  --name recommendation \
  -p 8080:8080 \
  --memory=512m \
  --cpus=0.5 \
  --read-only \
  --tmpfs /tmp \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  -e RECOMMENDATION_CATALOG_TIMEOUT_MS=2000 \
  recommendation:latest
```

---

## 5. Interview Cross-Questions & Quick Answers

**Q1: Why use `distroless` instead of `alpine` (`eclipse-temurin:21-jre-alpine`)?**
- **Security:** Distroless has no shell (`/bin/sh`), no `apk`, and no OS utilities—an attacker with RCE has nothing to pivot with, and Trivy/ECR reports far fewer CVEs.
- **Compatibility:** Distroless Debian uses `glibc` (matching standard JVM and gRPC native libraries), avoiding subtle `musl` DNS/JNI issues seen on Alpine.

**Q2: How do you debug or run Kubernetes health checks if there is no shell or `curl` inside distroless?**
- **Health checks:** EKS/Kubernetes uses native `grpc` or `httpGet` readiness/liveness probes handled by the kubelet directly over the network—no `curl` needed inside the container.
- **Debugging:** Use `kubectl debug -it <pod> --image=busybox --target=recommendation` (ephemeral debug containers) instead of shipping shells in production images.

**Q3: Why build from the repo root instead of `src/recommendation/`?**
- `build.gradle` compiles protobufs from `../../pb/demo.proto`. Docker cannot `COPY` files outside its build context, so building from the repo root keeps `pb/` accessible without duplicating shared proto files.

**Q4: Why `-XX:MaxRAMPercentage=75.0` instead of `-Xmx`?**
- Hardcoding `-Xmx` breaks when Helm/Kustomize changes pod memory limits across `dev` and `prod`. `MaxRAMPercentage=75.0` dynamically sizes the JVM heap to 75% of the container's cgroup memory limit, leaving 25% for metaspace, threads, and off-heap buffers.

**Q5: Why `-XX:+ExitOnOutOfMemoryError`?**
- Without it, a JVM hitting OOM can stay alive in a degraded zombie state while failing requests. Exiting immediately lets Kubernetes restart the pod cleanly and trigger PodRestart alerts.

**Q6: Why strip `*-plain.jar` before copying to the runtime stage?**
- Spring Boot's `bootJar` task often leaves a `*-plain.jar` (without dependencies) next to the executable fat JAR in `build/libs/`. Copying `*.jar` to a single file `/app/app.jar` fails if two JARs exist, so filtering out `*-plain.jar` guarantees the right artifact is copied.

**Q7: Why `-x test` inside the Dockerfile?**
- Unit/integration tests run as an earlier, dedicated step in the CI pipeline. Skipping tests inside `docker build` avoids running them twice and keeps container builds fast.

**Q8: Why `--no-daemon` in Gradle inside Docker?**
- The Gradle daemon stays alive in the background waiting for future builds, which wastes memory inside an ephemeral container build step and adds zero value.

**Q9: How do you handle `readOnlyRootFilesystem: true` in EKS for a Spring Boot app?**
- Mount an `emptyDir` volume at `/tmp` in the Kubernetes Pod spec so Spring/Tomcat/gRPC can write temporary files while keeping the container root filesystem immutable.
