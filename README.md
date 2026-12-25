# PORTAFOLIO PROFESIONAL

Colección de mapas y visualizaciones geoespaciales, estáticas e interactivas, elaboradas con Python a partir de datos territoriales.

Los productos mostrados son versiones públicas de trabajos realizados en consultorías, investigaciones y proyectos personales. Los originales usan información privada y confidencial de los clientes, por lo que no pueden publicarse. En su lugar, cada ejemplo reproduce el mismo tipo de análisis o visualización con datos abiertos (INE, SII, Geoportal), de modo que se pueda ver el resultado y revisar cómo está hecho.

El código se presenta como plantilla, por lo que es adaptable a otras comunas, territorios o conjuntos de datos modificando las rutas y los parámetros iniciales de cada código.

## PROYECTOS: 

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

#### 4. SINIESTROS DE TRÁNSITO Y LETALIDAD A ESCALA DE ZONA CENSAL EN LA REGIÓN DE VALPARAÍSO - AÑO 2025
Como parte de un ejercicio didáctico para una clase del Diplomado de Análisis Espacial de Datos de la Universidad de Chile, se pudo elaborar un visor interactivo, a partir de datos de siniestros de tránsito de CONASET (Comisión Nacional de Seguridad de Tránsito). El mapa (el archivo html "") presenta la cantidad de siniestros y víctimas fatales* cada 100 eventos a escala de zona censal, en la región de Valparaíso.

#### 5. ANÁLISIS DE CLUSTERIZACIÓN PARA CRIMINALIDAD A ESCALA COMUNAL EN LA REGIÓN DE VALPARAÍSO - AÑO 2025
Otro ejercicio para una clase distinta del mismo programa académico comprende un análisis de clusterización con método LISA con datos de crímenes y víctimas para las distintas comunas de la región antes nombrada. El método LISA, en simple, permite identificar relaciones entre los valores que presentan distintas unidades espaciales contiguas en el espacio para una variable de interés específica, permitiendo agrupar en categorías Alto-Alto, Alto-Bajo, Bajo-Alto y Bajo-Bajo. El mapa (el archivo html "") presenta la categoría LISA dentro de la que cae cada comuna, así como el número de delitos y de víctimas.

## DATOS UTILIZADOS: 

#### 1. División Política Administrativa 2023
Obtenida desde https://geoportal.cl/geoportal/catalog/36391/division-politica-administrativa-2023

#### 2. Cartografía País Censo 2024 
Obtenida desde: https://censo2024.ine.gob.cl/resultados/

#### 3. Base de microdatos - Personas Censo 2024
Obtenida desde: https://censo2024.ine.gob.cl/resultados/

#### 4. Índice de envejecimiento por sexo
Obtenida desde: https://censo2024.ine.gob.cl/resultados/

#### 5. Antenas en servicio Ley de Torres
Obtenida desde: https://geoportal.cl/geoportal/catalog/35911/antenas-en-servicio-ley-de-torres

#### 6. Sitios Prediales SII Comuna de Providencia (o para comuna a elección)
Obtenida desde: https://www.sii.cl/servicios_online/1048-cartografia_digital-.html

#### 7. Estimaciones y Proyecciones de Población Base 2024 
Obtenida de: https://www.ine.gob.cl/docs/default-source/prensa-y-comunicacion/eepp2024.pdf?sfvrsn=f8847283_2

#### 8. Siniestros de tránsito por tipo de vehículo
https://www.observatoriologistico.cl/datos/siniestros-de-transito-por-tipo-de-vehiculo

#### 9. Delincuencia CEAD - Año 2025
https://github.com/bastianolea/delincuencia_chile/tree/main/datos/procesados
