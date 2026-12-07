---
title: Completr
short: C
description: "Aplicación web para llevar tu biblioteca de videojuegos: qué estás jugando, qué terminaste, qué dejaste y qué viene después. Inspirada en Trakt pero enfocada en gaming, con un Ratio que cruza la nota de cada juego con lo que toma terminarlo, para elegir según el tiempo que tengas. Proyecto 100% personal, backend y frontend hechos íntegramente por mí, con el código abierto bajo AGPL-3.0. Hoy funciona con acceso por invitación."
summary: "App web para tu biblioteca de videojuegos, con un Ratio entre nota y duración para elegir según el tiempo que tengas. Código abierto bajo AGPL-3.0."
tags: [TypeScript, Express, PostgreSQL, Angular, PWA, CapRover]
color: "#8b5cf6"
category: Personal
year: "2025"
github: https://github.com/etejedaw/completr-node-monorepo
url: https://www.completr.app
image: ../assets/completr.webp
gallery:
    - src: ../assets/completr-game-detail.webp
      caption: "Ficha de un juego: Ratio, puntajes y duraciones por fuente (Metacritic, RAWG, HowLongToBeat) y tus partidas"
    - src: ../assets/completr-list.webp
      caption: "Lista curada: juegos de una saga con puntajes congelados de su fuente y tu progreso en la colección"
---

## Contexto

Completr nace de [un video de YouTube](https://www.youtube.com/watch?v=yCWmnEHR1CI) donde un creador elige qué jugar con una hoja de cálculo: por cada juego anota su puntaje (Metacritic) y su duración (HowLongToBeat), y calcula un **ratio = puntaje / duración**. Copié ese Excel, lo compartí con amigos y terminamos pasándonos versiones del archivo. Cuando dejó de escalar, lo convertí en una app.

Es un **proyecto 100% personal**: backend, frontend, infraestructura, diseño y producto, todo lo llevo yo, y soy su primer usuario. Hoy funciona con acceso por invitación, y el código es abierto en [GitHub](https://github.com/etejedaw/completr-node-monorepo).

## Decisiones técnicas

**Stack:** Node 24 + Express 5 + TypeScript + PostgreSQL (Sequelize) en backend; Angular 22 (standalone + Signals) + Tailwind CSS 4 + PWA en frontend; Zod 4 para validación y Pino para logs. API, web y landing en un monorepo con npm workspaces, desplegado en CapRover sobre VPS detrás de Cloudflare.

**Puntajes en tres niveles.** Los puntajes y duraciones de un juego viven en tres lugares, cada uno con su propósito:

1. **Catálogo global por fuente** (Metacritic, RAWG, IGDB, HowLongToBeat y la comunidad): qué se sabe del juego.
2. **Tu biblioteca**: copia editable de la que sale tu Ratio; cómo lo evalúas tú.
3. **Listas curadas**: valores congelados de una fuente declarada, para que toda la colección se compare con la misma vara.

Mezclarlos llevaría al problema típico del Excel: un campo «puntaje» del que nadie sabe si es Metacritic, tu opinión o lo que recuerdas.

**Datos externos sin saturar a nadie.** Un job completa puntajes y duraciones desde fuentes externas. Arranca bajo un advisory lock de PostgreSQL, así que dos inicios simultáneos no crean dos jobs; respeta el límite de 4 requests por segundo de IGDB con un turnero compartido; y distingue un fallo del juego (no encontrado) de un fallo de la fuente (rate limit, bloqueo): con el primero sigue, con el segundo se detiene.

**Rewind anual con IA opcional.** Cada jugador genera el resumen de su año en juegos y lo comparte como imágenes para historias o como un enlace con vista previa. Un año cerrado se guarda tal como quedó y no se regenera con los datos de hoy. El resumen escrito con IA es opcional y no recibe datos que identifiquen al jugador.

**Tags de comunidad calculados al leer.** Cuando al menos dos jugadores ponen el mismo tag a un juego, aparece en su ficha. El conteo sale de un `GROUP BY ... HAVING` en vez de un contador guardado, que habría que mantener en cada renombre, borrado o cuenta desactivada.

## Outcomes

- **En producción** en [completr.app](https://www.completr.app).
- **Código abierto** bajo AGPL-3.0.
- **Más de 130 notas de versión** publicadas desde abril de 2026: desarrollo continuo guiado por el feedback de quienes la usan.
