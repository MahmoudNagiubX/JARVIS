<a id="top"></a>

<p align="center">
  <img src="docs/images/banner.webp" alt="JARVIS: the core of a personal assistant that asks before it acts" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/language-Python-0369A1?style=flat-square&logo=python&logoColor=white" alt="language: Python" />
  <img src="https://img.shields.io/badge/dependencies-none-0369A1?style=flat-square" alt="dependencies: none" />
  <img src="https://img.shields.io/badge/platform-Windows%20first-0369A1?style=flat-square" alt="platform: Windows first" />
  <img src="https://img.shields.io/badge/status-in%20development-0369A1?style=flat-square" alt="status: in development" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> &nbsp;•&nbsp; <a href="#features"><b>Features</b></a> &nbsp;•&nbsp; <a href="#how-it-works"><b>How it works</b></a> &nbsp;•&nbsp; <a href="#getting-started"><b>Getting started</b></a> &nbsp;•&nbsp; <a href="#limitations"><b>Limitations</b></a>
</p>

## Overview

JARVIS is the core of a personal assistant that runs on your own computer. It keeps conversations, memory and goals in a local database, and it asks for approval before any action that matters. It uses only the Python standard library.

> [!NOTE]
> This is work in progress. Newer work is on the [`feature/jarvis-final-completion`](https://github.com/MahmoudNagiubX/JARVIS/tree/feature/jarvis-final-completion) branch and has not been merged.

## Features

| Feature | What it does |
| :--- | :--- |
| **Approvals** | Holds risky actions until the owner says yes, and records what happened |
| **Known devices** | Only accepts commands from devices the owner has enrolled |
| **Memory and goals** | Stores facts, goals and the state of things on your own machine |
| **Model routing** | Chooses between language models through one gateway |
| **Windows commands** | Runs typed, limited commands on a Windows computer |
| **Voice flow** | Handles listening, speaking and being interrupted |
| **Local API** | Messages, events and approvals over HTTP, on this computer only |

## How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#D8EEFB','primaryTextColor':'#1b1f24','primaryBorderColor':'#0369A1','lineColor':'#0369A1','edgeLabelBackground':'#ffffff'}}}%%
flowchart LR
    A[Text or voice] --> B[Agent loop]
    B --> C[Model gateway]
    B --> D{Needs approval?}
    D -->|Yes| E[Owner decides]
    D -->|No| F[Tool runs]
    E --> F
    F --> G[(Local database and audit log)]
```

The full design is in [`docs/architecture`](docs/architecture).

## Getting started

Run these in PowerShell from the main folder. There is nothing to install besides Python.

```powershell
git clone https://github.com/MahmoudNagiubX/JARVIS.git
cd JARVIS
$env:PYTHONPATH = "src"
python -m jarvis --text "hello JARVIS"
```

| Command | What it does |
| :--- | :--- |
| `python -m jarvis` | Starts a conversation in the terminal |
| `python -m jarvis --text "..."` | Sends one message |
| `python -m jarvis --serve --port 8787` | Starts the local API |

Until you connect a language model, JARVIS answers with a test reply. If your processor has only a few threads and JARVIS reports a thread count error, set `$env:JARVIS_LLAMA_CPP_THREADS = "2"`.

See [Running JARVIS](docs/RUNNING_JARVIS.md) for the API addresses and settings.

### Tests

```powershell
$env:PYTHONPATH = "src"
python -m unittest discover -s tests -v
```

The tests use stand-ins for models and devices. [Testing](docs/TESTING.md) lists what they cover.

## Limitations

- The real microphone, smart home devices, browser control and language models are not covered by the tests.
- It is written for Windows. Some tests fail on Linux.
- No licence has been chosen yet. See [the note](LICENSE_NOT_SELECTED.md) before reusing the code.

---

<p align="center">
  Built by <a href="https://github.com/MahmoudNagiubX"><b>Mahmoud Nagiub</b></a>, Software Engineering student at the Egyptian Chinese University
  <br />
  <a href="https://github.com/MahmoudNagiubX">GitHub</a> &nbsp;•&nbsp; <a href="https://www.linkedin.com/in/mahmoudnagiubb/">LinkedIn</a> &nbsp;•&nbsp; <a href="#top">Back to top</a>
</p>
