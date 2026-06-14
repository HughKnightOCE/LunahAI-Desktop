# 🌙 LunahAI: Premium Local-First Desktop AI Assistant

[![Python Version](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)](https://github.com/)
[![Framework](https://img.shields.io/badge/GUI-CustomTkinter-blueviolet.svg)](https://github.com/tomsimpson/CustomTkinter)
[![Inference Engine](https://img.shields.io/badge/LLM--Engine-Transformers-orange.svg)](https://github.com/huggingface/transformers)

LunahAI is a high-performance, **100% local, private, and air-gapped desktop AI assistant** designed to run entirely offline on consumer Windows machines. Decoupling the user interface from underlying inference, LunahAI enables zero-dependency execution of state-of-the-art LLMs, multi-agent pipelines, offline text-to-speech, real-time background voice transcription, and secure data storage with zero cloud outreach or token billing.

---

## 🎨 Architectural Overview

LunahAI uses a modular, decoupled architecture, separating the presentation layer (GUI) from OS integrations (services) and machine learning engines. This keeps core UI windows completely model-agnostic, allowing seamless backend switches, caching, and model swaps without freezing GUI execution threads.

```mermaid
graph TD
    User([User]) <--> GUI[app.gui: CustomTkinter Desktop UI]
    GUI <--> ServiceLayer[app.services: Service Layer]
    
    subgraph Service Layer
        ServiceLayer --> SettingsSvc[SettingsService]
        ServiceLayer --> SecuritySvc[SecurityService]
        ServiceLayer --> StorageSvc[StorageService / ProjectService]
        ServiceLayer --> ModelManager[ModelManager / ModelLoader]
        ServiceLayer --> VoiceSvc[VoiceService: SAPI & Vosk]
    end

    SettingsSvc --> ConfigFile[(config/settings.json)]
    SecuritySvc --> SecurityRules[Security Checks: File & Net Toggles]
    StorageSvc --> LocalDB[(data/ Conversations & Memory)]
    
    ModelManager --> ModelEngine[ModelEngine Interface]
    
    subgraph Model Inference Layer
        ModelEngine <--> TransformersEngine[TransformersModelEngine]
        ModelEngine <--> GGUFEngine[GGUFModelEngine]
    end
    
    TransformersEngine --> LocalSafetensors[(Models/Safetensors Folders)]
    GGUFEngine --> LocalGGUF[(Models/GGUF Files)]
```

---

## 🚀 Key Features

### 💻 Modern Desktop Interface
* **Responsive Dark-Theme Layout**: Tailored ChatGPT-style interface built on CustomTkinter with responsive sizing, custom theme accents, and dynamic hardware resource monitors.
* **Branching Conversations**: Edit and fork previous conversation steps to explore alternative dialogue paths.
* **Full-Text Archive Search**: Instantly query conversation archives by titles or message content.
* **Document Vault Context**: Pin documents directly inside active chat tabs to feed text chunks into the context vector space.
* **Multi-Format Export**: Save chats as clean Markdown (`.md`) or premium styled HTML (`.html`).

### 🤖 Multi-Agent Serialized Debate Arena
* **Sequential Execution Pipeline**: Coordinates autonomous collaboration loops (e.g., Software Engineer $\to$ Security Auditor $\to$ Technical Writer) sequentially in background threads, protecting system VRAM from concurrent generation spikes.
* **Live User Steering**: Interject custom guidance mid-debate (e.g., instructing agents to focus on specific code vulnerability categories).
* **Automated Deliverables Compilation**: Outputs code directly to runnable `.py` scripts and compiles documentation to styled `.md` and parsed `.docx` files.

### 🎙️ Premium Offline Voice Suite (TTS/STT)
* **Real-Time Dictation (STT)**: Uses local Vosk neural decoders listening to `sounddevice.RawInputStream` queues (16kHz mono), streaming live transcriptions to the input box with zero lag.
* **Hands-Free Mode**: Automatically submits prompts after a customizable pause (VAD-style 2-second silence).
* **Deep Pitch Jarvis effect (TTS)**: Synthesizes speech using Microsoft SAPI COM interface (`SpVoice`) with custom pitch shifts for a calm, professional assistant tone.
* **Registry Voice Unlocker**: Instantly unlocks hidden Windows OneCore high-fidelity voices (such as Microsoft George, the natural British male voice) system-wide.

### 🔒 Restricted Secure Sandbox Vault
* **Decryption Password Gate**: Restricts vault access behind password-gated security screens.
* **Secure Model Downloader**: Leverages Hugging Face Hub snapshots to pull model sharded weights, configs, and tokenizers dynamically.
* **Decrypted Private Chat**: Chat safely with sensitive local models (e.g., NVIDIA Nemotron 9B or Qwen 3.5) with automatic VRAM offloading.

---

## 📂 Directory Structure

| Directory / File | Description |
| :--- | :--- |
| **`app/`** | Core application package containing UI components, system services, and model management. |
| ├── **`core/`** | Base engines (Inference Managers, Custom Normalizers, and Security locks). |
| ├── **`gui/`** | Presentation layout (Tabs, Canvas controls, overlays, and CustomTkinter layouts). |
| └── **`services/`** | Services managing persistent system configurations, storage databases, and voice engines. |
| **`config/`** | Directory holding local settings and state configurations. |
| **`data/`** | Secure user storage folder containing local conversations, memory, projects, and datasets. |
| **`docs/`** | Technical system documentation and change logs. |
| **`scripts/`** | Bundler, LoRA training, voice downloader, and weight quantization scripts. |
| **`tests/`** | Python unittest suite checking safety permissions and sandbox overrides. |
| **`run_lunahai.py`** | Main entrypoint bootstrapping services and launching the desktop application. |

---

## 🛠️ Hardware Acceleration & Engine Patches

To execute large-scale, high-parameter LLMs on consumer hardware under Windows, LunahAI implements custom hardware adapters:

1. **DirectML Acceleration for AMD GPUs**: Binds to Microsoft DirectML for DirectX 12 hardware acceleration.
2. **SSM Tensor Reduction Workarounds**: Patches the 6-Dimensional tensor construction limit ($rank \le 5$) inside standard Mamba blocks by computing element-wise tensor multiplications directly.
3. **SSM GEMM bmm Contraction**: Replaces explicit `expand()` and `clone()` memory operations with hardware-accelerated batch matrix multiplications (`torch.bmm`), reducing layer memory footprints from **1.07 GB down to 8 MB** (a **120x reduction**).
4. **DirectML uint8_t Overflow Bypass**: Replaces causal mask `masked_fill` operations (which trigger C++ kernel cast overflows on DirectML at $-65504$) with type-safe `torch.where` operations.
5. **CPU Fallback Dtype Enforcer**: Automatically forces a fallback to `torch.float32` on CPU execution to bypass unsupported half-precision operations.

---

## 📥 Installation & Setup

### Prerequisites
* **OS**: Windows 10/11 (64-bit)
* **Python**: Python 3.11 - 3.13 (recommended in a Conda environment)
* **Hardware**: Nvidia GPU (CUDA) or AMD GPU (DirectML) for optimal inference speeds.

### 1. Clone the Codebase
```bash
git clone https://github.com/HughKnightOCE/LunahAI.git
cd LunahAI
```

### 2. Configure Environment
Create and activate your Anaconda or Miniconda environment:
```bash
conda create -n lunahai python=3.13 -y
conda activate lunahai
```

### 3. Install Dependencies
Install core dependencies, offline drivers, and PyWin32 COM libraries:
```bash
pip install -r requirements.txt
```
To set up DirectML hardware acceleration for AMD GPUs:
```bash
pip install torch-directml
```

### 4. Unlock Premium SAPI Voices (Optional)
To unlock the high-fidelity Microsoft Speech OneCore voices (including *Microsoft George* - British Male, ideal for a JARVIS persona), run the registry unlock script as **Administrator**:
```cmd
scripts\unlock_onecore_voices.bat
```

---

## 🚀 Running the Application

Launch the desktop assistant by executing the startup command:
```bash
python run_lunahai.py
```
Alternatively, double-click the local launcher batch file `launch_lunahai.bat` which will automatically detect and activate your Anaconda environment, check dependencies, configure console encodings to UTF-8, and boot the interface.

---

## 🛡️ Security Sandbox Policy

LunahAI enforces air-gapped data safety through strict program boundaries:

```
  ┌──────────────────────────────────────────────────────────┐
  │                   LunahAI Application                     │
  │                                                          │
  │   Network Isolation:                                     │
  │   - HF_HUB_OFFLINE=1                                     │
  │   - TRANSFORMERS_OFFLINE=1                               │
  │   - Offline Hugging Face Hub blocks socket outreach      │
  │                                                          │
  │   File Access Restrictions:                              │
  │   - interface_only: Restricts R/W to LunahAI root        │
  │   - specific_root: Bound strictly to chosen workspaces   │
  │   - whole_pc: Controlled by OS permissions               │
  │                                                          │
  └──────────────────────────────────────────────────────────┘
```

* **Network Lockdown**: When `internet_mode` is disabled (default), the `SecurityService` sets environment flags (`HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`, `HF_DATASETS_OFFLINE=1`), forcing all downstream modules to load exclusively from the offline filesystem.
* **File System Access Scopes**:
  * `interface_only`: Restricts reads/writes strictly to the application directory.
  * `specific_root_folder`: Restricts reads/writes to a specific chosen project directory.
  * `whole_pc`: Grants access matching standard user shell privileges.

---

## 🧪 Testing

Run the automated test suite to verify sandbox file restrictions and security lockups:
```bash
python -m unittest discover -s tests
```

---

## 📜 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
