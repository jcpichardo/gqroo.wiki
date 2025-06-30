# Objetivo: Ingresos Totales vs Egresos Totales

(Ingresos Totales - Egresos Totales) /Ingresos Totales × 100

Tablas Principales:
•	TNPresupEjercidoCtasIngEgr (la más completa)
•	TNACUMULADOPRESUPUESTOBASACONTABILIDAD
Campos Clave:
Ingresos Totales
Egresos Totales

## OPCION 1

# Clasificación de partidas
```sql
SELECT DISTINCT AcumuladoPresupuestoBasaContabilidadPartidad, AcumuladoPresupuestoBasaContabilidadPartidaDescripcion 
FROM TNACUMULADOPRESUPUESTOBASACONTABILIDAD
```


# BALANCE PRESUPUESTARIO REAL AÑO INCIERTO 

En esta columna deberia venir el año pero esta NULL **CveEjeMT**

````sql
SELECT 
    'INGRESOS TOTALES' as Concepto,
    SUM(AcumuladoPresupuestoBasaContabilidadAprobadoImporte) as Aprobado,
    SUM(AcumuladoPresupuestoBasaContabilidadDevengadoImporte) as Devengado,
    SUM(AcumuladoPresupuestoBasaContabilidadEjercidoImporte) as Ejercido
FROM TNACUMULADOPRESUPUESTOBASACONTABILIDAD
WHERE LEFT(AcumuladoPresupuestoBasaContabilidadPartidad, 1) = '8'

UNION ALL

SELECT 
    'EGRESOS TOTALES' as Concepto,
    SUM(AcumuladoPresupuestoBasaContabilidadAprobadoImporte) as Aprobado,
    SUM(AcumuladoPresupuestoBasaContabilidadDevengadoImporte) as Devengado,
    SUM(AcumuladoPresupuestoBasaContabilidadEjercidoImporte) as Ejercido
FROM TNACUMULADOPRESUPUESTOBASACONTABILIDAD
WHERE LEFT(AcumuladoPresupuestoBasaContabilidadPartidad, 1) IN ('1','2','3','4','5','6','7','9')

UNION ALL

SELECT 
    'BALANCE (SUPERÁVIT/DÉFICIT)' as Concepto,
    (SELECT SUM(AcumuladoPresupuestoBasaContabilidadAprobadoImporte) 
     FROM TNACUMULADOPRESUPUESTOBASACONTABILIDAD
     WHERE LEFT(AcumuladoPresupuestoBasaContabilidadPartidad, 1) = '8') -
    (SELECT SUM(AcumuladoPresupuestoBasaContabilidadAprobadoImporte) 
     FROM TNACUMULADOPRESUPUESTOBASACONTABILIDAD
     WHERE LEFT(AcumuladoPresupuestoBasaContabilidadPartidad, 1) IN ('1','2','3','4','5','6','7','9')) as Aprobado,
    NULL as Devengado,
    NULL as Ejercido
````

