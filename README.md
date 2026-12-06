<p align="center">
  <img src="docs/assets/aquality-banner.png" alt="Aquality, gemelo digital hidráulico" width="100%">
</p>

<p align="center">
  Gemelo digital hidráulico para acueductos en Colombia.
</p>

<p align="center">
  <img alt="Licencia" src="https://img.shields.io/badge/licencia-AGPL--3.0-1E6FC4">
  <img alt="EPANET" src="https://img.shields.io/badge/EPANET-2.2%20%C2%B7%20WNTR-0B7285">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.14-1E6FC4">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-111111">
  <img alt="PostGIS" src="https://img.shields.io/badge/PostgreSQL-18%20%2B%20PostGIS-336791">
  <img alt="IA" src="https://img.shields.io/badge/IA-STUMPY%20%C2%B7%20N--HiTS-12A4EE">
</p>

<p align="center">
  <a href="#1-mapa-de-la-red">Mapa</a> ·
  <a href="#2-añadir-una-red">Añadir red</a> ·
  <a href="#3-análisis-de-cierres">Cierres</a> ·
  <a href="#4-auditoría-normativa">Auditoría</a> ·
  <a href="#5-visitas-de-campo">Visitas</a> ·
  <a href="#6-calibración">Calibración</a> ·
  <a href="#7-inteligencia-artificial">IA</a> ·
  <a href="#8-arquitectura">Arquitectura</a>
</p>

---

Muchos acueductos medianos en Colombia tienen un modelo EPANET que alguien hizo para un
estudio y que nadie volvió a abrir. Mientras tanto, la operación decide con la
experiencia de la gente qué válvula cerrar, dónde poner el manómetro o si un proyecto
nuevo aguanta, y los diseños se revisan a mano contra la Resolución 0330.

Aquality toma ese modelo tal como está y lo pone a trabajar. Lo simula cada hora, indica
qué tanto se puede confiar en cada nodo, lo corrige con mediciones de campo y lo usa
para analizar cierres, preparar visitas y auditar proyectos contra la norma.

*English summary.* Aquality is a hydraulic digital twin for Colombian water utilities.
It imports any EPANET model, runs it hourly, rates how much each node can be trusted,
updates it with field data, analyses valve shutdowns on the full network and audits new
designs against the national design code, with a PDF report signed by a licensed
engineer. Anomaly detection (STUMPY) and demand forecasting (N-HiTS) run only on real
sensor data. This repository contains an early version (v9) released under AGPL-3.0.

---

## 1. Mapa de la red

<img src="docs/assets/capturas/01-mapa.png" alt="Mapa de la red con presión por nodo, alarmas y confianza del modelo" width="100%">

La red completa sobre cartografía real, servida como teselas vectoriales.

Cada nodo se colorea según su presión frente a los mínimos y máximos del RAS, y el panel
lateral resume cuántos quedan por fuera y cuáles son los peores. La barra inferior
recorre las 24 horas de la simulación.

El panel de confianza clasifica los nodos en cuatro niveles: N0 (solo topología), N1
(simulado), N2 (calibrado con facturación) y N3 (contrastado con una medición). Así queda
claro cuándo un número sale del modelo y cuándo de un manómetro.

## 2. Añadir una red

<img src="docs/assets/capturas/02-anadir-red.png" alt="Informe previo al añadir una red EPANET" width="100%">

Se carga el `.inp` como lo entregó el consultor. Antes de aceptarlo, la plataforma
genera un informe con la codificación del archivo, el sistema de coordenadas (incluidos
los orígenes MAGNA-SIRGAS), los sectores, los problemas de topología que encuentre y una
simulación de prueba.

El importador se probó con 28 redes públicas, la mayor de 12.523 nudos. Una red de unos
5.000 nodos queda cargada y simulada en poco más de un minuto.

## 3. Análisis de cierres

<img src="docs/assets/capturas/03-cierre.png" alt="Análisis de cierre de una tubería con las válvulas reales y la zona afectada" width="100%">

Se elige la tubería que hay que intervenir. La plataforma busca en la topología las
válvulas que la aíslan, simula la red con y sin el cierre y marca la zona afectada: nodos
sin servicio, nodos que bajan del mínimo y nodos que ya estaban por debajo y empeoran.
En una red de 5.000 nodos el análisis tarda alrededor de 15 segundos.

El resultado se imprime como borrador de orden de trabajo.

## 4. Auditoría normativa

<img src="docs/assets/capturas/04-auditoria.png" alt="Auditoría normativa de un proyecto acoplado a la red existente" width="100%">

El diseño de un proyecto nuevo se acopla a la red existente en los puntos de empalme y se
simula en seis escenarios: estático, hora de máximo consumo, incendio, lavado, periodo
extendido de 72 horas y las condiciones que declara el diseñador.

Las reglas se tomaron del texto de la Resolución 0330 de 2017 y de la 0799 de 2021, y
cada hallazgo cita su artículo. Solo las reglas de la norma pueden rechazar un diseño; los
criterios técnicos u operativos quedan como advertencias.

El dictamen sale en PDF y lo firma un ingeniero con matrícula profesional validada en la
plataforma, conforme a la Ley 527 de 1999. Lleva huella SHA-256 y un código QR para que
cualquiera verifique que el documento no cambió. Un dictamen firmado no se edita: se anula
y se reemplaza, y ambos movimientos quedan en la bitácora.

## 5. Visitas de campo

<img src="docs/assets/capturas/07-visitas.png" alt="Plan de visita de campo con los puntos a medir" width="100%">

La oficina arma la visita antes de que salga la cuadrilla. La plataforma sugiere dónde
medir, dando prioridad a los nodos con más incertidumbre y a los puntos críticos de las
auditorías, y para cada uno indica la presión esperada a la hora prevista.

El plan se imprime con mapa y QR, o se comparte como enlace de solo lectura para el
celular. Cuando las lecturas se registran, esos nodos pasan a N3.

## 6. Calibración

<img src="docs/assets/capturas/08-calibracion.png" alt="Calibración del modelo con versiones" width="100%">

Con la facturación y las mediciones de campo se genera un modelo candidato y se compara
con el vigente. El candidato solo reemplaza al modelo activo cuando alguien lo aprueba.
Cada versión guarda su huella, su origen, quién la aprobó y sus métricas, de modo que
siempre se sabe con qué modelo se tomó cada decisión.

## 7. Inteligencia artificial

Los módulos de IA trabajan sobre telemetría de sensores, no sobre resultados del
simulador. Si una red no tiene sensores, o no tiene suficientes datos, la pantalla lo
dice y no genera alertas ni pronósticos.

```mermaid
flowchart LR
    s["Sensores de<br/>presión y caudal"] --> v["Validación y<br/>promedios horarios"]
    v --> a["STUMPY"]
    v --> n["N-HiTS"]
    m["Modelo EPANET"] --> mc["Monte Carlo"]
    a --> r1["Anomalías"]
    n --> r2["Demanda de<br/>las próximas 24 h"]
    mc --> r3["Banda de incertidumbre<br/>por nodo"]
    r3 --> c["Confianza N0–N3<br/>y puntos a medir"]
```

**Detección de anomalías.** Usa el *matrix profile* de
[STUMPY](https://github.com/TDAmeritrade/stumpy) para comparar las últimas 24 horas de
cada sensor de presión con su propio historial. Si la ventana reciente no se parece a
nada de lo que ese sensor ha registrado, se evalúa contra la presión mínima de la norma;
una caída mayor a tres desviaciones estándar se reporta como posible rotura. Requiere al
menos 72 horas de lecturas en la última semana.

**Pronóstico de demanda.** Un modelo N-HiTS (NeuralForecast) entrenado con las series
de caudal de todos los sensores de la red. Con las últimas 48 horas estima las 24
siguientes. Requiere 14 días de datos por sensor.

**Incertidumbre del modelo.** Treinta simulaciones variando la rugosidad un 15 % arriba
y abajo dan un rango de presión probable en cada nodo. Ese rango es el que alimenta la
confianza N0–N3 y la selección de puntos para las visitas.

**En desarrollo:**

- detección de fugas comparando lo medido con lo simulado y con el caudal mínimo nocturno
  de cada sector;
- calibración automática de rugosidad por grupos de tuberías, que entrega un candidato
  para aprobación;
- un pronóstico más liviano que funcione sin GPU;
- conexión con SCADA para recibir telemetría continua.

## 8. Arquitectura

```mermaid
flowchart LR
    nav["Navegador"] --> caddy["Caddy"]
    caddy --> front["Next.js<br/>MapLibre"]
    caddy --> api["FastAPI"]
    caddy --> martin["Martin<br/>teselas"]
    api --> pg[("PostgreSQL<br/>PostGIS")]
    api --> q[("Valkey")]
    api --> obj[("Almacén de objetos<br/>S3 / Azure Blob")]
    q --> w["Workers Celery"]
    w --> pg
    w --> obj
    martin --> pg
```

| Componente | Tecnología |
|---|---|
| Motor hidráulico | EPANET 2.2 a través de WNTR |
| API y procesos | Python 3.14, FastAPI, Celery, ReportLab |
| IA | STUMPY, NeuralForecast |
| Base de datos | PostgreSQL 18 con PostGIS, migraciones con Alembic |
| Mapa | Martin y MapLibre GL |
| Interfaz | Next.js 16, React 19 |
| Despliegue | Docker Compose, en servidor propio, AWS o Azure |

La versión actual tiene 1.015 pruebas de backend, pruebas de interfaz con Vitest y
pruebas de extremo a extremo con Playwright. La integración continua corre siete
trabajos, entre ellos uno que levanta el sistema completo, hace un respaldo y lo
restaura.

## Normativa

- Resolución 0330 de 2017 y Resolución 0799 de 2021 del Ministerio de Vivienda (RAS):
  presiones, diámetros mínimos, dotación, pérdidas, factores K1 y K2, incendio, hidrantes
  y velocidad de lavado.
- Ley 527 de 1999 y Decreto 2364 de 2012 sobre firma electrónica, y Ley 842 de 2003
  sobre el ejercicio de la ingeniería.
- Indicadores de agua no contabilizada y calidad del agua para reportes a la SSPD.

## Sobre este repositorio

Aquí está el código de la versión 9 de Aquality, que todavía usa el nombre interno con
el que empezó el proyecto. La plataforma actual se reconstruyó a partir de ella y se
desarrolla en un repositorio privado; las capturas de este README son de la versión
actual.

```
src/          API, tareas en segundo plano, IA, importador y simulador
frontend/     aplicación web y página de presentación
sql/          esquema de base de datos de la v9
scripts/      instalación, respaldos y utilidades
tests/        pruebas de backend
grafana/      tableros
docs/assets/  logo, banner y capturas
```

Para correr la v9, copie `.env.example` como `.env`, defina las contraseñas y ejecute
`docker compose up -d`. Es una versión temprana, útil para estudiar el enfoque, no para
producción.

## Licencia

GNU Affero General Public License v3.0. Puede usar, modificar y redistribuir este código;
si lo ofrece como servicio en red, debe publicar su versión bajo la misma licencia. Texto
completo en [`LICENSE`](LICENSE).

El nombre Aquality y su logo no forman parte de la licencia.
