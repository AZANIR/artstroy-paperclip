# ArtStroy Blog — Paperclip Company

A [Paperclip](https://github.com/paperclipai/paperclip) company that automates the full lifecycle of [artstroy.net](https://artstroy.net) — a technical blog on QA Automation, penetration testing, and programming.

## Structure

```
artstroy-paperclip/
  COMPANY.md                    # Company manifest (agentcompanies/v1)
  .paperclip.yaml               # Paperclip config + env declarations
  agents/
    ceo/AGENTS.md               # CEO — Chief Editor & Operator
    editor-in-chief/AGENTS.md   # Content director
    cto/AGENTS.md               # Engineering director
    news-researcher/AGENTS.md
    writer/AGENTS.md
    translator/AGENTS.md
    editor/AGENTS.md
    publisher/AGENTS.md
    distribution-manager/AGENTS.md
    analytics-analyst/AGENTS.md
    frontend-engineer/AGENTS.md
    designer/AGENTS.md
    qa/AGENTS.md
    devops/AGENTS.md
    security-auditor/AGENTS.md
  skills/                       # 39 skill definitions
  images/
    org-chart.png               # 14-agent org chart
```

## Onboarding

```bash
npx paperclipai onboard --dry-run --company .
npx paperclipai onboard --company .
```

## Environment Variables

Declare values in your Paperclip instance secrets store (never commit). See `.paperclip.yaml` for the full list of required keys.

## Content Pipeline

```
User brief → CEO → Editor-in-Chief
                      ├── News Researcher (topic-brief)
                      ├── Writer (MDX draft in Ukrainian)
                      ├── Translator (EN version)
                      ├── Editor (peer review EN + UA)
                      ├── Publisher (post-publish: RSS, OG, sitemap, Lighthouse)
                      ├── Distribution Manager (dev.to, Hashnode, LinkedIn, newsletter)
                      └── Analytics Analyst (weekly traffic → topic priorities)

User brief → CEO → CTO
                      ├── Frontend Engineer (Astro/MDX/React)
                      ├── Designer (covers, inline images, OG)
                      ├── QA / Code Reviewer (Playwright, Pagefind, Lighthouse)
                      ├── DevOps Engineer (CI/CD, Hetzner, Docker, secrets)
                      └── Security Auditor (dep-vuln, secret-scan, OWASP headers)
```

## License

MIT — see [LICENSE](LICENSE)
