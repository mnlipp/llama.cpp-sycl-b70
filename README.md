# llama.cpp-sycl-b70

SYCL-enabled Docker images for **llama.cpp** built with a newer Intel oneAPI
runtime (makes more models run on the **Intel Arc Pro B70**).

## Motivation

The upstream [llama.cpp](https://github.com/ggml-org/llama.cpp) project ships
pre-built SYCL images based on an older Intel oneAPI runtime that prevented
the usage of some models on my Intel Arc Pro B70 GPU. This repository provides
the same build pipeline — using the upstream [Containerfile](./Containerfile)
from llama.cpp — but uses the current compute runtime that supports
the B70.

This project is independent of the upstream llama.cpp project. The
Containerfile is sourced from upstream at build time via the `LLAMA_CPP_REF`
build argument, and the images are built and pushed automatically
via GitHub Actions.

## Images

Three image targets are built for each release:

| Target   | Description                                      | Tag example                                     |
|----------|--------------------------------------------------|-------------------------------------------------|
| `server` | llama-server only (lightweight API server)       | `ghcr.io/mnlipp/llama.cpp-sycl-b70:server-latest` |
| `full`   | All tools, Python, UI, model conversion          | `ghcr.io/mnlipp/llama.cpp-sycl-b70:full-latest`     |
| `light`  | CLI tools only (`llama`, `llama-cli`, `llama-completion`) | `ghcr.io/mnlipp/llama.cpp-sycl-b70:light-latest` |

Each target is also tagged with the version (e.g. `server-b10108`).

## Runtime Versions

| Component           | Version              |
|---------------------|----------------------|
| oneAPI DL Essentials| `2026.1.2-devel-ubuntu24.04` |
| Intel IGC           | `v2.34.4`            |
| Compute Runtime     | `26.18.38308.1`      |
| libigdgmm           | `22.10.0`            |
| Level Zero          | `1.28.2`             |

## Building Locally

Manually with podman:

```bash
podman build \
  --target server \
  --build-arg LLAMA_CPP_REF=b10108 \
  --build-arg APP_VERSION=b10108 \
  --build-arg BUILD_DATE=2026-07-26_1 \
  -t llama.cpp-b70:server .
```

## CI/CD

Images are built and pushed to **GitHub Container Registry** automatically
on every tag push (`b*`) or via manual workflow dispatch. See
[`.github/workflows/build.yml`](.github/workflows/build.yml).

