<div align="center">

# Emmanuel King Christopher

### Creator of the **NEKOVA Programming Language**
### Software Developer · Nigeria 🇳🇬

*"Building the next generation of AI-native software development."*

[![NEKOVA](https://img.shields.io/badge/NEKOVA-Language-blueviolet?style=for-the-badge)](https://github.com/kinghenesey/NEKOVA)
[![PyPI](https://img.shields.io/pypi/v/nekova-lang?style=for-the-badge&color=blue)](https://pypi.org/project/nekova-lang)
[![Tests](https://img.shields.io/badge/Tests-1226%20passing-brightgreen?style=for-the-badge)](https://github.com/kinghenesey/NEKOVA)
[![License](https://img.shields.io/badge/License-BUSL--1.1-yellow?style=for-the-badge)](https://github.com/kinghenesey/NEKOVA/blob/main/LICENSE)

</div>

---

## Who I Am

I'm **Emmanuel King Christopher**, a 21-year-old software developer from Nigeria and the creator of **NEKOVA** — an AI-native programming language I started building shortly after I started learning to code, in October 2025.

I didn't build NEKOVA to learn. I built it because I watched people drop out of programming because the tools were too hard — and because no existing language treated AI as a first-class citizen. Every language made you import AI as a library. I made it a keyword.

I believe the era of AI deserves a language built for it from the ground up.

---

## 🌌 NEKOVA — AI-Native Programming Language

NEKOVA is the world's first programming language where AI is **syntax**, not a library.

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

### What makes NEKOVA different

| Feature | Python | NEKOVA |
|---|---|---|
| AI calls | `import anthropic` + 10 lines | `think "..." as text` |
| Text to speech | `import pyttsx3` + setup | `speak "Hello"` |
| Scheduling | `import schedule` + boilerplate | `every 5 minutes:` |
| Image generation | `import openai` + 15 lines | `imagine "a sunset"` |
| Data validation | `import pydantic` + class | `shape User: name str` |
| Isolated execution | No native support | `sandbox strict:` |
| Built-in testing | `import pytest` | `test "it works": expect ...` |
| AI/network retries | Manual try/except loops | `retry 3 times with exponential backoff:` |
| Reusable prompts | String templates + f-strings | `prompt summarize(text, style="casual"):` |
| Transformation chains | Nested function calls | `data \|> parse() \|> filter() \|> sort()` |

### What's shipped

- **Complete pipeline** — Lexer → Parser (AST) → Interpreter, written from scratch
- **AI-native keywords** — `think`, `speak`, `listen`, `imagine`, `shape`, `watch`, `every`
- **`prompt` blocks** — named, composable, typed prompt definitions, called via `think` (Phase 21)
- **`retry` / `fallback`** — first-class resilience for AI and network calls, with configurable backoff (Phase 21)
- **`observe` telemetry, `mock think` in tests, `\|>` pipe operator** (Phase 22)
- **Multi-provider AI** — Anthropic, OpenAI, Gemini — auto-detected, no configuration
- **Built-in database** — SQLite native, accessible via the `database` stdlib module
- **Web server** — `route`, `serve` as language keywords
- **Class system** — inheritance, `self`, `init`, decorators, generators, typed tasks
- **Custom error types** — `error NetworkError: message str, code int`
- **Standard library written in NEKOVA** — `math.nk`, `string.nk`, `date.nk`, `file.nk`
- **NEKOVA Sandbox** — isolated execution, resource limits, violation tracking, security API
- **Self-hosting: lexer shipped** — the NEKOVA lexer is written in NEKOVA itself (`lexer.nk`), verified token-for-token identical to the Python reference lexer, including tokenizing its own 3,666-token source (Phase 20)
- **Formatter & checker** — `nekova fmt`, `nekova check`
- **Package manager** — `nekova install`, `nekova search`
- **REPL** — `nekova repl`
- **VS Code extension** — published on the marketplace, with a branded "NEKOVA Dark" color theme (green/white/grey — true red is reserved exclusively for errors, so diagnostics stay visually distinct from ordinary syntax), a custom `.nk` file icon, syntax highlighting, and 65 snippets
- **1,226 tests** — across 25 development phases, all passing

### Install

```bash
pip install nekova-lang
nekova run myapp.nk
```

Licensed under **BUSL-1.1** — free for personal use, learning, and commercial products under $1M/year in revenue; converts to Apache 2.0 four years after each release.

---

## 🗺️ Roadmap

| Phase | Status | What |
|---|---|---|
| 1–14 | ✅ Done | Core language, AI primitives, web, classes, packages |
| 15 | ✅ Done | Stability — `in`/`not in`, `//`, `range()`, slicing, builtins |
| 16 | ✅ Done | `speak`, `listen`, `every`, `test`/`expect`, `imagine`, `shape`, `watch` |
| 17 | ✅ Done | Decorators, typed tasks, custom error types |
| 18 | ✅ Done | Standard library written in NEKOVA |
| 19 | ✅ Done | NEKOVA Sandbox — isolated execution environment |
| 19b | ✅ Done | 38 bugs fixed, self-hosting blockers cleared |
| 20 | ✅ Done | **Self-hosting begins** — NEKOVA lexer written in NEKOVA, verified against the Python reference |
| 21 | ✅ Done | `prompt` blocks, `retry`/`fallback` |
| 22 | ✅ Done | `observe` telemetry, `mock think` in tests, `\|>` pipe operator |
| 23 | 🔄 Next | Correctness & Trust — accurate recursion errors, labeled mock AI responses, type-mismatch errors, near-miss variable suggestions, a real semver policy |
| 24 | 📋 Planned | Language completeness II — destructuring, optional types, enums, `const`, spread, named args |
| 25 | 📋 Planned | AI-native differentiators II — cost tracking, `think as <shape>`, `converse` blocks |
| 26 | 📋 Planned | Developer experience — Language Server Protocol, multi-error parser recovery |
| 26b | 📋 Planned | Education layer — `nekova learn`, `nekova explain`, classroom mode |
| 27 | 📋 Planned | NEKOVA parser written in NEKOVA — v2.0 milestone |
| 31 | 🎯 Goal | Full self-hosting — NEKOVA interpreter written in NEKOVA — v3.0 |

Phases 23–26b are scoped directly from external feedback on live use — see
[`ROADMAP.md`](https://github.com/kinghenesey/NEKOVA/blob/main/ROADMAP.md)
for full detail on each.

**Long term:** NEKOVA Game Engine, WASM compilation.

---

## 💻 Tech Stack

**Languages I work in:**
Python · JavaScript · TypeScript · Java · SQL · NEKOVA (creator)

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

## 🤝 Connect

I'm interested in:
- Programming language design and compiler engineering
- AI-native developer tooling
- Open source collaboration
- Backend systems and architecture

If you're building something interesting in AI, compilers, or developer tools — reach out.

---

<div align="center">

> *"Great software begins with great tools. Great tools begin with great ideas."*

**Building NEKOVA** — the language the AI era deserves.

⭐ Star [NEKOVA](https://github.com/kinghenesey/NEKOVA) if the idea resonates.

</div>
