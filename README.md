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

FROM python:3.12.8-slim-bookworm AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    VENV_PATH=/opt/venv

RUN python -m venv "${VENV_PATH}"

ENV PATH="/opt/venv/bin:${PATH}"

COPY src/recommendation/requirements.txt /tmp/requirements.txt

RUN pip install --no-cache-dir "setuptools<81" \
    && pip install --no-cache-dir -r /tmp/requirements.txt \
    && opentelemetry-bootstrap -a install


FROM python:3.12.8-slim-bookworm AS release

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    VENV_PATH=/opt/venv \
    PATH="/opt/venv/bin:${PATH}" \
    RECOMMENDATION_PORT=9001

WORKDIR /app

RUN groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid app --home-dir /app --shell /usr/sbin/nologin app

COPY --from=builder --chown=app:app /opt/venv /opt/venv

COPY --chown=app:app \
    src/recommendation/demo_pb2.py \
    src/recommendation/demo_pb2_grpc.py \
    src/recommendation/logger.py \
    src/recommendation/metrics.py \
    src/recommendation/recommendation_server.py \
    ./

EXPOSE 9001

USER 10001:10001

ENTRYPOINT ["python", "recommendation_server.py"]

```

---

## 4. Build & Run Commands

**Build from repository root:**

```bash
docker build --no-cache -f src/recommendation/Dockerfile -t recommendation:local .
```

**Run locally (standard):**

```bash
docker run -d \
  --name recommendation \
  -p 9001:9001 \
  recommendation:local


kubectl exec -it <pod-name> -n dev -- env
```

**Run locally (hardened to mirror EKS pod security):**

```bash

```

---

## 5. Interview Cross-Questions & Quick Answers

```dockerfile
```

```bash

```

```bash

```

```dockerfile
```
```bash

```

```bash

```

```dockerfile
```
### Before writing compose.yml, check the exact env vars and mounts of the 7 containers product-catalog, ad-service, frontend-proxy) :
```bash
for c in product-catalog ad-service frontend-proxy; do
  echo "=== $c ==="
  docker inspect -f 'Env: {{json .Config.Env}}{{"\n"}}Mounts: {{json .Mounts}}' "$c"
done
```

```bash
# 0. Create shared network
docker network create astronomy-network

# 1. OpenTelemetry Collector
docker run -d \
  --name otel-collector \
  --network astronomy-network \
  --restart unless-stopped \
  -p 4317:4317 \
  -p 4318:4318 \
  -v "$PWD/otel-collector-config.yaml:/etc/otelcol-contrib/config.yaml:ro" \
  otel/opentelemetry-collector-contrib:latest

# 2. Product Catalog
docker run -d \
  --name product-catalog \
  --network astronomy-network \
  --restart unless-stopped \
  -p 3550:3550 \
  -e PRODUCT_CATALOG_PORT=3550 \
  product-catalog:local

# 3. Ad Service
docker run -d \
  --name ad-service \
  --network astronomy-network \
  --restart unless-stopped \
  -p 9555:9555 \
  -e AD_PORT=9555 \
  ad-service:local

# 4. Recommendation
docker run -d \
  --name recommendation \
  --network astronomy-network \
  --restart unless-stopped \
  -p 9001:9001 \
  -e RECOMMENDATION_PORT=9001 \
  -e PRODUCT_CATALOG_ADDR=product-catalog:3550 \
  -e OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317 \
  -e OTEL_SERVICE_NAME=recommendation \
  -e PYTHONUNBUFFERED=1 \
  recommendation:local

# 5. Image Provider
docker run -d \
  --name image-provider \
  --network astronomy-network \
  --restart unless-stopped \
  -p 8081:8081 \
  -e IMAGE_PROVIDER_PORT=8081 \
  -e OTEL_COLLECTOR_HOST=otel-collector \
  -e OTEL_COLLECTOR_PORT_GRPC=4317 \
  -e OTEL_SERVICE_NAME=image-provider \
  image-provider:local

# 6. Frontend
docker run -d \
  --name astronomy-frontend \
  --network astronomy-network \
  --restart unless-stopped \
  -p 8080:8080 \
  -e PORT=8080 \
  -e PRODUCT_CATALOG_ADDR=product-catalog:3550 \
  -e RECOMMENDATION_ADDR=recommendation:9001 \
  -e AD_ADDR=ad-service:9555 \
  -e ENV_PLATFORM=local \
  -e WEB_OTEL_SERVICE_NAME=frontend-web \
  -e PUBLIC_OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4318/v1/traces \
  -e OTEL_COLLECTOR_HOST=otel-collector \
  astronomy-frontend:latest

# 7. Frontend Proxy (Envoy)
docker run -d \
  --name frontend-proxy \
  --network astronomy-network \
  --restart unless-stopped \
  -p 8082:8080 \
  -e ENVOY_PORT=8080 \
  -e FRONTEND_HOST=astronomy-frontend \
  -e FRONTEND_PORT=8080 \
  -e IMAGE_PROVIDER_HOST=image-provider \
  -e IMAGE_PROVIDER_PORT=8081 \
  -e OTEL_COLLECTOR_HOST=otel-collector \
  -e OTEL_COLLECTOR_PORT_GRPC=4317 \
  -e OTEL_COLLECTOR_PORT_HTTP=4318 \
  -e OTEL_SERVICE_NAME=frontend-proxy \
  frontend-proxy:local
```

# Verify all endpoints through Envoy (localhost:8082) return 200
```
curl -s -o /dev/null -w "Home:            %{http_code}\n" http://localhost:8082/
curl -s -o /dev/null -w "Products:        %{http_code}\n" http://localhost:8082/api/products
curl -s -o /dev/null -w "Recommendations: %{http_code}\n" "http://localhost:8082/api/recommendations?productIds=0PUK6V6FV0"
curl -s -o /dev/null -w "Ads:             %{http_code}\n" "http://localhost:8082/api/data?contextKeys=telescopes"
curl -s -o /dev/null -w "Image:           %{http_code}\n" http://localhost:8082/images/products/NationalParkFoundationExplorascope.jpg
```

# Confirm telemetry is reaching otel-collector

```
docker compose logs otel-collector 2>&1 | grep -o 'service.name: Str([^)]*)' | sort -u
```
