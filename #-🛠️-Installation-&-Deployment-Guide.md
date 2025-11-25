# 🛠️ Installation & Deployment Guide

AiMi is designed to be **Hardware-Aware**. It automatically optimizes itself for your specific computer (CPU vs GPU).

---

## 💻 System Requirements

| Spec | Lightweight Mode (Minimum) | Full AI Power (Recommended) |
| :--- | :--- | :--- |
| **Processor** | CPU (4+ Cores) | CPU + NVIDIA GPU (or Apple Silicon) |
| **RAM** | 4GB+ | 8GB+ |
| **Storage** | 5GB+ | 8GB+ (for LLM weights) |
| **Capabilities** | Vector Search + Keyword Boosting | **+ Generative HyDE (Intent Translation)** |

**⚠️ Note:** Mac users (M1/M2/M3) are fully supported via `hnswlib` optimization.

---

## 🚀 Automated Installation (The Easy Way)

We have included an **Automated Installer** script (`setup.py`) that handles everything for you.

### Step 1: Create Virtual Environment

```bash
python -m venv testenv
# Activate:
# Windows: testenv\Scripts\activate
# Mac/Linux: source testenv/bin/activate
```

### 2. Run the Installer

```bash
python setup.py
```

The script will ask you to choose your mode:
* [1] CPU Mode: Select for standard laptops/MacBooks. 100% stable.
* [2] GPU Mode: Select ONLY if you have an NVIDIA GPU. Installs CUDA drivers automatically.

## ⚡ Launching the System

You can launch the entire ecosystem (Backends + Frontends) with a single script.

Windows: Double-click `run_aimi.bat`

### Linux / macOS:

```bash
sh run_aimi.sh
```



