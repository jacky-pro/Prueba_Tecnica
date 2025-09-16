# 📊 Prueba Técnica – Python y Power BI

Este repositorio contiene la solución a la prueba técnica de **Python y Power BI**, la cual consiste en procesar y validar datos de clientes para generar un dashboard interactivo.  

---

## 📂 Archivos necesarios
- `Base_Clientes.txt`
- `Reporte_Validacion.txt`

📌 Todos los archivos generados o modificados (`.txt`, `.xlsx`, `.pbix`, etc.) deben ser guardados y comprimidos en un archivo `.rar` con el nombre de tus apellidos.  
Luego, enviarlo al correo

---

## 🐍 Sección Python  

### Requerimientos
1. **Validación de ventas:**  
   - Cargar `Base_Clientes`.  
   - Con `Reporte_Validacion`, verificar qué clientes realizaron ventas.  
   - Añadir una nueva columna **`Ventas`** con los valores `[SI / NO]`.  

2. **Normalización de documentos:**  
   - En la columna **`TIP_DOCUMENTO`**, reemplazar:  
     - `L` → `DNI`  
     - `E` → `CE`  

3. **Rango de edad:**  
   - Generar una nueva columna **`Rango_Edad`** con la siguiente clasificación:  
     - `01` → 20 a 30  
     - `02` → 31 a 40  
     - `03` → 41 a 55  
     - `04` → 56 a 65  
     - `05` → 66 a más  

4. **Dominio por departamento:**  
   - Generar columna **`Dominio`** en base a **`Departamento`**:  
     - `LIMA` y `CALLAO` → `LIMA`  
     - Resto → `PROVINCIA`  

5. **Validación de teléfonos:**  
   - Generar columna **`Estado_Telefono`**:  
     - Si la longitud del teléfono es válida o inicia con `51` → `Valido`  
     - Caso contrario → `Invalido`  

6. **Clasificación por campaña:**  
   - Generar columna **`Asigna`** en base a la columna **`Campaign_name`**:  

| Campaign_name                          | Asigna             |
|----------------------------------------|--------------------|
| +SC                                    | +SC                |
| ATAQUE                                 | ATAQUE             |
| Cuota Fija                             | Cuota Fija         |
| 2TC                                    | 2TC                |
| Otros                                  | Regular            |
| Campana NuevaTC Jul 2022               | Campana NuevaTC Jul 2022 |
| Campana NuevaTC+SC Jul 2022            | Campana NuevaTC+SC Jul 2022 |
| Campana NuevaTC Cuota Fija Jul 2022    | Campana NuevaTC Cuota Fija Jul 2022 |
| Campana ReventaTC Jul 2022             | Campana ReventaTC Jul 2022 |
| Campana 2TC Jul 2022                   | Campana 2TC Jul 2022 |
| Campana ReventaTC Cuota Fija Jul 2022  | Campana ReventaTC Cuota Fija Jul 2022 |
| Campana ReventaTC+SC Jul 2022          | Campana ReventaTC+SC Jul 2022 |
| Campana 2TC+SC Jul 2022                | Campana 2TC+SC Jul 2022 |

---

## 📈 Sección Power BI  

### Requerimientos
1. **Cargar datos:**  
   - Importar `Base_Clientes` (ya modificada en Python) y `Reporte_Validacion`.  

2. **Generar calendario (DAX):**  
   - Crear tabla `Calendario` con columnas calculadas en base a fechas.  

3. **Tabla Empleados:**  
   - Crear tabla `Empleados` en base a la columna **`EJECUTIVO`** del `Reporte_Validacion`.  

4. **Dashboard:**  
   - Construir vistas y medidas necesarias para un dashboard interactivo con indicadores relevantes.  

---

## ✍️ Autor
Prueba elaborada por **Luis Villacorta T.**

