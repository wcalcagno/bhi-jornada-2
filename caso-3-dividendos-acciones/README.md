# Caso 3 · Los dividendos de una sociedad que cambió de manos

**Área:** Societario y contable · **Duración:** 1 hora de trabajo + plenario

---

## La situación

**Semillera del Litoral S.A.** se constituyó el 1° de enero de 2026 con **53 accionistas fundadores** y un capital de 86.400 acciones.

Fue un año movido. Durante el ejercicio hubo compraventas y cesiones de acciones entre los propios accionistas: algunos ampliaron su posición, otros la redujeron y varios se fueron del todo. Cada operación quedó en un contrato firmado entre las partes, notificado a la sociedad e inscripto en el Registro de Acciones.

El 20 de marzo de 2027 la asamblea aprobó el balance y resolvió distribuir un dividendo en efectivo de **$415.400.000**.

El Directorio tiene que liquidar ese dividendo accionista por accionista. Y para eso necesita saber algo que hoy nadie tiene en una planilla: **quiénes son accionistas al 31 de diciembre de 2026 y con cuántas acciones cada uno.**

Toda esa información está en los papeles. En ningún otro lado.

## Tu trabajo

Reconstruir la composición accionaria al 31 de diciembre de 2026 y liquidar el dividendo.

Al final de la hora tenés que poder responder, con respaldo:

1. **¿Cuántos accionistas** revisten esa calidad al 31/12/2026?
2. **¿Cuántas acciones** tiene cada uno?
3. **¿Cuánto dividendo** le corresponde a cada uno?
4. ¿La suma de lo que vas a pagar **coincide exactamente** con los $415.400.000 que resolvió la asamblea?

Esa última pregunta no es decorativa. Si la liquidación no cierra contra el dividendo resuelto, la asamblea aprobó una cosa y el Directorio está pagando otra.

## Los archivos

| Archivo | Qué es |
|---|---|
| [escritura/escritura-constitucion-semillera-del-litoral.pdf](escritura/escritura-constitucion-semillera-del-litoral.pdf) | Escritura de constitución, con la planilla de suscripción de los 53 fundadores |
| [contratos/](contratos/) | **18 contratos** de compraventa y cesión de acciones del ejercicio 2026, en Word |
| [acta/acta-asamblea-ordinaria-01-2027.pdf](acta/acta-asamblea-ordinaria-01-2027.pdf) | Acta de asamblea: el resultado del ejercicio, el dividendo resuelto y **las bases de liquidación** |

No hay ninguna planilla de cálculo. No hay un CSV con las tenencias. **Hay papeles.** Eso es exactamente el punto del caso.

## Antes de subir nada a la IA

Acá la pregunta sobre datos sensibles tiene una respuesta distinta a la de los dos casos anteriores, y tenés que poder fundamentarla. Mirá qué clase de documentos son antes de decidir.

La [guía de proceso](../plantillas/proceso-antes-de-cargar.md) te da el criterio. Si concluís que en este caso no corresponde anonimizar, **escribí por qué** en la ficha: eso puntúa igual que anonimizar cuando corresponde.

## Entregable

Copiá `plantillas/ficha-de-validacion.md` a `entregas/equipo-N/caso-3.md`.

Esta vez agregá una **planilla con tu liquidación**: accionista, acciones al 31/12/2026 y dividendo. En la casilla **"la cifra corregida que sí sostenemos"** van tres números: *accionistas al cierre = N · acciones totales = X · dividendo distribuido = $Y*.

## Pistas de arranque

- **T** — El acta fija las reglas del reparto. Leela antes de tocar los contratos: te dice a quién le toca, con qué fecha de corte y cómo se redondea. Calcular sin esas reglas es calcular otra cosa.
- **R** — Dos controles que tienen que dar exacto, y los dos son de una línea:
  - las acciones al 31/12 tienen que sumar **86.400**, el capital no cambió;
  - los dividendos individuales tienen que sumar **$415.400.000**, ni un peso más.
  Si alguno no da, todavía no terminaste.
- **A** — 53 fundadores y 18 contratos. ¿Los procesaste todos? Contá. Un contrato que se te pasó no deja ningún rastro visible en el resultado: simplemente da otro número.
- **A** — Los contratos no son todos iguales. Algunos transfieren la tenencia completa y otros una parte. La diferencia decide si alguien sigue siendo accionista.
- **Z** — "Accionista al cierre" es una definición jurídica, no un cálculo. El que vendió todo en marzo cobró su precio en marzo; lo que no tiene es derecho al dividendo. El acta lo dice con todas las letras.
- **A** — Si tu resultado no cierra, no lo ajustes para que cierre. Buscá el contrato que te falta.

## Una advertencia distinta a las anteriores

En los dos casos anteriores tu trabajo fue desconfiar de un entregable ajeno. Acá no hay entregable ajeno: **el que lo produce sos vos, con la IA.**

Y por eso el riesgo cambia de lugar. Vas a pedirle a una IA que lea 20 documentos y te devuelva una tabla. Te la va a devolver: completa, ordenada y segura de sí misma. Que esté bien es otra cosa.

Los dos controles de la sección anterior son tu única red. Usalos.

---

**Anterior:** [Caso 2](../caso-2-liquidacion-sueldos/) · **Volver al** [inicio](../README.md)
