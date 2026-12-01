---
title: Sistema Contable
short: SC
description: "Sistema interno para una oficina contable: fichas de clientes, control mensual de las declaraciones de IVA con asignación del trabajo e indicadores económicos al día. Reemplazó un flujo de planillas impresas y revisión manual por una plataforma única con el estado de cada cliente. Cerca de 150 clientes, en producción y en evolución continua."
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

Una oficina contable que gestiona cerca de **150 clientes**. Hasta antes de este sistema, el flujo era completamente manual: una planilla con los clientes que se imprimía y se chequeaba a mano cada mes para llevar el control de qué declaraciones de IVA ya estaban hechas.

Puntos de dolor típicos de ese tipo de flujo:

- **Doble visita al mismo cliente** cuando dos personas del staff hacían el IVA del mismo cliente por falta de coordinación visible en tiempo real.
- **Falta de sincronización al actualizar datos del cliente**: cuando alguien actualizaba información de un cliente, el resto del equipo no se enteraba hasta que la siguiente persona la necesitaba.
- **Declaraciones olvidadas**: con cerca de 150 clientes y revisión visual sobre papel, era frecuente acordarse de un IVA pendiente un mes después con el riesgo de multa del SII asociado.

El staff actual son 2 personas, pero el sistema está diseñado para escalar con el equipo.

El proyecto partió en 2025 como una demo. En 2026 se convirtió en el desarrollo real, que hoy está en producción y sigue creciendo con entregas iterativas.

Mi rol fue consultoría + decisiones de arquitectura + desarrollo backend completo; el frontend lo lleva mi compañera. Una ventaja en este proyecto: trabajé como asistente contable en esta misma oficina, así que el dominio (RUT, IVA, F29, plazos del SII, certificado digital) no necesité aprenderlo desde cero. Entiendo cómo trabaja una oficina contable día a día.

## Decisiones técnicas

**Stack:** NestJS 12 + TypeScript + PostgreSQL (TypeORM) + class-validator + Vitest. Despliegue en Coolify sobre VPS.

**Modularización por dominio.** El backend está dividido en módulos por contexto de negocio (clientes, declaraciones de IVA, indicadores económicos, usuarios del staff), cada uno autocontenido con su controlador, servicio, entidades, DTOs y errores. Un cambio queda localizado en un módulo en vez de tocar varias carpetas técnicas.

**Permisos por cargo.** La oficina recibe practicantes y refuerzo de temporada en verano, así que no tendría sentido que todos tuvieran los mismos permisos: cada cargo abre solo lo que esa persona necesita según su rol en la oficina.

**Clientes como personas y empresas relacionadas.** Una oficina contable no lleva clientes sueltos: la misma persona puede ser cliente y además estar detrás de una o varias empresas. Las fichas reflejan esa relación, así que desde un cliente se llega a todo lo que lo rodea.

**Control mensual del IVA.** Una tarea programada crea cada mes el registro de declaración de todos los clientes activos. El staff asigna quién se hace cargo de cada uno y marca su avance, así que el tablero del mes está completo desde el primer día y las declaraciones dejan de depender de la memoria del equipo.

**Unicidad estructural (cliente + período) para las declaraciones de IVA.** Un cliente solo puede tener una declaración por mes a nivel de base de datos, no solo a nivel de aplicación. Defensa estructural contra duplicados aunque el código se equivoque o una request llegue dos veces.

**Altas a prueba de doble clic.** Las altas que no deben repetirse aceptan una clave de idempotencia: si un doble clic o un reintento manda la misma alta dos veces, el sistema responde lo mismo sin crear un duplicado.

**Historial de cambios.** Todo cambio que una persona hace sobre los datos queda registrado con quién lo hizo, en la misma transacción que el cambio: si uno falla, no queda el otro.

**Indicadores económicos al día.** Un módulo dedicado sincroniza la UF y la UTM desde una API pública chilena, para que el staff no tenga que ir a buscarlas cada vez.

**Tests del usuario impredecible.** Además del contrato de cada endpoint, los tests e2e prueban lo que hace la gente real: doble clic y requests simultáneos, actuar sobre algo que otro acaba de desactivar, y texto escrito como lo escribe una persona (tildes, ñ, espacios, mayúsculas).

## Outcomes

- **Sistema en producción**, reemplazando completamente el flujo de planillas impresas + check manual.
- **Visibilidad compartida en tiempo real**: el staff ve qué cliente ya fue declarado este mes y quién lo hizo, así que la doble visita por descoordinación deja de pasar.
- **Ninguna declaración depende de la memoria**: todos los clientes activos aparecen en el tablero del mes desde el primer día.
- **Datos del cliente sincronizados**: cualquier actualización la ve todo el equipo de inmediato.
- **Sistema en evolución activa**: liberamos features nuevas con cierta regularidad, ajustando el sistema al flujo real del staff a medida que el día a día revela necesidades. Es un proyecto de iteración continua, no un entregable cerrado.
