# Tablero de Control de Movimientos de Inventario – WWI

## 1. Mock-up del Tablero

<img width="1207" height="766" alt="image" src="https://github.com/user-attachments/assets/85830793-ad69-495a-9c9b-b5e6bcb74b5b" />

### Descripción de los KPI
- **Productos Movidos (Unidades):** Muestra la cantidad total de unidades de productos que se movieron en el rango de fechas seleccionado. Permite dimensionar el volumen de operaciones.  
- **Clientes Activos:** Indica cuántos clientes realizaron movimientos en el periodo. Ayuda a conocer el nivel de participación y cobertura de mercado.  
- **Proveedores Activos:** Refleja cuántos proveedores intervinieron en el flujo de inventario. Es útil para analizar la dependencia o diversificación de fuentes de suministro.  
- **Tipos de Transacción:** Señala cuántos tipos distintos de transacción se registraron, diferenciando por ejemplo entre compras, ventas, devoluciones o ajustes.

### Descripción de los Gráficos
- **Serie de Tiempo – Productos Movidos por Fecha:** Representa la evolución del volumen de productos movidos en el tiempo. Sirve para detectar picos de actividad, estacionalidades y tendencias.  
- **Top Clientes por Productos Movidos:** Muestra a los clientes que concentran el mayor número de movimientos de inventario. Facilita la identificación de clientes estratégicos.  
- **Top Proveedores por Productos Movidos:** Destaca a los proveedores con mayor volumen de productos entregados o implicados en transacciones. Permite analizar la dependencia de ciertos proveedores.

### Descripción de la Tabla Detallada
- **Detalle de Movimientos de Inventario:** Presenta una vista granular con información de cada movimiento: producto, cantidad, cliente, proveedor, tipo de transacción y fecha. Permite la trazabilidad y el análisis puntual de los registros.

## 2. Query utilizado para la fuente de datos

```sql
SELECT 
  hm.ID_Fecha,
  f.Fecha,
  hm.Cantidad,
  c.Nombre AS Cliente,
  p.Nombre AS Proveedor,
  ph.Nombre AS Producto,
  t.Tipo AS TipoTransaccion
FROM Hecho_Movimiento5000 hm
JOIN Cliente c 
    ON hm.ID_Cliente_DWH = c.ID_Cliente_DWH
JOIN Proveedor p 
    ON hm.ID_Proveedor_DWH = p.ID_Proveedor_DWH 
JOIN ProductoHistoria ph 
    ON hm.ID_Producto_DWH = ph.ID_Producto_DWH 
JOIN TipoTransaccion t 
    ON hm.ID_Tipo_transaccion_DWH = t.ID_Tipo_transaccion_DWH 
JOIN Fecha f 
    ON hm.ID_Fecha = f.ID_Fecha
LIMIT 5000;
```

## 3. Tablero en funcionamiento

[Enlace al video del tablero funcionando](https://uniandes-my.sharepoint.com/:v:/g/personal/js_calderonb12_uniandes_edu_co/ESypDD3udQVHpOC6ogNuqJcBj-2YVkOFPwS-OyPt69wmuA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=uUEk2f)

[Enlace al tablero](https://lookerstudio.google.com/reporting/57a317b5-9883-4231-87a3-a19ad1c51d50)

### Ejemplo de tablero en funcionamiento

<img width="999" height="686" alt="image" src="https://github.com/user-attachments/assets/2ee8da97-3fa6-432b-9330-d8b801ab262c" />

## 4. Análisis de Caso de Uso

* **Rol y Área:** Gerente de Logística – Cadena de Suministro.

* **Hallazgo:** El tablero permite identificar que un pequeño grupo de clientes concentra la mayoría de los movimientos de inventario.

* **Alineación Estratégica:** Este hallazgo ayuda a WWI a enfocar recursos en sus clientes clave y a planear mejor la reposición de inventario.

* **Acción Sugerida:** Renegociar acuerdos con los principales proveedores y ajustar la capacidad logística para atender la alta demanda de esos clientes prioritarios.