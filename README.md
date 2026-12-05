# go-java-python-Dockerfile

## Understanding Go Application Configuration Using Linux Commands

# Product Catalog Service (Go) — Containerization & Interview Guide

A secure, minimalist multi-stage Docker build for the **OpenTelemetry Demo `product-catalog` service** (`Go 1.26`), designed for **AWS EKS**, **ECR vulnerability scanning**, and **ArgoCD GitOps** deployments.

---

---

## Dockerfile (`src/product-catalog/Dockerfile`)

```dockerfile
FROM golang:1.22.12-alpine3.21 AS builder

WORKDIR /src

# Copy Go dependency files
COPY src/product-catalog/go.mod src/product-catalog/go.sum ./

# Download dependencies
RUN go mod download

# Copy application source code and product JSON files
COPY src/product-catalog/ ./

# Compile the Go application
RUN mkdir -p /out && \
    CGO_ENABLED=0 go build \
    -trimpath \
    -ldflags="-s -w" \
    -o /out/product-catalog .

# Minimal runtime image
FROM gcr.io/distroless/static-debian12:nonroot AS release

WORKDIR /app

# Copy product data
COPY --from=builder --chown=nonroot:nonroot /src/products ./products

# Copy compiled executable
COPY --from=builder --chown=nonroot:nonroot /out/product-catalog ./product-catalog

ENV PRODUCT_CATALOG_PORT=3550

EXPOSE 3550

USER nonroot:nonroot

ENTRYPOINT ["./product-catalog"]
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


```PowerShell
docker build --no-cache \
  -f src/product-catalog/Dockerfile \
  -t product-catalog:local .
```



```PowerShell
docker run -d \
  --name product-catalog \
  -p 3550:3550 \
  product-catalog:local
---

## Why & How It Was Built


---


---

## Interview Cross-Questions (1-Hour Review)

### 
Test your Product Catalog
Once installed, run:


```install-grpcurl
Using Windows PowerShell (recommended)
If you have Go installed, run:
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest]
```
```test:
grpcurl -plaintext localhost:3550 list
```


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
FROM gradle:8.9-jdk21 AS builder

USER root
WORKDIR /src

COPY src/ad/gradlew src/ad/settings.gradle src/ad/build.gradle ./
COPY src/ad/gradle ./gradle

COPY pb ./proto

RUN gradle --no-daemon downloadRepos -PprotoSourceDir=./proto

COPY src/ad/src ./src

RUN gradle --no-daemon installDist -PprotoSourceDir=./proto


FROM eclipse-temurin:21.0.6_7-jre-noble AS release

WORKDIR /app

RUN groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid app --home-dir /app --shell /usr/sbin/nologin app

ADD https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v2.20.1/opentelemetry-javaagent.jar \
    /app/opentelemetry-javaagent.jar

RUN chmod 0444 /app/opentelemetry-javaagent.jar

COPY --from=builder --chown=app:app /src/build/install/opentelemetry-demo-ad/ ./

ENV AD_PORT=9555

EXPOSE 9555

USER 10001:10001

ENTRYPOINT ["./bin/Ad"]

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


---

## Build & Run

Always run from the **repository root** (so `pb/` is in the build context):

```bash
# Build image
 docker build --no-cache   -f src/ad/Dockerfile   -t ad-service:local .

# Run locally
docker run -d \
  --name ad-service \
  -p 9555:9555 \
  ad-service:local
```

---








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
