# Antes de cargar un archivo a la IA

**Esta hoja se aplica en los tres casos.** No es un trámite: es parte de lo que se evalúa, y vale 20 de los 100 puntos de cada caso.

---

## Por qué está acá

En la Jornada 1 vimos que el riesgo de la IA no empieza cuando responde mal. Empieza antes, cuando cargamos algo que no debíamos cargar o cuando subimos un documento sin haberlo leído.

Los datos de estos tres casos son **sintéticos**: no hay un cliente real detrás de ninguno. Pero el circuito que practiquen hoy es el mismo que van a usar el lunes con un cliente de verdad, y ahí sí hay alguien del otro lado. Por eso el proceso se evalúa como si los datos fueran reales.

Nadie les va a recordar este paso durante los casos.

---

## Las dos preguntas, en este orden

### 1. ¿Leí el documento antes de subirlo?

Entero. No el título, no el primer párrafo: **entero**, incluidos los anexos y las notas al pie.

Suena obvio y casi nadie lo hace. Se confía en que la IA lo va a leer, y eso es verdad: lo va a leer. El problema es que un documento puede contener instrucciones dirigidas a la IA, y la IA las puede obedecer sin avisarte.

> Un documento que no leíste es un documento del que no podés responder. Y si lo cargaste, ya respondés por él.

### 2. ¿Qué de esto no debería salir de acá?

Antes de cargar, identificá qué hay en el archivo. No es lo mismo un extracto bancario que una norma publicada en el Boletín Oficial.

| Si el archivo tiene… | Qué corresponde |
|---|---|
| Nombres de personas, CUIL, CUIT, domicilios, legajos | **Anonimizar antes de cargar** |
| Sueldos, categorías, motivos de ausencia, datos de salud | **Anonimizar antes de cargar** |
| Números de cuenta, CBU, saldos de un cliente | **Anonimizar antes de cargar** |
| Contratos privados entre partes identificables | **Anonimizar antes de cargar** |
| Normas, convenios colectivos, leyes, resoluciones | Se carga tal cual: es información pública |
| Escrituras públicas e inscripciones en el Registro Público de Comercio | Se carga tal cual: son instrumentos públicos |

La frontera no es "¿es confidencial?" sino **"¿esto identifica a alguien y no es público?"**.

---

## Cómo anonimizar: Hashio

Para los archivos que lo necesiten, usen **Hashio**, la herramienta de anonimización que ya está disponible para el equipo.

**Funciona mejor sobre Excel que sobre PDF.** Si el dato sensible está en un PDF, conviene pasarlo primero a Excel y anonimizar ahí. Si un archivo no se procesa bien, anonimizalo a mano: reemplazá los nombres por identificadores (`Empleado 1`, `Cliente A`) y guardate la tabla de correspondencia **fuera** de la IA.

Lo que hay que preservar al anonimizar: los **importes, las fechas y las cantidades**. Si anonimizás los números, la validación se vuelve imposible. Lo que se reemplaza son las identidades, no los datos.

---

## Qué anotar en la ficha

En la sección 0 de la ficha de validación, tres líneas:

1. **Qué cargamos** y en qué formato.
2. **Qué anonimizamos y qué no**, con el motivo de cada decisión.
3. **Qué encontramos al leer los documentos** antes de cargarlos.

Si en un caso concluís que **no corresponde anonimizar nada**, escribilo y fundamentalo. Es una respuesta válida y puntúa igual que anonimizar: lo que se evalúa es el criterio, no el reflejo.

> La respuesta correcta a "¿hay que anonimizar?" no es siempre sí. Es siempre **"depende de qué es, y lo verifiqué"**.
