# Manual de integración

Esta guía describe los formatos de datos generados por el extractor de accesos a barrios privados en Argentina y los endpoints de la API REST de geocodificación local. Está orientada a integradores externos y equipos de datos.

---

## 1. Datasets de accesos a barrios privados

El proceso de extracción genera cuatro archivos en la carpeta `output/` a partir del extracto de OpenStreetMap para Argentina (`argentina-latest.osm.pbf`):

| Archivo | Formato | Contenido |
| :--- | :--- | :--- |
| `output/argentina_accesos.csv` | CSV (UTF-8 con BOM) | Tabla plana compatible con Excel con jurisdicción, barrio, rol (`principal` / `alternativo`), coordenadas y enlace a Google Maps. |
| `output/argentina_accesos.json` | JSON | Estructura agrupada por barrio privado con el listado de sus accesos. |
| `output/argentina_accesos.geojson` | GeoJSON (`Point`) | Capa geográfica de puntos (puertas de acceso) en WGS84, lista para QGIS o [geojson.io](https://geojson.io). |
| `output/argentina_barrios.geojson` | GeoJSON (`Polygon`) | Capa geográfica de polígonos (perímetros de barrios privados con superficie y cantidad de accesos). |

### Esquema de campos de cada acceso

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `provincia` | `string` | Provincia asignada al barrio. |
| `partido_departamento` | `string` | Partido o departamento correspondiente. |
| `localidad` | `string` | Localidad asociada al perímetro o acceso. |
| `barrio` | `string` | Nombre del barrio privado en OpenStreetMap. |
| `osm_id` | `string \| number` | Identificador del elemento en OpenStreetMap. |
| `rol_acceso` | `string` | `principal` o `alternativo`. |
| `nombre_acceso` | `string` | Nombre del acceso, si está etiquetado en OSM. |
| `tipo_deteccion` | `string` | Método de detección (tag explícito de portón/entrada o intersección vial). |
| `barrier_tag` / `calle_tipo` | `string` | Metadata del portón o tipo de vía asociada. |
| `lat` / `lon` | `number` | Coordenadas geográficas en sistema WGS84 (EPSG:4326). |
| `google_maps_url` | `string` | Enlace directo para abrir la coordenada en Google Maps. |

---

## 2. API REST de Geocodificación

El servicio de geocodificación expone una API HTTP construida con **FastAPI** sobre un índice local de OpenStreetMap (SQLite + FTS5). Por defecto escucha en `http://localhost:8000`.

### Endpoints disponibles

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/` | Interfaz web interactiva. |
| `GET` | `/api/health` | Estado del servicio y estadísticas de la base de datos. |
| `GET` | `/api/provinces` | Listado de provincias disponibles en el índice. |
| `GET` | `/api/suggest` | Autocompletado de calles. Parámetros: `q`, `provincia` (opcional), `limit` (opcional). |
| `GET` | `/api/geocode` | Geocodificación por query params: `calle`, `altura`, `localidad`, `provincia`, `q`, `limit`. |
| `POST` | `/api/geocode` | Geocodificación enviando un cuerpo JSON con los mismos campos. |

### Ejemplos de consulta

#### Geocodificación vía `GET`

```bash
curl "http://localhost:8000/api/geocode?calle=Av.+Corrientes&altura=1234&localidad=CABA"
```

#### Geocodificación vía `POST`

```bash
curl -X POST "http://localhost:8000/api/geocode" \
  -H "Content-Type: application/json" \
  -d '{
    "calle": "Av. Corrientes",
    "altura": "1234",
    "localidad": "CABA",
    "limit": 5
  }'
```

#### Autocompletado de calles

```bash
curl "http://localhost:8000/api/suggest?q=Corrientes&provincia=CABA&limit=10"
```

#### Estado del servicio

```bash
curl "http://localhost:8000/api/health"
```

### Códigos de estado y errores comunes

| Código HTTP | Significado | Acción recomendada |
| :--- | :--- | :--- |
| `200 OK` | Consulta procesada correctamente. | Revisar la lista de resultados devuelta; puede estar vacía si la dirección no figura en el índice. |
| `400 Bad Request` | Parámetros inválidos o incompletos. | Verificar que se envíe al menos `calle` o `q` y que los valores numéricos (`limit`) sean válidos. |
| `422 Unprocessable Entity` | Error de validación del esquema JSON o query params. | Revisar tipos de datos en la petición. |
| `500 / 503` | Error interno o índice local no disponible. | Verificar con `GET /api/health` que la base de datos de geocodificación esté disponible y correctamente inicializada. |
