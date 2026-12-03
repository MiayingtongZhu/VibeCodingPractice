# AI Career Bridge — AI-Powered Recruitment & Career Assistant

A dual-sided AI recruitment prototype built through **vibe coding**, designed to help candidates communicate their experience more clearly and help recruiters evaluate applicants with more transparent evidence.

### 🔗 Project Links
- **[Launch Live Demo](https://ai-career-bridge-sys-d2yw.bolt.host/)**
- **[Read the Full Project Design (PDF)](<AI-HR%20STAR%E6%9C%B1%E9%A2%96%E5%BD%A4%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3_Career%20Bridge.pdf>)**

> Demo availability depends on the external hosting service.

## Project Overview
AI Career Bridge addresses two challenges in early-career recruitment: candidates often struggle to translate experiences into professional, outcome-oriented language, while recruiters need more interpretable screening and matching results.

The prototype offers two workflows:

### 👩‍💻 Candidate Mode
- **STAR-based experience rewriting:** structures experience into Situation, Task, Action and Result.
- **Skill identification:** extracts relevant competency labels from experience.
- **Resume improvement guidance:** suggests stronger wording and prompts for quantifiable outcomes without inventing achievements.
- **Job description alignment:** compares candidate experience against target job requirements and highlights gaps.

### 🧑‍💼 Recruiter Mode
- **JD analysis:** breaks a job description into assessment dimensions.
- **Candidate comparison:** supports multi-dimensional scoring, adjustable weights and ranking.
- **Evidence grounding:** connects assessment points to original resume excerpts.
- **Risk probes:** generates interview follow-up questions to examine gaps or ambiguities.

## Technology & Workflow
- **Bolt.new:** vibe-coding development environment
- **React + Tailwind CSS:** frontend and responsive interface
- **Coze:** AI workflow orchestration and role-based routing
- **GPT-4o and Gemini:** models described in the project design
- **pdfjs-dist + mammoth:** client-side extraction of PDF and Word document text

## Iteration Highlights
1. **V1 — STAR rewriting:** added evidence-based constraints to reduce fabricated details.
2. **V2 — Two-sided experience:** introduced role-based routing for candidates and recruiters.
3. **V3 — Recruiter controls:** introduced adjustable evaluation weights and improved layout for longer AI outputs.

## 📄 Project Documentation
**[View the 7-page AI Career Bridge Design Document](<AI-HR%20STAR%E6%9C%B1%E9%A2%96%E5%BD%A4%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3_Career%20Bridge.pdf>)**

The document covers the problem diagnosis, product design, AI tool selection, prompt design, iteration log and evaluation.

## Project Status
This repository currently documents a **prototype and design case study**. The full implementation source code has not yet been added to this repository. Features above are described according to the project design document and should not be interpreted as independently benchmarked production capabilities.

---
*AI Career Bridge | Vibe Coding Practice*
