# Formatos de salida

Al finalizar la ejecución, `argentina_accesos.py` genera los siguientes archivos en el directorio configurado con `--out-dir` (por defecto `output/`):

| Archivo | Formato | Contenido |
| :--- | :--- | :--- |
| `output/argentina_accesos.csv` | CSV (UTF-8 con BOM) | Tabla plana compatible con Excel. Incluye jurisdicción, barrio, rol (`principal` / `alternativo`), coordenadas y link a Google Maps. |
| `output/argentina_accesos.json` | JSON | Estructura agrupada por barrio privado con el listado de sus accesos. |
| `output/argentina_accesos.geojson` | GeoJSON (`Point`) | Capa geográfica de puntos (puertas de acceso) lista para QGIS o [geojson.io](https://geojson.io). |
| `output/argentina_barrios.geojson` | GeoJSON (`Polygon`) | Capa geográfica de polígonos (perímetros de barrios privados con superficie y cantidad de accesos). |

## Campos principales de cada acceso

* `provincia`, `partido_departamento`, `localidad`: Jurisdicción administrativa asignada.
* `barrio`: Nombre del barrio privado en OpenStreetMap.
* `osm_id`: Identificador del elemento en OpenStreetMap.
* `rol_acceso`: `principal` o `alternativo`.
* `nombre_acceso`: Nombre del acceso (si está etiquetado).
* `tipo_deteccion`: Método por el cual se detectó el punto (tag explícito o intersección vial).
* `barrier_tag` / `calle_tipo`: Metadata del portón o vía asociada.
* `lat` / `lon`: Coordenadas geográficas (WGS84).
* `google_maps_url`: Enlace directo para abrir la coordenada en Google Maps.
