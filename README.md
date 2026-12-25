# PORTAFOLIO PROFESIONAL

Colección de mapas y visualizaciones geoespaciales, estáticas e interactivas, elaboradas con Python a partir de datos territoriales.

Los productos mostrados son versiones públicas de trabajos realizados en consultorías, investigaciones y proyectos personales. Los originales usan información privada y confidencial de los clientes, por lo que no pueden publicarse. En su lugar, cada ejemplo reproduce el mismo tipo de análisis o visualización con datos abiertos (INE, SII, Geoportal), de modo que se pueda ver el resultado y revisar cómo está hecho.

El código se presenta como plantilla, por lo que es adaptable a otras comunas, territorios o conjuntos de datos modificando las rutas y los parámetros iniciales de cada script. Para consultar los visores interactivos (que no se ven en el preview o ventana de previsualización de GitHub), basta con descargar los archivos ".html" y abrirlos en un navegador.

## PROYECTOS 

#### 1. TIPOS DE USO/DESTINO DE SITIOS PREDIALES - COMUNA DE PROVIDENCIA
En el contexto de consultoría, usando datos de la cartografía predial oficial publicada por el Sistema de Impuestos Internos, se elaboraron diversos productos referentes a la descripción y caracterización de los distintos tipos de uso de suelo (siendo el término de "Destino" el que usa oficialmente el SII en sus bases de datos) de los sitios prediales de la comuna de Providencia, en la Región Metropolitana de Santiago. Dos de esos productos, un visor interactivo con los tipos de destino por predio en la comuna (el mapa interactivo "VISOR_USOS_PROVIDENCIA") y un mapa estático con los 5 usos que más se repiten en el área de estudio, se incluyen en el portafolio.

#### 2. ZONAS AZULES Y DISTRIBUCIÓN DE POBLACIÓN ADULTA MAYOR EN CHILE
En otro ámbito, en el de una investigación académica cancelada, se usaron la Cartografía Censal y los Microdatos a escala persona; productos generados con la información levantada en el censo 2024. Para este proyecto, se generaron una serie de gráficos y mapas, siendo estos últimos desde los cuales se seleccionaron algunos de los ejemplos más ilustrativos que se incluyen en el presente portafolio. 

En cuanto a los análisis en particular, se buscó comparar la distribución espacial de dos grupos etarios del segmento de adultos mayores: los tramos entre 65 y 84 años de edad, y el de 85 o más años. Además de los análisis de distribución simple con grilla hexagonal H3 (los mapas "POB_85_H3_CENTRO" y "POB_65_84_H3_CENTRO"), para obtener distintas interpretaciones, se aplicaron varias técnicas y metodologías específicas para sub-análisis varios en ambos grupos etarios, como el Índice de Localización (en inglés "Location Quotient", comúnmente abreviado "LQ", en los mapas "LQ_POB_85_CENTRO", "LQ_POB_6584_CENTRO"), el método LISA (en inglés "Local Indicators of Spacial Association", en los mapas "LISA_POB_85_CENTRO" y "LISA_POB_6584_CENTRO") y el Índice de Envejecimiento (en los mapas "IND_ENV_NAC_CENTRO" y "IND_ENV_COM_CENTRO") a escala comunal. 

Si bien el análisis tomó como escala todo Chile continental, se seleccionaron los mapas correspondientes a la zona centro-sur de Chile, dado que son aquellos donde se observa más variación en la distribución espacial que devuelve cada método, permitiendo ilustrar sus diferencias y diferentes utilidades y aplicaciones.

#### 3. FACTOR DE EXPANSIÓN POBLACIONAL E INTERPOLACIÓN DASIMÉTRICA MEDIANTE ANTENAS DE TELEFONÍA
Nuevamente en el contexto de consultoría, en el marco de un proyecto que buscaba la obtención del factores de expansión poblacionales a escala administrativa/espacial de manzana-entidad mediante la interpolación dasimétrica con el uso de antenas de telefonía, se elaboraron productos varios, desde los cuales se seleccionaron algunos de los más ilustrativos. Cabe mencionar que, por confidencialidad, los valores presentes en las figuras son referenciales y no corresponden a los resultados reales. De igual manera, la capa de puntos utilizada para la figura de "ANTENAS_PROVIDENCIA_VORONOI" corresponde a la capa de antenas de telefonía pública obtenida desde el Geoportal de IDE Chile.

En primer lugar, se incluye un mapa con el factor de expansión corregido considerando registros CDR ("call detail record", signo de actividad telefónica, ver mapa "FACTOR_EXPANSION_RM") a escala comunal para la región Metropolitana de Santiago.

En segundo lugar, correspondiendo a un paso metodológico previo a la interpolación dasimétrica, se construyeron polígonos de Voronoi en torno a las antenas de telefonía, para así eventualmente recalcular el área de influencia correspondiente a cada una, y aplicar a éstos polígonos los factores de expansión escalados. Cabe destacar que a pesar de que en la consultoría como tal el análisis se haya hecho a escala regional, el mapa incluido, como parte de la prueba de método, toma como escala exclusivamente a la comuna de Providencia.

#### 4. SINIESTROS DE TRÁNSITO Y TASA DE VÍCTIMAS A ESCALA DE ZONA CENSAL EN LA REGIÓN DE VALPARAÍSO - AÑO 2025
Como parte de un ejercicio didáctico para una clase del Diplomado de Análisis Espacial de Datos de la Universidad de Chile, se elaboró un visor interactivo a partir de datos de siniestros de tránsito de CONASET (Comisión Nacional de Seguridad de Tránsito). El mapa (el archivo html "VICTIMAS_SINIESTROS_POR_ZONA_VALPARAISO.html") presenta la cantidad de siniestros y la tasa de víctimas totales (fallecidos más lesionados) por cada 100 eventos a escala de zona censal en la Región de Valparaíso.

#### 5. ANÁLISIS BIVARIADO ENTRE DELITOS Y VÍCTIMAS VIALES A ESCALA COMUNAL EN LA REGIÓN DE VALPARAÍSO - AÑO 2025
Otro ejercicio para una clase distinta del mismo programa académico comprende un análisis espacial bivariado que relaciona la tasa de delitos (CEAD) por cada 100.000 habitantes y la tasa de víctimas viales totales (CONASET) por cada 100 siniestros, ambas suavizadas mediante Bayes empírico (EB), para las comunas continentales de la región. La dependencia espacial cruzada se evalúa mediante el índice I de Moran bivariado, mientras que la clasificación en el mapa agrupa cada comuna en cuadrantes respecto a la mediana de ambas tasas: Alto-Alto (ambos riesgos), Alto víctimas/Bajo delitos, Bajo víctimas/Alto delitos y Bajo-Bajo. El mapa (el archivo html "ANALISIS_BIVARIADO_SINIESTRALIDAD_CRIMINALIDAD.html") presenta el cuadrante correspondiente a cada comuna junto con sus tasas suavizadas de víctimas totales y de delitos. Cabe destacar que la elección de las variables utilizadas correspondió a un ejercicio de prueba de método bajo un contexto de ejemplificación durante la clase, por lo que la relación real entre ambas variables (víctimas viales y delitos) no es conclusiva por sí sola sin controles adicionales de significancia, correlación, regresión y posibles factores de confusión.

#### 6. INFRAESTRUCTURA VERDE EN LA COMUNA DE LA GRANJA: VEGETACIÓN (NDVI) Y NIVEL SOCIOECONÓMICO - PROYECTO STGO+
En el marco del proyecto Stgo+ "Sistema de Infraestructura Verde", se elaboraron dos láminas cartográficas en QGIS sobre la comuna de La Granja, en la Región Metropolitana de Santiago. Ambas se basan en el índice de vegetación de diferencia normalizada (NDVI), calculado a partir de imágenes satelitales.

La primera figura ("VEGETACION_NSE_LA_GRANJA") identifica la vegetación de la comuna a partir de una imagen del 8 de abril de 2023, usando un valor de corte de NDVI de 0,2, y cuantifica su superficie en metros cuadrados por zona del Índice Socio Material Territorial (ISMT). Cada zona incluye además un gráfico circular con la composición por grupo socioeconómico, de ABC1 a E.

La segunda figura ("VARIACION_NDVI_LA_GRANJA") compara el NDVI entre mayo de 2022 y abril de 2023 a partir de cinco imágenes de meses distintos, y presenta un gráfico con la evolución del valor promedio por subtipo de área verde (parque, plaza, bandejón, recinto deportivo, rotonda y vegetación urbana).

Estos dos productos fueron elaborados en QGIS. Para más detalles del proyecto, referirse a la siguiente web: https://infraestructuraverdesantiago.cl/visor-de-mapas-web/

#### 7. MEMORIA DE TÍTULO: GEOGRAFÍA DE LA DIMENSIÓN EMPRESARIAL DEL ECOSISTEMA DE INNOVACIÓN BIOTECNOLÓGICA EN CHILE CENTRO-SUR
Memoria para optar al título de Geógrafo de la Universidad de Chile (2025), desarrollada bajo la guía del Dr.(c) Cristián Escobedo Catalán. La investigación analiza cómo se configura territorialmente la dimensión empresarial del ecosistema biotecnológico en la zona centro-sur de Chile (macrozonas centro-sur y sur, y regiones de Valparaíso y Metropolitana), examinando los patrones de aglomeración, especialización y configuración regional de la base empresarial.

Se trabajó con una base anonimizada de 188 empresas biotecnológicas, que fue depurada, estandarizada y georreferenciada (con verificación manual de las coordenadas inconsistentes) mediante Python. El análisis combinó una grilla hexagonal jerárquica H3, cocientes de localización y autocorrelación espacial global, local y bivariada, y se cerró con una síntesis multicriterio para construir tipologías territoriales por región.

Los resultados muestran una distribución desigual de las capacidades empresariales, con alta concentración en polos urbanos, patrones de especialización localizados y predominio de empresas creadas entre 2013 y 2023. Las tipologías identifican ecosistemas consolidados en Valparaíso y la Región Metropolitana, emergentes en Biobío y Ñuble, con potencial estratégico en Maule y Los Lagos, y rezagados en O'Higgins, La Araucanía y Los Ríos. El estudio se limita a la dimensión empresarial del ecosistema, por la disponibilidad de información.

Se incluye el documento completo, con sus figuras y tablas, también disponible oficialmente y de manera abierta en el Repositorio Académico de la Universidad de Chile: https://repositorio.uchile.cl/handle/2250/209168. La base de datos no se incluye, por ser de acceso restringido.

## DATOS UTILIZADOS 

#### 1. División Política Administrativa 2023 - Infraestructura de Datos Espaciales (IDE)
Recuperado de: https://geoportal.cl/geoportal/catalog/36391/division-politica-administrativa-2023

#### 2. Cartografía País Censo 2024 - Instituto Nacional de Estadísticas (INE)
Recuperado de: https://censo2024.ine.gob.cl/resultados/

#### 3. Base de microdatos de personas, Censo 2024 - Instituto Nacional de Estadísticas (INE)
Recuperado de: https://censo2024.ine.gob.cl/resultados/

#### 4. Índice de envejecimiento por sexo - Instituto Nacional de Estadísticas (INE)
Recuperado de: https://censo2024.ine.gob.cl/resultados/

#### 5. Antenas en servicio Ley de Torres - Infraestructura de Datos Espaciales (IDE)
Recuperado de: https://geoportal.cl/geoportal/catalog/35911/antenas-en-servicio-ley-de-torres

#### 6. Sitios Prediales SII Comuna de Providencia (o para comuna a elección) - Sistema de Impuestos Internos (SII)
Recuperado de: https://www.sii.cl/servicios_online/1048-cartografia_digital-.html

#### 7. Estimaciones y Proyecciones de Población Base 2024 - Instituto Nacional de Estadísticas (INE)
Recuperado de: https://www.ine.gob.cl/docs/default-source/prensa-y-comunicacion/eepp2024.pdf?sfvrsn=f8847283_2

#### 8. Siniestros de tránsito por tipo de vehículo - Comisión Nacional de Seguridad de Tránsito (CONASET)
Recuperado de: https://www.observatoriologistico.cl/datos/siniestros-de-transito-por-tipo-de-vehiculo

#### 9. Delincuencia Año 2025 - Centro de Estudios y Análisis del Delito (CEAD)
Recuperado de: https://github.com/bastianolea/delincuencia_chile/tree/main/datos/procesados

#### 10. Áreas Verdes - Ministerio de Vivienda y Urbanismo/Instituto Nacional de Estadísticas (MINVU/INE)
https://ide.minvu.cl/datasets/areas-verdes-minvu-ine/about
