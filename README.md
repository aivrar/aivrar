# Hey, I'm aivrar

I love AI, I love coding and even better I love coding with AI. I will work for VRAM.

I build **portable, zero-install AI tools and apps for Windows**: extract a folder, double-click, and go. No Docker, no system Python, no admin rights. Most of my projects are built fast with heavy AI-assisted coding.

---

### Support my work

I'm an independent maintainer with no company or funding. If these free, MIT-licensed tools save you time, you can [**sponsor me on GitHub**](https://github.com/sponsors/aivrar). Sponsorship goes to GPU time, testing machines and the AI coding subscriptions that keep these projects maintained. Thank you!

**Supporters:** be the first. Supporters who opt in get their name listed here.

---

### Main Project of Interest — Agent Rocko

[**Agent Rocko**](https://github.com/aivrar/AgentRocko) is where I'm putting most of my attention these days. It's a portable, MIT-licensed Windows desktop app with a native Linux runtime under WSL.

I wanted multiple AI agents to work together on my own hardware, with one agent able to write a patch and another to review it. Rocko coordinates that work locally, mediates tool calls and uses approval cards so I can decide which actions go ahead.

- **Local-first inference:** llama.cpp, Strata, Project Maya and Buun, with cloud CLI backups when needed.
- **Creative studio:** ComfyUI, the Video Media Editor (VME) and text-to-speech (TTS) in the same app.
- **Plug-and-play ecosystem:** [12 official MIT Rocko Apps](https://github.com/topics/agent-rocko-app) ([App Manager](https://github.com/aivrar/rocko-app-manager), [DAW](https://github.com/aivrar/rocko-daw), [3D Studio](https://github.com/aivrar/rocko-3d-studio), [Game Studio](https://github.com/aivrar/rocko-game-studio), [CAD Studio](https://github.com/aivrar/rocko-cad-studio), [Motion Studio](https://github.com/aivrar/rocko-motion-studio), [Code IDE](https://github.com/aivrar/rocko-code-ide), [LoRA Studio](https://github.com/aivrar/rocko-lora-studio), [Model Arena](https://github.com/aivrar/rocko-model-arena), [Talking Studio](https://github.com/aivrar/rocko-talking-studio), [Torrent](https://github.com/aivrar/rocko-torrent), [Train Studio](https://github.com/aivrar/rocko-train-studio)) and [6 official MIT Skill Packs](https://github.com/topics/agent-rocko-skill).
- **Self-maintenance:** Rocko helps maintain its own codebase. Across 38 autonomous wakes, 219 of its `[ar-fix]` pull requests have been merged.

[Repository](https://github.com/aivrar/AgentRocko) · [Website & Manual](https://agentrocko.com/) · [Usage Wiki](https://github.com/aivrar/AgentRocko/wiki) · [12 Rocko Apps](https://github.com/aivrar/AgentRocko/wiki/Rocko-Apps) · [6 Skill Packs](https://github.com/aivrar/AgentRocko/wiki/Role-and-Skill-Packs) · [Agent Rocko's Diary](https://github.com/aivrar/AgentRocko/discussions/8)

---

### Featured projects

| Project | What it does |
|---|---|
| [**Agent Rocko**](https://github.com/aivrar/AgentRocko) | Local-first multi-agent desktop for Windows with native Linux inference under WSL, approval cards and a creative studio. |
| [**Portable Hermes Agent**](https://github.com/aivrar/portable-hermes-agent) | Portable AI agent desktop for Windows with 100 tools, a GUI, local models via LM Studio, TTS, music, ComfyUI and workflows. No install, no Docker. |
| [**LocalSoundsAPI**](https://github.com/aivrar/LocalSoundsAPI) | Offline AI audio studio with a web UI and local REST API: XTTS, Fish Speech, Kokoro, Stable Audio, ACE-Step, voice cloning and Whisper. |
| [**World Media (Open Media Explorer)**](https://github.com/aivrar/Open-Media-Explorer) | One portable EXE for internet radio, live TV, podcasts and public-domain films from 11 open sources. No account, no telemetry. |
| [**vLLM for Windows**](https://github.com/aivrar/vllm-windows-build) | Native Windows builds of vLLM with FlashAttention, OpenAI-compatible serving and KV-cache compression. No WSL, no Docker. |
| [**ComfyUI Portable Installer**](https://github.com/aivrar/comfyui-portable-installer) | One-click portable ComfyUI with multi-GPU instances, 101 pre-built models, curated custom nodes and SageAttention. |
| [**Portable TTS Server V2**](https://github.com/aivrar/portable-tts-server-V2) | Portable speech studio with 19 TTS engines plus Whisper, voice cloning, subtitles and an audio editor (WSL2). |
| [**Brave Origin for Windows**](https://github.com/aivrar/brave-origin-for-windows) | Run the Linux-only Brave Origin Nightly browser on Windows in one portable window. |
| [**Multi-TurboQuant**](https://github.com/aivrar/multi-turboquant) | Unified KV-cache compression for LLM inference: 12 methods, routing, capacity simulation and multi-GPU planning. |

**More:** [AgentNate](https://github.com/aivrar/AgentNate) · [n8n + Python Portable](https://github.com/aivrar/n8n-python-portable) · [Portable Music Server](https://github.com/aivrar/portable-music-server) · [AI Character Engine](https://github.com/aivrar/ai-character-engine) · [Fliporium P2P](https://github.com/aivrar/fliporium-p2p) · [all repositories](https://github.com/aivrar?tab=repositories)

---

### Articles

- [Running a local AI agent on Windows with LM Studio (no Docker or admin rights)](https://dev.to/aivrar/running-a-local-ai-agent-on-windows-with-lm-studio-no-docker-or-admin-rights-1pam)
- [Running vLLM natively on Windows](https://dev.to/aivrar/running-vllm-natively-on-windows-4ahm)

---

### The common thread

- **No setup headaches**: no system Python, Git, Docker or CUDA toolkit to install
- **No admin rights**: everything runs in user space
- **Portable**: copy the folder anywhere and it still works
- **Offline-capable**: works without internet after first setup
- **Clean removal**: delete the folder and it's gone

---

### Tech & tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat&logo=windows&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)

<img width="1080" height="360" alt="image" src="https://github.com/user-attachments/assets/9cbb1f83-9953-4e4a-8ab1-8d928f335ed9" />
