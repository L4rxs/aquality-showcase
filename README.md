<p align="center">
  <img src="docs/assets/aquality-banner.png" alt="Aquality — Gemelo digital hidráulico" width="100%">
</p>

<p align="center">
  <b>Gemelo digital hidráulico para acueductos en Colombia.</b><br>
  Modelos EPANET confiables, auditoría normativa con firma profesional y decisiones de operación con su nivel de confianza a la vista.
</p>

<p align="center">
  <img alt="CI" src="https://img.shields.io/badge/CI-7%20trabajos%20en%20verde-2ea44f">
  <img alt="Pruebas" src="https://img.shields.io/badge/pytest-1.015%20pruebas-2ea44f">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.14-1E6FC4">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-111111">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-18%20%2B%20PostGIS%203.6-1E6FC4">
  <img alt="EPANET" src="https://img.shields.io/badge/EPANET-2.2%20(WNTR)-12A4EE">
  <img alt="Licencia" src="https://img.shields.io/badge/licencia-AGPL--3.0-1E6FC4">
  <img alt="IA" src="https://img.shields.io/badge/IA-STUMPY%20%C2%B7%20N--HiTS%20%C2%B7%20Monte%20Carlo-12A4EE">
</p>

<p align="center">
  <img src="docs/assets/aquality-logo.svg" alt="Logo de Aquality" width="56">
</p>

> **Software libre (AGPL-3.0).** Este repositorio publica el código de una **versión
> temprana** de Aquality (v9, con su nombre interno anterior) bajo la licencia
> [GNU AGPL-3.0](LICENSE): puede usarlo, estudiarlo, modificarlo y redistribuirlo, y si lo
> ofrece como servicio en red debe publicar sus cambios con la misma licencia. La versión
> actual, reconstruida por fases con el estándar descrito abajo, se desarrolla en un
> repositorio privado. El nombre y el logo de Aquality no están cubiertos por la licencia.

> **In English:** Aquality is a hydraulic digital twin for water utilities in Colombia. It
> imports any EPANET `.inp` model, keeps a human-approved, versioned model of each network,
> runs hourly simulations with confidence levels (N0–N3), analyses valve shutdowns on the
> full network, prepares field visits from the office, and audits new designs against the
> literal text of Colombian water regulation (RAS, Res. 0330/2017 and 0799/2021), producing
> a PDF verdict electronically signed by a licensed engineer, with a SHA-256 fingerprint and
> a public verification QR. **AI on real data only:** matrix-profile anomaly detection
> (STUMPY) on pressure sensors, neural demand forecasting (N-HiTS) on flow sensors, and
> Monte Carlo uncertainty bands on every node; with no sensors, the AI says so instead of
> inventing results. Free software under AGPL-3.0 (early v9 version). Python 3.14 · FastAPI · Celery · WNTR/EPANET 2.2 · PostgreSQL 18 +
> PostGIS · Next.js 16 · MapLibre · S3/Azure object storage. Same code on-premises or in the
> cloud (AWS or Azure).

## Lo más destacado

| | |
|---|---|
| **Cualquier red, sin preparación** | Importa cualquier modelo EPANET `.inp` (codificaciones Latin-1 y Windows-1252, orígenes MAGNA-SIRGAS, coordenadas locales o sin coordenadas, todas las válvulas, PDD) con un informe previo antes de confirmar. Probado con un corpus de 28 redes públicas de hasta 12.523 nudos. |
| **El modelo solo cambia con una persona** | Cada red tiene un historial de versiones del modelo, inmutable, con hash, origen y aprobador. Las calibraciones se promueven de forma atómica y solo con aprobación explícita. |
| **Confianza a la vista** | Cada nodo muestra su nivel N0–N3 (de "solo modelo" a "medido en campo") y su banda de incertidumbre Monte Carlo. Sin datos se dice "Sin datos", nunca un valor inventado. |
| **Auditoría con la norma literal** | Diseños nuevos y ampliaciones se evalúan en cinco escenarios contra la Res. 0330 de 2017 y la 0799 de 2021, citando el artículo de cada hallazgo. |
| **Firma profesional verificable** | El dictamen lo firma un ingeniero con matrícula COPNIA validada, con reautenticación, huella SHA-256, QR de verificación pública e inmutabilidad (solo se anula y reemplaza, con bitácora). |
| **Cierres en segundos** | Encuentra las válvulas reales de aislamiento y simula el cierre sobre la red completa: unos 15 s en una red de 5.000 nodos, con la zona afectada dibujada en el mapa. |
| **De la oficina al campo** | La oficina prepara la visita (puntos sugeridos por incertidumbre, presión esperada a la hora de la visita, hoja PDF con QR y enlace de solo lectura para el celular) y las lecturas vuelven a subir la confianza del modelo. |
| **Listo para producción** | Docker Compose de producción, respaldos cifrados con age y restauración verificada, almacén de objetos con bloqueo de retención (SeaweedFS, AWS S3 o Azure Blob) y workers sin estado que escalan en varios servidores. |

## Inteligencia artificial

Aquality combina el modelo físico (EPANET) con IA y estadística, con una regla que no se
negocia: **la IA solo trabaja sobre datos reales y nunca inventa resultados.** Una versión
anterior entrenaba y "detectaba" sobre las salidas del propio simulador, es decir,
predecía el modelo y no la red; eso se eliminó. Sin telemetría suficiente, cada módulo
dice "Sin datos de sensores" y no genera alertas ni pronósticos.

| Módulo | Técnica | Qué hace | Datos que exige |
|---|---|---|---|
| **Detección de anomalías** (`/stumpy`) | *Matrix profile* con [STUMPY](https://github.com/TDAmeritrade/stumpy) | Compara las últimas 24 h de presión de cada sensor con su propio patrón histórico (*discord discovery* con distancias z-normalizadas). Una ventana discordante se clasifica frente a la presión mínima de la norma, y una caída de más de 3 desviaciones estándar se rotula como posible rotura. | Al menos 72 h de lecturas de presión válidas en los últimos 7 días |
| **Pronóstico de demanda** (`/nhits`) | Red neuronal **N-HiTS** (*Neural Hierarchical Interpolation for Time Series*) con NeuralForecast | Modelo global entrenado con las series horarias de caudal de todos los sensores: mira 48 h hacia atrás y pronostica las próximas 24 h. | Al menos 14 días de caudal por sensor |
| **Incertidumbre del modelo** | Monte Carlo (30 corridas, coeficientes de rugosidad ±15 %) | Calcula una banda de incertidumbre de presión en cada nodo, que dice dónde el modelo es menos confiable y dónde conviene medir. | Solo el modelo hidráulico |
| **Confianza N0–N3 y visitas sugeridas** | Reglas sobre la incertidumbre, las mediciones y las auditorías | Clasifica cada nodo de "solo topología" (N0) a "validado en campo" (N3) y sugiere qué nodos medir primero, por su banda de incertidumbre y por los puntos críticos. | Modelo, mediciones de campo y calibraciones |

La lectura de sensores entra por la API de telemetría (y por SCADA cuando exista el
conector), se valida y se agrega por hora antes de llegar a la IA. Los módulos de IA son un
perfil opcional del despliegue (`--profile ml`) para que un servidor modesto pueda correr
el resto de la plataforma sin ellos.

### Hoja de ruta de IA

- **Pronóstico de demanda liviano:** un modelo más pequeño que N-HiTS, que corra en
  servidores sin GPU y se reentrene solo con cada red.
- **Detección de fugas por residuo y caudal nocturno:** comparar lo medido con lo simulado
  (el residuo) y el caudal mínimo nocturno de cada sector para señalar dónde es probable
  una fuga, con su incertidumbre.
- **Calibración de rugosidad por grupos:** ajustar la rugosidad por grupos de tuberías
  (material y edad) con optimización sobre las mediciones de campo, siempre como
  candidato que una persona aprueba.
- **Conector SCADA real:** telemetría continua para que la detección y el pronóstico
  trabajen en tiempo casi real.

## Capturas (versión actual)

Plataforma funcionando con una **red de demostración** (sintética, construida con
información pública; no son datos de un operador) sobre el mapa base de CARTO.

<p align="center">
  <img src="docs/assets/capturas/01-mapa.png" alt="Mapa de la red con presiones por nodo, alarmas y panel de confianza del modelo N0–N3" width="100%"><br>
  <sub><b>Mapa:</b> presión de cada nodo frente a la norma, alarmas y confianza del modelo (N0–N3), con línea de tiempo de la simulación.</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/assets/capturas/03-cierre.png" alt="Análisis de cierre de una tubería con válvulas reales y zona de cierre"><br><sub><b>Cierres:</b> válvulas reales de aislamiento, nodos sin servicio y zona afectada, sobre los 4.981 nodos de la red.</sub></td>
    <td width="50%"><img src="docs/assets/capturas/04-auditoria.png" alt="Auditoría normativa de un proyecto con hallazgos en el mapa"><br><sub><b>Auditoría normativa:</b> proyecto acoplado a la red existente, seis escenarios y hallazgos con su artículo de la Res. 0330.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/capturas/02-anadir-red.png" alt="Informe previo al añadir una red EPANET"><br><sub><b>Añadir red:</b> informe previo de cualquier <code>.inp</code> (sistema de coordenadas, topología, simulación de prueba) antes de confirmar.</sub></td>
    <td width="50%"><img src="docs/assets/capturas/07-visitas.png" alt="Plan de visita de campo con puntos de medición"><br><sub><b>Visitas de campo:</b> la oficina elige qué medir y por qué; hoja PDF con QR y enlace de solo lectura para la cuadrilla.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/capturas/08-calibracion.png" alt="Calibración del modelo con versiones"><br><sub><b>Calibración:</b> comparación con el modelo activo y promoción solo con aprobación explícita, con historial de versiones.</sub></td>
    <td width="50%"></td>
  </tr>
</table>

## Módulos

| Módulo | Ruta | Propósito |
|---|---|---|
| Resumen | `/overview` | Estado de la plataforma y de las redes. |
| Mapa | `/mapa` | Red con teselas vectoriales por versión del modelo, presión y confianza N0–N3 por nodo, sectores y alertas de presión. |
| Añadir red | `/anadir-red` | Carga de cualquier `.inp` con informe previo asíncrono (codificación, sistema de coordenadas, sectores, simulación de prueba) antes de confirmar. |
| Análisis de cierre | `/watermain` | Válvulas de aislamiento en la topología real, simulación base y con el cierre (WNTR) de todos los nodos y polígono de la zona afectada. |
| Escenarios | `/escenarios` | Modificaciones virtuales de la red y comparación de presiones. |
| Telecontrol | `/telecontrol` | Orden con simulación previa y rechazo por riesgo. Hoy es un registro de órdenes ("Orden registrada"), no una actuación física. |
| Visitas de campo | `/visitas`, `/visita` | Puntos sugeridos con su porqué, presión esperada y banda a la hora de la visita, hoja PDF con QR y enlace público de solo lectura. |
| Campo | `/campo` | Lecturas de manómetro y *data logger*; medido contra simulado. |
| Calibración | `/calibracion` | CSV de facturación, comparación con el modelo activo, aprobación con confirmación explícita y versiones del modelo. |
| Auditoría normativa | `/auditoria` | Diseños nuevos y ampliaciones, cinco escenarios, reglas por tipo de fuente, población y zona, y dictamen PDF con huella SHA-256 y verificación pública. |
| Firma profesional | `/firma` | Perfil del ingeniero (matrícula COPNIA, certificado de vigencia, firma escaneada, validación por un administrador), firma de dictámenes y reportes, anulación y reemplazo, y aval del conjunto de reglas. |
| Balance y calidad | `/balance`, `/calidad` | IANC y calidad del agua. |
| Reportes regulatorios | `/reportes` | Reporte semanal en PDF, firmado e inmutable, con SHA-256. |
| IA | `/stumpy`, `/nhits` | Anomalías y pronóstico **solo con telemetría real**; sin sensores dice "Sin datos de sensores". |
| Accesos | `/accesos` | Bitácora y desbloqueo de accesos (solo `admin`). |

## Arquitectura

```mermaid
flowchart LR
    nav["Navegador"] --> caddy["Caddy<br/>TLS y rutas"]
    caddy -- "/" --> front["Frontend<br/>Next.js 16"]
    caddy -- "/api" --> api["API<br/>FastAPI"]
    caddy -- "/tiles (con sesión)" --> martin["Martin<br/>teselas MVT"]
    api --> pg[("PostgreSQL 18 + PostGIS")]
    api --> cola[("Valkey / Redis")]
    api --> obj[("Almacén de objetos<br/>SeaweedFS · S3 · Azure Blob")]
    cola --> workers["Workers Celery sin estado<br/>simulación, cierres, auditoría,<br/>general, IA (opcional)"]
    workers --> pg
    workers --> obj
    martin --> pg
```

- **Backend:** FastAPI síncrono, SQLAlchemy Core con `text()` sobre psycopg 3, Celery con
  colas separadas, WNTR con EPANET 2.2, ReportLab (PDF con SHA-256 y QR).
- **Datos:** PostgreSQL 18 + PostGIS 3.6 con esquema solo por Alembic y particionado
  mensual de las series de tiempo; modelos, dictámenes y reportes en un almacén de objetos
  detrás de una interfaz propia (`AlmacenObjetos`), con bloqueo de retención para los
  documentos firmados.
- **Frontend:** Next.js 16 + React 19, TanStack Query, Zustand, MapLibre GL.
- **Despliegue:** un solo `docker-compose.prod.yml` para servidores propios y nube; el
  proveedor de almacenamiento se elige por configuración.

Diagramas C4 y 15 decisiones de arquitectura (ADR) en el repositorio privado.

## Calidad de la versión actual (repositorio privado)

- **1.015 pruebas de backend** (pytest), Vitest en el frontend y **E2E de Playwright**
  sobre el build de producción, incluido el flujo completo de firma profesional.
- **CI con 7 trabajos:** backend con Valkey y con Redis, pre-commit (ruff, mypy,
  gitleaks), frontend (lint, Vitest, build), escaneo de seguridad y un trabajo de
  **producción** que construye las imágenes, levanta el compose real, corre la prueba de
  humo, hace un respaldo, un simulacro de restauración y una restauración en sitio.
- **Esquema solo por Alembic**, errores RFC 9457, routers delgados con capa de servicios,
  tipos estrictos y 15 decisiones de arquitectura documentadas (ADR).
- **Probado con datos reales en un equipo modesto** (Windows + WSL2, 8 GB de RAM): una red
  de demostración de unos 5.000 nodos se importa en 75 s y un cierre se analiza en unos 15 s.

## Normativa colombiana

- **Resolución 0330 de 2017 y Resolución 0799 de 2021 (MVCT, RAS):** las reglas se
  cotejaron contra el texto literal : presión mínima
  con tolerancias por área (art. 61), presión estática máxima (art. 62), diámetro mínimo
  (art. 63), dotación (art. 43), pérdidas (art. 44), K1 y K2 (art. 47), incendio con N
  hidrantes simultáneos según la población (art. 70), disposición y diámetro de hidrantes
  (arts. 71 y 72) y lavado a 1,8 m/s (art. 92A).
- **Tipo de fuente por regla:** solo una regla `normativa` puede rechazar un diseño; los
  `criterio_tecnico` y `criterio_operativo` generan advertencias u observaciones. Cada
  regla vive en la base de datos con su artículo y es editable; un cambio crea una versión
  nueva del conjunto de reglas, que queda "sin aval profesional" hasta que un ingeniero la
  avale.
- **Firma electrónica (Ley 527 de 1999, Decreto 2364 de 2012) y ejercicio profesional
  (Ley 842 de 2003):** el dictamen lo firma un ingeniero con matrícula COPNIA validada;
  interfaz preparada para firma digital PAdES con una entidad acreditada por ONAC.
- **Reportes a la SSPD:** IANC y calidad del agua en el reporte semanal.
- **Datos personales (Ley 1581 de 2012), accesibilidad y regulación del sector:** fase F22.

## Estado

En desarrollo activo, por fases, hacia un piloto con operadores y entidades del sector.
Siguen en curso, entre otras: correcciones de la auditoría de proyectos acoplados a redes
existentes, organizaciones con aislamiento por Row-Level Security, el lenguaje visual final
con su cartografía, el paquete de instalación para servidores del operador y el despliegue
en AWS y Azure.

## Contenido de este repositorio

Código de la versión temprana v9, sin datos, respaldos, modelos de red ni secretos:

```
src/           backend: API FastAPI, tareas Celery, importador y simulador EPANET (WNTR)
frontend/      plataforma web (Next.js) y página de presentación
sql/           esquema PostgreSQL + PostGIS de esa versión
scripts/       instalación, respaldo y utilidades de servidor
tests/         pruebas de backend
grafana/       tableros y fuentes de datos
docs/assets/   logo, banner y capturas de la versión actual
docker-compose*.yml, Dockerfile*, Caddyfile*   despliegue con Docker
LICENSE        GNU AGPL-3.0
```

## Licencia

El código de este repositorio es software libre: puede redistribuirlo y modificarlo bajo
los términos de la **GNU Affero General Public License, versión 3** ([`LICENSE`](LICENSE)).
Si lo ejecuta como servicio accesible por red, debe ofrecer a sus usuarios el código
fuente de su versión. Se distribuye sin ninguna garantía.

El nombre "Aquality" y su logo identifican el producto y no están cubiertos por esta
licencia. La versión actual de la plataforma, en el repositorio privado, sigue siendo
propietaria.
