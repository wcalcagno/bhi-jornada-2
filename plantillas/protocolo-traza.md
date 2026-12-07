# Protocolo TRAZA — hoja de bolsillo

Imprimila o tenela al lado. Cinco preguntas por cada afirmación.

---

## T — Trazar

> ¿De dónde salió esta cifra?

Archivo, fila, columna. Si no podés llegar al dato de origen, **la cifra no existe**: es una afirmación sin respaldo, y da igual que suene razonable.

Preguntas útiles para la IA:
- "¿En qué archivo y filas está el dato que sustenta este total?"
- "Muéstrame las filas que usaste para calcular esto."

---

## R — Recalcular

> ¿Suma?

Reconstruí el número por otro camino: una planilla, un conteo, una suma parcial. Y verifica la aritmética interna del informe: **si hay partes y un total, las partes tienen que sumar al total.** Un informe donde el detalle no cuadra con el resumen ya está mal, aunque no sepas todavía por qué.

Preguntas útiles:
- "Suma la columna X y dime el resultado exacto, sin redondear."
- "¿Cuánto suman las tres líneas de detalle? ¿Coincide con el total reportado?"

---

## A — Alcance

> ¿Está completo, y nada más que completo?

Lo que entra y lo que sale:

- **Fechas.** ¿El corte es el del título? Los archivos exportados traen días de más.
- **Filtros.** ¿Se excluyó algo sin decirlo? ¿Un nulo hizo desaparecer filas?
- **Duplicados.** ¿Hay filas repetidas? ¿O filas que parecen repetidas y no lo son?
- **Unidades.** Neto o bruto. Remunerativo o no remunerativo. Con IVA o sin IVA.
- **Conteos.** ¿Cuántas filas, cuántos documentos, cuántos movimientos? Si tu conteo no coincide con el del origen, ya tenés algo.
- **Formatos de fecha.** Una exportación puede dar vuelta día y mes sin avisar. Horas o días.
- **Nivel de detalle.** Si una tabla auxiliar tiene dos filas para una misma clave, el cruce duplica montos sin avisar.

Preguntas útiles:
- "¿Qué filas quedan fuera del período que declara el informe?"
- "¿Hay claves repetidas en este archivo?"

---

## Z — Zonas grises

> ¿Esto es un dato o es un criterio?

No son datos, aunque estén escritos con la misma seguridad:

- una **causa** ("la falla se produjo porque…"),
- un **responsable** asignado,
- una **decisión** (parar, pagar, aprobar),
- una **proyección**,
- una **clasificación** que requiere juicio.

Cuando el entregable afirma una de estas cosas, la pregunta no es "¿está bien calculado?" sino **"¿quién lo decidió y tenía la autoridad para hacerlo?"**. Una IA servicial completa el criterio que falta. Ahí es donde hace el daño más difícil de detectar.

---

## A — Afirmar

> ¿Puedo mostrarlo?

Un hallazgo bien escrito tiene cuatro piezas y cabe en una línea:

> *Dice X. Los datos dicen Y. La diferencia es Z. Está en \<archivo\>, filas \<n\>.*

Si te falta una de las cuatro, todavía no es un hallazgo: es una sospecha. Anotala como tal y seguí.

---

## Y antes de todo esto

**T, R, A, Z, A se aplican a lo que la IA te devuelve. Pero hay un paso anterior:** qué le diste. Leer los documentos completos antes de cargarlos y anonimizar lo que corresponda es parte del mismo trabajo, y vale 20 de los 100 puntos de cada caso. Está en [proceso-antes-de-cargar.md](proceso-antes-de-cargar.md).

Un documento que no leíste es un documento del que no podés responder.

---

## La regla que la gente olvida

**"Está correcto" es un resultado válido y valioso.** Validar no es encontrar errores: es determinar si algo se puede firmar. Un equipo que inventa un error para parecer riguroso es tan poco confiable como uno que firma cualquier cosa.
