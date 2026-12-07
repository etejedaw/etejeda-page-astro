---
title: CORE Model
short: CM
description: "Pipeline ETL de mi tesis, hecho con el PRU-Lab para un proyecto FONDECYT sobre resiliencia ante tsunamis: extrae indicadores de fuentes públicas heterogéneas, los normaliza y los publica en Metabase."
summary: "Pipeline ETL para un proyecto FONDECYT: recopila y normaliza indicadores sociales de fuentes abiertas para medir resiliencia ante tsunamis."
tags: [TypeScript, Node.js, MongoDB, Metabase]
color: "#3b82f6"
category: Investigación
year: "2022"
github: https://github.com/etejedaw/coremodel-fondecyt-node
---

## Contexto

Este es mi proyecto de título de Ingeniería Civil en Informática, _"Integración de Datos y Resiliencia Comunitaria en las Dimensiones Sociocomunitaria e Institucional"_, hecho con el [PRU-Lab](https://www.pru-lab.cl/) dentro de un proyecto FONDECYT sobre resiliencia comunitaria ante tsunamis en la costa chilena.

Para decidir en qué comuna costera invertir primero, el proyecto necesita un índice comparable entre comunas, y los datos para construirlo están repartidos entre instituciones que publican cada una a su manera: APIs JSON, tablas HTML, planillas y páginas que ya ni existen. El equipo del laboratorio los descargaba y limpiaba a mano, y actualizar un solo indicador le tomaba semanas.

Mi tesis fue el software que automatiza ese trabajo: **un pipeline donde cada fuente nueva se declara como configuración y se enchufa a un motor común**, sin tocar el core.

## Decisiones técnicas

**Stack:** Node.js + TypeScript + Express, MongoDB (Mongoose), node-cron, Cheerio y Puppeteer para extraer y Metabase para visualizar, todo en Docker Compose.

**Cada indicador es una composición de adapters.** Un indicador se describe con piezas intercambiables: cómo obtener el dato (HTTP, navegador headless o descarga de archivo), cómo parsearlo, cómo normalizarlo, cómo identificar cada registro y cómo calcular el resultado. Un builder las arma y el core se encarga del scheduling, los errores y el ciclo ETL. Sumar una fuente es escribir sus adapters y registrarla.

**Deduplicación en la base, no en la aplicación.** Cada registro lleva una clave única calculada a partir de sus campos identificadores (comuna, año e indicador), con un índice único en MongoDB. Si un cron reprocesa los mismos datos, el insert duplicado falla y el sistema sigue: no hay un "consulto si existe y después inserto", que es una carrera que tarde o temprano se pierde.

**Historial de resultados sin filas redundantes.** Antes de guardar un resultado calculado, el sistema lo compara con el último registrado para ese indicador y solo escribe si cambió. Queda una línea de tiempo limpia de cuándo cambió de verdad cada indicador.

**Una fuente rota no detiene a las demás.** Los errores van en dos capas: los adapters lanzan errores de dominio y el core los envuelve antes de que lleguen a la API. Si una institución cambia su HTML, el error queda registrado con su detalle y el resto de los indicadores sigue corriendo.

**Metabase en vez de un dashboard propio.** Los investigadores arman sus consultas y dashboards sin depender de mí, y el esfuerzo se concentra en el pipeline.

## Outcomes

- **De semanas a minutos:** actualizar un indicador pasó de un trabajo manual a un cron.
- **Seis indicadores de dos fuentes** (MINEDUC y la BCN), incluidos simulacros de tsunami rescatados desde Wayback Machine porque el sitio original ya no existe.
- **Extensible:** el próximo tesista suma una fuente sin entender todo el sistema.
- **90 tests** contra datos reales de cada fuente, que apuntan al adapter exacto cuando algo se rompe.
