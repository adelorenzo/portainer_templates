# Portainer AI Templates

> **20 production-ready AI/ML Docker Compose stacks for Portainer** — AI-only v3 template library.

## Background

The official [Portainer v3 templates](https://raw.githubusercontent.com/portainer/templates/v3/templates.json) contain **71 templates** with **zero pure AI/ML deployments**. This repository provides a curated, Portainer-compatible template set covering the AI infrastructure stack — from LLM inference to distributed training to vector databases.

## Quick Start

### Option A: Use as Custom Template URL in Portainer

1. In Portainer, go to **Settings > App Templates**
2. Set the URL to:
   ```
   https://raw.githubusercontent.com/adelorenzo/docker_templates/main/ai-templates/portainer-ai-templates.json
   ```
3. Click **Save** — all 20 AI templates appear in your App Templates list

### Option B: Deploy Individual Stacks

```bash
cd stacks/ollama
docker compose up -d
```

## Template Catalog

### LLM Inference and Model Serving

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 1 | **Ollama** | 11434 | Yes | Local LLM engine — Llama, Mistral, Qwen, Gemma, Phi |
| 2 | **Open WebUI + Ollama** | 3000 | Yes | ChatGPT-like UI bundled with Ollama backend |
| 3 | **LocalAI** | 8080 | Yes | Drop-in OpenAI API replacement |
| 4 | **vLLM** | 8000 | Yes | High-throughput serving with PagedAttention |
| 5 | **LiteLLM Proxy** | 4000 | No | Unified API gateway for 100+ LLM providers |
| 6 | **NVIDIA NIM** | 8000 | Yes | Enterprise TensorRT-LLM optimized inference |

### Production Inference Serving

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 7 | **NVIDIA Triton** | 8000 | Yes | Multi-framework inference server (TensorRT, ONNX, PyTorch, TF) |

### Image and Video Generation

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 8 | **ComfyUI** | 8188 | Yes | Node-based Stable Diffusion workflow engine |

### Industrial AI and Computer Vision

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 9 | **NVIDIA DeepStream** | 8554 | Yes | Video analytics for inspection, anomaly detection, smart factory |

### Distributed Training

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 10 | **Ray Cluster** | 8265 | Yes | Head + workers for LLM fine-tuning, distributed training, Ray Serve |

### AI Agents and Workflows

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 11 | **Langflow** | 7860 | No | Visual multi-agent and RAG pipeline builder |
| 12 | **Flowise** | 3000 | No | Drag-and-drop LLM chatflow builder |
| 13 | **n8n (AI-Enabled)** | 5678 | No | Workflow automation with AI agent nodes |

### AI Coding Agents

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 14 | **OpenCode** | 4096 | No | Browser-based AI coding agent (Anthropic, OpenAI, Ollama) |

### Vector Databases

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 15 | **Qdrant** | 6333 | No | High-performance vector similarity search |
| 16 | **ChromaDB** | 8000 | No | AI-native embedding database |
| 17 | **Weaviate** | 8080 | No | Vector DB with built-in vectorization modules |

### ML Operations

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 18 | **MLflow + MinIO** | 5000 | No | Production MLOps: PostgreSQL + S3 artifact store |
| 19 | **Jupyter (GPU/PyTorch)** | 8888 | Yes | GPU-accelerated notebooks |

### Speech and Audio

| # | Template | Port | GPU | Description |
|---|---|---|---|---|
| 20 | **Whisper ASR** | 9000 | Yes | Speech-to-text API server |

## GPU Requirements

Templates marked **GPU: Yes** require:
- NVIDIA GPU with CUDA support
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) installed
- Docker configured with `nvidia` runtime

For AMD GPUs (ROCm), modify the `deploy.resources` section to use ROCm-compatible images and remove the NVIDIA device reservation.

## Changelog

### v3 (March 2026)
- Trimmed to 20 high-popularity templates, removed niche/low-adoption tools
- Repo URLs updated to GitHub

### v2 (March 2026)
- Added NVIDIA Triton, DeepStream, NIM, Ray Cluster, MLflow+MinIO, OpenCode

### v1 (March 2026)
- Initial 18 AI templates

## License

These templates reference publicly available Docker images from their respective maintainers. Each tool has its own license — refer to the individual project documentation.

---

*Portainer AI Templates by Adolfo Delorenzo — March 2026*
