---
icon: lucide/house
---

# Introduction

ovi is a lightweight local model server that delivers an ollama‑style developer experience, built natively on Intel’s OpenVINO runtime for efficient CPU and GPU inference.

ovi is in early development. Core functionality is usable, but the project is evolving rapidly as the runtime and CLI mature.

## Quickstart

```bash
# 1. Clone and run the automated Linux setup
git clone https://github.com/nathanael-thms/ovi.git
cd ovi
bash setup.sh

# 2. Pull an OpenVINO model from Hugging Face Hub
ovi add hf OpenVINO/Qwen2.5-Coder-1.5B-Instruct-int4-ov qwen-coder

# 3. Start chatting
ovi run qwen-coder
```

See [Install/Update](installation.md) for supported Linux distributions and setup flags.

## Demo
Real-time response speed (not sped up) running `Qwen2.5-Coder-1.5B-Instruct-int4-ov` on an Intel Raptor Lake iGPU:
<img width="1000" height="600" alt="demo" src="https://github.com/user-attachments/assets/74f130af-ece0-438e-9411-634a00a8ca94" />

## Current Features
- **Local Execution** — Run raw OpenVINO‑format models directly from your `project_root/models/` directory.

- **Familiar CLI** — A clean, drop‑in alternative to ollama using intuitive commands like ovi run.

- **Interactive Chat Shell** — Navigate previous prompts using ↑/↓ for a smooth REPL‑style workflow.

- **Modelfiles** — Define parameters like temperature, top‑p, and other generation parameters for each model, choose an execution device, and set a custom system prompt

- - **Model Management** — Add models from Hugging Face Hub or local directories, and edit Modelfiles for each model via friendly wizards.

## Upcoming Features

- **Internal /x Command Interface** — Inspect and adjust runtime parameters from within the chat shell.

- **OpenAI‑Compatible API** — Native endpoints for seamless integration with tools like Open WebUI.

ovi is fully free, open‑source, and licensed under the Apache License 2.0.

---

!!! warning "Disclaimer"
     ovi is an independent, community‑driven project and is not affiliated with Intel Corporation.
    Intel and OpenVINO are trademarks of Intel Corporation or its subsidiaries.