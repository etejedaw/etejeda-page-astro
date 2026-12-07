---
title: Dawn Grimorio
short: DG
description: "Fork del tema oficial de Ghost para mi blog: dark mode para lectura nocturna, índice sticky, barra de progreso y más de cuarenta cambios, sin jQuery y con deploy automático por GitHub Actions."
summary: "Fork del tema Dawn de Ghost para mi blog: dark mode para lectura nocturna, índice sticky, barra de progreso y más de cuarenta mejoras."
tags: [Ghost, Handlebars, GitHub Actions, Claude Code]
color: "#e0a93b"
category: Personal
year: "2026"
github: https://github.com/etejedaw/ghost-blog-dawn
url: https://blog.etejeda.dev
image: ../assets/dawn-grimorio-home.png
gallery:
    - src: ../assets/dawn-grimorio-toc.png
      caption: "TOC sticky a la derecha con heading activo destacado en color accent, sobre el dark mode rediseñado para lectura nocturna"
    - src: ../assets/dawn-grimorio-404.png
      caption: "Página 404 propia en español con CTAs y sección 'Pero quizá te interesen estos posts' (3 destacados con fallback a recientes)"
---

## Contexto

Para escribir de forma sostenida elegí [Ghost](https://ghost.org/) en vez de un generador estático: un editor con borradores, publicación programada y suscriptores baja el roce a "abrir el admin y escribir". Como tema partí del oficial, [Dawn](https://github.com/TryGhost/Dawn), y lo forkeé para llevarlo a lo que necesita un blog técnico: la paleta de [etejeda.dev](https://etejeda.dev), un dark mode cómodo para leer de noche, índice, barra de progreso y botón para copiar código.

Buena parte del trabajo la hice con Claude Code: yo decidí qué quería y por qué, y usé la IA para acelerar la implementación y descubrir APIs de Ghost que no conocía.

## Decisiones técnicas

**Stack:** Ghost 5 + Handlebars + Gulp, con deploy por GitHub Actions. El fork mantiene el tema oficial como upstream para traer sus parches.

**Menos dependencias.** Saqué jQuery (~87 kB) y Owl Carousel: el carrusel de posts destacados quedó en scroll-snap de CSS y unas 50 líneas de JavaScript.

**Dark mode pensado para leer.** Fondos más suaves que el original, texto que cumple WCAG AA y un toggle manual que se impone a la preferencia del sistema operativo.

**Índice sticky con el heading activo**, marcado con `IntersectionObserver` y sin polling, en los posts de más de 8 minutos.

**SEO y deploy.** Cada post lleva su JSON-LD `BlogPosting`, y cada push a `main` compila y despliega el tema, con caché de dependencias por el hash del lockfile.

## Outcomes

- **Sirve todos los posts** de [blog.etejeda.dev](https://blog.etejeda.dev).
- **Bundle más liviano** y menos piezas que se rompan cuando Ghost se actualice.
- **Unos cuarenta cambios documentados** en el README, cada uno con su razón.
