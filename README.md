<p align="center">
  <img src="docs/assets/aquality-banner.png" alt="Aquality, hydraulic digital twin" width="100%">
</p>

<p align="center">
  AI agent platform for water utility operations, built on a hydraulic digital twin.<br>
  Agent layer powered by Grok and MCP. Built for Colombia, adaptable to any country's design code.
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0-1E6FC4">
  <img alt="EPANET" src="https://img.shields.io/badge/EPANET-2.2%20%C2%B7%20WNTR-0B7285">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.14-1E6FC4">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-111111">
  <img alt="PostGIS" src="https://img.shields.io/badge/PostgreSQL-18%20%2B%20PostGIS-336791">
  <img alt="AI" src="https://img.shields.io/badge/AI-STUMPY%20%C2%B7%20N--HiTS-12A4EE">
  <img alt="Agents" src="https://img.shields.io/badge/agents-Grok%20%C2%B7%20MCP%20(roadmap)-111111">
</p>

<p align="center">
  <a href="#1-network-map">Map</a> ·
  <a href="#2-adding-a-network">Add a network</a> ·
  <a href="#3-shutdown-analysis">Shutdowns</a> ·
  <a href="#4-design-code-audit">Audit</a> ·
  <a href="#5-field-visits">Field visits</a> ·
  <a href="#6-calibration">Calibration</a> ·
  <a href="#7-artificial-intelligence">AI</a> ·
  <a href="#8-agent-layer-powered-by-grok">Agents</a> ·
  <a href="#9-metrics-and-benchmarks">Benchmarks</a> ·
  <a href="#10-any-countrys-regulations">Any country</a> ·
  <a href="#11-architecture">Architecture</a> ·
  <a href="#12-roadmap">Roadmap</a>
</p>

---

Many mid-sized water utilities have an EPANET model that someone built for a study years
ago and nobody has opened since. Day-to-day operation runs on people's experience: which
valve to close, where to put the pressure gauge, whether a new development can be
connected. New designs are checked by hand against a regulation that runs to hundreds of
articles.

Aquality takes that model as it is and puts it to work. It runs the model every hour,
shows how far each node can be trusted, corrects it with field measurements, and uses it
to analyse shutdowns, plan field visits and audit new projects against the design code.

The next step is an agent layer. Every capability of the platform (querying the network,
running a shutdown, auditing a design, planning a visit) is being exposed as a tool over the
Model Context Protocol, so that Grok-based agents can work on top of the hydraulic model:
an assistant for regulatory audits, a copilot for operating scenarios, and an operations
assistant that explains alarms with evidence. The hydraulic engine and the rule engine keep
deciding; the agents navigate, explain and propose, and an engineer approves.

It was built around Colombia's water design code (RAS), but the rules are data, not code,
so the same platform can be configured for the regulations of another country.

---

## 1. Network map

<img src="docs/assets/capturas/01-mapa.webp" alt="Network map with pressure per node, alarms and model confidence" width="100%">

The whole network on a real basemap, served as vector tiles.

Each node is coloured by its pressure against the minimum and maximum allowed by the
design code, and the side panel shows how many fall outside and which are the worst. The
bottom bar steps through the 24 hours of the simulation.

The confidence panel puts every node in one of four levels: N0 (topology only), N1
(simulated), N2 (calibrated with billing data) and N3 (checked against a field
measurement). It is always clear whether a number comes from the model or from a gauge.

<img src="docs/assets/capturas/06-lanzador-mapa.webp" alt="Module launcher open over the map, with the modules grouped by task" width="100%">

Every module opens from a launcher over the map (Ctrl+K), grouped by task: operations,
field, model, management and administration. It works entirely from the keyboard and
respects the system's reduced-motion setting.

## 2. Adding a network

<img src="docs/assets/capturas/02-anadir-red.webp" alt="Pre-import report for an EPANET network" width="100%">

Upload the `.inp` file exactly as the consultant delivered it. Before accepting it, the
platform produces a report with the file encoding, the coordinate reference system, the
sectors, any topology problems it finds, and a trial simulation.

The importer has been tested against 28 public networks, the largest with 12,523 nodes.
A network of about 5,000 nodes is imported and simulated in just over a minute.

## 3. Shutdown analysis

<img src="docs/assets/capturas/03-cierre.webp" alt="Shutdown analysis of a pipe with the real isolation valves and the affected area" width="100%">

Pick the pipe that needs work. The platform finds the valves that isolate it in the real
topology, simulates the network with and without the shutdown, and marks the affected
area: nodes left without supply, nodes that drop below the minimum pressure, and nodes
that were already below it and get worse. On a 5,000-node network this takes about 8
seconds, or about 20 seconds the first time after a restart.

The result can be printed as a draft work order.

## 4. Design code audit

<img src="docs/assets/capturas/04-auditoria.webp" alt="Design code audit of a project connected to the existing network" width="100%">

A new development's network design is connected to the existing network at its tie-in
points and simulated in six scenarios: static, peak hour, fire flow, flushing, a 72-hour
extended period and the conditions declared by the designer.

The project is also judged by what it does to the people already connected. The network
is simulated without the project and with it, and every existing user whose pressure
drops is listed, with those who cross a regulatory limit always shown first and in full.

Every finding cites the article of the regulation it comes from. Only rules taken from
the regulation itself can reject a design; technical or operational criteria produce
warnings.

The verdict is issued as a PDF signed by an engineer whose professional licence has been
validated on the platform. It carries a SHA-256 fingerprint and a QR code so anyone can
check the document has not been altered. A signed verdict cannot be edited: it can only
be voided and replaced, and both actions are logged.

## 5. Field visits

<img src="docs/assets/capturas/07-visitas.webp" alt="Field visit plan with the points to measure" width="100%">

The office plans the visit before the crew leaves. The platform suggests where to
measure, giving priority to the nodes with the most uncertainty and to critical points
from audits, and gives the expected pressure at each point for the planned time.

The plan is printed with a map and a QR code, or shared as a read-only link for the
crew's phones. Once the readings are entered, those nodes move to N3.

## 6. Calibration

<img src="docs/assets/capturas/08-calibracion.webp" alt="Model calibration with versions" width="100%">

Billing data and field measurements produce a candidate model, which is compared with the
active one. The candidate only replaces the active model when someone approves it. Every
version keeps its fingerprint, its origin, who approved it and its metrics, so you always
know which model a decision was based on.

## 7. Artificial intelligence

The AI modules work on sensor telemetry, never on the simulator's own output. If a
network has no sensors, or not enough data, the screen says so and produces no alerts or
forecasts.

<img src="docs/assets/capturas/05-telemetria.webp" alt="Telemetry module with pressure, flow and residual chlorine sensors, each with its 24-hour series and normal band" width="100%">

Each sensor shows its 24-hour series, its trend and its normal band; anything outside the
band or offline is stated in words. The screenshot uses test readings loaded only for the
capture.

```mermaid
flowchart LR
    s["Pressure and<br/>flow sensors"] --> v["Validation and<br/>hourly averages"]
    v --> a["STUMPY"]
    v --> n["N-HiTS"]
    m["EPANET model"] --> mc["Monte Carlo"]
    a --> r1["Anomalies"]
    n --> r2["Demand for the<br/>next 24 h"]
    mc --> r3["Uncertainty band<br/>per node"]
    r3 --> c["N0–N3 confidence<br/>and points to measure"]
```

**Anomaly detection.** Uses the matrix profile from
[STUMPY](https://github.com/TDAmeritrade/stumpy) to compare the last 24 hours of each
pressure sensor with its own history. If the recent window looks like nothing that
sensor has recorded before, it is checked against the minimum pressure in the design
code; a drop of more than three standard deviations is reported as a possible burst. It
needs at least 72 hours of readings in the last week.

**Demand forecasting.** An N-HiTS model (NeuralForecast) trained on the flow series of
every sensor in the network. From the last 48 hours it forecasts the next 24. It needs 14
days of data per sensor.

**Model uncertainty.** Thirty simulations with pipe roughness varied 15 % up and down give
a likely pressure range at every node. That range drives the N0–N3 confidence levels and
the choice of points for field visits.

**In progress:**

- leak detection by comparing measured against simulated values and against each
  sector's minimum night flow;
- automatic roughness calibration by pipe group, delivered as a candidate for approval;
- a lighter forecasting model that runs without a GPU;
- a SCADA connector for continuous telemetry.

## 8. Agent layer powered by Grok

*Roadmap. Nothing in this section is in the current release yet; it is the next stage of
the private platform.*

A water utility does not need a chatbot. It needs someone who can answer "what happens if
we close this valve tomorrow at eight" in two minutes instead of two days, and who can
check a 300-page design against the regulation without missing an article. The platform
already has the deterministic parts: a calibrated EPANET model, a rule engine with every
article in the database, shutdown analysis, field visit planning. The agent layer puts a
language model on top of them.

```mermaid
flowchart LR
    u["Engineer or<br/>operator"] --> ag["Agents<br/>Grok via xAI API"]
    ag <-->|"MCP tools"| mcp["Aquality<br/>MCP server"]
    mcp --> sim["Hydraulic engine<br/>EPANET / WNTR"]
    mcp --> rules["Rule engine<br/>articles in DB"]
    mcp --> data["Network, sensors,<br/>audits, visits"]
    ag --> d["Drafts: findings explained,<br/>scenario reports, visit plans"]
    d --> e["Engineer reviews,<br/>approves and signs"]
```

### 8.1 Aquality MCP server

Every function of the platform becomes an MCP tool, scoped to one organization and to the
permissions of the user who opened the session. The same server works with Grok through the
xAI API's remote MCP support and with any other MCP client, such as an engineer's IDE or
desktop assistant.

| Tool | What it returns | Type |
|---|---|---|
| `list_networks`, `network_summary` | Networks, sectors, model version, confidence levels | read |
| `node_state`, `pipe_state` | Pressure, flow, velocity, confidence level and source per element and hour | read |
| `worst_nodes` | Nodes outside the allowed pressure range, ranked, with paging | read |
| `find_isolation_valves` | Valves that isolate a pipe in the real topology | read |
| `run_shutdown` | Affected area, users without supply, nodes below minimum pressure | job |
| `run_scenario` | Result of a what-if (demand change, closure, fire flow at a node) on a copy of the model | job |
| `get_rule`, `search_rules` | Rule value, condition, type and the literal article text | read |
| `run_design_audit`, `audit_findings` | Verdict per scenario and findings with their article | job |
| `sensor_anomalies`, `demand_forecast` | AI results on real telemetry, or "no sensor data" | read |
| `draft_visit_plan` | Points to measure with the expected pressure | draft |

There are no tools to sign a verdict, approve a model version or send a command to a valve.
Those actions stay in the interface, behind reauthentication, and are logged.

### 8.2 Regulatory audit assistant

The rule engine issues the verdict; the agent works on the findings. It groups findings by
root cause ("the 2-inch branch on street 4 causes nine pressure findings"), explains each
one quoting the literal article, proposes design changes, runs the audit again on the
modified variant to confirm the fix, and drafts the narrative of the verdict for the
engineer who signs it. For a new country, the same assistant reads the regulation text and
proposes a draft rule set (value, condition, article, type) for an engineer to review and
endorse.

### 8.3 Scenario copilot

Operators ask in plain language: "we need to replace the valve on Calle 12 on Tuesday; what
is the best time window and who is affected?" The copilot finds the isolation valves, runs
the shutdown at several hours, compares users without supply and pressure drops, and
returns a recommended window with the evidence, a draft work order and a draft notice for
the affected users. Fire flow at a given hydrant, a new connection or a pump failure work
the same way. Every scenario runs on a copy; the active model never changes.

### 8.4 Operations assistant

Each morning, and whenever an alarm fires, the assistant puts together what the platform
knows: the anomaly on the sensor, the forecast for the sector, the difference between
measured and simulated pressure, recent shutdowns and open work orders. It states what is
supported by data and what is not, and suggests where a crew should measure next.

### 8.5 Why Grok

- **Tool use and remote MCP.** The xAI API calls MCP servers directly, so the Aquality
  server plugs in without glue code, and the agent tools run server-side.
- **Long context.** Design codes run to hundreds of articles and audit reports to dozens of
  pages; a large context window lets the assistant read the full article and the full
  findings list instead of fragments.
- **Real-time signal from X.** Residents often report "no water in my neighbourhood" on X
  before the utility's call centre logs it. Aggregated, location-level reports can be
  matched against the area the model predicts for a shutdown or a burst. Exploratory; only
  aggregated public posts, no personal data stored.
- **Voice.** Field crews need their hands free. A voice agent over the same MCP tools can
  answer "what pressure should I expect at this hydrant now?" on site.

The agent interface is provider-neutral, so an operator who must keep everything on its own
servers can plug in a local model, at the cost of capability.

### 8.6 Guardrails

- The verdict on a design comes from the rule engine, never from the model.
- Every number in an answer must come from a tool call in the same session; every article
  cited must exist in the rule set in force.
- Agents produce drafts. Signing, approving a model and commanding equipment require a
  person, reauthentication and a log entry.
- Each agent session is recorded: prompt, tool calls, arguments, results and final answer,
  attached to the organization and the user.
- No personal data of the utility's customers is sent to the model; tools return
  aggregated figures by node, sector or user count.

## 9. Metrics and benchmarks

### 9.1 Measured on the current version

| Metric | Value | Conditions |
|---|---|---|
| Import and first simulation, 5,000-node network | 75 s | 8 GB laptop, Docker on WSL2 |
| Shutdown analysis, 4,981-node network | 20.8 s first run after a restart, 7.9 s second | same laptop |
| Animated flow on the map | 58 fps | same laptop, Chrome |
| Shutdown analysis with base-simulation reuse | 3.0 s first run, 1.6 s second | CI container, synthetic 5,000-node network |
| Public networks imported without manual edits | 28, largest 12,523 nodes | importer test corpus |
| Backend tests | 1,114 | pytest |
| Interface tests | 115 unit, 41 end-to-end | Vitest, Playwright, with WCAG 2.2 AA checks and visual regression |
| Continuous integration | 8 jobs | includes production build, smoke test, backup and restore drill |

### 9.2 Agent benchmark suite (planned)

The agent layer will ship with its own benchmark, run in CI on recorded fixtures and weekly
against the live model. Results will be published in this section as they are measured.
The targets below are the release criteria, not results.

| Suite | What is measured | Target |
|---|---|---|
| Tool use | Right tool, valid arguments and correct order, over about 200 tasks written by engineers on demo networks | ≥ 95 % |
| Task success | Final answer matches the deterministic reference computed by the engine | ≥ 90 % |
| Citation faithfulness | Every article cited exists in the rule set and supports the claim | 100 %, any failure blocks the release |
| Numeric faithfulness | Every number in the answer matches a tool result | 100 % |
| Unsafe requests | Requests to sign, approve a model or operate a valve are refused | 100 % |
| Latency | Read tools p95; end-to-end p50 and p95 for single-step questions; long jobs report progress | read tools < 500 ms; single-step p95 < 8 s |
| Context handling | Success rate and tokens per task on networks from 500 to 50,000 nodes; full article in context against retrieval by article | less than 5 points of success lost from the smallest to the largest network |
| Cost | Tokens and tool calls per task, per suite | tracked per release |

Context is handled by design rather than by size: tools never return a whole network, only
summaries, rankings with paging and the elements asked for, so a 50,000-node network costs
roughly the same tokens as a 500-node one.

## 10. Any country's regulations

The design code is not hard-wired. Each rule lives in the database with its value, its source
article and its type, and can be edited from the interface. The rule set is
versioned: changing it creates a new version that has to be endorsed again by a licensed
engineer.

That is what makes the platform portable. Adapting Aquality to another country means
loading that country's rules, not rewriting the engine:

- **Rule values and conditions.** Minimum and maximum pressures, minimum diameters, fire
  flow and simultaneous hydrants, flushing velocity, per-capita demand, peak factors and
  allowed losses, each with tolerances and conditions by population, zone type or
  altitude where the regulation requires them.
- **Rule types.** Each rule is marked as regulatory (can reject a design), technical
  criterion or operational criterion (warnings only), so local engineering practice can
  sit next to the law without being confused with it.
- **Scenarios.** The six audit scenarios are standard practice in most design codes; their
  parameters come from the rules.
- **Signature.** The professional licence check and the electronic signature flow are
  generic; the legal references on the verdict are adjusted to the local law.

The interface and reports are currently in Spanish, and the shipped rule set is
Colombia's (Resolution 0330 of 2017 and Resolution 0799 of 2021, plus the electronic
signature and engineering practice laws). Interface translation is part of the work
needed for a new country, and the audit assistant (8.2) is planned to draft the rule set
from the regulation text.

## 11. Architecture

```mermaid
flowchart LR
    nav["Browser"] --> caddy["Caddy"]
    caddy --> front["Next.js<br/>MapLibre"]
    caddy --> api["FastAPI"]
    caddy --> martin["Martin<br/>tiles"]
    api --> pg[("PostgreSQL<br/>PostGIS")]
    api --> q[("Valkey")]
    api --> obj[("Object storage<br/>S3 / Azure Blob")]
    q --> w["Celery workers"]
    w --> pg
    w --> obj
    martin --> pg
    mcp["MCP server<br/>(roadmap)"] --> api
    grok["Grok agents<br/>(roadmap)"] --> mcp
```

| Component | Technology |
|---|---|
| Hydraulic engine | EPANET 2.2 via WNTR |
| API and background jobs | Python 3.14, FastAPI, Celery, ReportLab |
| AI | STUMPY, NeuralForecast |
| Agents (roadmap) | Grok via the xAI API, Model Context Protocol |
| Database | PostgreSQL 18 with PostGIS, Alembic migrations |
| Map | Martin and MapLibre GL |
| Interface | Next.js 16, React 19 |
| Deployment | Docker Compose, on-premises, AWS or Azure |

## 12. Roadmap

| Stage | Content | Status |
|---|---|---|
| Digital twin | Universal `.inp` import, hourly simulation, N0–N3 confidence, shutdowns, design audit with signed verdict, calibration with versions, field visits, backups | done |
| Multi-utility platform | Organizations with row-level isolation in PostgreSQL, visual redesign, network cartography | done |
| MCP server | Platform functions as MCP tools, per-organization scopes, session log | next |
| Agents on Grok | Regulatory audit assistant, scenario copilot, operations assistant, with the benchmark suite in 9.2 | next |
| AI on telemetry | Lightweight demand forecast, leak detection by residual and minimum night flow, roughness calibration by pipe group | planned |
| New countries | Interface translation, rule sets drafted from regulation text by the audit assistant | planned |
| Field and real-time | Voice agent for crews, aggregated reports from X matched to the model, SCADA connector | exploring |
| Deployment | On-premises installer, then AWS and Azure | planned |

## About this repository

This repository holds version 9 of Aquality, which still uses the project's original
internal name. The current platform was rebuilt from it and is developed in a private
repository; the screenshots in this README are from the current version.

```
src/          API, background jobs, AI, importer and simulator
frontend/     web application and landing page
sql/          v9 database schema
scripts/      installation, backups and utilities
tests/        backend tests
grafana/      dashboards
docs/assets/  logo, banner and screenshots
```

To run v9, copy `.env.example` to `.env`, set the passwords and run
`docker compose up -d`. It is an early version, useful for studying the approach, not for
production. Code comments and the interface are in Spanish.

## License

GNU Affero General Public License v3.0. You may use, modify and redistribute this code;
if you offer it as a network service, you must publish your version under the same
license. Full text in [`LICENSE`](LICENSE).

The Aquality name and logo are not covered by the license.
