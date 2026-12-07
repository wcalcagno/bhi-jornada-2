# Protocolo TRAZA — hoja de bolsillo

Imprímela o tenla al lado. Cinco preguntas por cada afirmación.

---

## T — Trazar

> ¿De dónde salió esta cifra?

Archivo, fila, columna. Si no puedes llegar al dato de origen, **la cifra no existe**: es una afirmación sin respaldo, y da igual que suene razonable.

Preguntas útiles para la IA:
- "¿En qué archivo y filas está el dato que sustenta este total?"
- "Muéstrame las filas que usaste para calcular esto."

---

## R — Recalcular

> ¿Suma?

Reconstruye el número por otro camino: una planilla, un conteo, una suma parcial. Y verifica la aritmética interna del informe: **si hay partes y un total, las partes tienen que sumar al total.** Un informe donde el detalle no cuadra con el resumen ya está mal, aunque no sepas todavía por qué.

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
- **Unidades.** Neto o bruto. Con IVA o sin IVA. Pesos o dólares. Horas o días.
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

Si te falta una de las cuatro, todavía no es un hallazgo: es una sospecha. Anótala como tal y sigue.

---

## La regla que la gente olvida

**"Está correcto" es un resultado válido y valioso.** Validar no es encontrar errores: es determinar si algo se puede firmar. Un equipo que inventa un error para parecer riguroso es tan poco confiable como uno que firma cualquier cosa.
