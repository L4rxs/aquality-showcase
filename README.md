<p align="center">
  <img src="docs/assets/aquality-banner.png" alt="Aquality, hydraulic digital twin" width="100%">
</p>

<p align="center">
  Hydraulic digital twin for water utilities. Built for Colombia, adaptable to any country's design code.
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0-1E6FC4">
  <img alt="EPANET" src="https://img.shields.io/badge/EPANET-2.2%20%C2%B7%20WNTR-0B7285">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.14-1E6FC4">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-111111">
  <img alt="PostGIS" src="https://img.shields.io/badge/PostgreSQL-18%20%2B%20PostGIS-336791">
  <img alt="AI" src="https://img.shields.io/badge/AI-STUMPY%20%C2%B7%20N--HiTS-12A4EE">
</p>

<p align="center">
  <a href="#1-network-map">Map</a> ·
  <a href="#2-adding-a-network">Add a network</a> ·
  <a href="#3-shutdown-analysis">Shutdowns</a> ·
  <a href="#4-design-code-audit">Audit</a> ·
  <a href="#5-field-visits">Field visits</a> ·
  <a href="#6-calibration">Calibration</a> ·
  <a href="#7-artificial-intelligence">AI</a> ·
  <a href="#8-any-countrys-regulations">Any country</a> ·
  <a href="#9-architecture">Architecture</a>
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

It was built around Colombia's water design code (RAS), but the rules are data, not code,
so the same platform can be configured for the regulations of another country.

---

## 1. Network map

<img src="docs/assets/capturas/01-mapa.png" alt="Network map with pressure per node, alarms and model confidence" width="100%">

The whole network on a real basemap, served as vector tiles.

Each node is coloured by its pressure against the minimum and maximum allowed by the
design code, and the side panel shows how many fall outside and which are the worst. The
bottom bar steps through the 24 hours of the simulation.

The confidence panel puts every node in one of four levels: N0 (topology only), N1
(simulated), N2 (calibrated with billing data) and N3 (checked against a field
measurement). It is always clear whether a number comes from the model or from a gauge.

## 2. Adding a network

<img src="docs/assets/capturas/02-anadir-red.png" alt="Pre-import report for an EPANET network" width="100%">

Upload the `.inp` file exactly as the consultant delivered it. Before accepting it, the
platform produces a report with the file encoding, the coordinate reference system, the
sectors, any topology problems it finds, and a trial simulation.

The importer has been tested against 28 public networks, the largest with 12,523 nodes.
A network of about 5,000 nodes is imported and simulated in just over a minute.

## 3. Shutdown analysis

<img src="docs/assets/capturas/03-cierre.png" alt="Shutdown analysis of a pipe with the real isolation valves and the affected area" width="100%">

Pick the pipe that needs work. The platform finds the valves that isolate it in the real
topology, simulates the network with and without the shutdown, and marks the affected
area: nodes left without supply, nodes that drop below the minimum pressure, and nodes
that were already below it and get worse. On a 5,000-node network this takes about 15
seconds.

The result can be printed as a draft work order.

## 4. Design code audit

<img src="docs/assets/capturas/04-auditoria.png" alt="Design code audit of a project connected to the existing network" width="100%">

A new development's network design is connected to the existing network at its tie-in
points and simulated in six scenarios: static, peak hour, fire flow, flushing, a 72-hour
extended period and the conditions declared by the designer.

Every finding cites the article of the regulation it comes from. Only rules taken from
the regulation itself can reject a design; technical or operational criteria produce
warnings.

The verdict is issued as a PDF signed by an engineer whose professional licence has been
validated on the platform. It carries a SHA-256 fingerprint and a QR code so anyone can
check the document has not been altered. A signed verdict cannot be edited: it can only
be voided and replaced, and both actions are logged.

## 5. Field visits

<img src="docs/assets/capturas/07-visitas.png" alt="Field visit plan with the points to measure" width="100%">

The office plans the visit before the crew leaves. The platform suggests where to
measure, giving priority to the nodes with the most uncertainty and to critical points
from audits, and gives the expected pressure at each point for the planned time.

The plan is printed with a map and a QR code, or shared as a read-only link for the
crew's phones. Once the readings are entered, those nodes move to N3.

## 6. Calibration

<img src="docs/assets/capturas/08-calibracion.png" alt="Model calibration with versions" width="100%">

Billing data and field measurements produce a candidate model, which is compared with the
active one. The candidate only replaces the active model when someone approves it. Every
version keeps its fingerprint, its origin, who approved it and its metrics, so you always
know which model a decision was based on.

## 7. Artificial intelligence

The AI modules work on sensor telemetry, never on the simulator's own output. If a
network has no sensors, or not enough data, the screen says so and produces no alerts or
forecasts.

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

## 8. Any country's regulations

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
needed for a new country.

## 9. Architecture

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
```

| Component | Technology |
|---|---|
| Hydraulic engine | EPANET 2.2 via WNTR |
| API and background jobs | Python 3.14, FastAPI, Celery, ReportLab |
| AI | STUMPY, NeuralForecast |
| Database | PostgreSQL 18 with PostGIS, Alembic migrations |
| Map | Martin and MapLibre GL |
| Interface | Next.js 16, React 19 |
| Deployment | Docker Compose, on-premises, AWS or Azure |

The current version has 1,015 backend tests, interface tests with Vitest and end-to-end
tests with Playwright. Continuous integration runs seven jobs, including one that brings
up the full system, takes a backup and restores it.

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
