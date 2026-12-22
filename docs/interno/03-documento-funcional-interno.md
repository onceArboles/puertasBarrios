# Documento funcional

## 1. Propósito y alcance

El repositorio `puertasBarrios` resuelve dos necesidades operativas sobre datos abiertos de **OpenStreetMap (Geofabrik Argentina)**:

1. **Extracción masiva de puertas de acceso de barrios privados:** identificar perímetros residenciales cerrados en toda Argentina, detectar sus ingresos vehiculares y clasificarlos como `principal` o `alternativo`, enriquecidos con jurisdicción administrativa (provincia, partido/departamento y localidad).
2. **Geocodificación local por calle y altura:** construir un índice SQLite + FTS5 local a partir del mismo extracto `.osm.pbf` para resolver consultas de direcciones sin depender de APIs pagas de terceros.

## 2. Reglas de negocio y criterios de detección

### 2.1 Identificación de barrios privados (`keywords.txt`)
* Se evalúan polígonos `landuse=residential` en OpenStreetMap combinados con tags de nombre (`name` y etiquetas alternativas de nombre o polígonos contenedores para barrios sin nombre).
* Las palabras clave se cargan desde `keywords.txt` (una por línea, insensible a mayúsculas/minúsculas; se ignoran líneas vacías y comentarios `#`):
  * `barrio privado`, `barrio cerrado`, `country`, `club de campo`, `chacras`, `haras`, `fincas`, `estancia`.

### 2.2 Detección de accesos y clustering
* **Tags explícitos:** nodos/puntos etiquetados como portones o entradas (`barrier=*`, etc.).
* **Intersección geométrica:** cruce entre el perímetro del barrio privado y la red vial vehicular.
* **Unificación de carriles (clustering):** se agrupan puntos cercanos en un radio de **45 m** para consolidar carriles de entrada/salida en un único acceso.
* **Clasificación de rol:** cada acceso recibe el rol `principal` o `alternativo`.

### 2.3 Enriquecimiento jurisdiccional
* Cada barrio y acceso se asocia a su **provincia**, **partido/departamento** y **localidad**.
* Permite filtrar corridas desde CLI mediante `--provincia`.

### 2.4 Motor de geocodificación local
* Indexa tres fuentes del extracto OSM:
  1. Direcciones exactas (`addr:housenumber`).
  2. Vías de interpolación (`addr:interpolation`).
  3. Red vial con nombre (`highway=*` + `name=*`).

## 3. Métricas / KPIs de referencia

* **Última corrida sobre Argentina completa:** **2.234 accesos** detectados en **929 barrios privados**.
* **Cobertura geográfica:** todo el territorio argentino cubierto por `argentina-latest.osm.pbf` (Geofabrik).

## 4. Limitaciones actuales y consideraciones

* La calidad y completitud dependen directamente de **OpenStreetMap**: barrios sin etiquetar o calles faltantes no se detectan automáticamente.
* Los archivos generados (`argentina-latest.osm.pbf` y `data/argentina_geocoder.db`) son locales y de tamaño considerable; requieren regenerarse periódicamente si se busca reflejar actualizaciones diarias de Geofabrik.
* El geocodificador local actualmente no incluye autenticación, cuotas ni despliegue productivo administrado (está pensado para uso local/interno).
