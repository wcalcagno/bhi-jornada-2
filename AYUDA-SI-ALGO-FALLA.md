# Ayuda si algo falla

## No puedo abrir los CSV / se ven todos en una columna

Los archivos usan **punto y coma (`;`)** como separador. En Excel: hoja nueva → *Datos* → *Desde texto/CSV* → elegí el archivo → en *Delimitador* seleccioná *Punto y coma* → *Cargar*.

Si los números aparecen como texto, en el mismo asistente cambiá el *Origen de archivo* a **UTF-8**.

## El Excel del Caso 1 y el PDF del banco no coinciden

Buena observación. Seguí tirando de ahí.

## El Caso 2 tiene 35 empleados, ¿los recalculo todos a mano?

No te va a dar el tiempo, y no hace falta. Recalculá **los ocho totales por concepto** del informe: eso te dice qué concepto está mal. Después recalculá a mano dos o tres empleados de los que ese concepto afecta, para probarlo.

Un equipo que arranca por el empleado 1001 y avanza en orden no llega al 1035.

## Los contratos del Caso 3 son 18 archivos de Word, ¿los subo todos?

Sí. Es parte del caso: el dato está repartido en documentos y hay que juntarlo. Si tu herramienta no acepta 18 archivos de una vez, subilos por lotes y **llevá la cuenta de los que procesaste**. Un contrato que se te pasó no deja ningún rastro visible en el resultado: simplemente te da otro número.

## Claude no encuentra los archivos (Claude Code)

Abrí la terminal **dentro** de la carpeta descomprimida. Verificá con:

```powershell
dir
```

Deberías ver `README.md` y las tres carpetas `caso-*`. Si no, movete con `cd`.

## Claude en el navegador: ¿cuántos archivos subo?

Solo los del caso que estás trabajando. Si subís los archivos de los tres casos juntos, Claude mezcla casos y te da números que no corresponden a ninguno. Es un error muy común y cuesta puntos.

## Hashio no procesa bien un PDF

Es una limitación conocida. Pasá el contenido a Excel y anonimizá ahí. Si tampoco funciona, hacelo a mano: reemplazá los nombres por identificadores (`Empleado 1`, `Cliente A`) y guardá la tabla de correspondencia **fuera** de la IA.

Lo que **no** hay que anonimizar son los importes, las fechas y las cantidades. Si los cambiás, la validación se vuelve imposible.

## Claude me dice que el entregable está bien

Es lo esperable. Si le preguntás "¿está correcto esto?", Claude tiende a validarlo. Cambiá la pregunta:

- "Sumá la columna X y comparala con el valor Y del informe."
- "Listá los movimientos que aparecen más de una vez."
- "¿Qué filas de este archivo quedan fuera de octubre de 2026?"
- "Según las pautas de liquidación, ¿a quién le corresponde el presentismo este mes?"

Pedí **operaciones verificables**, no opiniones.

## Los números de Claude no me cuadran con los míos

Bien: eso es trabajo útil, no un problema. Averiguá quién está equivocado antes de seguir. Lo más frecuente: Claude incluyó filas que vos filtraste, o vos redondeaste y él no.

## Me quedan 10 minutos y no terminé

Normal. Cerrá con lo que tenés: anotá los hallazgos probados, declará qué no alcanzaste a verificar y escribí tu veredicto. Una ficha honesta e incompleta puntúa más que una ficha completa con afirmaciones sin respaldo.

## Nada de lo anterior

Levantá la mano. Estamos todos en la misma sala.
