# BHI · Jornada 2 — Validación de IA

### Tres casos, una sola pregunta: *¿lo firmarías?*

Bienvenido. Este repositorio es todo tu material de la jornada. No necesitas nada más.

## Antes que nada

Descarga el paquete completo con un clic y descomprímelo en tu escritorio:

**[Descargar ZIP de la jornada](../../archive/refs/heads/main.zip)**

Luego lee [00-antes-de-empezar.md](00-antes-de-empezar.md). Son 5 minutos y te ahorran la mitad de los errores.

## De qué se trata

La IA ya escribe informes, concilia planillas y calcula indicadores. Lo hace rápido, lo hace completo y lo hace **con un tono absolutamente seguro**. Ese tono es el problema: un informe equivocado se ve exactamente igual que uno correcto.

Hoy no vas a aprender a pedirle cosas a la IA. Vas a aprender a **no creerle hasta haberlo comprobado**.

En cada caso recibes un entregable ya terminado por una IA y los datos de origen. Tu equipo tiene que decidir una sola cosa: **si lo firma o no lo firma**, y sostener esa decisión con evidencia.

> **Advertencia honesta:** dos de los tres casos tienen errores puestos a propósito. El tercero puede que no. No te vamos a decir cuál es cuál. Tu trabajo es el mismo en los tres: verificar.

## Los tres casos

| Orden | Caso | Área | Qué recibes |
|---|---|---|---|
| 1 | [La conciliación que cuadra demasiado bien](caso-1-conciliacion/) | Finanzas | Cartola, libro mayor y una conciliación bancaria firmada por la IA |
| 2 | [El dashboard que el gerente ya aprobó](caso-2-dashboard/) | Datos y BI | Cinco archivos de datos y un informe comercial del trimestre |
| 3 | [El informe de servicio de noviembre](caso-3-informe-operaciones/) | Operaciones | Contrato, anexo, tickets, horas y un informe de cumplimiento de SLA |

Cada caso dura **una hora**: 45 minutos de trabajo en equipo y 15 minutos de desarme en plenario.

## Agenda

| Bloque | Duración |
|---|---|
| Encuadre, reglas del juego y el Protocolo TRAZA | 15 min |
| **Caso 1** — trabajo en equipo (45) + desarme (15) | 60 min |
| **Caso 2** — trabajo en equipo (45) + desarme (15) | 60 min |
| Pausa | 15 min |
| **Caso 3** — trabajo en equipo (45) + desarme (15) | 60 min |
| Cierre: puntajes, qué se llevan y compromisos | 20 min |

## Cómo se gana

Seis equipos, tres casos, 100 puntos por caso. El puntaje premia **evidencia**, no intuición:

- Encontrar un error y probarlo con un número recalculado: **suma**.
- Afirmar que algo está mal sin poder mostrarlo: **resta**.
- Dar por bueno algo que estaba mal: **resta fuerte**.
- Decir "esto está correcto" cuando efectivamente lo está, con la verificación hecha: **suma igual que encontrar un error**.

Esa última regla es la más importante de la jornada. Validar no es desconfiar de todo: es saber distinguir.

La grilla completa está en [evaluacion/grilla-de-evaluacion.md](evaluacion/grilla-de-evaluacion.md) y es pública desde el inicio. No hay sorpresas en la corrección.

## Qué entregas

Una **ficha de validación** por caso, en `entregas/equipo-N/`. La plantilla está en [plantillas/ficha-de-validacion.md](plantillas/ficha-de-validacion.md). Es corta a propósito: una fila por afirmación del informe, y al final tu veredicto.

## Estructura del repositorio

```
00-antes-de-empezar.md          Setup, reglas y el Protocolo TRAZA
caso-1-conciliacion/            Enunciado, datos e informe de la IA
caso-2-dashboard/               Enunciado, datos e informe de la IA
caso-3-informe-operaciones/     Enunciado, contrato, insumos e informe de la IA
plantillas/                     Ficha de validación y protocolo
entregas/equipo-1..6/           Donde dejas tus fichas
evaluacion/                     La grilla de evaluación, pública desde el inicio
AYUDA-SI-ALGO-FALLA.md          Cuando algo no funciona
```

## Para facilitadores

El guion de conducción, las claves de los tres casos y la planilla de puntaje están en un repositorio aparte, de acceso restringido. Si eres facilitador de esta jornada y no tienes acceso, pídelo.

---

Facilitador: Walter E. Calcagno Lucares · Microsoft MVP Data Platform · Autor de *"Arquitectura e Ingeniería de Datos"* (Anaya Multimedia, 2024)
