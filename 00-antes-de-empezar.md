# Antes de empezar

Cinco minutos de lectura. Te ahorran la mitad de los errores del día.

## 1. Qué necesitas tener listo

- **Claude** abierto: Claude Code en tu terminal, o Claude en el navegador (claude.ai). Cualquiera de los dos sirve.
- La carpeta de la jornada descomprimida en tu escritorio. Si usas Claude Code, abre la terminal **dentro** de esa carpeta.
- Una planilla (Excel o Google Sheets) a mano. No para hacer el trabajo: para **recalcular** lo que la IA afirme.
- Un integrante del equipo con el rol de **escéptico de turno**. Su única tarea es preguntar "¿y de dónde sacaste eso?" cada vez que alguien diga una cifra.

Si usas Claude en el navegador, sube los archivos del caso al chat. Si usas Claude Code, basta con nombrarle los archivos.

## 2. Las reglas del juego

**Regla 1 — Ninguna cifra se firma sin recálculo independiente.**
Que la IA diga que la suma es 24.318.550 no es evidencia de que la suma sea 24.318.550. Súmalo tú, por otro camino.

**Regla 2 — Un error sin evidencia no es un error, es una sospecha.**
Puedes anotar sospechas, pero en la ficha van separadas. Lo que vale puntos es el error que puedes mostrar con el dato de origen al lado.

**Regla 3 — "Está correcto" también es un hallazgo.**
Verificar y concluir que el entregable está bien, con la verificación documentada, vale lo mismo que encontrar una trampa. Inventar un error para parecer riguroso **resta**.

**Regla 4 — La IA es tu herramienta, no tu testigo.**
Puedes y debes usar Claude para verificar: que recalcule, que busque duplicados, que compare archivos. Lo que no puedes hacer es preguntarle "¿está bien este informe?" y copiar la respuesta. Si lo haces, probablemente te diga que sí.

**Regla 5 — El reloj corre.** 45 minutos. No alcanza para revisarlo todo. Parte de la habilidad es decidir **qué verificar primero**: la cifra de la que cuelgan las decisiones.

## 3. El Protocolo TRAZA

Cinco preguntas, en este orden, para cada afirmación del entregable. Es lo único que tienes que memorizar hoy. La versión de bolsillo, con ejemplos de preguntas para hacerle a Claude, está en [plantillas/protocolo-traza.md](plantillas/protocolo-traza.md).

| | Pregunta | Qué haces |
|---|---|---|
| **T** | **Trazar** — ¿de dónde salió esta cifra? | Encuentra el archivo, la fila y la columna. Si no puedes llegar al dato de origen, la cifra no existe. |
| **R** | **Recalcular** — ¿suma? | Reconstruye el número por tu cuenta. Si el total es la suma de partes, verifica que las partes sumen al total. |
| **A** | **Alcance** — ¿está completo y nada más que completo? | Fechas, filtros, períodos, unidades, moneda. ¿Entró algo que no correspondía? ¿Quedó algo fuera? |
| **Z** | **Zonas grises** — ¿esto es un dato o es un criterio? | Una decisión, una causa, una atribución de responsabilidad o una proyección **no son datos**. Pregunta quién las tomó y con qué autoridad. |
| **A** | **Afirmar** — ¿puedo mostrarlo? | Escribe el hallazgo con el número correcto, el número del informe y la diferencia. Sin eso, no lo afirmes. |

### Los cinco lugares donde mirar primero

La experiencia dice que los entregables de IA fallan casi siempre en los mismos sitios. Cuando tengas poco tiempo, parte por aquí:

1. **El período.** ¿El corte es el que dice el título? Los archivos reales traen filas de más.
2. **Los duplicados.** ¿Hay dos filas donde debería haber una? ¿Y dos filas que *parecen* iguales pero son dos cosas distintas?
3. **Los signos y las unidades.** Cargo/abono, neto/bruto, con IVA/sin IVA, pesos/dólares, horas/días.
4. **Lo que falta.** Las omisiones no se ven. Compara el conteo de filas de tu cálculo contra el del origen.
5. **La partida que cierra el cuadro.** Si un informe cuadra exactamente y hay una línea llamada "ajuste", "diferencia", "otros" o "por regularizar", esa línea es el lugar donde se esconde todo lo que no se entendió.

## 4. Cómo llenar la ficha

Copia [plantillas/ficha-de-validacion.md](plantillas/ficha-de-validacion.md) a `entregas/equipo-N/caso-1.md` (y así con cada caso). Una fila por afirmación verificada. Al final, el veredicto del equipo y quién lo firma.

No necesitas verificar todas las afirmaciones. Necesitas verificar las que importan, y decir cuáles no alcanzaste a revisar. **Declarar lo que no verificaste suma puntos.** Es exactamente lo que se espera de un profesional.

## 5. Y ahora sí

Empieza por el [Caso 1](caso-1-conciliacion/).
