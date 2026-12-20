# Pruebas automatizadas

El repositorio incluye pruebas unitarias y de integración para el geocodificador en `test_geocoder.py`.

## Ejecutar las pruebas

```bash
python3 -m unittest test_geocoder.py
```

O usando `pytest` si está disponible en tu entorno:

```bash
uv run --with pytest pytest test_geocoder.py
```
