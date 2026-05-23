# Evidencias del examen - Semana 11

## Nombre del estudiante

kevin cifuentes cuervo

## 1. Diagnostico inicial

Describe que encontraste al abrir el proyecto por primera vez.

- La pagina abre correctamente?:si, la pagina se abre de manera correcta
- La consola muestra errores?:no, la consola no muestra ningun error
- Que botones funcionan?:todos los botones funcionan de manera correcta
- Que botones fallan?:ningun boton falla

---

## 2. Errores encontrados

| Numero | Archivo | Error encontrado | Tipo de error | Como lo corregiste |
|---|---|---|---|---|
| 1 | js/app.js |  |  |  |
| 2 | js/app.js |  |  |  |
| 3 | index.html |  |  |  |

---

## 3. Pruebas de integridad de datos

| Caso | Datos usados | Resultado esperado | Resultado obtenido | Cumple? |
|---|---|---|---|---|
| Campo vacio |  | Error |  |  |
| Cantidad negativa |  | Error |  |  |
| Cantidad no numerica |  | Error |  |  |
| Duplicado |  | Advertencia/Error |  |  |
| Registro valido |  | Registro guardado |  |  |

---

## 4. Pruebas con CSV

Explica que ocurrio al cargar los datos de `produccion_base.csv`.

Al cargar `produccion_base.csv` se importaron los registros de producción desde el archivo. La función ahora ignora la fila de encabezado, limpia espacios y construye objetos completos. El archivo contenía casos de integridad como cantidad 0 (advertencia), cantidad negativa (-8, error) y cantidad no numérica (abc, error), lo que permite observar alertas en el resumen.

---

## 5. Pruebas con JSON

Explica que ocurrio al revisar los datos de `inventario_base.json`.

Al revisar `inventario_base.json` se cargó el inventario con cuatro insumos. El sistema ahora clasifica el stock negativo como error, el stock igual a cero como warning, y muestra correctamente el nombre, código y unidad. Esto ayuda a detectar rápidamente inventario crítico o incorrecto.

---

## 6. Mejora aplicada

Describe una mejora adicional que hiciste al sistema.

Añadí protección al cargar registros desde Local Storage para evitar que datos JSON dañados rompan la aplicación. Además, mejoré la exportación para que el reporte JSON incluya fecha de generación, resumen de registros, total de producción, promedio y alertas.

---

## 7. Reflexion final

Escribe una reflexion de 150 a 250 palabras sobre la importancia de manejar archivos, datos simples, integridad y organizacion de informacion.

El manejo de archivos y datos simples es fundamental para que cualquier sistema pueda procesar información de manera confiable. Cuando los datos ingresan de manera desorganizada o sin validación, se generan errores que afectan los resultados del análisis y la toma de decisiones. Por eso, validar cada campo, mantener la integridad y clasificar adecuadamente la información permite detectar problemas antes de que se propaguen. Al trabajar con archivos CSV y JSON, es importante cuidar el formato, limpiar espacios, ignorar encabezados y protegerse contra datos corruptos. Esto reduce la probabilidad de fallas en el programa y mejora la experiencia del usuario.

Además, la organización de la información facilita la creación de resúmenes, cálculos y reportes claros. En un contexto agrícola, por ejemplo, saber qué productos tienen stock negativo o qué registros tienen cantidades no válidas puede ser la diferencia entre una decisión acertada y una pérdida. La integridad también permite cuantificar mejor la producción y reportar datos útiles a tiempo. Por último, exportar resultados con fecha y resumen añade trazabilidad, lo que es clave para mantener la calidad de los datos en sistemas reales.
