# Ayuda si algo falla

## No puedo abrir los CSV / se ven todos en una columna

Los archivos usan **punto y coma (`;`)** como separador, que es lo estándar en Chile. En Excel: abre una hoja nueva → *Datos* → *Desde texto/CSV* → elige el archivo → en *Delimitador* selecciona *Punto y coma* → *Cargar*.

Si los números aparecen como texto, en el mismo asistente cambia el *Origen de archivo* a **UTF-8**.

## Claude no encuentra los archivos (Claude Code)

Abre la terminal **dentro** de la carpeta descomprimida. Verifica con:

```powershell
dir
```

Deberías ver `README.md` y las tres carpetas `caso-*`. Si no, muévete a la carpeta correcta con `cd`.

## Claude en el navegador: ¿cuántos archivos subo?

Sube solo los del caso que estás trabajando. Si subes los 15 archivos de la jornada, Claude mezcla casos y te va a dar números que no corresponden. Es un error muy común y cuesta puntos.

## Claude me dice que el informe está bien

Es lo esperable. Si le preguntas "¿está correcto este informe?", Claude tiende a validarlo. Cambia la pregunta:

- "Recalcula el total de la columna X y compáralo con el valor Y del informe."
- "Lista los folios que aparecen más de una vez."
- "¿Qué filas de este archivo quedan fuera del período julio-septiembre 2026?"

Pide **operaciones verificables**, no opiniones.

## Los números de Claude no me cuadran con los míos

Bien: eso es trabajo útil, no un problema. Averigua quién está equivocado antes de seguir. Lo más frecuente: Claude incluyó filas que tú filtraste, o tú redondeaste y él no.

## Me quedan 10 minutos y no he terminado

Normal. Cierra con lo que tienes: anota los hallazgos probados, declara qué no alcanzaste a verificar y escribe tu veredicto. Una ficha honesta e incompleta puntúa más que una ficha completa con afirmaciones sin respaldo.

## Nada de lo anterior

Levanta la mano. Estamos todos en la misma sala.
