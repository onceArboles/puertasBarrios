# Manual de usuario

Esta guía explica de forma simple cómo consultar los accesos de barrios privados en Argentina, descargar los datos en distintos formatos y buscar direcciones por calle y altura.

---

## 1. Visor de barrios y puertas de acceso

El visor interactivo permite explorar los barrios privados relevados, ver sus perímetros en el mapa e identificar cada puerta de acceso.

### Cómo usarlo paso a paso

1. **Abrí el visor** en tu navegador (una vez iniciado el servicio).
2. **Filtrá o buscá un barrio:** usá el buscador por nombre de barrio privado o filtrá por provincia, partido/departamento o localidad.
3. **Revisá el mapa:**
   * Los **polígonos** muestran el perímetro aproximado de cada barrio privado.
   * Los **marcadores** muestran cada puerta de acceso detectada, diferenciando visualmente entre acceso **principal** y **alternativo**.
   * Al hacer clic en un punto, podés ver su información y abrir la ubicación directamente en **Google Maps**.
4. **Exportá la selección:** descargá los resultados filtrados en el formato que necesites:
   * **CSV** (compatible con Excel, con acentos y caracteres correctamente codificados).
   * **Excel (`.xlsx`)** para análisis o armado de planillas.
   * **GeoJSON** para abrir en herramientas de mapas como QGIS o geojson.io.

---

## 2. Buscador de direcciones (calle y altura)

La herramienta de geocodificación web permite ubicar rápidamente una dirección en Argentina sobre un mapa interactivo.

### Cómo buscar una dirección

1. Ingresá a la página principal del buscador en tu navegador.
2. Completá los datos de la dirección:
   * **Calle** (con sugerencias automáticas mientras escribís).
   * **Altura** (número de puerta).
   * **Localidad** o **Provincia** (opcional, recomendado para resultados más precisos).
3. Hacé clic en buscar.
4. Revisá el resultado en el mapa junto con las coordenadas obtenidas.

---

## 3. Preguntas frecuentes (FAQ)

### ¿Por qué un barrio aparece con más de una puerta?
Muchos barrios privados tienen un acceso principal y uno o más ingresos alternativos, de servicio o de emergencia. La herramienta diferencia ambos tipos con el rol `principal` y `alternativo`.

### ¿Qué pasa si falta un barrio o una dirección no aparece?
La información se construye a partir de los datos disponibles en **OpenStreetMap**. Si un barrio no tiene nombre cargado, no está clasificado como barrio residencial cerrado o una calle aún no fue mapeada, puede no aparecer en la búsqueda.

### ¿Puedo abrir los puntos directamente en Google Maps?
Sí. En los listados exportados (CSV y Excel) cada acceso incluye un enlace directo a Google Maps con sus coordenadas exactas.

### ¿Qué formato me conviene descargar?
* Para **planillas y reportes**: CSV o Excel (`.xlsx`).
* Para **mapas y análisis geográfico**: GeoJSON.
