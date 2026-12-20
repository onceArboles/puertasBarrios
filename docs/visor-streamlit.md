# Visor interno en Streamlit

El archivo `app.py` levanta una aplicación web interactiva en **Streamlit** pensada para analistas funcionales y GIS. Permite explorar los resultados generados en `output/` sobre un mapa interactivo y exportar subconjuntos filtrados.

## Ejecución

```bash
uv run --with streamlit --with folium --with streamlit-folium --with pandas --with openpyxl streamlit run app.py
```

{% hint style="warning" %}
Asegurate de haber ejecutado `argentina_accesos.py` previamente para que exista `output/argentina_accesos.geojson`. Si el archivo no existe, la aplicación mostrará un aviso en pantalla.
{% endhint %}

## Funcionalidades principales

* **Filtros jerárquicos**: Filtrado por provincia, partido/departamento, localidad y nombre del barrio privado.
* **Mapa interactivo (`Folium`)**:
  * Visualización de polígonos de perímetros (`output/argentina_barrios.geojson`).
  * Diferenciación visual entre accesos `principal` y `alternativo`.
  * Ajuste automático del encuadre (`bounds`) según la selección actual.
* **Exportación directa**: Descarga de la tabla filtrada en formato **CSV**, **Excel (`.xlsx`)** o **GeoJSON**.
