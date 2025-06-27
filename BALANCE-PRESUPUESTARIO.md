# Objetivo: Ingresos Totales vs Egresos Totales

(Ingresos Totales - Egresos Totales) /Ingresos Totales × 100

Tablas Principales:
•	TNPresupEjercidoCtasIngEgr (la más completa)
•	TNACUMULADOPRESUPUESTOBASACONTABILIDAD
Campos Clave:
Ingresos Totales
Egresos Totales

# Clasificación de partidas
```sql
SELECT DISTINCT AcumuladoPresupuestoBasaContabilidadPartidad, AcumuladoPresupuestoBasaContabilidadPartidaDescripcion 
FROM TNACUMULADOPRESUPUESTOBASACONTABILIDAD
```


