# Coder Template — Private K8s + JFrog + Proxy (No Envbuilder)

A hardened, proxy‑aware Coder template that **avoids **`` by using a **prebuilt devcontainer image** stored in your private JFrog Artifactory. Works on a private Kubernetes cluster with outbound proxy.

---

## Repository layout

```
./
├─ README.md
├─ main.tf
├─ variables.tf
├─ devcontainer/
│  ├─ Dockerfile
│  └─ devcontainer.json            # optional: the spec you prebuild from
└─ .gitignore
```

---

## README.md

````md
# Coder on Private K8s + JFrog + Proxy (No Envbuilder)

This template runs a Coder workspace as a Kubernetes Pod using a **prebuilt** devcontainer image pulled from your **private JFrog registry**. It is designed for locked‑down networks requiring outbound proxies and custom CA bundles.

## Why not envbuilder?
Many enterprises block images with certain CVEs or require pre‑approved base images. By prebuilding your devcontainer image in CI and publishing it to JFrog, your security scanner can approve it ahead of time. Coder then just pulls that approved image.

## Prereqs
- Coder control plane reachable from the cluster
- Kubernetes namespace for workspaces (default: `coder-workspaces`)
- JFrog Docker registry credentials
- Corporate outbound proxy endpoints (HTTP(S))
- Corporate root CA bundle (PEM) base64 if TLS interception is used

## How it works
- The Terraform template:
  - Creates/uses a namespace
  - Creates an `imagePullSecret` for your JFrog registry
  - Provisions a `PersistentVolumeClaim` for `$HOME`
  - Starts a single **dev** container (your prebuilt image)
  - Injects proxy and CA variables
  - Bootstraps the **Coder agent** inside the container

## Build & push your devcontainer image
> Do this in CI (GitHub Actions, Jenkins, etc.) on a runner that has proxy/CA configured.

Example build:

```bash
REGISTRY="registry.example.com"   # your JFrog Docker registry host
REPO="dev/devcontainers"         # your repo path
IMAGE="${REGISTRY}/${REPO}/ubuntu-node"
TAG="2025-09-19"

# Optional: export proxy for build
export HTTP_PROXY="http://proxy.corp:3128"
export HTTPS_PROXY="http://proxy.corp:3128"
export NO_PROXY=localhost,127.0.0.1,.svc,.cluster.local

# Optional: pass a base64 CA bundle into the build (see Dockerfile)
export CA_BUNDLE_B64="$(base64 -w0 corp-ca.pem)"

docker build \
  --build-arg HTTP_PROXY \
  --build-arg HTTPS_PROXY \
  --build-arg NO_PROXY \
  --build-arg CA_BUNDLE_B64 \
  -t "${IMAGE}:${TAG}" devcontainer

docker login "${REGISTRY}"  # use JFrog credentials

docker push "${IMAGE}:${TAG}"
````

## Configure template variables (in Coder UI)

- `workspace_image`: your pushed JFrog image (e.g., `registry.example.com/dev/devcontainers/ubuntu-node:2025-09-19`)
- `registry_server`, `registry_username`, `registry_password`, `registry_email`
- `http_proxy`, `https_proxy`, `no_proxy`
- `ca_bundle_b64` (optional) base64 of your corporate root CA PEM (no newlines)
- `agent_download_url`: e.g., `https://coder.corp.local/assets/agent` (served by your Coder control plane)

## Notes

- The template avoids outbound internet except for: pulling your private image and downloading the Coder agent from your Coder control plane (both go through the proxy if needed).
- If your security policy forbids runtime downloads entirely, bake the `coder` agent binary into your image at `/usr/local/bin/coder` and it will be used instead.

```
# Example: add this to your Dockerfile build stage (behind proxy)
ADD https://coder.corp.local/assets/agent /usr/local/bin/coder
RUN chmod +x /usr/local/bin/coder
```

## Storage

- A PVC is created for `/home/coder`. Adjust `storage_class` and `storage_size` as needed.

## Troubleshooting

- Set `no_proxy` to include: `127.0.0.1,localhost,.svc,.cluster.local,<cluster DNS>,<pod CIDR>,<service CIDR>,<coder-control-plane-host>`
- If CA trust fails, ensure `ca-certificates` package exists and `update-ca-certificates` runs once at container start (our startup script tries this if `ca_bundle_b64` is provided).

```
```

---

## variables.tf

```hcl
variable "namespace" { type = string  default = "coder-workspaces" }

variable "workspace_image" { type = string }

variable "cpu"           { type = string  default = "2" }
variable "memory"        { type = string  default = "4Gi" }
variable "cpu_request"   { type = string  default = "500m" }
variable "memory_request"{ type = string  default = "1Gi" }

variable "storage_class" { type = string  default = null } # or your default SC
variable "storage_size"  { type = string  default = "25Gi" }

# Registry auth (for imagePullSecret)
variable "registry_server"   { type = string }
variable "registry_username" { type = string }
variable "registry_password" { type = string }
variable "registry_email"    { type = string  default = "devnull@example.com" }

# Proxy + CA
variable "http_proxy"   { type = string  default = "" }
variable "https_proxy"  { type = string  default = "" }
variable "no_proxy"     { type = string  default = "127.0.0.1,localhost,.svc,.cluster.local" }
variable "ca_bundle_b64"{ type = string  default = "" } # base64 of PEM (no newlines)
```

---

## main.tf

```hcl
terraform {
  required_providers {
    coder = { source = "coder/coder" }
    kubernetes = { source = "hashicorp/kubernetes" }
  }
}

provider "coder" {}
provider "kubernetes" {}

data "coder_workspace" "me" {}

resource "kubernetes_namespace" "ns" {
  metadata { name = var.namespace }
}

# Create dockerconfigjson pull secret for JFrog
locals {
  dockerconfigjson = base64encode(jsonencode({
    auths = {
      (var.registry_server) = {
        username = var.registry_username
        password = var.registry_password
        email    = var.registry_email
        auth     = base64encode("${var.registry_username}:${var.registry_password}")
      }
    }
  }))
}

resource "kubernetes_secret" "registry_auth" {
  metadata { name = "registry-auth" namespace = kubernetes_namespace.ns.metadata[0].name }
  type = "kubernetes.io/dockerconfigjson"
  data = {
    ".dockerconfigjson" = local.dockerconfigjson
  }
}

resource "kubernetes_persistent_volume_claim" "home" {
  metadata {
    name      = "${data.coder_workspace.me.name}-home"
    namespace = kubernetes_namespace.ns.metadata[0].name
  }
  spec {
    access_modes = ["ReadWriteOnce"]
    dynamic "storage_class_name" {
      for_each = var.storage_class == null ? [] : [1]
      content  = var.storage_class
    }
    resources { requests = { storage = var.storage_size } }
  }
}
# Coder agent bootstraps inside the dev container
resource "coder_agent" "dev" {
  os   = "linux"
  arch = "amd64"

  display_apps = true
  app {
    slug         = "code"
    display_name = "VS Code"
    icon         = "vscode"
    command      = "sh -lc 'code-server --auth none --disable-telemetry --bind-addr 0.0.0.0:13337 ~/project'"
  }

  # Startup script runs *inside* the dev container
  startup_script = <<-EOT
    #!/usr/bin/env bash
    set -euo pipefail

    # CA trust (optional)
    if [ -n "${CA_BUNDLE_B64:-}" ]; then
      echo "Installing corporate CA..." >&2 || true
      echo "${CA_BUNDLE_B64}" | base64 -d > /usr/local/share/ca-certificates/corp.crt || true
      update-ca-certificates || true
      git config --global http.sslCAInfo /etc/ssl/certs/ca-certificates.crt || true
      npm config set cafile /etc/ssl/certs/ca-certificates.crt || true
    fi

    # Proxies
    export http_proxy="${HTTP_PROXY:-}"
    export https_proxy="${HTTPS_PROXY:-}"
    export no_proxy="${NO_PROXY:-}"

    # Use user-local bin as fallback install path
    export PATH="$HOME/.local/bin:$PATH"

    # If coder is missing, try server-hosted binary first, then public installer
    if ! command -v coder >/dev/null 2>&1; then
      ARCH="$(uname -m)"
      case "$ARCH" in
        x86_64) ARCH=amd64 ;;
        aarch64|arm64) ARCH=arm64 ;;
        *) ARCH=amd64 ;;
      esac

      if [ -n "${CODER_ACCESS_URL:-}" ]; then
        BIN_URL="${CODER_ACCESS_URL%/}/bin/coder-linux-${ARCH}"
        echo "Attempting agent download from ${BIN_URL} ..." >&2
        if curl -fsSL --retry 3 "$BIN_URL" -o /tmp/coder && chmod +x /tmp/coder; then
          if install -m 0755 /tmp/coder /usr/local/bin/coder 2>/dev/null; then
            :
          else
            mkdir -p "$HOME/.local/bin"
            install -m 0755 /tmp/coder "$HOME/.local/bin/coder"
          fi
        else
          echo "Fallback to public installer ..." >&2
          if command -v sudo >/dev/null 2>&1; then
            curl -fsSL https://coder.com/install.sh | sudo sh
          else
            curl -fsSL https://coder.com/install.sh | sh
          fi
        fi
      else
        echo "CODER_ACCESS_URL not set; using public installer ..." >&2
        if command -v sudo >/dev/null 2>&1; then
          curl -fsSL https://coder.com/install.sh | sudo sh
        else
          curl -fsSL https://coder.com/install.sh | sh
        fi
      fi
    fi

    exec coder agent
  EOT

  env = {
    HTTP_PROXY   = var.http_proxy
    HTTPS_PROXY  = var.https_proxy
    NO_PROXY     = var.no_proxy
    CA_BUNDLE_B64= var.ca_bundle_b64
  }
}

resource "kubernetes_pod" "workspace" {
  metadata {
    name      = data.coder_workspace.me.name
    namespace = kubernetes_namespace.ns.metadata[0].name
    labels = {
      "coder.dev/workspace" = data.coder_workspace.me.id
    }
  }

  spec {
    restart_policy = "Never"

    image_pull_secrets { name = kubernetes_secret.registry_auth.metadata[0].name }

    security_context { fs_group = 1000 }

    container {
      name  = "dev"
      image = var.workspace_image
      image_pull_policy = "Always"

      command = ["sh", "-lc", coder_agent.dev.init_script]

      env { name = "CODER_AGENT_TOKEN" value = coder_agent.dev.token }
      env { name = "HTTP_PROXY"       value = var.http_proxy }
      env { name = "HTTPS_PROXY"      value = var.https_proxy }
      env { name = "NO_PROXY"         value = var.no_proxy }
      env { name = "CA_BUNDLE_B64"    value = var.ca_bundle_b64 }
      env { name = "AGENT_DOWNLOAD_URL" value = var.agent_download_url }

      resources {
        limits   = { cpu = var.cpu, memory = var.memory }
        requests = { cpu = var.cpu_request, memory = var.memory_request }
      }

      volume_mount { name = "home" mount_path = "/home/coder" }
    }

    volume {
      name = "home"
      persistent_volume_claim { claim_name = kubernetes_persistent_volume_claim.home.metadata[0].name }
    }
  }
}
```

---

## devcontainer/Dockerfile

> Example hardened base that bakes in proxy/CA at build time and prepares a non‑root `coder` user.

```Dockerfile
# syntax=docker/dockerfile:1.7
ARG BASE=ubuntu:22.04
FROM ${BASE}

# Build args for enterprise proxies & CA
ARG HTTP_PROXY=""
ARG HTTPS_PROXY=""
ARG NO_PROXY=""
ARG CA_BUNDLE_B64=""

# Respect proxies during build
ENV DEBIAN_FRONTEND=noninteractive \
    http_proxy=${HTTP_PROXY} \
    https_proxy=${HTTPS_PROXY} \
    no_proxy=${NO_PROXY}

RUN set -eux; \
    apt-get update; \
    apt-get -y dist-upgrade; \
    apt-get -y install --no-install-recommends \
      ca-certificates curl git sudo locales jq unzip \
      build-essential vim less tzdata; \
    if [ -n "${CA_BUNDLE_B64}" ]; then \
      echo "${CA_BUNDLE_B64}" | base64 -d > /usr/local/share/ca-certificates/corp.crt; \
      update-ca-certificates; \
    fi; \
    rm -rf /var/lib/apt/lists/*

# Create a non-root user `coder`
RUN useradd -m -s /bin/bash -u 1000 coder && \
    echo "coder ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/90-coder && chmod 0440 /etc/sudoers.d/90-coder

# Optional: install code-server or leave it to be provided by Coder app
# RUN curl -fsSL https://.../code-server.sh | bash

# Default workdir & envs
WORKDIR /home/coder
ENV HOME=/home/coder \
    HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY} \
    NO_PROXY=${NO_PROXY}

# Optionally drop in language runtimes, package managers, etc. (node/python/go)
# Example (Node LTS) behind proxy:
# RUN curl -fsSL https://deb.nodesource.com/setup_lts.x | bash && \
#     apt-get update && apt-get install -y nodejs && rm -rf /var/lib/apt/lists/*

# Ensure ownership
RUN chown -R coder:coder /home/coder
USER coder

# Healthcheck is optional; Coder uses agent liveness
CMD ["bash", "-lc", "sleep infinity"]
```

---

## devcontainer/devcontainer.json (optional)

> Keep this for parity with local VS Code devcontainers; CI can build from it.

```json
{
  "name": "Ubuntu Base (Proxy‑aware)",
  "image": "${localEnv:WORKSPACE_IMAGE}",
  "remoteUser": "coder",
  "overrideCommand": true,
  "updateContentCommand": "",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.vscode-typescript-next",
        "ms-azuretools.vscode-docker"
      ]
    }
  }
}
```

---

## .gitignore

```
# Ignore local files
*.pem
*.crt
*.key
terraform.tfstate*
.terraform/
```

