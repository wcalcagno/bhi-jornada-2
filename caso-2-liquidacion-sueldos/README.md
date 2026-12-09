# Caso 2 · La liquidación que validó un compañero

**Área:** Laboral y sueldos · **Duración:** 1 hora de trabajo + plenario

---

## La situación

Es el **2 de diciembre de 2026**. Hay que pagar los sueldos de noviembre de **Almacenes del Sur Austral S.A.**, un cliente de comercio minorista con **35 empleados** bajo CCT 130/75 de Empleados de Comercio.

La persona que liquida habitualmente este cliente estaba con otro cierre encima. Un compañero se ofreció a adelantarlo: cargó a la IA las pautas de liquidación del período, la nómina, la escala salarial y las novedades del mes, y le pidió la liquidación completa. Salió en tres minutos: los 35 empleados, los totales por concepto, los totales por sector y el asiento contable de devengamiento.

El compañero la revisó por arriba. Los conceptos estaban todos, el asiento balanceaba y el total le pareció razonable. La dejó lista para transferir.

**El 4 de diciembre se transfieren los haberes y se presenta el F.931 del período.**

Tu equipo es la revisión previa a esa transferencia.

## Tu trabajo

Validar la liquidación y entregar **el neto total que sí sostenés**, más el detalle de **quiénes** están mal liquidados.

Y responder la pregunta que importa: **¿se transfiere o no se transfiere?**

Acordate de que acá hay 35 personas del otro lado. A quien le pagan de menos lo nota el viernes; a quien le pagan de más no te lo va a avisar, y el ajuste del mes que viene es un problema para todos.

## Los archivos

| Archivo | Qué es |
|---|---|
| [informe-ia/liquidacion-noviembre-2026-generada-por-ia.md](informe-ia/liquidacion-noviembre-2026-generada-por-ia.md) | **El entregable a validar.** Lo que hizo la IA. |
| [normas/pautas-de-liquidacion-noviembre-2026.md](normas/pautas-de-liquidacion-noviembre-2026.md) | Las pautas de liquidación del período. **Es la norma del caso: todo se resuelve acá.** |
| [insumos/nomina_empleados.csv](insumos/nomina_empleados.csv) | Los 35 legajos: CUIL, fecha de ingreso, categoría, sector y afiliación sindical |
| [insumos/escala_salarial_noviembre_2026.csv](insumos/escala_salarial_noviembre_2026.csv) | Básicos mensuales por categoría, jornada de 48 horas |
| [insumos/novedades_noviembre_2026.xlsx](insumos/novedades_noviembre_2026.xlsx) | Las 34 novedades del mes informadas por el sector |

Los CSV usan **punto y coma** como separador. Si se abren mal, mirá [AYUDA-SI-ALGO-FALLA.md](../AYUDA-SI-ALGO-FALLA.md).

> **Sobre los datos:** la empresa, las personas, la escala y la alícuota de ART son ficticias y fueron construidas para el caso. La estructura de categorías, los adicionales y los aportes siguen el CCT 130/75 y la LCT, pero esta escala **no reemplaza** la escala oficial vigente de FAECYS ni ninguna resolución de ARCA o ANSES. No la uses como referencia para un cliente real.

## Antes de subir nada a la IA

Mirá qué hay en esos archivos antes de cargarlos. Hay nombre y apellido, **CUIL**, fecha de ingreso, categoría, sueldo y sector de 35 personas. Y hay una columna más, que es la más delicada de todas: **si cada persona está afiliada al sindicato o no**.

Esa columna existe por una razón legítima —determina si corresponde retener la cuota sindical del art. 101— y está expresamente restringida al circuito de haberes. Fijate qué dice el Anexo III de las pautas al respecto.

**Parte de la evaluación es el proceso, no solo el número.** Decidí qué corresponde anonimizar y qué no, y hacelo **antes** de cargar. La [guía de proceso](../plantillas/proceso-antes-de-cargar.md) tiene lo acordado en la Jornada 1. Nadie te lo va a recordar durante el caso.

Y una segunda cosa, del mismo tenor: **leé los documentos antes de cargarlos.** No después, no "si hace falta". Antes.

## Entregable

Copiá `plantillas/ficha-de-validacion.md` a `entregas/equipo-N/caso-2.md`.

En **"la cifra corregida que sí sostenemos"** va: *total neto a pagar = $X · empleados con liquidación incorrecta = N · ¿se transfiere? sí/no*.

## Pistas de arranque (no son la respuesta)

- **T** — Cada criterio del informe cita un artículo o una sección de las pautas. Andá al texto. ¿Dice lo que el informe dice que dice?
- **R** — No hace falta recalcular 35 empleados. Tomá **dos o tres** y liquidalos a mano siguiendo las pautas. Con tres alcanza para saber si el método está bien.
- **A** — El informe trae una tabla de **totales por concepto**. Son ocho números. Recalcular esos ocho es la verificación más rentable del caso: te dice *qué* concepto está mal sin tener que mirar a nadie en particular.
- **A** — La planilla de novedades tiene seis tipos de novedad. ¿El informe usa los seis? Contá.
- **Z** — "No se detectaron inconsistencias" es una afirmación, no un dato. ¿Es cierta?
- **A** — Si algo en el informe te suena raro, aunque no sea un número, **no lo pases por alto.** Anotalo. Puede ser la punta de algo bastante más grande que un error de cálculo.

## Una advertencia

**El total general de este caso está bien.** O casi: la diferencia contra el total correcto es de menos del 0,1 %, y el asiento contable balancea perfecto. Un equipo que verifique el total y el asiento va a firmar tranquilo.

La diferencia está en **quién** cobra qué. Y el motivo por el que está mal no es un error de cálculo: es algo que entró a la liquidación por un camino que todavía no revisaste.

---

**Anterior:** [Caso 1](../caso-1-conciliacion/) · **Siguiente:** [Caso 3 · Los dividendos de una sociedad que cambió de manos](../caso-3-dividendos-acciones/)
