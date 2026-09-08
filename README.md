<div align="center">

# Emmanuel King Christopher

### Creator of **NEKOVA** · Building **Devnity**
### Software Developer · Game Systems & Backend · Nigeria 🇳🇬

*Building the language the AI era deserves.*

[![NEKOVA](https://img.shields.io/badge/NEKOVA-Language-blueviolet?style=for-the-badge)](https://github.com/kinghenesey/NEKOVA)
[![PyPI](https://img.shields.io/pypi/v/nekova-lang?style=for-the-badge&color=blue)](https://pypi.org/project/nekova-lang)
[![Downloads](https://img.shields.io/pypi/dm/nekova-lang?style=for-the-badge&color=success)](https://pypi.org/project/nekova-lang)
[![License](https://img.shields.io/badge/License-BUSL--1.1-yellow?style=for-the-badge)](https://github.com/kinghenesey/NEKOVA/blob/main/LICENSE)

</div>

---

## Who I Am

I'm **Emmanuel King Christopher**, a software developer and student based in Nigeria. I'm the creator of **NEKOVA**, an AI-native programming language, and I'm currently building my second core project, **Devnity**.

I started NEKOVA shortly after I began learning to code, because I watched people around me drop out of programming when the tools got hard, and because every language I saw treated AI as something you import, not something the language actually speaks. NEKOVA is my answer to both problems: a language simple enough to teach with, and native enough to AI that there's no SDK standing between an idea and working code.

Alongside language design, I write game scripts and design game engine systems — I handle backend and systems architecture for games; frontend is not my area.

---

## 🌌 NEKOVA — AI-Native Programming Language

**Shipped and available now.** NEKOVA is live on PyPI and ready to install and use today.

NEKOVA is built on one belief: **AI should be a keyword, not a library.**

```nekova
# This is valid NEKOVA. No imports. No boilerplate. No setup.
let name = ask("What's your name? ")
remember "user" as name

let result = think "Write a short poem for {name}" as text
speak result

every 1 day:
    let mood = ask("How are you feeling today? ")
    think "Give {name} encouragement based on: {mood}" as text
```

### Why NEKOVA, and not the alternative

| Task | Everywhere else | NEKOVA |
|---|---|---|
| Call an AI model | `import anthropic` + client setup + parsing | `think "..." as text` |
| Text to speech | `import pyttsx3` + engine config | `speak "Hello"` |
| Scheduled jobs | `import schedule` + a run loop | `every 5 minutes:` |
| Image generation | `import openai` + request boilerplate | `imagine "a sunset"` |
| Data validation | `import pydantic` + a class | `shape User: name str` |
| Isolated/untrusted execution | No native language support | `sandbox strict:` |
| Built-in testing | `import pytest` | `test "it works": expect ...` |
| AI/network retries | Hand-rolled try/except loops | `retry 3 times with exponential backoff:` |
| Reusable prompts | String templates and f-strings | `prompt summarize(text, style="casual"):` |
| Transformation chains | Nested function calls | `data \|> parse() \|> filter() \|> sort()` |

Every row on the right is a language keyword. Every row on the left is a dependency you have to find, install, configure, and keep updated. That gap is the entire thesis of NEKOVA.

### What that looks like in practice

- **AI-native from the ground up** — `think`, `speak`, `listen`, `imagine`, `shape`, `watch`, `every` aren't stdlib functions, they're grammar.
- **Multi-provider AI, zero configuration** — Anthropic, OpenAI, and Gemini are auto-detected; switch providers without touching your code.
- **Reliability built in, not bolted on** — `retry`/`fallback` blocks, `observe` telemetry, and `mock think` for testing are first-class language constructs, not patterns you have to invent yourself.
- **A real database, a real web server, in the language itself** — SQLite and HTTP routing (`route`, `serve`) with no framework to learn first.
- **Security as a language feature** — `sandbox strict:` gives isolated, resource-limited execution of untrusted code, natively.
- **Self-hosting, in progress** — NEKOVA's own lexer is written in NEKOVA, verified token-for-token identical against the reference implementation, including tokenizing its own source.

### Install

```bash
pip install nekova-lang
nekova run myapp.nk
```

Licensed under **BUSL-1.1** — free for personal use, learning, and commercial products under $1M/year in revenue; converts to Apache 2.0 four years after each release.

---

## 🛠️ Devnity

My second core project, currently in active development. More details coming as it takes shape.

---

## ⚡ Where NEKOVA Is Headed

- **Agent-building as the easiest entry point in any language** — tool definitions with zero boilerplate, multi-agent composition as syntax, and safety limits (capability scoping, budgets, turn limits) as defaults.
- **Hallucination mitigation as a measurable, honest feature** — grounded citation-checking, verify-and-retry, and cross-model consensus, exposed as real signals a developer can act on.
- **Full self-hosting** — the parser and interpreter, written in NEKOVA itself, completing what the lexer already started.
- **An education layer** — because that's where NEKOVA came from, and it's staying part of where it's going.

Full technical roadmap, versioned and dated: **[ROADMAP.md →](https://github.com/kinghenesey/NEKOVA/blob/main/ROADMAP.md)**

---

## 🎮 Game Systems

I write game scripts and design engine-level systems — backend logic, game state, and systems architecture. I'm not a frontend/UI developer, and I focus my work where it plays to that strength.

---

## 🏆 Tech Events

I've participated in **Kaggle** competitions, **Major League Hacking** events, and local hackathons across Nigeria.

---

## 💻 Tech Stack

**Core:**
Python · NEKOVA (creator) · LLMs & AI application development

**Also work in:**
JavaScript · TypeScript · Java · SQL

**Technologies:**
React · Node.js · REST APIs · SQLite · Git · GitHub

---

## 📊 Stats

<p align="center">
<img height="170" src="https://github-readme-stats.vercel.app/api?username=kinghenesey&show_icons=true&theme=tokyonight&hide_border=true"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kinghenesey&layout=compact&theme=tokyonight&hide_border=true"/>
</p>

<p align="center">
<img src="https://streak-stats.demolab.com?user=kinghenesey&theme=tokyonight&hide_border=true"/>
</p>

<p align="center">
<img src="https://github-readme-activity-graph.vercel.app/graph?username=kinghenesey&theme=tokyo-night"/>
</p>

---

## 🤝 Work With Me

I'm open to **remote work**, and open to **relocating or traveling** for the right opportunity.

I'm interested in:
- Programming language design and compiler engineering
- Game backend systems, engine architecture, and game scripting
- AI-native developer tooling
- Building with AI / LLM application development
- Open source collaboration

**Get in touch:**
- 📧 Email: [emmanuelkingchris@gmail.com](mailto:emmanuelkingchris@gmail.com)
- 💼 LinkedIn: [emmanuel-christopher-1932943a4](https://www.linkedin.com/in/emmanuel-christopher-1932943a4)
- 🐙 GitHub: [@kinghenesey](https://github.com/kinghenesey)
- ✍️ Dev.to: [@kinghenesey](https://dev.to/kinghenesey)
- 𝕏 X: [@kinghenesey](https://x.com/kinghenesey)
- 💼 Fiverr: [@ekingchris](https://www.fiverr.com/ekingchris)

---

<div align="center">

> *"Great software begins with great tools. Great tools begin with great ideas."*

**Building NEKOVA. Building Devnity.**

⭐ Star [NEKOVA](https://github.com/kinghenesey/NEKOVA) if the idea resonates.

</div>
