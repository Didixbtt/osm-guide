# osm Guide: AI Bug Bounty Agent for Your Terminal

**Give it a target that is in scope. It does the recon, hunts for bugs, and proves them with real evidence.**

[![Upstream](https://img.shields.io/badge/upstream-Limbo0x01%2Fosm-red.svg)](https://github.com/Limbo0x01/osm)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Limbo0x01/osm/blob/main/LICENSE)
[![Language: Go](https://img.shields.io/badge/language-Go-00ADD8.svg)](https://github.com/Limbo0x01/osm)
[![Follow on X](https://img.shields.io/badge/follow-%40didi__xbt-black?logo=x)](https://x.com/didi_xbt)

> Follow [@didi_xbt](https://x.com/didi_xbt) on X for daily hacking and AI tool drops.
>
> **Interactive Playbook Atlas:** [Browse all 94 osm playbooks visually](https://didixbtt.github.io/osm-guide/)

## Contents

- [What is osm?](#what-is-osm)
- [Why it's wild](#why-its-wild)
- [Install](#install)
- [Usage examples](#usage-examples)
- [Safety features](#safety-features)
- [Attribution](#attribution)
- [Disclaimer](#disclaimer)

## What is osm?

[**osm**](https://github.com/Limbo0x01/osm) is an open-source AI agent for bug bounty, pentesting and CTFs that runs in your terminal.

You give it a target and a task in plain words. It runs real commands, reads what comes back, and keeps going until it has proof or runs out of leads. It works with any model that can call tools: Claude, GPT, Gemini, OpenRouter, DeepSeek, Groq, or a local model through Ollama, llama.cpp or LM Studio. Claude Code can also guide it over MCP.

| | |
|---|---|
| **What it is** | AI bug bounty / pentest / CTF agent for the terminal |
| **Language** | Go, single binary |
| **Platform** | Linux (Kali, Ubuntu, Debian, Fedora, Arch) |
| **Models** | Any tool-calling model, hosted or local |
| **License** | MIT |
| **Author** | [Limbo0x01](https://github.com/Limbo0x01) |
| **First released** | December 21, 2026 |

## Why it's wild

- **It proves bugs instead of guessing.** The model does not decide what counts as a finding. osm checks the evidence itself:
  - **IDOR / broken access control:** one test account, or no account at all, gets a private value that belongs to another user.
  - **XSS:** the payload runs in a real browser and returns a value only osm knows.
  - **SSRF / XXE:** the target server calls a one-time address.
  - **SQL injection:** the page follows conditions osm makes true and false, or answers as late as osm tells it to.
  - **Command execution / SSTI:** the server multiplies two numbers osm picked, or waits as long as osm says.
  - **File reads:** `/etc/passwd` or `win.ini` comes back, and a made-up filename does not.
- **94 playbooks** for other bug classes (JWT, OAuth, request smuggling, race conditions, pwn, crypto and more), reported as leads for you to confirm.
- **Benchmarks the author published:** 104/104 on the XBOW validation benchmarks (over three passes) and 31/31 on Cybench, both with Claude Opus 5.6. With a 30B local model on practice apps it had never seen, it found 18 of 27 access bugs with 0 false positives.
- **Sandboxed and scope-locked.** Commands run in a bubblewrap jail, and the network stays off until you name a scope.
- **It learns.** After a win it can save a lesson and reuse it on the next hunt.
- **Browser view.** `/graph` opens the attack surface as a live graph, with findings, evidence and Allow / Deny prompts.

## Install

You need Linux, Git, and a model that supports tool calls (an API key, or a local model server).

```bash
git clone https://github.com/Limbo0x01/osm.git
cd osm/agent && ./setup.sh
```

`setup.sh` installs what is missing (Go, bubblewrap, passt, nftables), builds osm and puts it on your PATH. It is safe to run again.

Then start it inside a folder for your target:

```bash
mkdir -p ~/hunts/practice && cd ~/hunts/practice
osm
```

Connect a model once with `/connect` inside osm. If something looks wrong, `/doctor` checks the setup.

## Usage examples

**1. Hunt a local practice app from the chat**

```
practice                                  # name the workspace
/scope 127.0.0.1                          # what it may touch
/mode auto                                # ask before anything that changes data
find access-control bugs on http://127.0.0.1:8080
```

**2. Solve one CTF challenge without the chat**

```bash
osm -url http://127.0.0.1:8000 -desc "login bypass"
osm -dir ~/ctf/babyrev -desc "find the password" -cat rev -fmt 'flag{...}'
```

**3. Hunt access bugs with two test accounts**

```bash
osm -url https://app.example.test -scope app.example.test -accounts accounts.json
```

Add `-allow-changes` to let it prove write bugs by changing one harmless field and putting it back.

**4. Read-only look, no accounts yet**

```bash
osm -url https://app.example.test -scope app.example.test -look
```

Only sends GET requests and lists what looks wrong as leads.

**5. Recon and source review**

```bash
osm -recon example.test                   # map domains, networks and hosts from public sources
osm -review ~/src/plugin -desc "attacker: an ordinary member"
```

Inside the chat, `/findings` shows what osm proved with the evidence, and `/report` writes it up as Markdown, JSON or SARIF.

## Safety features

- Commands can only write to the work folder. Your home folder and API keys are hidden from them.
- Network access is off until you set a scope, and then only reaches that scope.
- `touch ~/.osm/KILL` stops every job within a second.
- Every call is logged in `~/.osm/runs`.

## Attribution

This repo is a **guide and quickstart**. It does not contain or redistribute osm's code.

All credit for osm goes to its author, **[Limbo0x01](https://github.com/Limbo0x01)**.

- Upstream repo: **https://github.com/Limbo0x01/osm**
- Manual: **https://github.com/Limbo0x01/osm/blob/main/.github/MANUAL.md**
- License: [MIT](https://github.com/Limbo0x01/osm/blob/main/LICENSE)

If you find it useful, go star the original repo.

## Disclaimer

_osm and this guide are shared for learning, authorized pentests, bug bounty programs and CTFs only. Only test systems you own or are authorized to test. Respect the law and each program's scope._

---

> Follow [@didi_xbt](https://x.com/didi_xbt) on X for more hacking and AI tool drops.
