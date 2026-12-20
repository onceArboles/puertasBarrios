# Motor e índice SQLite

El módulo `geocoder_engine.py` implementa la clase `OsmGeocoder` y el constructor del índice local en **SQLite + FTS5** a partir del extracto de OpenStreetMap de Argentina (`data/argentina-latest.osm.pbf`).

## Qué indexa

* **Direcciones exactas** (`addr:housenumber`).
* **Vías de interpolación** (`addr:interpolation`).
* **Red vial con nombre** (`highway=*` + `name=*`), permitiendo estimar alturas cuando no existe numeración puntual exacta.

## Construcción del índice

```bash
uv run --with osmium --with shapely python3 geocoder_engine.py
```

Si `data/argentina-latest.osm.pbf` no se encuentra en disco, el script lo descarga automáticamente desde Geofabrik y genera `data/argentina_geocoder.db`.

## Parámetros CLI

| Parámetro | Por defecto | Descripción |
| :--- | :--- | :--- |
| `--pbf` | `data/argentina-latest.osm.pbf` | Ruta al archivo `.osm.pbf` de Geofabrik. |
| `--db` | `data/argentina_geocoder.db` | Ruta de salida de la base SQLite. |
| `--provincia` | `""` | Filtrar la indexación por una provincia específica (opcional). |
| `--force-download` | `false` | Fuerza la re-descarga del `.osm.pbf` desde Geofabrik. |
