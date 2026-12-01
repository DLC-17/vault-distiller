# Vault Distiller

[![GitHub Release](https://img.shields.io/github/v/release/DLC-17/vault-distiller?color=purple)](https://github.com/DLC-17/vault-distiller/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Obsidian: >= 1.5.0](https://img.shields.io/badge/Obsidian-%3E%3D%201.5.0-705dcf.svg)](https://obsidian.md)
[![Ollama: Local & Offline](https://img.shields.io/badge/Ollama-100%25%20Offline-black.svg)](https://ollama.com)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20DLC--17-ff5e5b?logo=kofi&logoColor=white)](https://ko-fi.com/dlc17)

**Vault Distiller** is a local-first AI research assistant and knowledge organizer for [Obsidian](https://obsidian.md), powered by your local [Ollama](https://ollama.com) instance.

## The Problem

An Obsidian vault can collect notes faster than you can organize them. Useful ideas become buried in long documents, related notes stay disconnected, and extracting summaries, tasks, and consistent tags becomes repetitive manual work. Cloud-based AI tools also require sending note content to an external service.

**Vault Distiller brings that work into Obsidian:** chat with your notes, distill summaries and tasks, suggest links to existing notes, and organize your vault using a locally running language model. Core note processing works offline with Ollama installed and a model downloaded; optional web and paper retrieval requires network access and is controlled by a domain whitelist.

## System Architecture

```mermaid
flowchart TD
    subgraph Local["Your computer — Obsidian and local Ollama"]
        User["You"] --> UI["Obsidian plugin UI<br/>Chat Studio, commands, and review dialogs"]
        Vault[("Obsidian vault<br/>Markdown notes and metadata")]
        Vault --> Context["Vault context<br/>Active note, relevant notes, titles, tags, and folders"]
        UI --> Context
        Context --> AI["Ollama client<br/>Prompts and response parsing"]
        AI -->|"HTTP /api/chat"| Ollama["Local Ollama server<br/>Downloaded language model"]
        Ollama -->|"Generated response"| AI
        AI -->|"Markdown replies"| UI
        AI -->|"Structured distillation"| Mutator["Note updates<br/>Summaries, tasks, tags, and verified links"]
        Mutator -->|"Obsidian APIs"| Vault
        UI -->|"Insert, append, or save reply"| Vault
        UI --> Conflicts["Sync conflict scanner and merger"]
        Vault --> Conflicts
        Conflicts -->|"Merge notes; trash conflict copies"| Vault
        UI -->|"Optional web requests"| Web["Web fetcher<br/>Domain whitelist checks"]
        Web -->|"Retrieved source text"| AI
    end
    Web <-->|"HTTP — when web features are enabled"| Sources["External sources<br/>Articles, arXiv, and documentation"]
```

**Data flow:** the plugin gathers note context through Obsidian's APIs, sends prompts to your configured Ollama server, and displays replies or applies note updates. With Ollama running locally, AI inference stays on your computer. Web retrieval is a separate, optional path that contacts allowed external sources; disable **Enable Web Features** for offline-only use.

---

## Key Features

### 1. Interactive AI Chat Studio (Right Sidebar)
- **NotebookLM-Style Studio**: A dedicated right-sidebar chat panel rendered with native Obsidian markdown, syntax highlighting, callouts, and internal `[[wikilinks]]`.
- **Active Note Grounding**: Automatically grounds answers in the note you are currently editing. Toggle between note-grounded and vault-wide context with a single click.
- **Dual-Track Query Specificity Engine**:
  - *General Track*: Responds conversationally with intuitive explanations, analogies, and summaries for broad queries (*"What is the difference between sync and async?", "Brainstorm portfolio ideas"*).
  - *Specific Documentation Track*: When asking about syntax, APIs, configurations, or specific libraries (*"How do I configure schema resolvers in GraphQL?"*), the assistant automatically searches your vault documentation (`Computer Science/`, `#concept`, `#reference`) or official technical documentation to provide verified code examples with anti-hallucination constraints.
- **One-Click Actions**:
  - `Insert at Cursor`: Injects AI responses directly into your active note.
  - `Append to Note`: Appends the response to the bottom of the active note preceded by `---`.
  - `Save as Note`: Creates a clean, formatted `.md` file in your vault.
  - `Copy`: Copies formatted markdown to clipboard.

### 2. Autonomous Concept Discovery & Reference Primers
- Analyzes your notes and automatically detects novel tools, frameworks, and foundational concepts that lack dedicated notes in your vault.
- Synthesizes comprehensive **Reference Primers** containing:
  - Executive Overview
  - Core Principles & Architecture
  - **Quickstart Implementation Tutorial** (Setup, Configure, Implement, Run)
  - Practical Syntax & Working Code Boilerplate
  - Bidirectional cross-linking to your existing vault notes.

### 3. External Web & arXiv Paper Ingestion
- Paste any web article URL or arXiv research paper link (e.g. `https://arxiv.org/abs/1706.03762`) directly into the Chat Studio or run `/fetch <url>`.
- Automatically fetches and distills the paper or article into an executive abstract, core mechanisms, practical implications, and relevant vault wikilinks.

### 4. Smart Lossless Sync Conflict Resolver
- Automatically detects conflict files created by **Syncthing**, **Obsidian Sync**, Dropbox, or OneDrive (`.sync-conflict-YYYYMMDD-HHMMSS-DEVICE.md` or `(conflicted copy)`).
- Intelligently merges additions across devices:
  - **Checklists**: Unions checklist tasks (`- [ ]`), preserving completed state (`- [x]`) if checked on either device.
  - **Sections**: Unions unique paragraphs and bullet points under corresponding markdown headings.
  - **Relocated Matching**: Safely matches files even if one copy was relocated to a subfolder.
  - **Non-Destructive Cleanup**: Moves conflict files safely to Obsidian's `.trash` folder (`app.vault.trash(file, true)`).

### 5. Automated Distillation & Organization
- **Executive Summaries**: Places high-density `> [!abstract] Distilled Summary` callouts at the top of notes.
- **Task Extraction**: Extracts action items and unanswered questions into clean checklist tasks (`- [ ]`).
- **Hallucination-Proof Backlinks**: Recommends related notes strictly verified against real Markdown files in your vault.
- **Vault Taxonomy Tags**: Merges suggested tags with your existing vault tag taxonomy.
- **Sourced Title Renaming**: Standardizes social/video notes (e.g. `alex3danim_How_to_Animate_Lego_DbLsFBpvJeW.md` → `How to animate lego by alex3danim instagram.md`).
- **Bulk Processing**: Batch process folders or the entire vault with live progress logging and cancellation controls.

---

## Quickstart & Installation

### Prerequisites

1. Install and run [Ollama](https://ollama.com).
2. Pull a recommended lightweight model (optimized for speed and efficiency):
   ```bash
   # Meta's 3B model (recommended for fast, structured reasoning)
   ollama pull llama3.2:3b

   # Qwen 2.5 3B (strong technical and multilingual performance)
   ollama pull qwen2.5:3b
   ```

### Option A: Install via Obsidian Community Plugins (Recommended once approved)
1. Open **Settings** → **Community Plugins** in Obsidian.
2. Turn off **Restricted mode**.
3. Click **Browse** and search for **Vault Distiller**.
4. Click **Install**, then **Enable**.

### Option B: Install via BRAT (Beta Reviewers Auto-update Tester)
1. Install the [BRAT plugin](https://github.com/TfTHacker/obsidian42-brat) from Community Plugins.
2. In BRAT settings, click **Add Beta plugin**.
3. Enter repository: `DLC-17/vault-distiller`.
4. Click **Add Plugin** and enable **Vault Distiller**.

### Option C: Manual Installation
1. Download `main.js`, `manifest.json`, and `styles.css` from the [Latest Release](https://github.com/DLC-17/vault-distiller/releases).
2. Inside your Obsidian vault, navigate to `.obsidian/plugins/` and create a folder named `vault-distiller`.
3. Copy the 3 downloaded files into that folder.
4. In Obsidian, go to **Settings** → **Community Plugins** → **Reload plugins**, then toggle on **Vault Distiller**.

---

## Configuration

Open **Settings** → **Vault Distiller**:

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Ollama Server URL** | `http://127.0.0.1:11434` | The endpoint where your local Ollama server is running. |
| **Model Selection** | Dropdown | Automatically populated from your installed Ollama models via `/api/tags`. |
| **Temperature** | `0.2` | Lower values ensure deterministic, structured responses. |
| **Auto-Scan Sync Conflicts** | `true` | Checks for Syncthing/Obsidian Sync conflicts on vault startup. |
| **Default Concept Folder** | `Computer Science` | Folder where generated concept notes and technical primers are saved. |
| **Max Context Notes / Tags** | `50` / `50` | Number of existing notes and tags supplied to Ollama to guide backlink generation. |
| **Enable Web Features** | `true` | Toggle external web ingestion and online doc fetching completely on or off. |
| **Whitelisted Domains** | `wikipedia.org` | Whitelist policy for web fetching. Blocks outbound network calls to unlisted domains. |
| **Custom Documentation API URL** | *(Empty / Wikipedia)* | Alternative `{topic}` REST endpoint to fetch technical documentation summaries. |

---

## Command Reference

| Command | Action |
| :--- | :--- |
| `Vault Distiller: Open AI Chat Studio` | Opens the interactive Chat Studio in the right sidebar. |
| `Vault Distiller: Process Active Note` | Distills summary, extracts tasks, assigns tags, and suggests related notes. |
| `Vault Distiller: Research & Generate Concept Note...` | Opens modal to generate an in-depth reference primer for any technical topic. |
| `Vault Distiller: Bulk Organize Vault or Folder` | Batch organizes notes in a selected folder or the entire vault. |
| `Vault Distiller: Reformat Notes to Convention...` | Moves tags to the end preceded by `---` and cleans legacy markers. |
| `Vault Distiller: Scan & Merge Sync Conflicts...` | Scans for `.sync-conflict` files, displays diffs, and performs lossless smart merge. |

### Chat Studio Slash Commands
* `/condense` — Generate an executive summary and key takeaways from the active note.
* `/synthesize <topic>` — Synthesize knowledge across all vault notes mentioning the topic with `[[wikilinks]]`.
* `/doc <topic>` — Force strict documentation grounding on a specific library or syntax.
* `/generate <topic>` — Draft a full reference primer with step-by-step tutorial and code examples.
* `/format` — Reformat the active note to adhere to vault-distiller conventions.
* `/fetch <url>` — Ingest, analyze, and summarize an external web article or arXiv research paper (subject to domain whitelist).

---

## Network Access & Security Policy

### Why Network Access Is Needed
Vault Distiller is local-first, but includes optional on-demand knowledge retrieval features that make outbound HTTP requests:
1. **Authoritative Documentation Grounding (`/doc <topic>`)**: When querying specific technical frameworks or syntax where no local note exists in your vault, the assistant fetches a summary from the Wikipedia REST API (`en.wikipedia.org`) to ground Ollama's code generation against verified documentation.
2. **Explicit Web & Paper Ingestion (`/fetch <url>`)**: When you explicitly provide a URL in Chat Studio (e.g., an article or arXiv paper link), the plugin fetches and distills the external text into a structured vault note.

### Whitelist Security Policy
To guarantee privacy and protect against unexpected outbound traffic:
- **Strict Domain Whitelisting**: All external web calls pass through a domain whitelist. Any request to a domain not explicitly whitelisted is immediately blocked with an explanatory error notice.
- **Initial Whitelist**: Ships with `wikipedia.org` as the **only site whitelisted initially**.
- **User-Designated Sites**: To fetch articles or papers from additional sites (such as `arxiv.org`), you must explicitly add the target domain in **Settings → Vault Distiller → Whitelisted Domains**.
- **No Cloud AI / No Telemetry**: All LLM processing runs strictly on your local Ollama instance (`127.0.0.1`). Zero analytics, telemetry, or user data are ever collected or sent to remote servers.
- **Safe Vault Modification**: All file mutations operate strictly within your vault via Obsidian's official APIs (`app.fileManager.processFrontMatter`, `app.vault.process`, and `app.vault.trash`).

### Permissions & Data Handling
- **Vault Enumeration (`app.vault.getMarkdownFiles`, `getAllLoadedFiles`)**: Used exclusively to index existing note titles for halluncination-proof `[[wikilink]]` suggestions, locate `.sync-conflict` files, and discover vault folders. No file names or paths ever leave your local machine.
- **Clipboard Access**: Strictly write-only (`navigator.clipboard.writeText`). Invoked only when you explicitly click the "Copy" button on an AI response in Chat Studio. The plugin never reads from or monitors your clipboard.
- **Release Provenance**: All release assets (`main.js`, `manifest.json`, `styles.css`) include official GitHub artifact attestations signed via Sigstore, allowing cryptographic verification of build origin.

---

## Building from Source

```bash
# Clone the repository
git clone https://github.com/DLC-17/vault-distiller.git
cd vault-distiller

# Install dependencies
npm install

# Build for production
npm run build

# Development build with live watch
npm run dev
```

---

## Support & Donations

If you find Vault Distiller helpful for your research, studies, and note-taking workflow, consider supporting its continued development:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/dlc17)

Or visit [https://ko-fi.com/dlc17](https://ko-fi.com/dlc17). 

---

## License

This project is licensed under the [MIT License](LICENSE).
