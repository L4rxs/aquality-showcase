<p align="center">
  <img src="docs/assets/aquality-banner.png" alt="Aquality — Gemelo digital hidráulico" width="100%">
</p>

<h3 align="center">El gemelo digital hidráulico para acueductos en Colombia</h3>

<p align="center">
  Importa cualquier red EPANET, la mantiene confiable y la convierte en decisiones:<br>
  cierres, visitas de campo, calibración, auditoría normativa con firma profesional e IA sobre datos reales.
</p>

<p align="center">
  <img alt="Licencia" src="https://img.shields.io/badge/licencia-AGPL--3.0-1E6FC4">
  <img alt="IA" src="https://img.shields.io/badge/IA-STUMPY%20%C2%B7%20N--HiTS%20%C2%B7%20Monte%20Carlo-12A4EE">
  <img alt="EPANET" src="https://img.shields.io/badge/EPANET-2.2%20%C2%B7%20WNTR-0B7285">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.14-1E6FC4">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-111111">
  <img alt="PostGIS" src="https://img.shields.io/badge/PostgreSQL-18%20%2B%20PostGIS-336791">
  <img alt="Pruebas" src="https://img.shields.io/badge/pruebas-1.015%20%2B%20E2E-2ea44f">
</p>

<p align="center">
  <a href="#-el-gemelo-digital-en-el-mapa">Mapa</a> ·
  <a href="#-cualquier-red-en-minutos">Añadir red</a> ·
  <a href="#-cierres-sobre-la-red-completa">Cierres</a> ·
  <a href="#-auditoría-normativa-con-firma-profesional">Auditoría</a> ·
  <a href="#-de-la-oficina-al-campo">Campo</a> ·
  <a href="#-calibración-con-aprobación-humana">Calibración</a> ·
  <a href="#-inteligencia-artificial">IA</a> ·
  <a href="#-arquitectura">Arquitectura</a>
</p>

---

## Por qué existe

En Colombia, muchos acueductos medianos operan con un modelo hidráulico desactualizado, o
sin ninguno. Las decisiones del día a día (qué válvula cerrar, dónde medir, si un proyecto
nuevo cumple la norma) se toman a ojo, y los diseños se revisan a mano contra una
resolución de cientos de artículos.

**Aquality convierte el modelo EPANET que ya existe en un gemelo digital vivo**: lo
importa tal como está, lo simula cada hora, muestra cuánto se puede confiar en cada
nodo, lo mejora con mediciones de campo y lo usa para responder preguntas concretas de
operación y de diseño, citando la norma.

> **In English —** Aquality is a hydraulic digital twin for water utilities in Colombia.
> It imports any EPANET model, simulates it hourly, shows how trustworthy each node is,
> improves it with field measurements, analyses valve shutdowns on the full network, and
> audits new designs against the literal text of Colombian regulation, producing a PDF
> verdict signed by a licensed engineer. AI runs on real sensor data only: matrix-profile
> anomaly detection (STUMPY), neural demand forecasting (N-HiTS) and Monte Carlo
> uncertainty. This repository publishes an early version (v9) as free software under
> AGPL-3.0; the current platform is developed in a private repository.

---

## 🗺️ El gemelo digital en el mapa

<img src="docs/assets/capturas/01-mapa.png" alt="Mapa de la red con presión por nodo, alarmas y confianza del modelo" width="100%">

Toda la red sobre un mapa real, servida como teselas vectoriales para que redes de miles
de nodos carguen en segundos.

- **Presión de cada nodo frente a la norma**: en rojo los que quedan bajo el mínimo del
  RAS, con el resumen de alarmas y los peores puntos.
- **Línea de tiempo** de la simulación de 24 h para ver cómo cambia la red hora a hora.
- **Confianza del modelo N0–N3** por nodo, del modelo sin verificar al dato validado en
  campo, con su banda de incertidumbre Monte Carlo. La plataforma nunca presenta un
  resultado del modelo como si fuera una medición.

---

## 📥 Cualquier red, en minutos

<img src="docs/assets/capturas/02-anadir-red.png" alt="Informe previo al añadir una red EPANET" width="100%">

Se sube el archivo `.inp` tal como lo entregó el consultor y, **antes de confirmar**,
Aquality muestra un informe previo:

- sistema de coordenadas detectado (orígenes MAGNA-SIRGAS, coordenadas locales o sin
  coordenadas), codificación del archivo y sectores;
- problemas de topología, como nodos aislados o elementos desconectados;
- una **simulación de prueba** para saber si la red corre antes de aceptarla.

Probado con un corpus de **28 redes públicas de hasta 12.523 nudos**. Una red de unos
5.000 nodos queda importada y simulada en unos 75 segundos.

---

## 🔧 Cierres sobre la red completa

<img src="docs/assets/capturas/03-cierre.png" alt="Análisis de cierre de una tubería con las válvulas reales y la zona afectada" width="100%">

¿Qué pasa si hay que cerrar esta tubería mañana a las 8? Aquality:

1. busca en la topología real **qué válvulas hay que cerrar** para aislarla;
2. simula la red **con y sin el cierre**, nodo por nodo (en una red de 5.000 nodos, unos
   15 segundos);
3. dibuja la **zona afectada** y lista los nodos sin servicio, los que quedan bajo el
   mínimo y los que ya estaban mal y empeoran;
4. imprime el **borrador de la orden de trabajo** para la cuadrilla.

---

## 📐 Auditoría normativa con firma profesional

<img src="docs/assets/capturas/04-auditoria.png" alt="Auditoría normativa de un proyecto acoplado a la red existente" width="100%">

Un urbanizador entrega el diseño de la red de su proyecto. Aquality lo **acopla a la red
existente**, lo simula en seis escenarios (estático, máximo consumo, incendio con
hidrantes simultáneos, lavado, 72 horas y el diseño declarado) y revisa cada regla contra
el **texto literal** de la Resolución 0330 de 2017 y la 0799 de 2021.

- Cada hallazgo cita su **artículo** y se dibuja en el mapa.
- Solo las reglas **normativas** pueden rechazar un diseño; los criterios técnicos y
  operativos generan advertencias.
- El dictamen en PDF lo **firma un ingeniero** con matrícula profesional validada
  (Ley 527 de 1999), con huella SHA-256, código QR de **verificación pública** e
  inmutabilidad: un dictamen firmado solo se anula y reemplaza, con bitácora.

---

## 🧭 De la oficina al campo

<img src="docs/assets/capturas/07-visitas.png" alt="Plan de visita de campo con los puntos a medir" width="100%">

La cuadrilla no tiene que adivinar qué medir. La oficina prepara la visita:

- la plataforma **sugiere los puntos** donde el modelo es menos confiable o donde hay
  problemas, y explica por qué medir cada uno;
- para cada punto da la **presión esperada a la hora de la visita**, con su banda;
- sale una **hoja PDF con QR** y un **enlace de solo lectura** para el celular, sin
  instalar nada.

Las lecturas que vuelven del campo **suben la confianza** de esos nodos a N3.

---

## 🎯 Calibración con aprobación humana

<img src="docs/assets/capturas/08-calibracion.png" alt="Calibración del modelo con versiones" width="100%">

Con datos de facturación y mediciones, Aquality propone un **modelo candidato** y lo
compara con el vigente. **El modelo solo cambia cuando una persona lo aprueba**: cada
versión queda registrada con su huella, su origen, su aprobador y sus métricas, y la
promoción es atómica.

---

## 🤖 Inteligencia artificial

Aquality combina el modelo físico (EPANET) con IA y estadística, con una regla que no se
negocia: **la IA solo trabaja sobre datos reales y nunca inventa resultados.** Sin
telemetría suficiente, cada módulo dice "Sin datos de sensores" en lugar de mostrar una
alerta o un pronóstico falsos.

```mermaid
flowchart LR
    s["Sensores<br/>presión y caudal"] --> v["Validación y<br/>agregación horaria"]
    v --> a["STUMPY<br/>matrix profile"]
    v --> n["N-HiTS<br/>red neuronal"]
    m["Modelo EPANET"] --> mc["Monte Carlo<br/>30 corridas"]
    a --> r1["Anomalías y<br/>posibles roturas"]
    n --> r2["Demanda de las<br/>próximas 24 h"]
    mc --> r3["Banda de incertidumbre<br/>por nodo"]
    r3 --> c["Confianza N0–N3 y<br/>puntos sugeridos para medir"]
```

### Detección de anomalías — STUMPY

Usa el *matrix profile* de [STUMPY](https://github.com/TDAmeritrade/stumpy) para comparar
las últimas 24 horas de presión de cada sensor con su propio patrón histórico. Una ventana
"discordante" (muy distinta de todo lo que ese sensor ha hecho antes) se clasifica frente
a la presión mínima de la norma, y una caída de más de tres desviaciones estándar se
señala como **posible rotura**. Necesita al menos 72 horas de lecturas en la última
semana.

### Pronóstico de demanda — N-HiTS

Una red neuronal **N-HiTS** (*Neural Hierarchical Interpolation for Time Series*,
NeuralForecast) entrenada como modelo global con las series de caudal de todos los
sensores: mira 48 horas hacia atrás y pronostica las **próximas 24 horas**. Necesita al
menos 14 días de datos por sensor.

### Incertidumbre del modelo — Monte Carlo

Treinta simulaciones con los coeficientes de rugosidad variados ±15 % dan, para cada
nodo, una **banda de presión probable**. Esa banda alimenta la confianza N0–N3 y decide
qué puntos conviene medir primero.

### Lo que viene

- **Detección de fugas** por residuo (medido contra simulado) y caudal mínimo nocturno de
  cada sector.
- **Calibración automática de rugosidad** por grupos de tuberías, siempre como candidato
  que una persona aprueba.
- **Pronóstico liviano** que corra en servidores sin GPU.
- **Conector SCADA** para telemetría continua y detección casi en tiempo real.

---

## 🏗️ Arquitectura

```mermaid
flowchart LR
    nav["Navegador"] --> caddy["Caddy<br/>TLS"]
    caddy --> front["Next.js 16<br/>MapLibre"]
    caddy --> api["FastAPI"]
    caddy --> martin["Martin<br/>teselas vectoriales"]
    api --> pg[("PostgreSQL 18<br/>+ PostGIS")]
    api --> q[("Valkey")]
    api --> obj[("Almacén de objetos<br/>S3 · Azure Blob")]
    q --> w["Workers Celery<br/>simulación · cierres ·<br/>auditoría · IA"]
    w --> pg
    w --> obj
    martin --> pg
```

| Capa | Tecnología |
|---|---|
| Motor hidráulico | EPANET 2.2 vía WNTR |
| Backend | Python 3.14, FastAPI, Celery con colas separadas, ReportLab |
| IA | STUMPY, NeuralForecast (N-HiTS), Monte Carlo |
| Datos | PostgreSQL 18 + PostGIS, Alembic, particionado mensual de series de tiempo |
| Mapa | Martin (teselas MVT) y MapLibre GL |
| Frontend | Next.js 16, React 19, TanStack Query, Zustand |
| Despliegue | Docker Compose, el mismo código en servidor propio, AWS o Azure |

### Calidad de la versión actual

- **1.015 pruebas de backend**, Vitest y **pruebas E2E con Playwright** sobre el build de
  producción.
- **CI con 7 trabajos**, incluido uno que levanta el sistema completo, hace un respaldo y
  lo restaura.
- Probado con datos reales en un equipo de **8 GB de RAM**.

---

## 🇨🇴 Hecho para la norma colombiana

- **RAS — Resolución 0330 de 2017 y Resolución 0799 de 2021:** presiones con
  tolerancias por área, presión estática, diámetros mínimos, dotación, pérdidas, factores
  K1 y K2, incendio con hidrantes simultáneos según la población, disposición y diámetro
  de hidrantes y velocidad de lavado.
- **Firma electrónica (Ley 527 de 1999 y Decreto 2364 de 2012)** y ejercicio de la
  ingeniería con matrícula COPNIA (Ley 842 de 2003).
- **Reportes a la SSPD:** índice de agua no contabilizada y calidad del agua.

---

## 📂 Este repositorio

Publica como **software libre** el código de una versión temprana de Aquality (v9, que
todavía usa el nombre interno anterior del proyecto). La plataforma actual, reconstruida
por fases a partir de esta, se desarrolla en un repositorio privado; las capturas de
arriba son de esa versión actual.

```
src/          API FastAPI, tareas Celery, IA, importador y simulador EPANET
frontend/     plataforma web (Next.js) y página de presentación
sql/          esquema PostgreSQL + PostGIS de la v9
scripts/      instalación, respaldo y utilidades de servidor
tests/        pruebas de backend
grafana/      tableros
docs/assets/  logo, banner y capturas
```

Para ejecutar la v9: copie `.env.example` a `.env`, complete las contraseñas y levante
`docker compose up -d`. Es una versión temprana, sin el endurecimiento ni las migraciones
de la versión actual: úsela para estudiar o experimentar, no en producción.

---

## Licencia

Software libre bajo la **GNU Affero General Public License v3.0** ([`LICENSE`](LICENSE)):
puede usarlo, estudiarlo, modificarlo y redistribuirlo. Si lo ofrece como servicio en
red, debe publicar el código de su versión con la misma licencia. Se distribuye sin
ninguna garantía.

El nombre **Aquality** y su logo no están cubiertos por la licencia.
