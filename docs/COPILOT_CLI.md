# Copilot CLI Setup

Career-Ops supports GitHub Copilot CLI through the `.github/copilot-instructions.md` file, which Copilot CLI reads automatically when opened in this directory.

## Prerequisites

- [GitHub Copilot CLI](https://docs.github.com/en/copilot) installed and configured
- Node.js 18+ (for PDF generation and utility scripts)
- Playwright Chromium installed for PDF generation and reliable job verification
- (Optional) Go 1.21+ for the TUI dashboard

## Install

```bash
git clone https://github.com/lewis-mcgillion/career-ops.git
cd career-ops
npm install
npx playwright install chromium
```

## How It Works

Copilot CLI reads `.github/copilot-instructions.md` on every session, just like Claude Code reads `CLAUDE.md`. The instruction file contains:

- Mode routing (which mode file to load for each request type)
- Tool mapping (Claude tool names → Copilot CLI equivalents)
- Onboarding flow
- Data contract rules
- Ethical boundaries

No plugins, no extra infrastructure. The same mode files, scripts, and templates power both Claude Code and Copilot CLI.

## Recommended Prompts

Use natural language — Copilot CLI doesn't have slash commands like Claude Code:

| Instead of | Say |
|------------|-----|
| `/career-ops` | "What can career-ops do?" |
| `/career-ops scan` | "Scan my portals for new jobs" |
| `/career-ops pdf` | "Generate a tailored PDF for this role" |
| `/career-ops batch` | "Evaluate these 5 job URLs in parallel" |
| `/career-ops tracker` | "Show my application status" |
| `/career-ops apply` | "Help me fill this application form" |
| `/career-ops pipeline` | "Process my pending job URLs" |
| `/career-ops contacto` | "Draft a LinkedIn message for this recruiter" |
| `/career-ops deep` | "Research this company in depth" |
| Paste a JD or URL | Same — just paste it and the auto-pipeline runs |

## Skill Map

| Action | Source files |
|--------|-------------|
| Full auto-pipeline | `modes/_shared.md`, `modes/auto-pipeline.md` |
| Single evaluation | `modes/_shared.md`, `modes/oferta.md` |
| Compare offers | `modes/_shared.md`, `modes/ofertas.md` |
| Portal scanning | `modes/_shared.md`, `modes/scan.md` |
| PDF generation | `modes/_shared.md`, `modes/pdf.md`, `generate-pdf.mjs` |
| Batch evaluation | `modes/_shared.md`, `modes/batch.md` |
| Application form | `modes/_shared.md`, `modes/apply.md` |
| Process URL queue | `modes/_shared.md`, `modes/pipeline.md` |
| Outreach drafting | `modes/_shared.md`, `modes/contacto.md` |
| Company research | `modes/deep.md` |
| Training/cert eval | `modes/training.md` |
| Project eval | `modes/project.md` |
| Tracker status | `modes/tracker.md` |

## Behavioral Rules

- Treat raw JD text or a job URL as the full auto-pipeline path unless the user explicitly asks for evaluation only.
- Keep all personalization in `config/profile.yml`, `modes/_profile.md`, `article-digest.md`, or `portals.yml`.
- Never verify a job's live status with generic web fetch when browser tools are available.
- Never submit an application for the user.
- Never add new tracker rows directly to `data/applications.md`; use the TSV addition flow and `merge-tracker.mjs`.

## Verification

```bash
npm run verify
cd dashboard && go build ./...
```
