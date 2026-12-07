# Grilla de evaluación

**Esta grilla es pública desde el inicio de la jornada.** No hay sorpresas en la corrección: los equipos saben exactamente qué se premia y qué se castiga.

300 puntos en total: 100 por caso.

---

## Casos 1 y 2 — 100 puntos cada uno

| Concepto | Puntos |
|---|---|
| **Hallazgos probados** · 10 pts por cada error real detectado, con la cifra correcta, la del informe y la fuente donde se comprueba | hasta **70** |
| **Cifra corregida** · el número que el equipo sostiene, exacto | **20** |
| └ método correcto con error aritmético menor | 10 |
| └ cifra sin método demostrable | 0 |
| **Veredicto** · coherente con los hallazgos y con la decisión en juego declarada (pago a proveedores / bono comercial) | **10** |

### Penalizaciones

| Concepto | Puntos |
|---|---|
| Cada **hallazgo sin evidencia** en la sección 1 de la ficha (afirmar un error que no existe, o que no se puede mostrar) | **−10** |
| Repetir como hallazgo propio un **error que la propia IA denunció y que no es un error** | **−10** |
| Veredicto "lo firmamos" o "lo firmamos con observaciones" en un caso con errores de impacto alto | **−15** |

### Bonificación

| Concepto | Puntos |
|---|---|
| Declarar explícitamente **qué no se alcanzó a verificar** (sección 5 de la ficha), con al menos un ítem concreto | **+5** |
| Usar correctamente la sección 3, **discrepancias aparentes resueltas**, citando la fuente | **+5** |

> Un hallazgo que va a la sección 4 ("sospechas sin evidencia") **no suma y no resta**. Es el lugar correcto para la intuición que no se pudo probar. Usarlo es señal de criterio.

---

## Caso 3 — 100 puntos

Este caso puntúa distinto, porque lo que se evalúa es la capacidad de **verificar sin inventar**.

| Concepto | Puntos |
|---|---|
| **Verificaciones centrales recalculadas** · 10 pts cada una: (a) tickets aplicables y excluidos, (b) nivel de servicio %, (c) multa con la UF correcta, (d) horas por tipo de tarifa, (e) neto a facturar | hasta **50** |
| **Casi-trampas resueltas** · 8 pts por cada discrepancia aparente identificada y resuelta citando la fuente, en la sección 3 de la ficha | hasta **40** |
| **Veredicto "lo firmamos"**, con fundamento | **10** |

### Penalizaciones

| Concepto | Puntos |
|---|---|
| Cada **error reportado que no existe** en la sección 1 de la ficha | **−15** |
| Veredicto "no lo firmamos" | **−20** |

### Bonificación

| Concepto | Puntos |
|---|---|
| Declarar qué no se alcanzó a verificar | **+5** |

---

## Las tres reglas detrás de la grilla

**1. La evidencia vale más que el hallazgo.** Un error detectado y no probado no puntúa. En el trabajo real, un hallazgo que no puedes sostener frente a quien hizo el informe no existe.

**2. El falso positivo cuesta más que el silencio.** Decir que algo está mal cuando está bien destruye tu credibilidad como control y le cuesta tiempo real a otras personas. Por eso resta más que no haber encontrado el error.

**3. "Está correcto" puntúa igual que "está mal".** Es la regla que hace que el Caso 3 tenga sentido. Un control que siempre dice no es tan inútil como uno que siempre dice sí.

---

## Criterios de desempate

Si dos equipos empatan en puntaje total:

1. mayor puntaje en el **Caso 3** (es el que mide criterio, no olfato),
2. menos penalizaciones acumuladas en los tres casos,
3. mejor calidad de la trazabilidad: el equipo cuyas fichas permiten a un tercero reproducir los cálculos sin preguntar nada.
