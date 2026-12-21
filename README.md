<div align="center">

<img src="assets/banner.svg" width="100%" alt="Paul Adu-Gyamfi — Applied AI and Systems Engineering" />

<br />

[![Portfolio](https://img.shields.io/badge/Portfolio-pauladugyamfi.com-0f172a?style=for-the-badge&logo=vercel&logoColor=white)](https://www.pauladugyamfi.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Paul%20Adu--Gyamfi-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/paul-adu-gyamfi/)
[![Email](https://img.shields.io/badge/Email-pjadu7%40gmail.com-1e293b?style=for-the-badge&logo=gmail&logoColor=38bdf8)](mailto:pjadu7@gmail.com)

</div>

<!-- ## Start here
**[Project Name](https://github.com/PaulAduGyamfi/repo)**: one-line description.
metric {before → after} with key technique · key guardrail · eval gate in CI · [live demo](url) · [2-min video](url)
-->

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/PaulAduGyamfi/northstar">northstar</a></h3>
      <p>
        <a href="https://github.com/PaulAduGyamfi/northstar/actions/workflows/checks.yml"><img src="https://github.com/PaulAduGyamfi/northstar/actions/workflows/checks.yml/badge.svg" alt="northstar CI" /></a>
        <img src="https://img.shields.io/badge/ADRs-101-6366f1?style=flat-square" alt="101 ADRs" />
        <img src="https://img.shields.io/badge/Architecture-Local--First-0ea5e9?style=flat-square" alt="Local-First" />
      </p>
      <p>Local-first AI job-search workspace unifying ATS board polling, Gmail alert intake, citation-checked resume tailoring, and guarded form submission.</p>
      <ul>
        <li><strong>Durable &amp; safe:</strong> Temporal workflows, append-only PostgreSQL event log, approval gates with 2-min undo</li>
        <li><strong>Verified AI:</strong> hash-locked prompts, CI replay evals, Playwright checking proxy &amp; Chrome extension</li>
      </ul>
      <p><code>TypeScript</code> <code>Next.js</code> <code>PostgreSQL</code> <code>Temporal</code> <code>Playwright</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/PaulAduGyamfi/scripture-challenge">scripture-challenge</a></h3>
      <p>
        <a href="https://github.com/PaulAduGyamfi/scripture-challenge/actions/workflows/test.yml"><img src="https://github.com/PaulAduGyamfi/scripture-challenge/actions/workflows/test.yml/badge.svg" alt="scripture-challenge CI" /></a>
        <img src="https://img.shields.io/badge/Status-In%20Production-10b981?style=flat-square" alt="In Production" />
      </p>
      <p>Daily interactive Bible-verse game running in a real church WhatsApp group since Oct 2026—deterministic scoring with Claude for hints and messy-guess parsing.</p>
      <ul>
        <li><strong>Live usage:</strong> 44 active members, ~40 messages/day (peak 112), 7 automated daily posts</li>
        <li><strong>Operable:</strong> Google Sheets CMS, offline-mocked test suite, CI auto-deploys &amp; 30-day state backups</li>
      </ul>
      <p><code>TypeScript</code> <code>Node.js</code> <code>Claude</code> <code>WhatsApp</code> <code>GitHub Actions</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/PaulAduGyamfi/fde-portfolio">fde-portfolio</a> <small>(CaseFlow)</small></h3>
      <p>
        <a href="https://github.com/PaulAduGyamfi/fde-portfolio/actions/workflows/ci.yml"><img src="https://github.com/PaulAduGyamfi/fde-portfolio/actions/workflows/ci.yml/badge.svg" alt="fde-portfolio CI" /></a>
        <img src="https://img.shields.io/badge/Eval%20Gate-CI%20Enforced-8b5cf6?style=flat-square" alt="CI Eval Gate" />
      </p>
      <p>AI-assisted support triage built on a deterministic FastAPI + Pydantic spine—models fill narrow extraction/drafting gaps and never auto-send.</p>
      <ul>
        <li><strong>Measured:</strong> 20-case golden eval wired as a CI merge gate (100% account ID · 80% intent · 75% urgency/review)</li>
        <li><strong>Hardened:</strong> classified retries with full jitter, read-before-draft investigator &amp; request-ID tracing</li>
      </ul>
      <p><code>Python</code> <code>FastAPI</code> <code>Pydantic</code> <code>Pytest</code> <code>Docker</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/PaulAduGyamfi/fde-kit">fde-kit</a></h3>
      <p>
        <a href="https://github.com/PaulAduGyamfi/fde-kit/actions/workflows/ci.yml"><img src="https://github.com/PaulAduGyamfi/fde-kit/actions/workflows/ci.yml/badge.svg" alt="fde-kit CI" /></a>
        <img src="https://img.shields.io/badge/Package-Shared%20Library-38bdf8?style=flat-square" alt="Shared Library" />
      </p>
      <p>Thin async Python LLM adapter over Anthropic and OpenAI shared across projects via pinned Git tags—no framework lock-in.</p>
      <ul>
        <li><strong>Production primitives:</strong> retries, per-call USD cost tracking, and JSONL call telemetry</li>
        <li><strong>Empirical rigor:</strong> ADRs + lab benchmarks on prompt design, variance, streaming TTFT &amp; structured-output repair</li>
      </ul>
      <p><code>Python 3.13</code> <code>Anthropic</code> <code>OpenAI</code> <code>httpx</code> <code>uv</code></p>
    </td>
  </tr>
</table>

---

## How I Build AI Systems

```mermaid
flowchart LR
    A["1. Deterministic Spine<br/>Validation · Auth · State"] --> B["2. Bounded LLM Call<br/>Typed Schema · Retries"]
    B --> C["3. CI Eval Gate<br/>Golden Sets · Variance"]
    C --> D["4. Human-in-the-Loop<br/>Drafts · Undo · Audit Trail"]

    style A fill:#0f172a,stroke:#38bdf8,color:#f8fafc
    style B fill:#0f172a,stroke:#818cf8,color:#f8fafc
    style C fill:#0f172a,stroke:#a78bfa,color:#f8fafc
    style D fill:#0f172a,stroke:#34d399,color:#f8fafc
```

> **Evals before features** · **core logic written by hand** · **decisions recorded as ADRs** · **everything deployed**

<details>
<summary><strong>Deep dives — ADRs, evals &amp; engineering notes</strong></summary>
<br />

- **[101 Architecture Decision Records (`northstar`)](https://github.com/PaulAduGyamfi/northstar/tree/main/docs/adr)** — durable workflows, safe headless sending, no background scraping, and unified evidence formats
- **[LLM Lab Notes (`fde-kit`)](https://github.com/PaulAduGyamfi/fde-kit/blob/main/labs/LABS.md)** — controlled benchmarks on prompt A–D accuracy/cost, sampling variance, streaming TTFT, and why retry-on-validation can cause silent hallucination
- **[ADR: Own a Thin LLM Adapter (`fde-kit`)](https://github.com/PaulAduGyamfi/fde-kit/blob/main/docs/adr/0001-own-thin-llm-adapter.md)** — why owning a thin async wrapper beats heavy orchestration frameworks
- **[Engineering Proof Ledger (`fde-portfolio`)](https://github.com/PaulAduGyamfi/fde-portfolio/blob/main/PORTFOLIO.md)** — commit-backed log of hypotheses tested, regressions isolated, and CI eval gates

</details>

---

## Core Stack

| Area | Technologies |
|---|---|
| **AI & Evals** | ![Anthropic](https://img.shields.io/badge/Anthropic%20Claude-191919?style=flat-square&logo=anthropic&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![Evals](https://img.shields.io/badge/CI%20Eval%20Gates-6366f1?style=flat-square) ![RAG](https://img.shields.io/badge/RAG%20%26%20Agents-0ea5e9?style=flat-square) |
| **Backend & Web** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Temporal](https://img.shields.io/badge/Temporal-141414?style=flat-square&logo=temporal&logoColor=white) |
| **Infra & Testing** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white) |

---

## Experience

| Organization | Role |
|---|---|
| **Mastercard** | Software Engineer II *(prev. Software Engineer Intern)* |
| **Inguo.io, Inc.** | Software Engineer Intern |
| **Stony Brook University** *(Dept. of Communication & Marketing)* | Software Engineer Intern |
