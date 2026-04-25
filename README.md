<div align="center">

# ⬡ AEGIS
### Adaptive Engine for Governance Intelligence & Synthesis

*Democracy has a broken nervous system. AEGIS rebuilds it.*

[![Hackathon](https://img.shields.io/badge/Claude%20Builder%20Club-UMD%202026-blue?style=flat-square)](https://devpost.com)
[![Track](https://img.shields.io/badge/Track-Governance%20%26%20Accessibility-gold?style=flat-square)]()
[![Live Demo](https://img.shields.io/badge/Demo-Live-brightgreen?style=flat-square)](https://dan0003umd.github.io/aegis/aegis.html)

</div>

---

## The Problem

Democracy's feedback loops were designed for a world where information traveled by horse. Town halls, comment periods, and ballots are 200-year-old infrastructure.

The "argument layer" of modern democracy — social media, comment sections, public hearings — is optimized to surface **conflict** and bury **consensus**.

Research from Taiwan's vTaiwan experiment proved something extraordinary: when you remove the ability to argue and only let people express nuanced positions, **hidden consensus emerges.** People who think they fundamentally disagree actually agree on 60–70% of specifics. That agreement is real. It is just being buried.

**No one has built the tool that surfaces this hidden consensus at scale and delivers it as actionable intelligence to actual decision-makers. That is AEGIS.**

---

## What It Does

AEGIS is a 5-phase civic deliberation platform:

- Phase 0 — Setup: Paste any policy document. Enter API key (or type "demo").
- Phase 1 — Analysis: Claude breaks it into stakeholders, provisions, fault lines, and runs a bias audit.
- Phase 2 — Deliberation: 24 participants vote on 12 structured statements. D3.js force graph shows consensus forming in real time.
- Phase 3 — Synthesis: AI surfaces hidden consensus, genuine fault lines, and the Minimum Viable Compromise.
- Phase 4 — Brief: A Decision Intelligence Brief ready for actual decision-makers.

---

## The Core Insight

> "The argument layer of democracy actively hides the consensus that already exists."

AEGIS removes the argument layer. What is left is signal.

The live consensus topology map is the heart of the experience — a D3.js force-directed graph where nodes representing 24 participants drift toward each other when they agree. You **watch** consensus form in real time. Strangers from opposite clusters gravitating together on issues you thought were divisive. That visual tells the entire story.

---

## Architecture

Single file. Zero build step. Zero backend.

- aegis.html — entire app, CDN dependencies only
- README.md
- assets/

**Stack:** Vanilla JS, Claude AI (Anthropic), D3.js v7, Lucide Icons, Google Fonts (Instrument Serif + Inter), Demo Mode (no API key required)

**To run:** Open aegis.html via VS Code Live Server. Type "demo" as API key for full offline demo, or paste a real Anthropic/Gemini key.

---

## The Simulation Engine

23 participants across 5 stakeholder clusters with distinct voting probability profiles:

| Cluster | Size | Profile |
|---|---|---|
| Financially Concerned Students | 6 | Skeptical of fee increases, prioritize cost burden |
| Student Org Leaders | 5 | Support infrastructure investment, prioritize funding |
| First-Gen Students | 4 | Demand aid protection, prioritize equity |
| Faculty Representatives | 4 | Prioritize process, mixed on substance |
| Administration-Aligned | 4 | Support fee mechanism, prioritize facility quality |

Votes arrive via randomized setTimeout scheduling — creating genuine real-time deliberation activity.

---

## Responsible AI Design

The most dangerous version of this tool is one that manufactures consensus. Our safeguards are structural:

- Claude never writes deliberation statements — only synthesizes human votes
- All clustering is transparent — users see exactly which statements grouped them with whom
- Bias audit on every document — Claude flags loaded language before deliberation begins
- Epistemic humility built in — every Brief includes a "What the Data Cannot Tell You" section
- Human authority preserved — the Brief recommends next steps for human decision-makers, never replaces them

---

## Inspiration

- Dario Amodei's "Machines of Loving Grace" — AI as collaborator in civilizational progress
- vTaiwan / Pol.is — 80%+ government action rate on AI-facilitated deliberations
- The Collective Intelligence Project — structured deliberation as democracy's missing infrastructure

---

## What We Would Build Next

- Real authentication and persistent cross-device sessions
- Direct API integration with UMD Student Government Association
- College Park City Council public comment system integration
- Multi-language support (30% of UMD students speak a non-English primary language)
- Longitudinal impact tracking — does structured deliberation actually change decisions?

---

## The Demo

1. Open aegis.html via Live Server
2. Type "demo" as API key
3. Leave the pre-filled UMD fee resolution as-is
4. Click Analyze Policy
5. Watch Phase 2 — the consensus topology map is the moment

---

<div align="center">

Built at **Claude Builder Club Hackathon @ UMD** — April 2026

*"If you want to go fast, go alone. If you want to rebuild democracy's nervous system, go beyond dimensions."*

</div>
