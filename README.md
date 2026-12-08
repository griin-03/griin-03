<p align="center"><img src="assets/header.svg" width="100%" alt="Le Thanh Tung — Applied AI &amp; Full-Stack Systems Engineer" /></p>
<p align="center"><strong>Applied AI &amp; Full-Stack Systems Engineer</strong> · Hanoi, Vietnam (Onsite / Hybrid)</p>
<p align="center">Building end-to-end AI &amp; web products, then making their behavior bounded, measurable and recoverable.</p>
<p align="center">
  <a href="https://tungledev.id.vn">Portfolio</a> ·
  <a href="https://cvia.sunstudy.app/case-study.html">Carevia Case Study</a> ·
  <a href="https://s2g.io.vn">S2G Live</a> ·
  <a href="https://cna.io.vn/?demo=BaoVe_Cogni2026">CogniAssess Demo</a> ·
  <a href="https://www.linkedin.com/in/l%C3%AA-thanh-t%C3%B9ng-627956453/">LinkedIn</a>
</p>

Final-year IT student at **University of Transport and Communications (UTC), Vietnam** (expected graduation: **Feb 2027**) and participant in the **VinUni &amp; Vingroup Applied AI Training Program (Cohort 5)**.

I work across the full lifecycle of **production AI agents and user-facing web platforms**: tool-calling orchestration, deterministic policy guardrails, evaluation &amp; telemetry, full-stack Next.js/FastAPI engineering, and self-hosted Linux/VPS operations. I care about what happens *after* the demo — failover defects, prompt-injection surfaces, query bottlenecks, backup/restore drills, and honest scope boundaries for every metric.

---

### Selected Engineering Work &amp; Inspectable Code

| Project | Role &amp; Engineering Scope | Code &amp; Evidence |
| --- | --- | --- |
| **Carevia &amp; Carevia Lab** | **AI Systems &amp; Full-Stack Lead (Team P-033 · 337/521 commits)** + independent Reliability Lab. Team Gate 3 passed `50/50` safety (`150` runs), `37/37` numeric, `5`-user pilot (`64` visitors, `0/212` 14d errors). Independent Lab adds versioned `policy.yaml`, `ContextVar` telemetry, OpenAI→Gemini tool-history failover fix (`3/3` real-API recovery), `1,981` V2 regression scope (`110/110` dual-oracle golden) and `36`-table online SQLite backup/restore. | [Case study &amp; artifacts](https://cvia.sunstudy.app/case-study.html) · [Lab](https://cvia.sunstudy.app) · [Official repo](https://github.com/AI20K-Build-Phase-Cohort-5/P-033) |
| **S2G Study Together** | **Founder &amp; Full-Stack Engineer.** Real-time study community (`1,147` clean accounts, `30,720+` sessions, `37,793+` recorded hours as of 6 Dec 2026). Dedicated Express + Socket.IO engine with server-anchored timers, `60s` DB write buffers, and `98` MariaDB tables on a 24 GB Oracle ARM VPS. | [Timer core &amp; tests](https://github.com/griin-03/s2g-realtime-core) · [Live](https://s2g.io.vn) |
| **CogniAssess** | **Solo Full-Stack &amp; Applied AI.** Exam platform (`105` non-demo accounts, `51` exams, `1,200` questions). Light RAG exam authoring with verbatim source citations, zero-latency deterministic prompt-injection guardrails, role-scoped academic review, and server-side Python/OpenCV (`YuNet` + `YOLOX`) proctoring. | [Guardrails &amp; citation tests](https://github.com/griin-03/cogniassess-engineering) · [Demo](https://cna.io.vn/?demo=BaoVe_Cogni2026) |
| **Life of Study** | **Full-Stack &amp; Bot Developer.** Synchronized Discord bot + FastAPI/React dashboard (`370` tracked members, `2,737` voice-study hours, `171` pytest). Consolidated `35` sequential Supabase queries (`~24s`) down to `3` repeatable-read queries (`2.0–2.9s`) with transactional outbox sync. | [Live (`focus.sunstudy.app`)](https://focus.sunstudy.app) |
| **Prelynx &amp; OnlyGift** | **Full-Stack Developer.** Next.js + Drizzle + TiDB IELTS/SAT learning app (`prelynx`) and React + Express + Prisma digital-gift storefront with QR webhook reconciliation (`onlygift`). | [prelynx](https://github.com/griin-03/prelynx) · [onlygift](https://github.com/griin-03/onlygift) |

> **Attribution &amp; Scope Note:** Carevia Gate 3 and its pilot are four-person Team P-033 achievements; the Reliability Lab (`cvia.sunstudy.app`) is my independent engineering extension on top of that release. S2G, CogniAssess, Life of Study, Prelynx and OnlyGift are independently developed products. Public repositories contain sanitized/selected modules with runnable offline tests; production credentials and user PII are excluded.

<details>
<summary><strong>2-Minute Code Reviewer Guide (where to inspect real tests &amp; incidents)</strong></summary>

- **Real failover incident &amp; recovery (`400 → 200`):** See the [Carevia Case Study](https://cvia.sunstudy.app/case-study.html) for the OpenAI→Gemini `thought_signature` tool-history defect, fault-injection probe (`3/3` recovery), and offline vs. live eval scope separation.
- **Deterministic AI guardrails &amp; citation checks (TypeScript + offline tests):** [`griin-03/cogniassess-engineering`](https://github.com/griin-03/cogniassess-engineering)
- **Server-anchored real-time timer state machine (JS + deterministic tests):** [`griin-03/s2g-realtime-core`](https://github.com/griin-03/s2g-realtime-core)
- **Full-stack Next.js / Express application code:** [`griin-03/prelynx`](https://github.com/griin-03/prelynx) · [`griin-03/onlygift`](https://github.com/griin-03/onlygift)

</details>

---

### Applied AI Engineering Labs (VinUni &amp; Vingroup · Cohort 5)

Hands-on coursework complementing the production projects above. Original course starters and attribution are preserved in each repository ([full index &amp; reproduction notes](labs/README.md)).

| Lab | Engineering Focus | Scope |
| --- | --- | --- |
| [Day 22 · Post-Training RL](https://github.com/griin-03/K5-L3B-Track3-Day22-LeThanhTung-2A202603819-PostTrainingRL) | Post-training reinforcement learning workflows &amp; reward verification | Individual lab (Track 3) |
| [Day 21 · LoRA SFT (Qwen3-0.6B)](https://github.com/griin-03/K5-L3B-Track3-Day21-LeThanhTung-2A202603819-LoRASFT) | Parameter-efficient LoRA fine-tuning vs. base model evaluation | Individual lab (Track 3) |
| [Day 20 · Agent Evaluation](https://github.com/griin-03/K5-L3B-Track3-Day20-LeThanhTung-2A202603819-AdvancedAgentEvaluationAndBenchmarking/blob/main/report_individual.md) | Benchmark audit, harness/simulator attribution, reliability estimates &amp; frozen baselines | Individual lab; offline benchmark-lite |
| [Day 19 · Synthetic Dataset](https://github.com/justcoffeee/K5-L3B-Track3-DAY19-Aliba6-SyntheticDatasetLab/blob/main/TEAM.md) | Verifier-guided generation, filtering, rejection analysis &amp; preference pairs | Team lab (contribution in `TEAM.md`) |
| [Day 17 · Agent Knowledge Base](https://github.com/griin-03/K5-L3-Track3-DAY17-LeThanhTung-2A202603819-AgentKnowledgeBase/blob/main/REPORT.md) | Agentic retrieval, compiled wiki &amp; quality/latency/token trade-offs | Individual lab; 25-question benchmark |
| [Day 14 · Deployment &amp; Observability](https://github.com/griin-03/K5-L3B-DAY14-LeThanhTung-2A202603819-Deployment-Benchmark-Observability/blob/main/BENCHMARK_REPORT.md) | SLOs, tail latency, load tests, structured metrics &amp; tracing | Individual lab; mock LLM upstream |
| [Day 11 · Guardrails &amp; Red Team](https://github.com/griin-03/K5-L3B-DAY11-LeThanhTung-2A202603819-Guardrails-HITL-Responsible-AI/blob/main/outputs/lab_report.md) | Input/output checks, safe-vs-attack evaluation &amp; PII leak testing | Individual lab |

---

### Core Stack &amp; Engineering Principles

- **AI Systems &amp; Evaluation:** Tool-calling agents, RAG (`BM25 / FTS5`), YAML policy guardrails, JSON Schema validation, PII masking, multi-provider failover, `pytest`, fault injection, `RAGAS`, `OpenCV` (`YuNet / YOLOX`), LoRA SFT
- **Full-Stack &amp; Real-Time:** Python, FastAPI, TypeScript, Next.js, React, Node.js, Express, Socket.IO, Tailwind CSS
- **Data &amp; Operations:** PostgreSQL, MariaDB / MySQL, SQLite, TiDB, Prisma, Drizzle ORM, Linux, Nginx, `systemd`, Oracle Cloud ARM VPS, GitHub Actions

**Engineering habits:** Put deterministic checks around model output · Make state transitions and authorization explicit · Separate test snapshots from production guarantees · Keep runnable tests and architecture notes next to the code.

Open to **Applied AI &amp; Full-Stack Systems Engineering** roles (Internship / Full-time, Hanoi Onsite/Hybrid).  
Portfolio &amp; contact: **[tungledev.id.vn](https://tungledev.id.vn)** · `lethanhtung6803@gmail.com`
