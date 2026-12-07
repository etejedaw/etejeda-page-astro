---
title: Wayback Scraping
short: WB
description: "Pipeline en Node y TypeScript que extrajo millones de snapshots históricos de care.com desde Wayback Machine, como insumo de un proyecto FONDECYT sobre la gig economy en Estados Unidos durante la pandemia."
summary: "Pipeline en Node y TypeScript que extrajo millones de snapshots de care.com desde Wayback Machine para un proyecto FONDECYT sobre la gig economy en pandemia."
tags: [TypeScript, Node.js, Web Scraping, Wayback Machine]
color: "#10b981"
category: Investigación
year: "2022"
github: https://github.com/etejedaw/caredotcom-fondecyt-node
---

## Contexto

Fue mi primera colaboración con un equipo de investigación: los datos para el [proyecto FONDECYT de Iniciación 11221344](https://researchers.uss.cl/es/projects/from-automation-to-home-production-via-the-gig-economy-a-novel-ge/) del Prof. Luis Ignacio Valenzuela (Universidad San Sebastián), sobre cómo la pandemia cambió el mercado de cuidados en Estados Unidos.

La fuente era [care.com](https://www.care.com/), la plataforma más grande de EE.UU. para contratar cuidadores y servicios domésticos. Su catálogo cambia a diario y los avisos desaparecen, así que los datos del peak de la pandemia solo quedaban en las copias históricas de [Wayback Machine](https://web.archive.org/). Mi trabajo fue reconstruir ese mercado: unas **60.000 URLs** (13 tipos de servicio × 4.638 localidades), cada una con decenas o cientos de snapshots. Millones de páginas.

## Decisiones técnicas

**Stack:** Node.js + TypeScript, Cheerio para parsear el HTML y CSV como salida, listo para cargar en R o Stata.

**URLs generadas, no crawleadas.** Las URLs de care.com siguen el patrón `servicio/localidad`, así que las genero como producto cartesiano de dos archivos de texto en vez de recorrer el sitio. Sumar un servicio o una región es editar un archivo, no el código.

**Snapshots desde la TimeMap API de Wayback**, deduplicados por día.

**Rate limiting a propósito.** Una pausa antes de cada request: un pipeline que tarda días pero termina, antes que uno rápido al que Wayback bloquea a las dos horas.

**Parsing tolerante a rediseños.** care.com cambió su HTML varias veces entre 2018 y 2021, así que cada campo tiene selectores alternativos según la época del snapshot.

**Escritura en streaming.** Cada snapshot va al CSV apenas se procesa: si el proceso se cae a las 12 horas, solo se pierde el que estaba en curso.

## Outcomes

- **Millones de snapshots procesados** a CSV, sin servidores ni base de datos: el pipeline corre en un notebook.
- **Insumo del proyecto FONDECYT** sobre brechas de género en la gig economy estadounidense durante la pandemia.
- **Detonante de CORE Model:** los problemas de este pipeline (HTML que cambia, deduplicación, separar cómo se obtiene un dato de cómo se parsea) definieron la arquitectura de adapters de mi tesis.
