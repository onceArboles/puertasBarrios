# API REST y aplicación web

El servidor `geocoder_server.py` expone una API REST construida con **FastAPI** y sirve la interfaz web ubicada en `web/`.

## Iniciar el servidor

```bash
uv run --with fastapi --with uvicorn python3 geocoder_server.py --port 8000
```

También podés iniciarlo con `uvicorn` directamente:

```bash
uvicorn geocoder_server:app --host 0.0.0.0 --port 8000
```

### Parámetros CLI de `geocoder_server.py`

| Parámetro | Por defecto | Descripción |
| :--- | :--- | :--- |
| `--host` | `0.0.0.0` | Dirección de escucha del servidor. |
| `--port` | `8000` | Puerto HTTP. |
| `--db` | `data/argentina_geocoder.db` | Ruta a la base SQLite generada por `geocoder_engine.py`. |

## Endpoints disponibles

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/` | Interfaz web interactiva (`web/index.html`). |
| `GET` | `/api/health` | Estadísticas y estado de la base SQLite. |
| `GET` | `/api/provinces` | Listado de provincias disponibles en el índice. |
| `GET` | `/api/suggest` | Autocompletado de calles (`q`, `provincia`, `limit`). |
| `GET` | `/api/geocode` | Geocodificación por query params (`calle`, `altura`, `localidad`, `provincia`, `q`, `limit`). |
| `POST` | `/api/geocode` | Geocodificación enviando un JSON con los mismos campos. |

### Ejemplo de consulta `GET`

```bash
curl "http://localhost:8000/api/geocode?calle=Av.+Corrientes&altura=1234&localidad=CABA"
```

### Ejemplo de consulta `POST`

```bash
curl -X POST "http://localhost:8000/api/geocode" \
  -H "Content-Type: application/json" \
  -d '{"calle": "Av. Corrientes", "altura": "1234", "localidad": "CABA", "limit": 5}'
```
