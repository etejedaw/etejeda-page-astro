---
title: SMC2SFC2
short: SF
description: "Conversor de ROMs de SNES (.smc ↔ .sfc) que corre 100% en el navegador: el rescate de un proyecto abandonado que quedó caído en Heroku, reescrito en Astro y TypeScript como PWA."
summary: "Conversor de ROMs de SNES (.smc ↔ .sfc) que corre 100% en el navegador. Rescate de un proyecto abandonado, reescrito en Astro y TypeScript."
tags: [Astro, TypeScript, PWA, Cloudflare Workers]
color: "#2d4f9e"
category: Personal
year: "2026"
github: https://github.com/etejedaw/smc2sfc2
url: https://smc2sfc2.etejeda.dev
image: ../assets/smc2sfc2.png
---

## Contexto

Usaba [mwmccarthy/smc2sfc2](https://github.com/mwmccarthy/smc2sfc2) para convertir ROMs de SNES entre `.smc` (con un header de 512 bytes) y `.sfc` (sin header). Cuando Heroku terminó su tier gratuito, el sitio quedó caído y nadie lo migró. Años después lo rescaté: mismo propósito, stack mínimo y crédito al autor original en el repo y en la app.

## Decisiones técnicas

**Stack:** Astro 6 + TypeScript + [fflate](https://github.com/101arrowz/fflate), desplegado como sitio estático en Cloudflare Workers.

**100% en el navegador.** El original subía las ROMs a un servidor Flask para convertirlas. Ahora la conversión ocurre en el cliente con `ArrayBuffer` y `Blob`: las ROMs nunca salen del equipo del usuario y no hay servidor que mantener, justo lo que mató al original.

**Parser propio del header de SNES.** Muestra el título interno, la región, el tipo (HiROM o LoROM, detectado por el checksum complementario) y el coprocesador, a partir de la [especificación del header](https://snes.nesdev.org/wiki/ROM_header).

**Lotes con deduplicación.** Arrastras varias ROMs, las que se repiten se descartan con un hash SHA-256 de la Web Crypto API y el resultado se descarga en un solo ZIP.

**Seguridad y modo offline.** CSP estricta sin `unsafe-inline`, HSTS y el resto de los headers declarados en un archivo `_headers`, y una PWA que funciona sin conexión.

## Outcomes

- **Reemplaza el deploy caído** del proyecto original, ahora en [smc2sfc2.etejeda.dev](https://smc2sfc2.etejeda.dev).
- **Stack reducido a la mitad:** de Flask + React + Webpack + Heroku a Astro + TypeScript + Cloudflare Workers.
- **Privacidad por construcción:** no hay un servidor que pueda filtrar o perder las ROMs.
