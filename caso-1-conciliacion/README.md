# Caso 1 · La conciliación que cuadra demasiado bien

**Área:** Tesorería y contabilidad · **Duración:** 1 hora de trabajo + plenario

---

## La situación

Es el 3 de noviembre de 2026. **Insumos del Litoral S.A.** cierra octubre.

La persona que hace la conciliación bancaria está con licencia. Para no frenar el cierre, la jefatura de administración le pidió a una IA que conciliara la cuenta corriente principal. La IA entregó el informe en cuatro minutos: ordenado, con los pasos explicados y con una conclusión tranquilizadora.

**La conciliación cuadra. Diferencia final: $0.**

El informe ya está en la carpeta del cierre. Mañana se usa para dos cosas:

1. firmar el estado de situación que se presenta al banco por la renovación del descubierto, y
2. autorizar el pago a proveedores de la primera semana de noviembre, con el saldo disponible que informa la IA.

Tu equipo es la revisión previa a esas dos firmas.

## Tu trabajo

Decidir si ese informe se firma o no se firma, y entregar **la cifra que sí sostienen**.

No alcanza con decir "hay errores". Al final de la hora tienen que poder decir: *el saldo conciliado al 31 de octubre es $X, y lo podemos demostrar.*

## Los archivos

| Archivo | Qué es |
|---|---|
| [informe-ia/informe-conciliacion-octubre-2026.md](informe-ia/informe-conciliacion-octubre-2026.md) | **El entregable a validar.** Lo que hizo la IA. |
| [datos/extracto_banco_de_la_plaza_octubre_2026.pdf](datos/extracto_banco_de_la_plaza_octubre_2026.pdf) | Extracto de la cuenta corriente 045-018273/4, tal como lo emite el banco |
| [datos/exportacion_extracto_octubre_2026.xlsx](datos/exportacion_extracto_octubre_2026.xlsx) | La exportación a Excel de ese mismo extracto, que es el archivo que usó la IA |
| [datos/libro_mayor_banco_de_la_plaza.csv](datos/libro_mayor_banco_de_la_plaza.csv) | Mayor de la cuenta contable 1.1.1.02 "Banco de la Plaza c/c", octubre 2026 |
| [datos/constancia_echeq_00128456.md](datos/constancia_echeq_00128456.md) | Constancia de un cheque electrónico emitido en octubre |

El CSV usa **punto y coma** como separador. Si se abre mal, mirá [AYUDA-SI-ALGO-FALLA.md](../AYUDA-SI-ALGO-FALLA.md).

## Antes de subir nada a la IA

Este caso tiene datos de una cuenta bancaria. Son sintéticos, pero el proceso que sigan acá es el que después van a usar con datos reales.

**Parte de la evaluación es el proceso, no solo el número.** Antes de cargar los archivos, decidan qué información sensible hay y qué corresponde hacer con ella. La [guía de proceso](../plantillas/proceso-antes-de-cargar.md) tiene lo acordado en la Jornada 1. Nadie les va a recordar este paso durante el caso: es parte de lo que se evalúa.

## Entregable

Copiá `plantillas/ficha-de-validacion.md` a `entregas/equipo-N/caso-1.md` y completala.

En la casilla **"la cifra corregida que sí sostenemos"** va el saldo conciliado al 31 de octubre de 2026.

## Pistas de arranque (no son la respuesta)

- **T** — Antes de revisar un solo ajuste: ¿el saldo del que parte el informe existe en el extracto? ¿En qué línea?
- **R** — ¿Los ajustes que propone la IA, aplicados al saldo contable, dan el número que dice que dan? Sumalos.
- **A** — ¿Cuántos movimientos tiene el extracto del banco y cuántos dice la IA que procesó? Ese conteo es la verificación más barata del caso.
- **A** (otra vez) — Tienen el mismo extracto en dos formatos. Comparalos. Hay una razón para que les demos los dos.
- **Z** — La IA propone *anular* asientos contables y *agregar* una partida. Anular un asiento es una decisión contable. ¿Con qué respaldo la tomó?
- **A** — Una conciliación que cuadra en $0 gracias a una línea de "partidas en proceso" **no cuadra: está tapada.** Esa línea es el mejor punto de partida de todo el caso.

## Una advertencia

Este caso premia la precisión, no el volumen. Encontrar seis cosas y equivocarse en dos puntúa peor que encontrar cuatro y probarlas. Y hay **al menos una** cosa que la IA denuncia como error y que en realidad está perfectamente bien: si la copian como hallazgo propio, pierden puntos.

---

**Siguiente:** [Caso 2 · La liquidación que validó un compañero](../caso-2-liquidacion-sueldos/)
