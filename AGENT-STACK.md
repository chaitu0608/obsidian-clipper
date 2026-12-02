# Obsidian Web Clipper in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [obsidianmd/obsidian-clipper](https://github.com/obsidianmd/obsidian-clipper) by Obsidian · License: MIT (see LICENSE).

**Layer:** Second Brain — An Obsidian wiki that AI agents write and keep tidy for you: you collect sources, they do the bookkeeping.

## What it is

A browser extension for Chrome, Firefox and Safari (macOS and iOS) that turns the page you are reading into a Markdown note in your vault, with templates, variables, highlights and filters.

## Its job in a swarm

The intake. Point its template at raw/ and every article you clip becomes a source for the next ingest.

## Install

```bash
Install "Obsidian Web Clipper" from the Chrome Web Store, Firefox Add-ons or the App Store
```

## Quick start

```bash
# In the extension settings:
# Vault: your vault    Default folder: raw
# Note name: {{title}}
# Then click the clipper on any article → Add to Obsidian
```

## Wiring it in, step by step

1. Install the extension for your browser.
2. Set the default folder to raw/.
3. Clip five articles.
4. Optional: set Obsidian’s attachment folder to raw/assets and download images.

## Works well with

- **LLM Wiki (Karpathy)** — An idea file: an AI builds and maintains a personal wiki from everything you save. ([mirror](https://github.com/chaitu0608/llm-wiki))
- **MarkItDown** — Turns PDF, Word, Excel, PowerPoint, HTML, images and audio into clean Markdown. ([mirror](https://github.com/chaitu0608/markitdown))

## Check it is connected

This is a library/protocol used inside your app; there is no machine-level check. The dashboard shows the mirror and upstream activity.

## Official documentation

https://help.obsidian.md/web-clipper
