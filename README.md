<p align="center">
  <img src="hero.jpg" alt="AVA - Adversarial Venture Audit" width="100%"/>
</p>

# AVA (Crucible)

> An adversarial venture-audit engine that stress-tests startups and investment opportunities using the Crucible diagnostic framework. Built for VCs, corporate development teams, and founders who want the truth before they commit capital.

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![Anthropic](https://img.shields.io/badge/Claude_API-191919?style=flat-square&logoColor=white)

---

## The Problem

Due diligence is slow, expensive, and biased. Investment committees rely on pitch decks designed to hide weaknesses. There is no standardised, adversarial stress-test that systematically probes a venture's real vulnerabilities before capital is deployed.

## The Solution

AVA applies the **Crucible Framework**, a multi-axis adversarial diagnostic that scores ventures across six threat personas:

| Persona | What It Tests |
|---------|---------------|
| **The Predator** | Can a well-funded competitor crush this venture? |
| **The Copycat** | How defensible is the IP/moat? |
| **The Saboteur** | What internal risks could implode the business? |
| **The Spectator** | Is anyone actually paying attention to this market? |
| **The Sentinel** | Regulatory and compliance exposure |
| **The Orchestrator** | Execution risk and team capability |

Each persona generates a **PIVOT, HOLD, or KILL** recommendation with supporting evidence.

---

## Key Features

- **Automated venture scoring** across 6 adversarial threat dimensions
- **AI-generated stress reports** using Claude for deep contextual analysis
- **Interactive threat matrix** with impact vs. likelihood heatmaps
- **Portfolio monitoring** dashboard for tracking multiple ventures
- **PDF export** of branded audit reports

---

## Architecture

```
Frontend (Next.js App Router)
    |-- Animated dashboard (Framer Motion)
    |-- Interactive threat matrix
    |-- Real-time scoring visualisations
    |
AI Engine
    |-- Anthropic Claude API (adversarial analysis)
    |-- Custom prompt chains per threat persona
    |-- Structured JSON output for scoring
    |
Data Layer
    |-- Supabase (PostgreSQL)
    |-- Venture profiles + audit history
```

---

## Design Philosophy

- Dark editorial aesthetic with crimson/red accent system
- Card-based modular layout
- Deliberate use of negative space and oversized typography
- Zero clutter. Every pixel earns its place.

---

**Built by [Aakash Arora](https://github.com/aakasharora15)**
