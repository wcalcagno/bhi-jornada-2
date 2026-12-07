# Política comercial BHI — extracto vigente (PC-07, rev. marzo 2026)

> Documento interno. Define cómo se miden los resultados comerciales de BHI SpA.

## 3.1 Definición de venta

La **venta neta** de un período es la suma de los montos netos facturados en ese período, **menos** las notas de crédito emitidas, imputadas al período de la factura de origen.

El IVA **no forma parte** de la venta para ningún efecto de medición interna.

## 3.2 Período de medición

Los trimestres comerciales de BHI coinciden con los trimestres calendario:

| Trimestre | Meses |
|---|---|
| Q1 | enero – marzo |
| Q2 | abril – junio |
| **Q3** | **julio – septiembre** |
| Q4 | octubre – diciembre |

Una operación pertenece al período de la **fecha de su factura**, sin excepciones.

## 3.3 Metas

Las metas del archivo `metas.csv` están expresadas en **venta neta, sin IVA**, por mes y por línea de negocio. El cumplimiento se calcula:

```
cumplimiento % = venta neta del período / meta del período × 100
```

## 3.4 Margen

El margen bruto del período se calcula sobre los totales del período:

```
margen % = (venta neta − costo de lo vendido) / venta neta × 100
```

**No** se calcula como promedio de los márgenes unitarios de los productos. Un promedio simple de márgenes de catálogo no refleja el margen del negocio, porque ignora cuánto se vendió de cada producto.

## 3.5 Identificación de clientes

El cliente se identifica por **RUT**, no por razón social ni por código interno. Un mismo RUT con más de un `cliente_id` en los sistemas corresponde a **un solo cliente** para efectos de ranking, cartera y condiciones comerciales.

## 3.6 Bonos comerciales

El bono trimestral del equipo comercial se paga cuando el cumplimiento consolidado del trimestre **supera el 100%** de la meta. Entre 95% y 100% se paga bono parcial. Bajo 95% no hay bono.
