# Local AI Workbench (Harness Studio)

**A local console to try and compare language models on the same files and tools: local models, rented GPUs on RunPod and cloud APIs. Models can run controlled checks on a web app, and GPU rental has cost guards.**

▶️ **[Interactive demo](https://mattiabalda01.github.io/demos/local-ai-workbench/)** · 📄 **[Full case study](https://mattiabalda01.github.io/projects/local-ai-workbench.html)**

> 🇮🇹 **In breve:** console locale per provare e confrontare modelli di IA. Lo stesso modello può girare sul PC, su una GPU a noleggio o in cloud, con gli stessi file e strumenti. Il modello può fare verifiche controllate su un'app web, dentro Docker e un browser isolato, e il noleggio delle GPU ha controlli sui costi. Progetto personale.

![GPU pods with cost guards](docs/screenshot.png)

## Why I built it
I wanted evidence about which model is good enough for which job, and what it costs. Each option (a local model, a GPU by the hour, a cloud API) needed its own tool, so comparisons were never on the same files. Small models are also unreliable with tools: they invent arguments or loop on the same call. So I built one console where the destination is a switch, the tools are the same, and every run leaves a record.

## What it does
- **Chat with four destinations:**
  - a local model (LM Studio or Ollama);
  - a RunPod pod with vLLM;
  - RunPod Serverless;
  - an OpenAI-compatible cloud API.
- **Files from Git:** up to 6 files / 40 KB from the current commit.
- **GPU management:** a live catalogue, vLLM pods from a Hugging Face id, start and stop with confirmation.
- **About 23 model tools:** file and Git reading, allow-listed commands in Docker, browser and offline-app checks, an SBOM and a secret scan.
- **Two-model review:** a cloud model asks, a small local model reads the code and returns evidence, and the cloud model writes the report.
- **Portable Windows copy** with an encrypted key vault.

![Offline app check](docs/check.png)

## Architecture
```mermaid
flowchart LR
  B["Browser on 127.0.0.1"] --> UI["Plain JS UI"]
  UI --> API["Node.js server<br/>26 API routes"]
  API --> PR{"Provider layer"}
  PR --> L["Local model<br/>LM Studio / Ollama"]
  PR --> POD["RunPod pod<br/>vLLM"]
  PR --> SL["RunPod Serverless"]
  PR --> CL["Cloud API<br/>OpenAI-compatible"]
  API --> TOOLS["Model tools (~23)"]
  TOOLS --> DK["Docker<br/>read-only source, no network"]
  TOOLS --> PW["Isolated Chrome<br/>Playwright MCP"]
  TOOLS --> GIT["Git: current commit"]
  TOOLS --> RV["Local reviewer model"]
  API --> DATA[("Sessions, encrypted vault,<br/>immutable results")]
```

## Tools and why I chose them
| Tool | Why |
|---|---|
| **Node.js, built-in HTTP server** | The MCP SDK and Playwright MCP are JavaScript, so everything stays in one runtime with few dependencies. |
| **OpenAI-compatible Chat Completions** | LM Studio, Ollama, vLLM and most clouds speak it: one client, four destinations. |
| **vLLM on RunPod** | The standard fast server for open models, on GPUs rented by the hour instead of bought. |
| **MCP + Playwright MCP** | A standard way to give any model the same tools, including a real browser. |
| **Docker** | Models run real commands without touching the PC or the network. |
| **Plain JS UI + node:test** | Nothing to build or install. |

## Highlights
- **No surprise bills:** a pod is created only with explicit confirmation and only if the price still matches the catalogue re-read at that moment (HTTP 409 otherwise).
- **Isolated checks:** the commit goes into a network-less Docker volume, with `no-new-privileges`.
- **Code stays home:** in the two-model review, only the local model reads the files.
- **Empty answers diagnosed:** a token limit, a provider filter and a reasoning-only reply are told apart.
- **Key vault:** scrypt + AES-256-GCM.

## Numbers
| | |
|---|---|
| Inference destinations | 4 |
| Model tools | ~23 |
| API routes | 26 |
| Code | ~7,300 lines |
| Tests | 19 unit tests + 4 smoke scripts |

## Code
A personal project, private for now while I clean it up. The demo uses made-up models, a made-up repository and illustrative prices.
