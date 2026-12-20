# Palabras clave de detección

El archivo `keywords.txt` define los términos utilizados por `argentina_accesos.py` para identificar polígonos residenciales (`landuse=residential` + `name`) que corresponden a barrios privados en OpenStreetMap.

## Reglas de formato

* Un término por línea (sin distinguir mayúsculas/minúsculas).
* Las líneas vacías o que comienzan con `#` se ignoran.

## Términos incluidos por defecto

```text
barrio privado
barrio cerrado
country
club de campo
chacras
haras
fincas
estancia
```

Podés extender esta lista editando `keywords.txt` o pasando términos puntuales en tiempo de ejecución mediante `--extra-keywords`.
