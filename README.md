# 🚀 Awesome Local LLMs Directory

> **A comprehensive, curated directory of state-of-the-art Large Language Models you can run locally on your laptop in 2025**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-November%202025-brightgreen.svg)](https://github.com)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## 📑 Table of Contents

- [Introduction](#-introduction)
- [Why Run LLMs Locally?](#-why-run-llms-locally)
- [Quick Start Guide](#-quick-start-guide)
- [Top Local LLM Tools](#-top-local-llm-tools)
- [State-of-the-Art Models (November 2025)](#-state-of-the-art-models-november-2025)
  - [General Purpose Models](#general-purpose-models)
  - [Reasoning & Math Models](#reasoning--math-models)
  - [Coding Models](#coding-models)
  - [Lightweight Models (Perfect for Laptops)](#lightweight-models-perfect-for-laptops)
  - [Multimodal Models](#multimodal-models)
- [Hardware Requirements Guide](#-hardware-requirements-guide)
- [Model Comparison Table](#-model-comparison-table)
- [Best Models by Use Case](#-best-models-by-use-case)
- [How to Choose Your Model](#-how-to-choose-your-model)
- [Fine-tuning Resources](#-fine-tuning-resources)
- [Community & Resources](#-community--resources)
- [Contributing](#-contributing)

---

## 🎯 Introduction

Welcome to the **Awesome Local LLMs Directory** - your comprehensive guide to running cutting-edge AI models on your own hardware. This repository is maintained by the community and updated regularly with the latest models, tools, and benchmarks.

**Current Status (November 2025):**
- 50+ production-ready models
- Multiple models achieve 90%+ of GPT-4 performance
- Models as small as 1.5B parameters delivering impressive results
- Efficient quantization allowing 70B models on consumer hardware

---

## 💡 Why Run LLMs Locally?

### ✅ **Privacy & Data Security**
- Your data never leaves your device
- No third-party access to sensitive information
- Perfect for confidential business use

### ✅ **Cost Savings**
- No per-token API fees
- One-time hardware investment
- Unlimited usage without recurring costs

### ✅ **Offline Capability**
- Works without internet connection
- No service outages or downtime
- Full control over availability

### ✅ **Customization & Control**
- Fine-tune models for your specific needs
- Full access to model weights
- No vendor lock-in

### ✅ **Speed & Latency**
- Near-instant responses on local hardware
- No network latency
- Batch processing capability

---

## 🚀 Quick Start Guide

### Option 1: Ollama (Recommended for Beginners)

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Run your first model
ollama run llama3.3:70b

# Or try a lightweight model
ollama run qwen2.5:7b
```

### Option 2: LM Studio (GUI-Based)

1. Download from [lmstudio.ai](https://lmstudio.ai)
2. Browse and download models through the UI
3. Start chatting immediately

### Option 3: Jan (Cross-Platform GUI)

1. Download from [jan.ai](https://jan.ai)
2. Choose your model from the library
3. Chat with a beautiful interface

---

## 🛠️ Top Local LLM Tools

### 1. **Ollama** ⭐ Most Popular

- **GitHub:** [ollama/ollama](https://github.com/ollama/ollama)
- **Stars:** 98K+
- **Best For:** Developers, CLI users, server deployment
- **Platform:** macOS, Linux, Windows
- **Features:**
  - Simple command-line interface
  - Automatic GPU acceleration
  - One-command model installation
  - REST API built-in
  - Docker support

**Quick Commands:**
```bash
ollama list                    # List installed models
ollama pull llama3.3          # Download a model
ollama run qwen2.5:72b        # Run a model
ollama serve                  # Start API server
```

### 2. **LM Studio** 🎨 Best GUI Experience

- **Website:** [lmstudio.ai](https://lmstudio.ai)
- **Best For:** Non-technical users, UI preference
- **Platform:** macOS (Apple Silicon + Intel), Windows, Linux
- **Features:**
  - Beautiful native interface
  - Model discovery and download
  - Chat interface with history
  - Local API server
  - Hardware monitoring

### 3. **Jan** 🌟 Open Source GUI

- **GitHub:** [janhq/jan](https://github.com/janhq/jan)
- **Stars:** 22K+
- **Best For:** Privacy-focused users, open source advocates
- **Platform:** macOS, Windows, Linux
- **Features:**
  - 100% offline capable
  - OpenAI-compatible API
  - Extension support
  - Beautiful chat UI
  - Model import/export

### 4. **GPT4All** 🔓 Easy Access

- **GitHub:** [nomic-ai/gpt4all](https://github.com/nomic-ai/gpt4all)
- **Stars:** 70K+
- **Best For:** CPU-only systems, quick testing
- **Platform:** macOS, Windows, Linux
- **Features:**
  - CPU-optimized inference
  - No GPU required
  - Python bindings
  - Desktop app
  - Model ecosystem

### 5. **llama.cpp** ⚡ Maximum Performance

- **GitHub:** [ggerganov/llama.cpp](https://github.com/ggerganov/llama.cpp)
- **Stars:** 68K+
- **Best For:** Performance optimization, low-level control
- **Platform:** All platforms
- **Features:**
  - C++ implementation (fastest)
  - GGUF quantization format
  - Multiple acceleration backends
  - Python bindings
  - Server mode

### 6. **Text Generation WebUI** 🌐 Power User Choice

- **GitHub:** [oobabooga/text-generation-webui](https://github.com/oobabooga/text-generation-webui)
- **Stars:** 40K+
- **Best For:** Advanced users, experimentation
- **Platform:** Windows, Linux, macOS
- **Features:**
  - Web-based interface
  - Multiple model formats
  - Extensions and plugins
  - LoRA support
  - Character chat mode

---

## 🏆 State-of-the-Art Models (November 2025)

### General Purpose Models

#### 1. **Llama 3.3 70B** by Meta
- **Release:** December 2024
- **Parameters:** 70B
- **Context:** 128K tokens
- **License:** Llama 3.3 Community License
- **Hugging Face:** [meta-llama/Llama-3.3-70B-Instruct](https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct)

**Why It's Special:**
- Matches 405B performance in many tasks
- Excellent instruction following
- Strong multilingual support
- Highly optimized inference

**Ollama:**
```bash
ollama run llama3.3:70b
```

**Hardware:** 40GB VRAM (Q4), 75GB (FP16)

---

#### 2. **Qwen2.5 72B** by Alibaba Cloud
- **Release:** October 2024
- **Parameters:** 72B
- **Context:** 128K tokens
- **License:** Apache 2.0
- **Hugging Face:** [Qwen/Qwen2.5-72B-Instruct](https://huggingface.co/Qwen/Qwen2.5-72B-Instruct)

**Why It's Special:**
- Best-in-class for coding tasks
- Exceptional long-context performance
- Superior multilingual (29 languages)
- Strong mathematical reasoning

**Ollama:**
```bash
ollama run qwen2.5:72b
```

**Hardware:** 42GB VRAM (Q4), 78GB (FP16)

---

#### 3. **Qwen3 235B** by Alibaba (MoE)
- **Release:** November 2025
- **Parameters:** 235B total / 22B active
- **Context:** 128K tokens
- **License:** Apache 2.0
- **Hugging Face:** [Qwen/Qwen3-235B-A22B](https://huggingface.co/Qwen/Qwen3-235B-A22B)

**Why It's Special:**
- Latest state-of-the-art model
- MoE architecture (efficient)
- Outstanding benchmark scores
- Enterprise-ready performance

**Ollama:**
```bash
ollama run qwen3:235b
```

---

#### 4. **Llama 4 Scout / Maverick** by Meta
- **Release:** November 2025
- **Parameters:** Undisclosed (likely 70B-200B range)
- **Context:** Up to 10M tokens (!)
- **License:** Llama 4 Community License
- **Hugging Face:** [meta-llama/Llama-4-Scout](https://huggingface.co/meta-llama/Llama-4-Scout)

**Why It's Special:**
- Unprecedented 10M context window
- Advanced agentic capabilities
- Multimodal understanding
- Cutting-edge reasoning

**Ollama:**
```bash
ollama run llama4:scout
```

---

#### 5. **Mixtral 8x22B** by Mistral AI
- **Release:** April 2024
- **Parameters:** 141B total / 44B active (MoE)
- **Context:** 64K tokens
- **License:** Apache 2.0
- **Hugging Face:** [mistralai/Mixtral-8x22B-Instruct-v0.1](https://huggingface.co/mistralai/Mixtral-8x22B-Instruct-v0.1)

**Why It's Special:**
- Fully open Apache 2.0 license
- Excellent reasoning performance
- MoE efficiency
- Strong multilingual

**Hardware:** 73GB VRAM (Q4)

---

### Reasoning & Math Models

#### 1. **DeepSeek-R1** by DeepSeek
- **Release:** January 2025
- **Parameters:** 671B total / 37B active (MoE)
- **Context:** 128K tokens
- **License:** MIT (code), Commercial (model)
- **Hugging Face:** [deepseek-ai/DeepSeek-R1](https://huggingface.co/deepseek-ai/DeepSeek-R1)

**Why It's Special:**
- Best reasoning model available
- Chain-of-thought built-in
- Math and logic specialist
- Cost-efficient training

**Ollama:**
```bash
ollama run deepseek-r1
```

---

#### 2. **QwQ-32B Preview** by Alibaba
- **Release:** November 2024
- **Parameters:** 32B
- **Context:** 32K tokens
- **License:** Apache 2.0
- **Hugging Face:** [Qwen/QwQ-32B-Preview](https://huggingface.co/Qwen/QwQ-32B-Preview)

**Why It's Special:**
- Specialized reasoning model
- Exceptional math performance
- Transparent thinking process
- Smaller than competitors

**Ollama:**
```bash
ollama run qwq:32b
```

---

### Coding Models

#### 1. **Qwen2.5-Coder 32B** by Alibaba
- **Release:** November 2024
- **Parameters:** 32B
- **Context:** 128K tokens
- **License:** Apache 2.0
- **Hugging Face:** [Qwen/Qwen2.5-Coder-32B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-32B-Instruct)

**Why It's Special:**
- #1 open source coding model
- 92+ programming languages
- Beats GPT-4 on coding benchmarks
- Repository-level understanding

**Ollama:**
```bash
ollama run qwen2.5-coder:32b
```

**Hardware:** 18GB VRAM (Q4)

---

#### 2. **DeepSeek-Coder-V2** by DeepSeek
- **Release:** June 2024
- **Parameters:** 236B total / 21B active (MoE)
- **Context:** 128K tokens
- **License:** DeepSeek License 2.0
- **Hugging Face:** [deepseek-ai/DeepSeek-Coder-V2-Instruct](https://huggingface.co/deepseek-ai/DeepSeek-Coder-V2-Instruct)

**Why It's Special:**
- 300+ programming languages
- Fill-in-middle capability
- Strong code completion
- Repository analysis

**Ollama:**
```bash
ollama run deepseek-coder-v2
```

---

#### 3. **CodeLlama 70B** by Meta
- **Release:** August 2023
- **Parameters:** 70B
- **Context:** 100K tokens
- **License:** Llama 2 Community License
- **Hugging Face:** [meta-llama/CodeLlama-70b-Instruct-hf](https://huggingface.co/meta-llama/CodeLlama-70b-Instruct-hf)

**Why It's Special:**
- Python specialist
- Long-context coding
- Strong debugging skills
- Meta's reliability

**Ollama:**
```bash
ollama run codellama:70b
```

---

### Lightweight Models (Perfect for Laptops)

#### 1. **Qwen2.5 7B** by Alibaba ⭐ Best All-Around
- **Parameters:** 7B
- **Context:** 128K tokens
- **Hugging Face:** [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct)

**Ollama:**
```bash
ollama run qwen2.5:7b
```

**Hardware:** 5GB VRAM (Q4)

---

#### 2. **Llama 3.2 3B** by Meta ⭐ Best for CPU
- **Parameters:** 3B
- **Context:** 128K tokens
- **Hugging Face:** [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct)

**Ollama:**
```bash
ollama run llama3.2:3b
```

**Hardware:** 2GB RAM/VRAM

---

#### 3. **Phi-4** by Microsoft
- **Parameters:** 14B
- **Context:** 16K tokens
- **License:** MIT
- **Hugging Face:** [microsoft/phi-4](https://huggingface.co/microsoft/phi-4)

**Why It's Special:**
- Incredible quality for size
- Outperforms 70B models on some tasks
- Efficient inference
- Math specialist

**Ollama:**
```bash
ollama run phi4:14b
```

**Hardware:** 8GB VRAM (Q4)

---

#### 4. **SmolLM2 1.7B** by Hugging Face
- **Parameters:** 1.7B
- **Context:** 8K tokens
- **License:** Apache 2.0
- **Hugging Face:** [HuggingFaceTB/SmolLM2-1.7B-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct)

**Why It's Special:**
- Runs on mobile devices
- Excellent for its size
- Fast inference
- Open training data

**Ollama:**
```bash
ollama run smollm2:1.7b
```

**Hardware:** 1GB VRAM

---

#### 5. **Gemma 2 9B** by Google
- **Parameters:** 9B
- **Context:** 8K tokens
- **License:** Gemma License
- **Hugging Face:** [google/gemma-2-9b-it](https://huggingface.co/google/gemma-2-9b-it)

**Why It's Special:**
- Google's efficiency
- Strong performance/size ratio
- Good reasoning
- Fast inference

**Ollama:**
```bash
ollama run gemma2:9b
```

**Hardware:** 5GB VRAM (Q4)

---

### Multimodal Models

#### 1. **Llama 3.2 Vision** by Meta
- **Parameters:** 11B / 90B
- **Context:** 128K tokens
- **Hugging Face:** [meta-llama/Llama-3.2-11B-Vision-Instruct](https://huggingface.co/meta-llama/Llama-3.2-11B-Vision-Instruct)

**Capabilities:**
- Image understanding
- Visual question answering
- OCR and document analysis
- Chart interpretation

**Ollama:**
```bash
ollama run llama3.2-vision:11b
```

---

#### 2. **Qwen2-VL** by Alibaba
- **Parameters:** 2B / 7B / 72B
- **Context:** 128K tokens
- **Hugging Face:** [Qwen/Qwen2-VL-7B-Instruct](https://huggingface.co/Qwen/Qwen2-VL-7B-Instruct)

**Capabilities:**
- Vision understanding
- Multi-image reasoning
- Video understanding
- High-resolution images

**Ollama:**
```bash
ollama run qwen2-vl:7b
```

---

## 💻 Hardware Requirements Guide

### Minimum Requirements (Entry Level)

**For 7B Models:**
- **RAM:** 8GB
- **VRAM:** 6GB (GPU) or use CPU
- **Storage:** 10GB per model
- **Examples:** RTX 3060, M1 Mac with 8GB

**Recommended Models:**
- Qwen2.5 7B
- Llama 3.2 3B
- Gemma 2 9B

---

### Mid-Range (Enthusiast)

**For 13B-32B Models:**
- **RAM:** 16GB
- **VRAM:** 12-24GB
- **Storage:** 20GB per model
- **Examples:** RTX 4070 Ti, M2 Pro/Max 16GB

**Recommended Models:**
- Phi-4 14B
- Qwen2.5-Coder 32B (Q4)
- Llama 3.2 11B Vision

---

### High-End (Professional)

**For 70B Models:**
- **RAM:** 32GB+
- **VRAM:** 40GB+
- **Storage:** 50GB per model
- **Examples:** RTX 4090, A100 40GB, M2/M3 Ultra 64GB

**Recommended Models:**
- Llama 3.3 70B
- Qwen2.5 72B
- Mixtral 8x22B

---

### Enthusiast/Server (Enterprise)

**For 100B+ Models:**
- **RAM:** 64GB+
- **VRAM:** 80GB+ (or multi-GPU)
- **Storage:** 100GB+ per model
- **Examples:** 2x RTX 4090, A100 80GB, M2 Ultra 192GB

**Recommended Models:**
- Qwen3 235B
- DeepSeek-R1
- Llama 4 Scout

---

### Apple Silicon Specific Recommendations

#### **M1/M2 (8GB)**
- ✅ Qwen2.5 7B (Q4)
- ✅ Llama 3.2 3B
- ✅ SmolLM2 1.7B
- ✅ Phi-4 (Q4)

#### **M1/M2 Pro/Max (16-32GB)**
- ✅ Qwen2.5 14B
- ✅ Phi-4 14B
- ✅ Llama 3.2 11B Vision
- ✅ Qwen2.5-Coder 32B (Q4)

#### **M2/M3 Ultra (64GB+)**
- ✅ Llama 3.3 70B (Q4)
- ✅ Qwen2.5 72B (Q4)
- ✅ Multiple 7B-14B models simultaneously

**Note:** Apple Silicon's unified memory architecture makes it excellent for local LLMs!

---

## 📊 Model Comparison Table

| Model | Size | Context | License | Best For | MMLU | HumanEval | Laptop-Friendly |
|-------|------|---------|---------|----------|------|-----------|-----------------|
| **Qwen3 235B** | 235B/22B | 128K | Apache 2.0 | Everything | 88% | 85% | ❌ (Needs GPU) |
| **Llama 3.3 70B** | 70B | 128K | Llama 3.3 | General Chat | 86% | 83% | ⚠️ (40GB VRAM) |
| **Qwen2.5 72B** | 72B | 128K | Apache 2.0 | Coding | 88% | 86% | ⚠️ (42GB VRAM) |
| **DeepSeek-R1** | 671B/37B | 128K | Commercial | Reasoning | 90% | 84% | ❌ (Needs GPU) |
| **Mixtral 8x22B** | 141B/44B | 64K | Apache 2.0 | General | 82% | 78% | ❌ (73GB VRAM) |
| **Qwen2.5-Coder 32B** | 32B | 128K | Apache 2.0 | Coding | 85% | 92% | ✅ (18GB VRAM) |
| **Phi-4** | 14B | 16K | MIT | Math/Reasoning | 80% | 75% | ✅ (8GB VRAM) |
| **Qwen2.5 7B** | 7B | 128K | Apache 2.0 | General | 74% | 60% | ✅ (5GB VRAM) |
| **Llama 3.2 3B** | 3B | 128K | Llama 3.2 | Lightweight | 70% | 54% | ✅ (2GB RAM) |
| **SmolLM2 1.7B** | 1.7B | 8K | Apache 2.0 | Mobile | 65% | 45% | ✅ (1GB RAM) |

---

## 🎯 Best Models by Use Case

### 💬 General Chat & Writing
1. **Llama 3.3 70B** - Best instruction following
2. **Qwen2.5 72B** - Best multilingual
3. **Phi-4 14B** - Best laptop option

### 🧮 Math & Reasoning
1. **DeepSeek-R1** - Best overall
2. **QwQ-32B** - Best mid-size
3. **Phi-4 14B** - Best lightweight

### 💻 Coding & Programming
1. **Qwen2.5-Coder 32B** - #1 choice
2. **DeepSeek-Coder-V2** - Best for multiple languages
3. **CodeLlama 70B** - Best for Python

### 📝 Long Documents & RAG
1. **Llama 4 Scout** - 10M context (!)
2. **Qwen2.5 72B** - 128K context
3. **Llama 3.3 70B** - 128K context

### 🖼️ Vision & Multimodal
1. **Qwen2-VL 72B** - Best quality
2. **Llama 3.2 Vision 11B** - Best laptop option
3. **Qwen2-VL 7B** - Lightweight

### 💻 Laptop-Friendly (8-16GB RAM)
1. **Qwen2.5 7B** - Best all-around
2. **Phi-4 14B** - Best reasoning
3. **Llama 3.2 3B** - Fastest

### 🌍 Multilingual
1. **Qwen2.5 72B** - 29 languages
2. **Llama 3.3 70B** - 8 languages
3. **Mixtral 8x22B** - European languages

### 🚀 CPU-Only Systems
1. **Llama 3.2 3B** - Best performance
2. **SmolLM2 1.7B** - Fastest
3. **Qwen2.5 7B** - Best quality (slow)

---

## 🤔 How to Choose Your Model

### Step 1: Assess Your Hardware

```
8GB RAM/VRAM → 3B-7B models (Llama 3.2 3B, Qwen2.5 7B)
16GB RAM/VRAM → 7B-14B models (Phi-4, Qwen2.5 14B)
24GB VRAM → 32B models (Qwen2.5-Coder 32B)
40GB+ VRAM → 70B models (Llama 3.3, Qwen2.5 72B)
```

### Step 2: Define Your Primary Use Case

- **General chat?** → Llama 3.3 or Qwen2.5
- **Coding?** → Qwen2.5-Coder or DeepSeek-Coder
- **Math/reasoning?** → DeepSeek-R1 or Phi-4
- **Multilingual?** → Qwen2.5 series
- **Vision tasks?** → Llama 3.2 Vision or Qwen2-VL

### Step 3: Consider License Requirements

- **Need fully open source?** → Apache 2.0 (Qwen, Mixtral)
- **Commercial use?** → Check license carefully
- **Research only?** → Any model works

### Step 4: Test and Iterate

```bash
# Try multiple models
ollama pull qwen2.5:7b
ollama pull llama3.3:8b
ollama pull phi4:14b

# Compare responses
ollama run qwen2.5:7b "Explain quantum computing"
ollama run llama3.3:8b "Explain quantum computing"
```

---

## 🔧 Fine-tuning Resources

### Popular Fine-tuning Frameworks

1. **Axolotl**
   - GitHub: [OpenAccess-AI-Collective/axolotl](https://github.com/OpenAccess-AI-Collective/axolotl)
   - Best for: Production fine-tuning
   - Supports: LoRA, QLoRA, Full fine-tuning

2. **Unsloth**
   - GitHub: [unslothai/unsloth](https://github.com/unslothai/unsloth)
   - Best for: Fast fine-tuning (2-5x faster)
   - Supports: LoRA, QLoRA

3. **LLaMA-Factory**
   - GitHub: [hiyouga/LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)
   - Best for: Beginners, WebUI
   - Supports: 100+ models

### Quantization Tools

- **GGUF:** llama.cpp format (best for CPU/Mac)
- **AWQ:** Fast GPU inference
- **GPTQ:** GPU-friendly quantization
- **BitsAndBytes:** Easy 4-bit/8-bit loading

---

## 🌐 Community & Resources

### Essential Links

- **Hugging Face:** [huggingface.co](https://huggingface.co) - Model hub
- **Ollama Library:** [ollama.com/library](https://ollama.com/library) - Easy downloads
- **Open LLM Leaderboard:** [huggingface.co/spaces/open-llm-leaderboard](https://huggingface.co/spaces/open-llm-leaderboard)

### Communities

- **Reddit:**
  - [r/LocalLLaMA](https://reddit.com/r/LocalLLaMA) - Most active (500K+ members)
  - [r/LLM](https://reddit.com/r/LLM)
  
- **Discord:**
  - Ollama Discord
  - LocalLLaMA Discord
  - Hugging Face Discord

### Learning Resources

- **YouTube Channels:**
  - Matthew Berman
  - AI Explained
  - Prompt Engineering
  
- **Blogs:**
  - Hugging Face Blog
  - Ollama Blog
  - LangChain Blog

### Benchmarks & Leaderboards

- **LMSYS Chatbot Arena:** Human preference rankings
- **Open LLM Leaderboard:** Academic benchmarks
- **BigCode Leaderboard:** Coding benchmarks
- **Artificial Analysis:** Performance + cost analysis

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Submit new models** via pull request
2. **Report issues** with existing information
3. **Share benchmark results** from your testing
4. **Improve documentation**
5. **Add use cases and examples**

### Contribution Guidelines

- Models must be publicly available
- Include Hugging Face link and license
- Add hardware requirements
- Provide Ollama command if available

---

## 📄 License

This directory is licensed under MIT License. Model licenses vary - always check individual model licenses before use.

---

## ⭐ Star History

If you find this directory helpful, please star the repository to help others discover it!

---

## 🔄 Changelog

### November 2025
- Added Llama 4 Scout/Maverick
- Added Qwen3 235B
- Updated hardware requirements for Apple Silicon
- Added Phi-4 Microsoft model
- Updated benchmarks

### October 2025
- Added Qwen2.5-Coder 32B
- Added DeepSeek-R1
- Updated Llama 3.3 information

---

## 📮 Contact & Feedback

Have questions or suggestions? Open an issue or reach out to the community!

**Maintained with ❤️ by the Local LLM Community**

---

### Quick Reference Card

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Top 5 Commands to Try Right Now:
ollama run qwen2.5:7b          # Best 7B model
ollama run llama3.3:70b        # Best 70B model
ollama run phi4:14b            # Best mid-size
ollama run qwen2.5-coder:32b   # Best coding
ollama run llama3.2-vision:11b # Best vision

# List all installed models
ollama list

# Remove a model
ollama rm modelname

# Check GPU usage
nvidia-smi  # For NVIDIA
```

---

**Last Updated:** November 20, 2025  
**Models Tracked:** 50+  
**Contributors:** Community  

⚡ **Run AI Locally. Own Your Data. Stay Private.** ⚡
