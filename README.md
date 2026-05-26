# AgentProof 🔍

[![Next.js](https://img.shields.io/badge/Next.js-15-black)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-blue)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen)](https://agentproof-phi.vercel.app)

**Reviewer-ready proof packs for AI builders.**

AgentProof is a local-first web app that helps grant applicants, hackathon builders, and model credit seekers turn messy AI workflow evidence into clear, reviewable proof. Instead of sending reviewers a pile of screenshots, chat logs, repo links, and deployment notes, AgentProof converts that material into a structured Markdown dossier and a copy-ready application answer.

---

## 🎯 Why This Matters

AI-assisted building is now common, but proof is still fragmented. Real work often lives across terminal logs, agent sessions, commits, screenshots, PRDs, and live demos. That makes strong projects look weaker than they are, because the reviewer has to reconstruct the story by hand.

**AgentProof solves that review gap.** It helps builders present:
- ✅ What they made
- ✅ How AI agents were used
- ✅ What evidence supports each claim
- ✅ Why the output is credible

---

## 🚀 Live Project

- **Live Demo:** https://agentproof-phi.vercel.app
- **Builder Tool:** https://agentproof-phi.vercel.app/builder
- **Examples:** https://agentproof-phi.vercel.app/examples
- **PRD:** https://agentproof-phi.vercel.app/PRD.md
- **Original Repo:** https://github.com/HakimIqbal/agentproof

---

## 📦 What AgentProof Generates

AgentProof transforms raw build evidence into reviewer-facing outputs.

### Input
- Project name, problem, users, impact
- GitHub repository and live demo links
- Agent tool and model series used
- Workflow summary and verification notes
- Evidence items: logs, screenshots, commits, demos, artifacts

### Output
- 📄 **Structured Markdown proof pack** for human reviewers
- 📝 **Concise grant-answer draft** within application length constraints
- 🔗 **Claim-to-evidence map** for audits, grants, and model-credit reviews

---

## ✨ MVP Capabilities

- ✅ Capture project profile with public proof links
- ✅ Record AI workflow details in reviewer-friendly format
- ✅ Add evidence entries with source and claim mapping
- ✅ Generate two modes:
  - **Proof Pack** — Comprehensive reviewer dossier
  - **Grant Answer** — Direct application copy
- ✅ Copy generated text instantly or download as Markdown
- ✅ Load Xiaomi MiMo-flavored sample to demonstrate workflow
- ✅ Run fully in browser — no login, database, or API key required

---

## 🔄 Product Flow

1. Open `/builder`
2. Enter project details and public links
3. Describe AI-assisted workflow and verification method
4. Add evidence items supporting main claims
5. Generate either reviewer proof pack or grant-answer draft
6. Copy or download final Markdown output

---

## 📄 Pages

| Route | Description |
|-------|-------------|
| `/` | Landing page and product overview |
| `/builder` | Interactive builder for proof packs and grant answers |
| `/examples` | Reviewer-facing examples and sample proof-pack gallery |
| `/PRD.md` | Public product requirements document |

---

## 👥 Who It's For

- 🎓 **Grant Applicants** — Builders applying to AI grants
- 🏆 **Hackathon Teams** — Teams using AI agents in delivery workflows
- 💻 **Open-Source Developers** — Developers needing stronger proof-of-work artifacts
- 👀 **Reviewers** — Evaluators wanting claims mapped to inspectable evidence
- 🌐 **Ecosystem Programs** — Programs evaluating real AI-assisted execution, not just ideas

---

## 🛠️ Tech Stack

- **Framework:** Next.js 15
- **UI Library:** React 19
- **Language:** TypeScript 5.7
- **Icons:** Lucide React
- **State Management:** Client-side state
- **Deployment:** Vercel
- **Package Manager:** pnpm 9.15.4

---

## 🚀 Quick Start

### Prerequisites
- Node.js 20.x
- pnpm (via corepack)

### Installation

```bash
# Enable corepack for pnpm
corepack enable

# Install dependencies
pnpm install

# Run development server
pnpm dev
```

Open `http://localhost:3000` in your browser.

### Production Build

```bash
pnpm build
pnpm start
```

---

## 📁 Project Structure

```text
app/                  Next.js routes
├── builder/          Interactive proof-pack builder
├── examples/         Example proof-pack gallery
lib/
└── generate-proof.ts Proof-pack and grant-answer generators
public/
└── examples/         Markdown samples
docs/                 Architecture and workflow notes
PRD.md                Product requirements
vercel.json           Deployment configuration
```

---

## 🎯 Current Scope

This is an MVP focused on fast proof creation.

### Current Limitations
- ❌ No authentication or team workspaces
- ❌ No persistent database
- ❌ No direct GitHub, billing, or screenshot ingestion APIs yet
- ❌ Markdown output first (not PDF or hosted review dashboards)

### Roadmap
- 🔜 GitHub API integration for automatic commit/PR evidence
- 🔜 Screenshot upload and hosting
- 🔜 PDF export
- 🔜 Team workspaces with authentication
- 🔜 Persistent storage for draft proof packs

---

## 📋 Good Evidence to Use

- ✅ Public GitHub repositories
- ✅ Live demo URLs
- ✅ Terminal logs
- ✅ Agent session summaries
- ✅ Screenshots of workflows or deployments
- ✅ Generated artifacts and exported Markdown

---

## 🔍 Why AgentProof Is Credible

This repository is not just a concept note. It includes:

- ✅ Public GitHub repository
- ✅ Live Vercel deployment
- ✅ Working builder flow
- ✅ Public example pages
- ✅ Shipped PRD
- ✅ Proof-oriented output generation logic

**The project itself was built through an AI-assisted workflow and then packaged as a tool for documenting AI-assisted work.**

---

## 📊 Status

AgentProof is **live and publicly reviewable**.

**Production Deployment:** https://agentproof-phi.vercel.app

---

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

MIT License - see [LICENSE](LICENSE) file for details

---

## 🙏 Acknowledgments

Built with modern web technologies and AI-assisted development workflows.

**Original Creator:** [@HakimIqbal](https://github.com/HakimIqbal)

---

**Version:** 0.1.0 | **Last Updated:** May 2026
