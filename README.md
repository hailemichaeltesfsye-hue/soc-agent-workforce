# FalconStream SOC — Agent Workforce

**Live App:** [https://soc-agent-workforce-2ltjjgpd7uuoyz3pnhpvcu.streamlit.app](https://soc-agent-workforce-2ltjjgpd7uuoyz3pnhpvcu.streamlit.app)

An AI-powered Security Operations Center (SOC) investigation pipeline that automates alert intake, triage, threat hunting, compliance review, and report generation with a mandatory **Human-In-The-Loop (HITL)** approval gate.

---

## How the Pipeline Works

When an alert enters the queue (such as a suspicious SSH login pattern), it flows through a 6-stage collaborative agent workflow visualized in the **Investigation Pipeline** view:

1. **SOC Manager (`Intake & Triage`)** — Receives incoming alerts, assigns initial case structure, and routes work across the pipeline.
2. **Alert Analyst (`Triage`)** — Evaluates alert context, filters noise, and classifies severity (such as `Critical` or `High`).
3. **Threat Hunter (`Hunt`)** — Checks indicators and IP reputation (via AbuseIPDB) to uncover supporting threat evidence.
4. **Compliance (`Review`)** — Reviews findings against security and compliance requirements before final action.
5. **Reporter (`Write`)** — Compiles the investigation summary, evidence trail, and recommended response steps into a structured report.
6. **Human Approval (`Review` / HITL)** — Pauses for final human analyst sign-off before closing or escalating the case.

---

## Dashboard Features (Streamlit UI)

- **Alert Queue Management:** Create new alerts (`+ New Alert`), refresh active cases, and filter cases by severity (`Critical`, `High`, etc.).
- **Live Team Collaboration Flow:** Interactive pipeline graph tracking where each active investigation sits across the six roles.
- **Structured Case Tabs:** Dedicated tabs to inspect the **Investigation**, **Evidence**, **Compliance**, and final **Report**.

---

## Local Setup & Running the UI

### 1. Configure Environment Variables

Copy `.env.example` to `.env` and fill in your credentials:

- `GROQ_API_KEY` — Required for LLM processing
- `ABUSEIPDB_API_KEY` — Required for IP reputation lookups
- `LANGCHAIN_TRACING_V2=true` — Required to stream execution traces to LangSmith

### 2. Run the SOC Analyst Portal

From the root of the repository, run:

```bash
uv run streamlit run src/soc_agent_workforce/app/streamlit_app.py
