---
title: Sistema Contable
short: SC
description: "Sistema interno para una oficina contable con cerca de 150 clientes: fichas de clientes, control mensual del IVA con responsables e indicadores al día. Reemplazó planillas impresas y revisión manual."
summary: "Sistema interno para una oficina contable con cerca de 150 clientes: fichas de clientes, control mensual del IVA e indicadores económicos."
tags: [NestJS, TypeScript, PostgreSQL, Coolify]
color: "#ef4444"
category: Freelance
year: "2025"
image: ../assets/contabilidad-inicio.png
gallery:
    - src: ../assets/contabilidad-iva.png
      caption: "IVA del mes: avance de cierre, atrasos de meses anteriores y declaraciones por plazo con su responsable y notas"
    - src: ../assets/contabilidad-clientes.png
      caption: "Clientes: personas naturales y empresas con su RUT, teléfono y día de vencimiento del IVA"
disclaimer: "Las capturas muestran un entorno de demo con datos ficticios. En producción el sistema opera con la información real de la oficina contable."
---

## Contexto

Una oficina contable con cerca de **150 clientes** controlaba sus declaraciones de IVA con una planilla impresa que se revisaba a mano cada mes. Eso traía dos personas haciendo el IVA del mismo cliente, cambios de datos que el resto del equipo no veía y declaraciones que se recordaban un mes tarde, con riesgo de multa del SII.

El sistema reemplaza ese flujo: fichas de clientes (personas y empresas relacionadas entre sí), control mensual del IVA con responsable y avance, e indicadores como la UF y la UTM siempre al día. Partió en 2025 como una demo y en 2026 se convirtió en el desarrollo real, que sigue creciendo con entregas iterativas.

Mi rol fue consultoría + decisiones de arquitectura + desarrollo backend completo; el frontend lo lleva mi compañera. Antes de dedicarme al software trabajé como asistente contable, así que el dominio (RUT, IVA, F29, plazos del SII) no tuve que aprenderlo desde cero.

## Decisiones técnicas

**Stack:** NestJS + TypeScript + PostgreSQL (TypeORM) + Vitest, desplegado con Coolify sobre un VPS.

**Módulos por dominio.** El backend se divide por contexto de negocio (clientes, declaraciones de IVA, indicadores, usuarios, historial), cada uno con su controlador, servicio, entidades, DTOs y errores. Un cambio queda localizado en un módulo en vez de repartirse por carpetas técnicas.

**El tablero del mes, listo desde el primer día.** Una tarea programada crea cada mes la declaración de cada cliente activo; el staff asigna quién se hace cargo y marca el avance. La tarea es idempotente y usa una transacción por registro: un fallo deshace solo ese cliente, no frena al resto y se reintenta en la siguiente ejecución.

**Concurrencia explícita.** Lo que se lee y después se escribe sobre una fila compartida, como asignar una declaración, se bloquea con `SELECT ... FOR UPDATE` para que dos personas no la tomen a la vez. Una edición desde un formulario lleva la versión que el usuario leyó, y si otro la cambió entretanto responde un conflicto en vez de pisarla.

**Duplicados imposibles por construcción.** Un cliente tiene una sola declaración por período, como restricción de la base de datos y no solo de la aplicación. Además, las altas con efecto legal aceptan una clave de idempotencia, así que un doble clic o un reintento no crea un registro repetido.

**Historial en la misma transacción.** Cada cambio que una persona hace sobre los datos queda registrado con quién lo hizo: si el registro falla, el cambio tampoco se hace.

**Tests del usuario impredecible.** Además del contrato de cada endpoint, los tests e2e prueban el doble clic, los requests simultáneos, actuar sobre algo que otro acaba de desactivar y el texto como lo escribe una persona (tildes, ñ, espacios, mayúsculas).

## Outcomes

- **Reemplazó la planilla impresa** y el check manual.
- **Visibilidad compartida:** el staff ve qué cliente ya fue declarado este mes y quién lo hizo.
- **Ninguna declaración se olvida:** todos los clientes activos aparecen en el tablero del mes desde el primer día.
