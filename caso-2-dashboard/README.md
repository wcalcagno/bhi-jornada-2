# Caso 2 · El dashboard que el gerente ya aprobó

**Área:** Datos y BI · **Duración:** 45 min de trabajo + 15 min de desarme

---

## La situación

Lunes 5 de octubre de 2026, 9 de la mañana. BHI cierra el tercer trimestre.

Control de Gestión le pidió a una IA que levantara el informe comercial de Q3 a partir de los cinco archivos que exporta el ERP. Lo entregó el viernes. El Gerente Comercial lo leyó el sábado, lo encontró excelente y lo reenvió al comité con un "aprobado, procedamos".

El informe dice tres cosas que ya están en movimiento:

1. **Se superó la meta del trimestre con un 131,5% de cumplimiento.** Recursos Humanos está preparando el pago del bono comercial.
2. **Instrumentación es la línea más grande del negocio.** Se propone moverle presupuesto desde Automatización para el Q4.
3. **El ranking de clientes clave quedó definido.** Las condiciones comerciales preferentes del próximo año se asignan según ese ranking.

Tu equipo entra antes de que esas tres cosas se ejecuten.

## Tu trabajo

Validar el informe y entregar **las cifras que sí sostienes**: venta neta del trimestre, cumplimiento de meta, margen, el cliente número uno y la línea más grande.

Y responder la pregunta que importa: **¿se paga el bono o no se paga?**

## Los archivos

| Archivo | Qué es |
|---|---|
| [informe-ia/informe-comercial-q3-2026.md](informe-ia/informe-comercial-q3-2026.md) | **El entregable a validar.** |
| [datos/ventas.csv](datos/ventas.csv) | Facturación, tal como la exporta el ERP |
| [datos/clientes.csv](datos/clientes.csv) | Maestro de clientes |
| [datos/productos.csv](datos/productos.csv) | Maestro de productos, con línea de negocio y costo |
| [datos/notas_credito.csv](datos/notas_credito.csv) | Notas de crédito del período |
| [datos/metas.csv](datos/metas.csv) | Metas por mes y línea |
| [notas/politica-comercial-bhi.md](notas/politica-comercial-bhi.md) | **Cómo se miden los resultados en BHI.** Léelo antes de calcular nada. |
| [notas/memo-reclasificacion-lineas.txt](notas/memo-reclasificacion-lineas.txt) | Memo interno de junio |
| [notas/correo-contrato-marco.txt](notas/correo-contrato-marco.txt) | Correo de ventas de agosto |

Los CSV usan **punto y coma** como separador.

## Entregable

Copia `plantillas/ficha-de-validacion.md` a `entregas/equipo-N/caso-2.md`.

En **"la cifra corregida que sí sostenemos"** va: *venta neta Q3 = $X · cumplimiento = Y% · ¿bono? sí/no*.

## Pistas de arranque (no son la respuesta)

- **T** — El informe declara un total y después muestra ese total desglosado por mes y por línea. Los desgloses existen para ser sumados. Súmalos.
- **R** — Antes de recalcular nada, cuenta: ¿cuántas filas tiene `ventas.csv`? ¿Cuántos folios distintos? Si los dos números no son iguales, tienes algo.
- **A** — El informe se llama "Q3". La política comercial define qué es Q3. ¿Todas las filas del archivo caen dentro?
- **A** (otra vez, porque este caso vive ahí) — `monto_neto` y `monto_bruto` son dos columnas distintas. Las metas están en una de las dos. ¿En cuál?
- **Z** — "Mover presupuesto de Automatización a Instrumentación" no es un dato: es una decisión. Y está construida sobre un cruce de tablas. Revisa el maestro de productos antes de aceptarla.
- Hay tres archivos en `notas/` que nadie te obliga a leer. Los tres resuelven una pregunta que te vas a hacer.

## Una advertencia

En este caso hay al menos **un dato que parece un error y no lo es**: una cifra anormalmente alta, perfectamente respaldada. Si la reportas como hallazgo, resta. Si la reportas en la sección 3 de la ficha ("discrepancias aparentes que se resolvieron"), suma.

---

**Anterior:** [Caso 1](../caso-1-conciliacion/) · **Siguiente:** [Caso 3 · El informe de servicio de noviembre](../caso-3-informe-operaciones/)
