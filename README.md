<div align="center">

# Monte Cristo

### End-to-End Call Center Intelligence — for healthcare

*The control room of a billion-dollar operation: from the moment the line rings to the words in the agent's ear.*

`HIPAA-Secured` · `No-LLM · Deterministic` · `RAG · CAG · DAG` · `Near-Real-Time`

</div>

---

Monte Cristo turns a healthcare AI call center into a measured, audited, executive-grade operation. It ingests the voice agent's data, classifies **every** call against a strict-containment doctrine, and presents the result two ways: a cinematic **CEO briefing** and a live, broadcast-style **race-control** view of operations as they happen.

It is built for a regulated environment. **No LLM is in the loop** — every narrative, trend readout, and summary is rule-built in-process, so no PHI (or anything derived from it) ever leaves the box.

## The experience

- **CEO Briefing** — a full-screen, multi-act morning briefing: containment rate + letter grade, a **16-second containment roll** that compresses the last 30 days into the present moment, hourly heatmap, transfer-reason intelligence, benchmark deltas, and a deterministic one-sentence summary.
- **Race Control (live)** — an F1-broadcast skin: a live containment ticker (session-best highlighting, gap readout, telemetry trace) and a live **timing tower** of in-flight calls (position, journey sectors, lap time, transfer/finish flags).
- **Operations intelligence** — peak simultaneous calls and peak transfers, plus a **cost model** comparing the AI agent against human agents (editable $/call and $/hour) with live savings totals.
- **Boot / health control room** — every subsystem boots inside a status ledger with real staged progress, explicit failure surfacing, and dropped-connection detection.
- **EllaViewer** — a native workstation client for drill-down to the session and full transcript.

## How it's built

- A faithful **strict-containment classification engine** — mutually-exclusive outcomes (contained, transferred, journey-failed, pre-journey, hang-up) computed per session.
- **Near-real-time ingestion** of the vendor's OData feed as a dependency-ordered **DAG**, with a fast incremental tick that keeps the live views fresh.
- **HIPAA posture**: workstation approval bound to IP + hostname, one-time temporary passwords with forced reset, and an immutable Postgres audit trail of every action, exportable as CSV.
- A built-in **RAG/CAG** knowledge base for the integration's endpoints.

## Integration roadmap — one call, three systems

| System | Role | Status |
|---|---|---|
| **RingCentral** | Telephony & the inbound line — every call captured at the source | On the roadmap |
| **Cognigy** | The AI voice agent & strict-containment engine | **● Live** |
| **Balto** | Real-time guidance in the human agent's ear after a transfer | On the roadmap |

---

<div align="center">

The source for Monte Cristo is private. This repository is a public description of the product.

</div>
