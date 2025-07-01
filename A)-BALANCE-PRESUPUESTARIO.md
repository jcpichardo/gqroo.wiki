# Objetivo: Ingresos Totales vs Egresos Totales

(Ingresos Totales - Egresos Totales) /Ingresos Totales × 100

Tablas Principales:
* **TNPresupEjercidoCtasIngEgr** (la más completa en cuanto a estructura, pero todos los montos estan en 0.00)
* **TNACUMULADOPRESUPUESTOBASACONTABILIDAD**

Otras Opciones 


Campos Clave:
* **Ingresos Totales**
* **Egresos Totales**

# OPCIÓN 1

## Buscar clasificación de partidas
```sql
SELECT DISTINCT AcumuladoPresupuestoBasaContabilidadPartidad, AcumuladoPresupuestoBasaContabilidadPartidaDescripcion 
FROM TNACUMULADOPRESUPUESTOBASACONTABILIDAD
```


## BALANCE PRESUPUESTARIO REAL AÑO INCIERTO 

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
![image](https://github.com/user-attachments/assets/ecad301a-8957-44f4-b411-d8d145821d51)

(Ingresos Totales - Egresos Totales) /Ingresos Totales × 100 <br>
(8245717262,00 - 43228082782,00) / 8245717262,00 x 100 <br>
**-424.249** <br>

# OPCION 2

EGRESOS TOTALES 2024

````sql
-- EGRESOS TOTALES 2024
SELECT 
    SUM(AcummuladoPresupuestoRamoAutorizado) as EgresosTotales2024
FROM TNACUMULADOPRESUPUESTORAMO
WHERE CveEjeMT = '2024'
````
EGRESOS 2024 con detalle
````sql
-- EGRESOS 2024 con detalle
SELECT 
    AcummuladoPresupuestoRamoDesc as ConceptoEgreso,
    SUM(AcummuladoPresupuestoRamoAutorizado) as MontoAutorizado,
    SUM(AcummuladoPresupuestoRamoDevengado) as MontoDevengado,
    SUM(AcummuladoPresupuestoRamoPagado) as MontoPagado
FROM TNACUMULADOPRESUPUESTORAMO
WHERE CveEjeMT = '2024'
GROUP BY AcummuladoPresupuestoRamoDesc
ORDER BY MontoAutorizado DESC
````


