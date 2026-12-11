# Proyecto final evaluado | JUNJI – CINDER
Duración de trabajo: 150 minutos + 15 de entrega. Exposición por definir. Modalidad individual o equipos según indique la relatora.

## Objetivo
Responder una pregunta de gestión de su área mediante datos totalmente simulados. No usar datos reales, RUT, nombres, domicilios ni antecedentes de niños o funcionarios. Las conclusiones describen el escenario simulado, no la situación real de JUNJI.

## Requisitos mínimos
1. Formular una pregunta, destinatario y decisión que podría apoyar. Definir unidad de análisis, periodo y variables.
2. Generar dos o más archivos de distintas unidades, regiones o periodos (sugerencia: 30–100 filas, dos regiones y tres periodos), más un catálogo con clave única. Incorporar intencionalmente tres tipos de problemas de calidad. Documentar supuestos y semilla si usa Python.
3. Diagnosticar en Excel; registrar hallazgos, reglas, acciones y conciliación de filas. Conservar originales.
4. Consolidar y limpiar con Power Query o Python Colab. Guardar pasos/código y probar actualización agregando un archivo. Documentar el resultado antes y después.
5. Crear dos tablas relacionadas en SQLite, comprobar claves y ejecutar al menos tres consultas: filtro, agregación y JOIN. Exportar una consulta a CSV.
6. Importar tablas a Power BI Desktop, revisar tipos y relación 1:*; crear al menos tres KPI (uno de razón o porcentaje), con definición, fuente, unidad y periodicidad. Usar medidas rápidas o DAX básico. Evitar sumar porcentajes y distinguir ausencia de cero.
7. Crear una página de informe con tarjetas, gráfico temporal, comparación territorial y segmentador. Comparar con una meta simulada o periodo previo. Verificar un KPI contra SQL o Excel.
8. Redactar dos hallazgos, una limitación y una recomendación vinculada a la pregunta. Entregar al finalizar.

## Entrega
Un ZIP: datos originales y limpios, diccionario y bitácora, notebook/script o evidencia de pasos Power Query, base SQLite y consultas SQL, archivo PBIX, ficha de proyecto y conclusiones. No es obligatorio publicar en GitHub/Drive; si se usa, mantener permisos adecuados. Canal y nombre de entrega según indique la relatora.

## Rúbrica propuesta (100 puntos)
- Pregunta, diseño y simulación: 15.
- Calidad, trazabilidad y tratamiento: 20.
- Integración y actualización reproducible: 20.
- Modelo SQLite y consultas: 15.
- KPI y reporte Power BI: 20.
- Interpretación, limitaciones y recomendación: 10.
Cada criterio: completo y verificable = 100% de sus puntos; parcial = 50%; ausente o no verificable = 0%. Uso de datos personales reales: detener y reemplazar por datos sintéticos antes de entregar.

## Cronograma de trabajo
0–20 min pregunta y diseño; 20–50 simulación y diagnóstico; 50–80 transformación y actualización; 80–105 SQLite; 105–140 Power BI; 140–150 interpretación; 15 min adicionales para entrega. Consultar a la relatora durante todo el proceso.

## Demostración guiada
Descomprimir el kit. Abrir Laboratorio_M5.ipynb en Colab y subir el ZIP cuando se solicite. Ejecutar celdas; descargar resultados. Alternativa local: python integrar.py (requiere pandas). Abrir salida/junji_m5.sqlite en DB Browser y ejecutar consulta.sql. En Power BI importar salida/jardines.csv y salida/registros.csv; relacionar id_jardin 1:*; crear medidas y gráficos. Seleccionar un periodo para tarjetas de capacidad y matrícula. Los totales de varios meses representan jardín-mes, no personas únicas. La meta 80% es didáctica. Para proyecto propio adaptar el código o usar Power Query; no es obligatorio replicar el tema de matrícula.
