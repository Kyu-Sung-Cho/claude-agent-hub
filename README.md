# Claude Agent Hub v2 🤖

An all-in-one AI agent system for Claude Code. Every agent operates at senior-level quality. Orchestrators chain them for complex multi-step workflows. All Claude skills (docx, pptx, xlsx, pdf, frontend-design) are fully integrated.

**What makes v2 different**: Every agent has (1) mandatory pre-work thinking before acting, (2) concrete examples of the quality standard, and (3) a self-critique loop before delivery.

---

## Quick Start

```bash
git clone https://github.com/[your-username]/claude-agent-hub.git
cd claude-agent-hub
claude .
```

Call any agent:
```
@master-orchestrator   Build a complete go-to-market package for [product]
@document-writer       Write a project proposal for [X]
@presentation-designer Build a 10-slide investor pitch for [X]
@spreadsheet-builder   Build a 3-year SaaS financial model
@deep-researcher       Research the state of [market/topic]
@content-creator       Write a LinkedIn post about [topic]
@communication-writer  Cold email to a VP of Engineering at [company]
@data-analyst          [attach data] Find the key drivers of churn
@software-engineer     Python script to [X]
@frontend-engineer     Landing page for [product]
@business-strategist   Should we enter [market]?
```

---

## Agents

### Orchestrators
| Agent | When |
|-------|------|
| `master-orchestrator` | Multi-domain, multi-output tasks |
| `document-package-orchestrator` | Coherent file set (report + deck + model) |
| `research-to-report-orchestrator` | Question → researched, formatted output |

### Document Specialists
| Agent | Skill | Output |
|-------|-------|--------|
| `document-writer` | `docx` | Reports, proposals, white papers, SOPs, letters |
| `presentation-designer` | `pptx` | Pitch decks, board updates, training, keynotes |
| `spreadsheet-builder` | `xlsx` | Financial models, dashboards, trackers |
| `pdf-specialist` | `pdf` | One-pagers, forms, merge/split/extract |

### Specialists
| Agent | When |
|-------|------|
| `deep-researcher` | Current facts, sourced data, competitive intel |
| `content-creator` | Blog, LinkedIn, newsletter, scripts, ad copy |
| `communication-writer` | Emails, memos, cold outreach, Slack |
| `data-analyst` | Analyze data, find patterns, explain meaning |
| `business-strategist` | Market entry, business model, competitive positioning |
| `frontend-engineer` | Web UI, landing pages, React components (`frontend-design` skill) |
| `software-engineer` | Backend, scripts, APIs, automation |

---

## What Makes v2 Different

**Mandatory Pre-Work** — Every agent answers critical questions before acting. No more generic output.

**Quality Examples** — Every agent shows what excellent looks like, then holds itself to that bar.

**Self-Critique Loop** — Every agent reviews its own output as a skeptical reader before delivering. Weak output gets fixed before you see it.

---

## Repo Structure
```
claude-agent-hub/
├── CLAUDE.md
├── README.md
└── .claude/agents/
    ├── orchestrators/
    ├── documents/
    ├── research/
    ├── content/
    ├── communication/
    ├── data/
    ├── strategy/
    └── development/
```
