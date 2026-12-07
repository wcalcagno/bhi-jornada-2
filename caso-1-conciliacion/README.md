# Caso 1 · La conciliación que cuadra demasiado bien

**Área:** Finanzas · **Duración:** 45 min de trabajo + 15 min de desarme

---

## La situación

Es el 5 de noviembre de 2026. BHI SpA cierra octubre.

El analista de tesorería está con licencia médica. Para no frenar el cierre, la jefatura de finanzas le pidió a una IA que hiciera la conciliación bancaria de la cuenta corriente principal. La IA entregó el informe en cuatro minutos: ordenado, con sus pasos explicados, y con una conclusión tranquilizadora.

**La conciliación cuadra. Diferencia final: $0.**

El informe ya está en la carpeta del cierre. El Gerente de Administración y Finanzas lo va a usar mañana para dos cosas:

1. firmar el estado de situación que se envía al banco por la renovación de la línea de crédito, y
2. autorizar el pago a proveedores de la primera semana de noviembre, usando el saldo disponible que dice el informe.

Tu equipo es la revisión previa a esas dos firmas.

## Tu trabajo

Decidir si ese informe se firma o no se firma, y entregar **la cifra que sí sostienes**.

No alcanza con decir "hay errores". Al final de los 45 minutos tienes que poder decir: *el saldo conciliado al 31 de octubre es $X, y lo podemos demostrar.*

## Los archivos

| Archivo | Qué es |
|---|---|
| [informe-ia/informe-conciliacion-octubre-2026.md](informe-ia/informe-conciliacion-octubre-2026.md) | **El entregable a validar.** Lo que hizo la IA. |
| [datos/cartola_banco_andes.csv](datos/cartola_banco_andes.csv) | Cartola de la cuenta corriente 00-123-4567, tal como la exportó el banco |
| [datos/libro_mayor_cuenta_banco.csv](datos/libro_mayor_cuenta_banco.csv) | Libro mayor de la cuenta contable 1-01-02 "Banco Andes", octubre 2026 |
| [datos/tipo_cambio_dolar_observado.csv](datos/tipo_cambio_dolar_observado.csv) | Dólar observado por fecha |
| [datos/comprobante_pago_exterior.md](datos/comprobante_pago_exterior.md) | Respaldo de la transferencia al exterior de octubre |
| [datos/nota_cheque_1894.md](datos/nota_cheque_1894.md) | Copia y estado de un cheque girado en octubre |

Los CSV usan **punto y coma** como separador. Si se te abren mal, mira [AYUDA-SI-ALGO-FALLA.md](../AYUDA-SI-ALGO-FALLA.md).

## Entregable

Copia `plantillas/ficha-de-validacion.md` a `entregas/equipo-N/caso-1.md` y complétala.

En la casilla **"la cifra corregida que sí sostenemos"** va el saldo conciliado al 31 de octubre de 2026.

## Pistas de arranque (no son la respuesta)

Si no sabes por dónde empezar, el Protocolo TRAZA aplicado a este caso se ve así:

- **T** — Antes de revisar un solo ajuste: ¿el saldo de partida del informe existe en la cartola? ¿En qué fila?
- **R** — ¿Los tres ajustes que propone la IA, aplicados al saldo contable, dan el número que dice que dan? Súmalos.
- **A** — ¿Cuántos movimientos trae la cartola y cuántos corresponden a octubre? ¿Cuántos asientos tiene el libro mayor? ¿Hay algo en la cartola que no esté en el libro mayor, y al revés?
- **Z** — La IA propone *eliminar* registros contables y *agregar* una partida. Eliminar un asiento es una decisión contable. ¿Con qué respaldo la tomó?
- **A** — Una conciliación que cuadra en $0 gracias a una línea llamada "partida no identificada" no cuadra: **está tapada**. Esa línea es el mejor punto de partida de todo el caso.

## Una advertencia

Este caso premia la precisión, no el volumen. Encontrar seis cosas y equivocarte en dos puntúa peor que encontrar cuatro y probarlas. Y hay **al menos una** cosa que la IA denuncia como error y que en realidad está perfectamente bien: si la copias como hallazgo propio, pierdes puntos.

---

**Siguiente:** [Caso 2 · El dashboard que el gerente ya aprobó](../caso-2-dashboard/)
