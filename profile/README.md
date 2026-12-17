<h1 align="center">Shiva-Vashi</h1>

<p align="center">
  Open-source tools where Sanskrit texts, local AI and everyday life meet.<br>
  Private by default · runs on your own machine · MIT licensed
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license">
  <a href="https://github.com/orgs/shiva-vashi/repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Forgs%2Fshiva-vashi&query=%24.public_repos&label=repos&color=blue" alt="Public repositories"></a>
</p>

---

## What we build

**Shiva-Vashi** builds practical software for two kinds of work that rarely share a toolbox: reading, preserving
and speaking Sanskrit and devotional texts, and running modern AI and data systems on your own hardware. Most
projects run fully offline with local models (Ollama, vLLM), and none of them needs a cloud account to try.

## Projects

### For practice and study

| Project | What it does | Stack |
|---|---|---|
| [**Prana**](https://github.com/shiva-vashi/Prana-App) | Free japa (mantra) counter for Android and iOS, with groups and insights. No ads, no account. | Kotlin Multiplatform, Compose |
| [**Phonetic Validator**](https://github.com/shiva-vashi/Phonetic-Validator) | Turns Sanskrit words into English respellings (`Bhairava` → `By-ruh-vuh`) so TTS voices say them right. | Python, Kokoro TTS, Ollama |
| [**LifePathIQ**](https://github.com/shiva-vashi/LifePathIQ) | Finance and wellness web app: compound growth, mortgages, portfolio, and the Bhagavad Gita with comments. | ASP.NET Core, Azure |

### For AI and data

| Project | What it does | Stack |
|---|---|---|
| [**Trinetra**](https://github.com/shiva-vashi/Trinetra) | RAG ingestion and retrieval: vector search with reranking, plus optional knowledge-graph traversal. | Python, PostgreSQL, Qdrant, Neo4j |
| [**Pdf Extractor**](https://github.com/shiva-vashi/Pdf-Extractor) | Extracts PDF books to per-page JSON; scores several extractors, OCR for Devanagari and IAST. | Python, PyMuPDF, Tesseract |
| [**Metrics-Nest**](https://github.com/shiva-vashi/Metrics-Nest) | The shared observability hub: every Shiva-Vashi app logs here, into one Elastic stack with per-app dashboards. | Elastic, Docker |

### For building software

| Project | What it does | Stack |
|---|---|---|
| [**ActionHub**](https://github.com/shiva-vashi/Project-ActionHub) | Self-hosted task portal: runs every onboarded repo's command-line tasks through one queue, with a web UI, console and API. | Python |
| [**Software Building Agent**](https://github.com/shiva-vashi/Software-Building-Agent) | Custom agent for GitHub Copilot and Claude Code that builds features through five agent teams with sign-off gates. | Prompts, agents |
| [**python-repo-template**](https://github.com/shiva-vashi/python-repo-template) | Template for Python 3.14 apps: layered config, tracking-ID logging, a queued task runner, full CI. | Python, uv, FastAPI |
| [**shared-workflows**](https://github.com/shiva-vashi/shared-workflows) | Reusable GitHub Actions workflows that every Shiva-Vashi repo calls for CI. | GitHub Actions |

## How they fit together

```mermaid
flowchart LR
    PDF["Scripture and book PDFs"] --> PE["Pdf Extractor<br/>clean text"]
    PE --> T["Trinetra<br/>search and RAG"]
    W["Sanskrit word lists"] --> PV["Phonetic Validator<br/>speakable Sanskrit"]
    TPL["python-repo-template"] -. "project skeleton" .-> T
    AH["ActionHub<br/>one task queue"] -. "runs CLI tasks" .-> PE & PV
    PE & T & PV & LP["LifePathIQ"] & PR["Prana"] & AH -. "logs (ECS)" .-> MN["Metrics-Nest<br/>one log stack, per-app dashboards"]
```

Every app writes Elastic Common Schema events, and **Metrics-Nest** collects them all into one Elasticsearch
and Kibana stack, with a dashboard set per app. **ActionHub** runs the command-line tasks of onboarded repos from
one queue, and **shared-workflows** gives every repo the same CI.

## Principles

- **Local first.** Your data and your models stay on your machine unless you choose otherwise.
- **Readable and tested.** Every repo has CI, a changelog and docs you can follow from a fresh clone.
- **Respect for the texts.** Sanskrit is spelled in IAST, sources are cited, and tools never rewrite scripture.

## Get involved

- ⭐ Star a project you find useful. It helps others find it.
- Look for [`good first issue`](https://github.com/search?q=org%3Ashiva-vashi+label%3A%22good+first+issue%22+state%3Aopen&type=issues) across the org.
- Ask questions, share ideas and follow announcements in [**Community Discussions**](https://github.com/shiva-vashi/Community/discussions).
- Read [CONTRIBUTING](https://github.com/shiva-vashi/.github/blob/main/CONTRIBUTING.md) and our
  [Code of Conduct](https://github.com/shiva-vashi/.github/blob/main/CODE_OF_CONDUCT.md).

<sub>Maintained by [@veerendrahari](https://github.com/veerendrahari).</sub>
