### Sandipan Basak

AI and platform engineer in Bengaluru. I run AI agents on real work, measure what they get wrong, and build the systems they run on.

Founding engineer, the fifth person, at an AI startup automating logistics operations, since late 2025. What I've built there, newest first:

**Nov – Dec 2026**
- A document agent that asks a person instead of guessing, scored on unseen real cases by how often it's wrong without asking. In shadow runs since 10 December.
- Round one of a browser-agent benchmark: simulated web portals, a hidden task set fixed before testing, scoring by code, and three passing runs required. A teammate now extends it.
- A coordinator that runs my coding agents in parallel and checks every change for a week after it ships.
- A shared model gateway for the team's development and testing, with tracing and per-person daily spend caps.

**Sep – Oct 2026**
- An AI code reviewer, tested blind against real past bugs.
- Frame-by-frame audits of browser-agent session recordings, to catch values an agent reports but misread.
- With a teammate, one engine for vendor rate lookups, replacing separate integrations.
- The core of a tracking service, tested blind before launch and now live. Teammates extended it.
- An analysis of human review on production data: how often reviewers bypass or edit the AI's suggestions, by type and recipient.
- Moved the GPU document-parsing service (OCR and table structure) to new machines in about a week, behind a load balancer with a health watchdog.
- Led the company's infrastructure.

**Jul – Aug 2026**
- The company's first Kubernetes platform, a development environment for a 20+ service stack, built in about five days: Terraform, Helmfile, one generic chart, event-driven autoscaling. The production version was team work.
- AI merge checks every change to the main app must pass, reviewing async code, personal-data handling and typing. I built version one; the team extended them.
- A pre-registered A/B test of giving an agent a large set of written rules. It showed no gain, so the rules became a reference for people instead.
- Browser-agent groundwork for a teammate's ERP robot: running the browser in the same region as the site cut a test run from about 33 minutes to 5.

**Apr – Jun 2026**
- A pilot of document-grounded extraction: each value cites its source, a box on a PDF page or a span of the email, and an LLM judge that reads the whole source checks every citation.
- In the same pilot, browser automation that filed the extracted data into an ERP through its web UI: an LLM agent found the path once, then a recorded run replayed it.
- Led, and built most of, stateful extraction with compare-and-swap writes.
- Work on moving extraction from chained prompts to an orchestrator of sub-agents (OpenAI Agents SDK).
- An eval stack, built up from December: production replay, ground truth audited against the source documents, and a two-gate judge (value and grounding).

**Nov 2025 – Mar 2026**
- Led, and built most of, the rebuild of a single-tenant pipeline into one multi-tenant platform, with per-client databases and a human review step.
- Six-level priority queues on Redis, so work a person is waiting on jumps ahead of bulk jobs.
- Moved every model call to OpenAI's Responses API, and set up LiteLLM and Langfuse with a trace on every model call.

**How I work:** AI coding agents write much of my code. I set the goals and rules, run many sessions in parallel, and have a second model family attack my plans and larger changes before they reach the team. I answer for the result.

**Earlier:** Autonomize AI · Quizizz (now Wayground), full-stack engineer · VMware, Member of Technical Staff, building scripts and tools for vSphere (vCenter and ESXi) · Eximius Design, deep learning intern.

**Open source:** [a locale fix](https://github.com/ing-bank/lion/pull/619) merged into ing-bank/lion, March 2020.

**Tools:** Python, TypeScript, SQL · OpenAI Agents SDK, LangGraph, LiteLLM, Langfuse · Kubernetes, Terraform, Helm, Docker, GitHub Actions · PostgreSQL, Redis, Celery · Prometheus, Grafana, Loki · Playwright

B.Tech in computer science, VIT, 2019 · [LinkedIn](https://linkedin.com/in/sandipan-basak-exp)
