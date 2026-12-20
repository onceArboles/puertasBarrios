# Arquitectura y detección

El script `argentina_accesos.py` extrae las coordenadas de las puertas de acceso de barrios privados en toda Argentina a partir del extracto diario de OpenStreetMap publicado por Geofabrik (`argentina-latest.osm.pbf`).

## Flujo de procesamiento

El procesamiento se ejecuta en **dos pasadas de bajo consumo de memoria** utilizando `osmium` y un índice espacial `Shapely STRtree`:

1. **Descarga del extracto**: Si `data/argentina-latest.osm.pbf` no existe (o si se pasa `--force-download`), se descarga automáticamente desde Geofabrik.
2. **Identificación de perímetros**: Se detectan polígonos residenciales (`landuse=residential`) cuyo `name` coincide con las palabras clave configuradas en `keywords.txt` (y `--extra-keywords`), o que poseen tags explícitos de urbanización cerrada.
3. **Indexación espacial (`STRtree`)**: Los perímetros se indexan espacialmente para consultar intersecciones y proximidad de forma eficiente.
4. **Detección de accesos**:
   * **Tags explícitos**: Nodos de portones o entradas (`barrier=gate`, `entrance=*`, etc.) ubicados dentro de la tolerancia configurada respecto del perímetro (`--gate-tolerance`, por defecto `10.0` m).
   * **Intersección geométrica**: Cruces entre los perímetros de los barrios y la red vial vehicular de OpenStreetMap.
5. **Clustering de carriles**: Se unifican carriles paralelos de entrada y salida pertenecientes a una misma puerta dentro de un radio configurable (`--cluster-radius`, por defecto `45.0` m).
6. **Asignación de rol y jurisdicción**: Cada puerta recibe un rol (`principal` o `alternativo`) y se enriquece con su **provincia**, **partido/departamento** y **localidad**.

{% hint style="info" %}
En la última corrida registrada sobre Argentina completa se obtuvieron **2,234 accesos en 929 barrios privados**.
{% endhint %}
