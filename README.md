# Bus Urbano Aranda - Dataset GTFS

Este repositorio contiene los datos del sistema de transporte público del Bus Urbano de Aranda en formato GTFS (General Transit Feed Specification).

## Sobre el servicio

- **Operador**: UTE Clemente-Dávila
- **Zona**: Aranda de Duero
- **Web**: [busurbanoaranda.com](https://busurbanoaranda.com/)
- **Vigencia del feed**: Del 1 de diciembre de 2025 al 31 de diciembre de 2028

## ¿Qué es GTFS?

GTFS (General Transit Feed Specification) es un formato estándar internacional para datos de transporte público que permite a los desarrolladores crear aplicaciones de planificación de viajes y a los usuarios consultar horarios e información del servicio.

## Archivos incluidos

Este dataset contiene los siguientes archivos conforme a la especificación GTFS:

### Archivos obligatorios

- **`agency.txt`**: Información sobre la agencia de transporte (nombre, URL, zona horaria, idioma, contacto).
- **`stops.txt`**: Información sobre las paradas (ubicación, nombre, identificadores).
- **`routes.txt`**: Información sobre las líneas de autobús (nombre, tipo, colores, descripción).
- **`trips.txt`**: Viajes individuales de cada línea (identificadores, dirección, calendario).
- **`stop_times.txt`**: Horarios de llegada y salida en cada parada para cada viaje.
- **`calendar.txt`**: Calendario de servicio regular (días de la semana que opera cada servicio).

### Archivos opcionales

- **`calendar_dates.txt`**: Excepciones al calendario regular (días festivos, cambios de servicio).
- **`frequencies.txt`**: Información sobre la frecuencia de paso cuando el servicio opera con intervalos regulares.
- **`shapes.txt`**: Representación geográfica del trazado de las rutas (coordenadas GPS).
- **`feed_info.txt`**: Metadatos del feed (versión, vigencia, editor).

## Líneas disponibles

El servicio incluye las siguientes líneas:

- **L1**: Línea 1 - Aranda
- **L2**: Línea 2 - Aranda - Polígono Industrial - Institutos
- **L3**: Línea 3 - Aranda - Sinovas - Urb. Costaján - Policía Nacional

## Descarga

Puedes descargar la última versión del feed GTFS desde:

- **[Releases de GitHub](../../releases/latest)**: Descarga el archivo `gtfs_YYYYMMDD.zip` de la última versión
- **[Página web](https://arandadeduero.github.io/gtfs-busurbano/)**: Accede a la web con información y enlace de descarga directo

## Uso

Estos datos pueden ser utilizados para:

- Aplicaciones de planificación de viajes
- Integración en mapas y navegadores
- Análisis de rutas y cobertura
- Desarrollo de aplicaciones móviles de transporte público
- Integración con servicios como Google Maps, Apple Maps, Transit App, etc.

## Licencia

[Licencia Pública de la Unión Europea (EUPL) v1.2](LICENSE), © Ayuntamiento de Aranda de Duero. Es la licencia común de todo el software del Ayuntamiento: ver [arandadeduero/licencia](https://github.com/arandadeduero/licencia).

Los datos extraídos de OpenStreetMap (`osm/` y `app/places.json`) conservan su licencia [ODbL](https://www.openstreetmap.org/copyright) © colaboradores de OpenStreetMap.

## Recursos adicionales

- [Especificación GTFS oficial](https://gtfs.org/)
- [GTFS Reference](https://developers.google.com/transit/gtfs/reference)
- [Validador GTFS](https://gtfs-validator.mobilitydata.org/)

---

_Última actualización: Diciembre 2025_

## Tests

Tests de consistencia del feed (referencias, horarios, calendario, shapes y ubicación de paradas), solo con la librería estándar de Python:

```sh
python3 -m unittest discover -s tests -v
```

Se ejecutan en GitHub Actions (`tests.yml`) en cada push y pull request, junto con el validador oficial de MobilityData (`validate.yml`).

## Mapa y horarios

`mapa.html` es un visor (Leaflet + OpenStreetMap) que lee los `.txt` de este mismo repositorio: líneas, paradas con próximas salidas, tablas de horarios por fecha y posición estimada de los buses según el horario. Se publica con GitHub Pages junto a `index.html`.

### App «¿A dónde quieres ir?» (`app/`)

`app/` (https://…/app/) es una webapp estática para planificar un viaje en bus urbano por Aranda de Duero: se busca un destino con la búsqueda de OpenStreetMap (Nominatim), se toma el origen de la ubicación del dispositivo o del mapa y se muestran las líneas directas con sus próximas salidas, los tramos a pie y un enlace «Ver en Google Maps» en modo transporte público.

- Lógica pura en `app/core.js`, probada con `node --test tests/test_app_core.js`.
- Los ficheros se cachean con un Service Worker (`app/sw.js`): **al cambiar ficheros de `app/` hay que subir `APP_VERSION` en `sw.js`, y al publicar datos GTFS nuevos hay que subir `feed_version` en `feed_info.txt`**; si no, los usuarios seguirán viendo la versión cacheada.
