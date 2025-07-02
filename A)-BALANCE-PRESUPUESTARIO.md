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

**(Ingresos Totales - Egresos Totales) /Ingresos Totales × 100 **<br>
(8245717262,00 - 43228082782,00) / 8245717262,00 x 100 <br>
**-424.249** <br>

# OPCIÓN 2

### Ver si hay patrones que indiquen INGRESOS vs EGRESOS

````sql
-- Ver si hay patrones que indiquen INGRESOS vs EGRESOS
SELECT 
    AcummuladoPresupuestoRamoDesc,
    AcummuladoPresupuestoRamoProyecto,
    AcummuladoPresupuestoRamoAutorizado
FROM TNACUMULADOPRESUPUESTORAMO
WHERE CveEjeMT = '2024'
  AND (AcummuladoPresupuestoRamoDesc LIKE '%Recaudación%'
    OR AcummuladoPresupuestoRamoDesc LIKE '%Tributaria%'
    OR AcummuladoPresupuestoRamoDesc LIKE '%Participacion%'
    OR AcummuladoPresupuestoRamoDesc LIKE '%Aportacion%')
ORDER BY AcummuladoPresupuestoRamoAutorizado DESC

-- Ver si el código de proyecto indica algo
SELECT DISTINCT 
    LEFT(AcummuladoPresupuestoRamoProyecto, 1) as PrimerDigito,
    COUNT(*) as Conceptos,
    SUM(AcummuladoPresupuestoRamoAutorizado) as Monto,
    -- Algunos ejemplos de conceptos
    STRING_AGG(AcummuladoPresupuestoRamoDesc, '; ') as EjemplosConceptos
FROM TNACUMULADOPRESUPUESTORAMO
WHERE CveEjeMT = '2024'
GROUP BY LEFT(AcummuladoPresupuestoRamoProyecto, 1)
````

### 🔍 ANÁLISIS DE LOS CÓDIGOS DE PROYECTO:
PROYECTO "28" - Parece ser INGRESOS (Participaciones Federales):

* "Participaciones a los Municipios del Estado" - $4,494M
* "Administración Tributaria" - $229M
* "Recaudación en Bebidas Alcohólicas" - $6M
* Total Proyecto 28: ¿Ingresos que el estado RECIBE de federación?

PROYECTO "33" - Parece ser INGRESOS (Ramo 33):

* "Aportaciones a los Municipios del Estado" - $3,192M
* ¿Aportaciones federales que el estado RECIBE?

OTROS PROYECTOS (01, 02, etc.) - EGRESOS:

Todos los programas de gasto gubernamental

````sql
-- Posible clasificación INGRESOS vs EGRESOS
SELECT 
    CASE 
        WHEN AcummuladoPresupuestoRamoProyecto IN ('28', '33') THEN 'INGRESOS'
        ELSE 'EGRESOS'
    END as TipoMovimiento,
    COUNT(*) as Conceptos,
    SUM(AcummuladoPresupuestoRamoAutorizado) as MontoTotal
FROM TNACUMULADOPRESUPUESTORAMO
WHERE CveEjeMT = '2024'
GROUP BY CASE 
    WHEN AcummuladoPresupuestoRamoProyecto IN ('28', '33') THEN 'INGRESOS'
    ELSE 'EGRESOS'
END
````
### ✅CONSULTA DEFINITIVA PARA BALANCE PRESUPUESTARIO 2024:

````sql
-- BALANCE PRESUPUESTARIO 2024 COMPLETO
SELECT 
    SUM(CASE WHEN AcummuladoPresupuestoRamoProyecto IN ('28', '33') 
             THEN AcummuladoPresupuestoRamoAutorizado ELSE 0 END) as IngresosTotales2024,
    
    SUM(CASE WHEN AcummuladoPresupuestoRamoProyecto NOT IN ('28', '33') 
             THEN AcummuladoPresupuestoRamoAutorizado ELSE 0 END) as EgresosTotales2024,
    
    SUM(CASE WHEN AcummuladoPresupuestoRamoProyecto IN ('28', '33') 
             THEN AcummuladoPresupuestoRamoAutorizado ELSE 0 END) -
    SUM(CASE WHEN AcummuladoPresupuestoRamoProyecto NOT IN ('28', '33') 
             THEN AcummuladoPresupuestoRamoAutorizado ELSE 0 END) as BalancePresupuestario2024,
    
    CASE 
        WHEN (SUM(CASE WHEN AcummuladoPresupuestoRamoProyecto IN ('28', '33') 
                       THEN AcummuladoPresupuestoRamoAutorizado ELSE 0 END) -
              SUM(CASE WHEN AcummuladoPresupuestoRamoProyecto NOT IN ('28', '33') 
                       THEN AcummuladoPresupuestoRamoAutorizado ELSE 0 END)) > 0 
        THEN 'SUPERÁVIT'
        ELSE 'DÉFICIT'
    END as TipoBalance

FROM TNACUMULADOPRESUPUESTORAMO
WHERE CveEjeMT = '2024'
````
![image](https://github.com/user-attachments/assets/23a63d0e-fbde-4d75-8b5b-a084a371a756)

**(Ingresos Totales - Egresos Totales) /Ingresos Totales × 100** <br>
(34025491858,00 - 13327111666,00) / 34025491858,00 x 100 <br>
**60.83** <br>

