# Uso y parámetros CLI

## Instalación de dependencias

Requiere **Python 3.10+**, `osmium` y `shapely`.

### Con `uv` (sin instalación global)

```bash
uv run --with osmium --with shapely python3 argentina_accesos.py
```

### Con `pip`

```bash
pip install osmium shapely
python3 argentina_accesos.py
```

## Parámetros disponibles

| Parámetro | Por defecto | Descripción |
| :--- | :--- | :--- |
| `--pbf` | `data/argentina-latest.osm.pbf` | Ruta al archivo `.osm.pbf` de entrada. |
| `--out-dir` | `output` | Directorio donde se escriben los archivos generados. |
| `--provincia` | `""` (todas) | Filtra los resultados por provincia (ej. `"Buenos Aires"`, `"Córdoba"`). |
| `--force-download` | `false` | Fuerza la re-descarga del `.osm.pbf` desde Geofabrik aunque ya exista localmente. |
| `--gate-tolerance` | `10.0` | Tolerancia en metros para asociar portones explícitos al perímetro. |
| `--cluster-radius` | `45.0` | Radio en metros para unificar carriles de una misma puerta. |
| `--keywords-file` | `keywords.txt` | Archivo `.txt` con palabras clave para buscar en el tag `name`. |
| `--extra-keywords` | `""` | Palabras clave adicionales separadas por coma (ej. `"loteo,urbanizacion"`). |

## Ejemplos frecuentes

### Filtrar por provincia

```bash
uv run --with osmium --with shapely python3 argentina_accesos.py --provincia "Buenos Aires"
```

### Forzar actualización de datos de Geofabrik

```bash
uv run --with osmium --with shapely python3 argentina_accesos.py --force-download
```

### Agregar palabras clave personalizadas

```bash
uv run --with osmium --with shapely python3 argentina_accesos.py --extra-keywords "loteo,urbanizacion"
```
