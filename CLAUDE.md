# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Wayak is an agentic data and automation platform. This repo contains the documentation site, built on [Mintlify](https://mintlify.com). Pages are MDX files with YAML frontmatter. Site configuration lives in `docs.json`.

## Commands

- `mint dev` — Local preview at http://localhost:3000 (auto-reloads on file changes)
- `mint dev --port <number>` — Run on a custom port
- `mint broken-links` — Validate all internal/external links
- `mint update` — Update the CLI to match the production Mintlify version

**Prerequisites:** Node.js v19+, Mintlify CLI (`npm i -g mint`)

## Architecture

- **`docs.json`** — Central config: navigation structure, theme, colors, logos. All page routing is defined here under `navigation.tabs[].groups[].pages`.
- **`index.mdx`** — Landing page
- **`quickstart.mdx`** — Getting started guide
- **`concepts/`** — Core platform concepts (data sources, knowledge spaces, semantic layer)
- **`logo/`** — Wayak logos: `emblem.png` (icon), `logo_main_black.png` (light mode), `logo_main_white.png` (dark mode)

## Theme

Black and white, Palantir-inspired. Dark mode is the default. The `quill` Mintlify theme is used.

## Adding a New Page

1. Create an `.mdx` file with YAML frontmatter (`title`, `description`)
2. Register the page path in `docs.json` under the appropriate `navigation` group

## Wayak Platform Concepts

- **Data sources** — Databases, APIs, and file uploads (lakehouse) that provide structured data
- **Knowledge spaces** — Unstructured document uploads with RAG indexing + full document access
- **Semantic layer** — Business logic definitions that teach AI how to navigate data (metrics, relationships, terminology)

## Terminology

- Use "data source" not "connector" or "integration"
- Use "knowledge space" not "document store" or "file repository"
- Use "semantic layer" not "business logic layer" or "metadata layer"
- Use "agent" not "chatbot" or "AI assistant"
- Use "lakehouse" for the built-in file storage

## Writing Conventions

- Use active voice and second person ("you")
- Sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths
- One idea per sentence
- Focus on quickstart tutorials and concepts, not deep technical/API documentation
