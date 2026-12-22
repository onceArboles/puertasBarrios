# Documento de arquitectura

## 1. Stack tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| Lenguaje | Python 3.10+ (ejecutable vía `pip` o `uv run`) |
| Procesamiento geoespacial | `osmium`, `shapely` (`STRtree` para indexación espacial) |
| Base de datos local | SQLite con extensión FTS5 (`data/argentina_geocoder.db`) |
| Visor interno | `streamlit`, `folium`, `streamlit-folium`, `pandas`, `openpyxl` |
| API REST / Servidor web | `fastapi`, `uvicorn` |
| Frontend geocodificador | HTML/CSS/JS + Leaflet (`web/`) |
| Pruebas | `test_geocoder.py` |

## 2. Estructura del repositorio

```text
puertasBarrios/
├── argentina_accesos.py     # Extractor masivo de barrios privados y puertas (2 pasadas OSM)
├── app.py                   # Visor web interno en Streamlit
├── geocoder_engine.py       # Constructor y motor de consulta SQLite + FTS5
├── geocoder_server.py       # API REST FastAPI y servidor de la UI web
├── keywords.txt             # Lista configurable de keywords de barrios privados
├── test_geocoder.py         # Suite de pruebas del geocodificador
├── web/                     # Interfaz web Leaflet del geocodificador
├── output/                  # Datasets generados (CSV, JSON, GeoJSON)
└── docs/
    ├── publico/             # Space Público (GitBook)
    ├── clientes/            # Space Clientes (GitBook)
    └── interno/             # Space Interno (GitBook)
```

## 3. Diagrama de flujo y arquitectura

```mermaid
flowchart LR
    OSM["Geofabrik\nargentina-latest.osm.pbf"] --> EXT["argentina_accesos.py\n(osmium + Shapely STRtree)"]
    KW["keywords.txt"] --> EXT
    EXT --> OUT["output/\nCSV · JSON · GeoJSON"]
    OUT --> ST["app.py\n(Visor Streamlit + Folium)"]

    OSM --> ENG["geocoder_engine.py\n(SQLite + FTS5)"]
    ENG --> DB[("data/argentina_geocoder.db")]
    DB --> API["geocoder_server.py\n(FastAPI)"]
    API --> WEB["web/\n(UI Leaflet)"]
    API --> CLI["Integradores REST\nGET/POST /api/geocode"]
```

## 4. Comandos de ejecución y pruebas

### Extractor de accesos (`argentina_accesos.py`)

```bash
# Corrida completa para Argentina
uv run --with osmium --with shapely python3 argentina_accesos.py

# Filtrar por provincia
uv run --with osmium --with shapely python3 argentina_accesos.py --provincia "Buenos Aires"

# Forzar re-descarga del extracto de Geofabrik
uv run --with osmium --with shapely python3 argentina_accesos.py --force-download
```

### Visor interno (`app.py`)

```bash
uv run --with streamlit --with folium --with streamlit-folium --with pandas --with openpyxl streamlit run app.py
```

### Geocodificador (`geocoder_engine.py` + `geocoder_server.py`)

```bash
# 1. Construir índice SQLite + FTS5
uv run --with osmium --with shapely python3 geocoder_engine.py

# 2. Levantar servidor FastAPI + UI web
uv run --with fastapi --with uvicorn python3 geocoder_server.py --port 8000
```

### Pruebas automatizadas

```bash
python3 -m unittest test_geocoder.py
```

## 5. Deuda técnica y mejoras sugeridas

* Agregar archivo `pyproject.toml` o `requirements.txt` para formalizar dependencias y facilitar CI/CD.
* Automatizar la ejecución de `test_geocoder.py` y validación de links/Markdown en GitHub Actions.
* Evaluar la migración o limpieza de la estructura heredada de `docs/` (`docs/extractor/`, `docs/geocodificador/`, `docs/referencia/`, `docs/visor-streamlit.md`) una vez que los 3 Spaces de GitBook estén completamente validados.
* Documentar esquemas JSON formales (OpenAPI / JSON Schema) para versionar los contratos de `argentina_accesos.json` y `/api/geocode`.
