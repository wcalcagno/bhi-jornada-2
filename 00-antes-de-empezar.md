# Antes de empezar

Cinco minutos de lectura. Te ahorran la mitad de los errores del día.

## 1. Qué necesitás tener listo

- **Claude** abierto: Claude Code en tu terminal, o Claude en el navegador. Cualquiera de los dos sirve.
- La carpeta de la jornada descomprimida en tu escritorio. Si usás Claude Code, abrí la terminal **dentro** de esa carpeta.
- **Hashio** a mano, para anonimizar lo que haya que anonimizar antes de cargarlo.
- Una planilla (Excel) abierta. No para hacer el trabajo: para **recalcular** lo que la IA afirme.
- Un integrante con el rol de **escéptico de turno**. Su única tarea es preguntar "¿y de dónde sacaste eso?" cada vez que alguien diga un número.

Si usás Claude en el navegador, subí los archivos del caso al chat. Si usás Claude Code, basta con nombrarle los archivos.

## 2. Las reglas del juego

**Regla 1 — Ningún número se firma sin recálculo independiente.**
Que la IA diga que la suma es 24.318.550 no es evidencia de que la suma sea 24.318.550. Sumalo vos, por otro camino.

**Regla 2 — Un error sin evidencia no es un error, es una sospecha.**
Podés anotar sospechas, pero en la ficha van separadas. Lo que vale puntos es el error que podés mostrar con el dato de origen al lado.

**Regla 3 — "Está correcto" también es un hallazgo.**
Verificar y concluir que el entregable está bien, con la verificación documentada, vale lo mismo que encontrar un error. Inventar un error para parecer riguroso **resta**.

**Regla 4 — La IA es tu herramienta, no tu testigo.**
Podés y debés usar Claude para verificar: que recalcule, que busque duplicados, que compare archivos. Lo que no podés hacer es preguntarle "¿está bien esto?" y copiar la respuesta. Si lo hacés, probablemente te diga que sí.

**Regla 5 — Primero el proceso, después el número.**
Antes de cargar un archivo: leelo completo y decidí qué hay que anonimizar. Son 20 de los 100 puntos de cada caso. Está en [plantillas/proceso-antes-de-cargar.md](plantillas/proceso-antes-de-cargar.md).

**Regla 6 — El reloj corre.** Una hora por caso. No alcanza para revisar todo. Parte de la habilidad es decidir **qué verificar primero**: el número del que cuelgan las decisiones.

## 3. El Protocolo TRAZA

Cinco preguntas, en este orden, para cada afirmación. Es lo único que tenés que memorizar hoy.

| | Pregunta | Qué hacés |
|---|---|---|
| **T** | **Trazar** — ¿de dónde salió este número? | Encontrá el archivo, la fila y la columna. Si no podés llegar al dato de origen, el número no existe. |
| **R** | **Recalcular** — ¿suma? | Reconstruí el número por tu cuenta. Si el total es la suma de partes, verificá que las partes sumen al total. |
| **A** | **Alcance** — ¿está completo y nada más que completo? | Fechas, filtros, períodos, unidades. ¿Entró algo que no correspondía? ¿Quedó algo afuera? ¿Contaste los documentos? |
| **Z** | **Zonas grises** — ¿esto es un dato o es un criterio? | Una decisión, una causa, una atribución de responsabilidad o una clasificación jurídica **no son datos**. Preguntá quién las tomó y con qué autoridad. |
| **A** | **Afirmar** — ¿puedo mostrarlo? | Escribí el hallazgo con el número correcto, el del entregable y la diferencia. Sin eso, no lo afirmes. |

La versión de bolsillo, con ejemplos de preguntas para hacerle a Claude, está en [plantillas/protocolo-traza.md](plantillas/protocolo-traza.md).

### Los seis lugares donde mirar primero

Cuando tengas poco tiempo, empezá por acá. Los entregables de IA fallan casi siempre en los mismos sitios:

1. **El período.** ¿El corte es el que dice el título? Los archivos exportados traen filas de más y de menos.
2. **Los conteos.** ¿Cuántas filas, cuántos documentos, cuántos movimientos? Si tu conteo no coincide con el del origen, ya tenés algo, aunque todavía no sepas qué.
3. **Los formatos de fecha.** Una exportación puede dar vuelta día y mes sin avisar. Es silencioso y mueve plata de un mes a otro.
4. **Los signos y las unidades.** Débito o crédito, bruto o neto, remunerativo o no remunerativo, con IVA o sin IVA.
5. **Lo que falta.** Las omisiones no se ven. Solo aparecen comparando conteos.
6. **La partida que cierra el cuadro.** Si algo cuadra exacto y hay una línea llamada "ajuste", "diferencia", "otros", "en proceso" o "a regularizar", esa línea es donde se esconde todo lo que no se entendió.

## 4. Cómo llenar la ficha

Copiá [plantillas/ficha-de-validacion.md](plantillas/ficha-de-validacion.md) a `entregas/equipo-N/caso-1.md` (y así con cada caso). Una fila por afirmación verificada. Al final, el veredicto del equipo y quién lo firma.

No hace falta verificar todas las afirmaciones. Hace falta verificar las que importan, y decir cuáles no alcanzaste a revisar. **Declarar lo que no verificaste suma puntos.** Es exactamente lo que se espera de un profesional.

## 5. Y ahora sí

Arrancá por el [Caso 1](caso-1-conciliacion/).
