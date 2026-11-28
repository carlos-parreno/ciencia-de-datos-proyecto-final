# Registro Estadístico de Egresos Hospitalarios 2024

**Proyecto final de Ciencia de Datos**  
**Autores:** Carlos Parreño Méndez y Nancy Chango Chango

## 1. Introducción

El Registro Estadístico de Egresos Hospitalarios 2024, publicado por el Instituto Nacional de Estadística y Censos (INEC), reúne información sobre los egresos reportados por establecimientos de salud con internación en Ecuador. Según el INEC, la base contiene **1.132.667 registros y 38 variables**. Cada fila representa un egreso hospitalario, por lo que una misma persona puede estar representada en varios episodios.

El proyecto analizará cómo varía la duración de la hospitalización según el grupo de edad, el sector y el tipo de establecimiento, y si la atención se realizó dentro o fuera de la provincia de residencia. Para preparar los datos, se interpretará la edad junto con su unidad y se distinguirá la provincia de residencia del paciente de la provincia donde se encuentra el establecimiento.

**Pregunta de investigación.** ¿Cómo varía la duración de la hospitalización según el grupo de edad, las características del establecimiento y la atención dentro o fuera de la provincia de residencia?

## 2. Ficha de la fuente

| Campo | Valor |
|---|---|
| `nombre` | Registro Estadístico de Egresos Hospitalarios 2024 |
| `tipo` | Fuente secundaria, externa y pública, basada en registros administrativos |
| `productor` | Instituto Nacional de Estadística y Censos (INEC) |
| `fuente_original` | Reportes de egresos de los establecimientos de salud con internación |
| `fecha_extraccion` | AAAA-MM-DD (completar con la fecha efectiva de descarga) |
| `periodo_cubierto` | Enero a diciembre de 2024, según la fecha de egreso. El ingreso pudo ocurrir antes de 2024 |
| `unidad_observacion` | Un egreso hospitalario |
| `cobertura_geografica` | Ecuador |
| `volumen` | 1.132.667 registros y 38 variables, según el INEC |
| `formato` | CSV. El diccionario de variables y el perfil de metadatos se publican en ODS |
| `archivo` | `INEC_Egresos_Hospitalarios_2024.csv` |
| `ubicacion_local` | `data/raw/INEC_Egresos_Hospitalarios_2024.csv` |
| `periodicidad` | Anual |
| `actualizacion_en_el_portal` | 2025-08-06 |
| `licencia` | Creative Commons Attribution (CC BY), según la ficha de Datos Abiertos Ecuador |
| `limitaciones` | Representa egresos reportados por establecimientos con internación. El alcance excluye la atención ambulatoria y los resultados se interpretan por episodio hospitalario |

[Datos Abiertos Ecuador — ficha y descarga del dataset](https://www.datosabiertos.gob.ec/dataset/registro-estadistico-de-egresos-hospitalarios-2024)

## 3. Evaluación de la fuente

| Pregunta | Evaluación |
|---|---|
| **1. ¿Quién produce la fuente y con qué propósito? ¿Tiene conflicto de interés?** | El INEC procesa la información reportada por los establecimientos para generar estadísticas sobre morbilidad hospitalaria, mortalidad hospitalaria y utilización de camas. En la documentación consultada no se identificó un interés comercial directo del productor. La cobertura y la calidad de los reportes de los establecimientos pueden influir en los resultados. |
| **2. ¿Tiene documentación, como metadatos, diccionario y metodología?** | Sí. El portal ofrece un perfil de metadatos y un diccionario de variables. El INEC también publica la metodología de recolección, validación y difusión. |
| **3. ¿Con qué frecuencia se actualiza y qué periodo cubre?** | La operación estadística se publica anualmente. La edición seleccionada cubre los egresos de enero a diciembre de 2024. El portal registra el 6 de agosto de 2025 como fecha de actualización de la ficha. |
| **4. ¿Qué licencia tiene? ¿Permite uso académico o comercial?** | La licencia Creative Commons Attribution (CC BY) permite la reutilización académica y comercial con atribución. Al reutilizar la base se debe acreditar al INEC, enlazar la fuente e indicar las modificaciones realizadas. |
| **5. ¿La población representada coincide con la población del problema?** | Sí. La pregunta del proyecto se refiere a la duración de las hospitalizaciones con egreso reportado en Ecuador durante 2024. Las conclusiones se limitarán a esos episodios. |

- [INEC — metodología de Camas y Egresos Hospitalarios 2024](https://www.ecuadorencifras.gob.ec/documentos/web-inec/Estadisticas_Sociales/Camas_Egresos_Hospitalarios/2024/Metodologia_de_Camas_y_Egresos_Hospitalarios_2024.pdf)
- [Creative Commons — tipos de licencia](https://creativecommons.org/cc-licenses/)

## 4. Datos personales y técnicas de protección

El diccionario de la versión pública no incluye nombres, números de cédula ni números de historia clínica. Sin embargo, una combinación de edad, residencia, fechas y diagnóstico puede facilitar la identificación indirecta, especialmente en casos poco frecuentes. La Ley Orgánica de Protección de Datos Personales (LOPDP) considera sensibles los datos de salud y etnia cuando se refieren a una persona identificada o identificable.

| Columnas | Información y riesgo | Técnica de protección propuesta |
|---|---|---|
| `edad`, `cod_edad` | Edad del paciente. El valor exacto puede facilitar la identificación al combinarse con otros datos. | Interpretar primero la unidad de edad y luego crear grupos etarios. Agrupar edades extremas. |
| `sexo` | Característica demográfica que puede contribuir a la identificación indirecta en cruces detallados. | Publicar estadísticas por grupo y ocultar los resultados de cruces con pocos registros. |
| `prov_res`, `cant_res`, `parr_res`, `area_res` | Ubicación habitual del paciente. El riesgo aumenta con el detalle geográfico. | Generalizar la ubicación a provincia o usar la variable derivada «atención fuera de la provincia de residencia». |
| `nac_pac`, `cod_pais`, `nom_pais` | Nacionalidad y país. Algunas categorías pueden ser poco frecuentes. | Omitir estos campos si no aportan a la pregunta. Si se analizan, agrupar categorías poco frecuentes en los resultados. |
| `fecha_ingr`, `anio_ingr`, `mes_ingr`, `dia_ingr`, `fecha_egr`, `anio_egr`, `mes_egr`, `dia_egr` | Fechas de ingreso y egreso vinculadas a un evento de salud. | Publicar periodos por mes o trimestre. Omitir el día exacto en las tablas compartidas. |
| `etnia`, `dis_pac` | Información sobre etnia y discapacidad que requiere especial protección. | Omitir estos campos del modelo inicial. Si se usan en el análisis descriptivo, publicar estadísticas por grupo y suprimir resultados de grupos pequeños. |
| `cau_cie10`, `causa3`, `cap221rx`, `cau221rx`, `cau298rx`, `esp_egrpa` | Diagnóstico y especialidad de egreso. Los diagnósticos poco frecuentes pueden facilitar la identificación. | Usar grupos diagnósticos amplios en tablas y gráficos. Suprimir resultados de cruces con pocos casos. |
| `tipo_seg`, `con_egrpa`, `dia_estad` | Tipo de seguro, condición al egreso y duración de la estancia. | Agrupar categorías de seguro poco frecuentes. Mostrar recuentos por condición de egreso y medianas o percentiles para la duración. |
| `prov_ubi`, `cant_ubi`, `parr_ubi`, `area_ubi` | Ubicación del establecimiento. Su combinación con fechas o diagnósticos poco frecuentes puede facilitar la identificación indirecta. | Publicar a nivel provincial cuando la ubicación se cruce con variables clínicas o demográficas detalladas. |

**Ejemplo de publicación.** Se puede mostrar la mediana de días de hospitalización por grupo de edad y provincia. Si un cruce contiene un solo egreso, esa mediana equivaldría a la estadía de ese caso. En ese escenario, se oculta el resultado del cruce o se agrupa con una categoría más amplia.

El CSV original se conservará localmente en `data/raw/`. El repositorio incluirá el código, la documentación y los resultados agregados. Los notebooks que se suban a GitHub deberán tener las salidas con filas individuales borradas.

[INEC — diccionario de variables de egresos hospitalarios 2024](https://anda.inec.gob.ec/anda5/index.php/catalog/1151/data-dictionary/F51?file_name=egresos_hospitalarios_2024)  
[Superintendencia de Protección de Datos Personales — Ley Orgánica de Protección de Datos Personales](https://spdp.gob.ec/wp-content/uploads/2024/12/03.pdf.pdf)