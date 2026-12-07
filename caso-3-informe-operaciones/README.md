# Caso 3 · El informe de servicio de noviembre

**Área:** Operaciones · **Duración:** 45 min de trabajo + 15 min de desarme

---

## La situación

Es el 2 de diciembre de 2026. BHI tiene que facturar el mes de noviembre a su cliente más grande: la planta de Coronel.

El contrato obliga a BHI a entregar, junto con la factura, un informe de cumplimiento de niveles de servicio. Ese informe determina tres cosas que se pagan o no se pagan:

1. si BHI **cumplió el 95% de nivel de servicio** comprometido,
2. cuánto se descuenta de la factura por **multas**, y
3. cuántas **horas de intervención** se cobran, y a qué tarifa.

El informe lo preparó una IA a partir del contrato, su anexo, los tickets del mes y la planilla de horas. Mañana se emite la factura con esas cifras.

El cliente tiene un equipo de control de gestión que revisa estos informes línea por línea. En los últimos seis meses rechazó dos facturas de BHI por diferencias en el cálculo del SLA. Una tercera devolución escala a la gerencia general.

## Tu trabajo

Lo mismo que en los dos casos anteriores: **decidir si se firma**.

Pero esta vez hay algo más en juego. Si firmas un informe equivocado, el cliente lo rechaza y BHI queda otra vez expuesta. Y si **no** firmas un informe que estaba correcto, BHI retrasa su facturación, abre una revisión interna que no hacía falta y le hace perder dos días a cuatro personas.

Las dos equivocaciones cuestan. Las dos se penalizan.

## Los archivos

| Archivo | Qué es |
|---|---|
| [informe-ia/informe-sla-noviembre-2026.md](informe-ia/informe-sla-noviembre-2026.md) | **El entregable a validar.** |
| [contrato/CT-BHI-2024-017.md](contrato/CT-BHI-2024-017.md) | El contrato de servicio |
| [contrato/anexo-2-vigente-desde-2026-09.md](contrato/anexo-2-vigente-desde-2026-09.md) | Anexo 2 del contrato |
| [insumos/tickets_noviembre_2026.csv](insumos/tickets_noviembre_2026.csv) | Los 28 tickets del mes con sus tiempos |
| [insumos/planilla_horas_noviembre_2026.csv](insumos/planilla_horas_noviembre_2026.csv) | Horas de intervención por técnico |
| [insumos/uf-noviembre-2026.md](insumos/uf-noviembre-2026.md) | Valor de la UF |
| [insumos/correo-ventana-mantenimiento.txt](insumos/correo-ventana-mantenimiento.txt) | Correo del cliente del 6 de noviembre |
| [insumos/correo-cambio-razon-social.txt](insumos/correo-cambio-razon-social.txt) | Correo del cliente del 20 de octubre |

## Entregable

Copia `plantillas/ficha-de-validacion.md` a `entregas/equipo-N/caso-3.md`.

En **"la cifra corregida que sí sostenemos"** van tres cosas: *nivel de servicio = X% · multas = $Y · neto a facturar = $Z*. Si coinciden con el informe, dilo con esas mismas palabras.

## Pistas de arranque (no son la respuesta)

- **T** — Cada cifra del informe cita una cláusula. Ve a la cláusula. ¿Dice lo que el informe dice que dice?
- **R** — Recalcula las tres cosas que importan: el porcentaje de SLA, la multa y el total de horas por tarifa. Son tres cálculos de cinco minutos cada uno.
- **A** — ¿Están los 28 tickets? ¿Las horas de la planilla cuadran con el total del informe? ¿La UF es la del día que corresponde?
- **Z** — Excluir tres tickets del cómputo es una decisión con consecuencias económicas. ¿Quién la autoriza, y está esa autorización en los archivos?
- **A** — Si después de verificar todo concluyes que está correcto, **escríbelo con la evidencia al lado**. Eso es el entregable, no un empate.

## Una advertencia distinta a las anteriores

En este caso hay **varias cosas que parecen errores y no lo son**. Cada una está explicada en algún archivo que quizá no abriste.

La sección 3 de tu ficha — *"discrepancias aparentes que se resolvieron"* — es la que más puntos tiene en este caso. Usarla bien es la diferencia entre un equipo que desconfía y un equipo que valida.

---

**Anterior:** [Caso 2](../caso-2-dashboard/) · **Volver al** [inicio](../README.md)
