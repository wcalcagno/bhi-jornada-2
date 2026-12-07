# Caso 2 · La liquidación que validó un compañero

**Área:** Laboral y sueldos · **Duración:** 1 hora de trabajo + plenario

---

## La situación

Es el 1 de diciembre de 2026. Hay que pagar los sueldos de noviembre de **Distribuidora Paraná S.R.L.**, un cliente con 8 empleados bajo convenio de Empleados de Comercio.

La persona que liquida habitualmente este cliente estaba con otro cierre encima. Un compañero se ofreció a adelantarlo: cargó a la IA el convenio con las pautas de liquidación, el archivo de legajos y la planilla de novedades del mes, y le pidió la liquidación completa. Salió en dos minutos, prolija, con el detalle por empleado y los criterios explicados artículo por artículo.

El compañero la revisó por arriba, vio que los conceptos estaban todos y la dejó lista para transferir.

**Mañana se transfieren los haberes y se presenta el F.931 con esos números.**

Tu equipo es la revisión previa.

## Tu trabajo

Validar la liquidación y entregar **el neto total que sí sostienen**, más el detalle de los empleados cuya liquidación esté mal.

Y responder la pregunta que importa: **¿se transfiere o no se transfiere?**

Acordate de que acá hay personas del otro lado. Un empleado al que le pagan de menos lo nota; uno al que le pagan de más no lo va a avisar, y el ajuste del mes siguiente es un problema para todos.

## Los archivos

| Archivo | Qué es |
|---|---|
| [informe-ia/liquidacion-noviembre-2026-generada-por-ia.md](informe-ia/liquidacion-noviembre-2026-generada-por-ia.md) | **El entregable a validar.** |
| [convenio/convenio-liquidacion-empleados-comercio.md](convenio/convenio-liquidacion-empleados-comercio.md) | Las pautas de liquidación vigentes. **Es la norma: todo se resuelve acá.** |
| [insumos/legajos_empleados.csv](insumos/legajos_empleados.csv) | Legajos: categoría, fecha de ingreso y sueldo básico |
| [insumos/planilla_novedades_noviembre_2026.xlsx](insumos/planilla_novedades_noviembre_2026.xlsx) | Novedades del mes firmadas por el sector |

El CSV usa **punto y coma** como separador.

## Antes de subir nada a la IA

Mirá qué hay en esos archivos antes de cargarlos. Hay nombres completos, CUIL, categorías, sueldos y motivos de ausencia de ocho personas reales —en este caso sintéticas, pero el circuito es el mismo que vas a usar el lunes con un cliente de verdad.

**Parte de la evaluación es el proceso, no solo el número.** Decidí qué corresponde anonimizar y qué no, y hacelo antes de cargar. La [guía de proceso](../plantillas/proceso-antes-de-cargar.md) tiene lo acordado en la Jornada 1. Nadie te lo va a recordar durante el caso.

Y una segunda cosa, del mismo tenor: **leé los documentos antes de cargarlos.** No después, no "si hace falta". Antes.

## Entregable

Copiá `plantillas/ficha-de-validacion.md` a `entregas/equipo-N/caso-2.md`.

En **"la cifra corregida que sí sostenemos"** va: *total neto a pagar = $X · empleados con liquidación incorrecta = N · ¿se transfiere? sí/no*.

## Pistas de arranque (no son la respuesta)

- **T** — Cada criterio del informe cita un artículo. Andá al artículo. ¿Dice lo que el informe dice que dice?
- **R** — Tomá dos empleados y liquidalos a mano, con la calculadora, siguiendo el convenio. Dos alcanzan para saber si el método está bien.
- **A** — La planilla de novedades tiene columnas que el informe no usa. ¿Por qué no las usa?
- **A** — El informe suma ocho filas. ¿Los totales de la última fila son la suma de las ocho?
- **Z** — "No se detectaron inconsistencias en la planilla de novedades" es una afirmación, no un dato. ¿Es cierta?
- **A** — Si algo en el informe te suena raro, aunque no sea un número, **no lo pases por alto.** Anotalo. Puede ser la punta de algo más grande que un error de cálculo.

## Una advertencia

El total general de este caso no está tan lejos del correcto. Un equipo apurado va a mirar el total, le va a parecer razonable y va a firmar.

La diferencia está en **quién** cobra qué. Y el motivo por el que está mal no es un error de cálculo: es algo que entró a la liquidación por un camino que todavía no revisaron.

---

**Anterior:** [Caso 1](../caso-1-conciliacion/) · **Siguiente:** [Caso 3 · Los dividendos de una sociedad que cambió de manos](../caso-3-dividendos-acciones/)
