# Puertas de Barrios Privados & Geocodificador OSM

Documentación técnica del repositorio [`onceArboles/puertasBarrios`](https://github.com/onceArboles/puertasBarrios), una suite de herramientas geoespaciales en Python sobre datos de **OpenStreetMap (Geofabrik)** para Argentina.

## ¿Qué incluye este repositorio?

| Componente | Archivo principal | Descripción |
| :--- | :--- | :--- |
| **Extractor de accesos** | `argentina_accesos.py` | Detecta barrios privados en toda Argentina y extrae las coordenadas de sus puertas de acceso (`principal` y `alternativo`). |
| **Visor interno** | `app.py` | Interfaz web en Streamlit + Folium para explorar polígonos, filtrar por jurisdicción y exportar a CSV, Excel o GeoJSON. |
| **Motor geocodificador** | `geocoder_engine.py` | Construye un índice local SQLite + FTS5 con direcciones y red vial de Argentina desde `.osm.pbf`. |
| **Servidor y Web UI** | `geocoder_server.py` + `web/` | API REST en FastAPI y aplicación web para geocodificación por calle y altura. |

## Inicio rápido

### Requisitos previos

* Python 3.10 o superior.
* [`uv`](https://docs.astral.sh/uv/) (opcional, recomendado para ejecutar sin instalar dependencias globalmente) o `pip`.
* Conexión a internet en la primera ejecución para descargar el extracto diario `argentina-latest.osm.pbf` desde Geofabrik.

### Ejecutar el extractor de accesos

```bash
uv run --with osmium --with shapely python3 argentina_accesos.py
```

### Abrir el visor en Streamlit

```bash
uv run --with streamlit --with folium --with streamlit-folium --with pandas --with openpyxl streamlit run app.py
```

### Construir el índice y levantar el geocodificador

```bash
uv run --with osmium --with shapely python3 geocoder_engine.py
uv run --with fastapi --with uvicorn python3 geocoder_server.py --port 8000
```
