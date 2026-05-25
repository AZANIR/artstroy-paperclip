---
schema: agentcompanies/v1
name: ArtStroy Blog Company
slug: artstroy
version: 1.0.0
license: MIT
authors:
  - name: Leonid Maievskyi
    github: AZANIR
goals:
  - Publish 2–4 high-quality technical articles per month on QA Automation, penetration testing, and programming
  - Maintain a 6-stage content pipeline (Writing → Code Review → Image Gen → Build/Test → Approval/PR → Publication)
  - All human-facing content in English; Ukrainian drafts are acceptable as input to the Translator
  - Every article must pass SEO/GEO validation (schema.org, OG tags, sitemap) before publication
  - No direct commits to master — all changes via feature branches and human-approved PRs
  - Cover images generated with Gemini (nano-banana-pro); AVIF format preferred
  - Site builds with Bun; TypeScript must pass astro check before any deploy
  - Deployment exclusively via GitHub Actions → SSH → Docker Compose on Hetzner
  - Track Plausible analytics weekly; use data to prioritize next article topics
  - Syndicate published articles to dev.to and Hashnode within 48 hours of publication
  - Run dependency audit and security headers check monthly; critical CVEs patched within 72 hours
  - All agents communicate via Paperclip issues + heartbeats only — no direct chat channels
  - Conventional Commits 1.0.0 enforced across all agents; merge to master requires human approval
---

# ArtStroy Blog Company

[ArtStroy News](https://artstroy.net) is a technical blog focused on QA Automation, penetration testing, programming, and IT topics. Built with Astro 5 (SSG), MDX content, React 19 interactive components, and deployed on Hetzner via Docker Compose.

This Paperclip company orchestrates the full lifecycle of the blog — from research and drafting to publication, syndication, and infrastructure maintenance — through a team of 14 AI agents organized in a hybrid CEO + 2-director structure.

## Team Structure

- **CEO** — Chief Editor & Operator (root orchestrator)
  - **Editor-in-Chief** — Content director; manages 7 content ICs
    - News Researcher, Writer, Translator, Editor, Publisher, Distribution Manager, Analytics Analyst
  - **CTO / Lead Engineer** — Engineering director; manages 5 engineering ICs
    - Frontend Engineer, Designer, QA / Code Reviewer, DevOps Engineer, Security Auditor

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Astro 5 (SSG) + MDX |
| UI | React 19, Tailwind 4, DaisyUI 5 |
| Search | Pagefind |
| Runtime | Bun |
| Deploy | GitHub Actions → SSH → Docker Compose on Hetzner |
| Analytics | Plausible |
| Image gen | Gemini 3 Pro (nano-banana-pro) |
