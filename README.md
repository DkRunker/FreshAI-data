# FreshAI-data

Paquetes de datos de temporada por región que descarga la app FreshAI: productos, cultivos, ventanas de siembra y cosecha, climatología y recetas (ES/EN).

- `manifest.json`: índice con versión, tamaño y SHA-256 de cada paquete.
- `<región>.db.gz`: SQLite comprimido con gzip.

Son ficheros generados: no se editan a mano.

**Aviso:** los datos son aproximados. Solo están contrastadas las temporadas de España que citan una fuente (`reviewStatus: verified` en cada paquete); el resto, incluidos los demás países y las ventanas de siembra y cosecha, está pendiente de contrastar.

## Fuentes

- Temporadas de huerta, fruta y frutos secos de España: elaboración propia a partir de Ministerio de Agricultura, Pesca y Alimentación (MAPA), [*Calendario de siembra, recolección y comercialización, años 2014-2016*](https://www.mapa.gob.es/es/estadistica/temas/estadisticas-agrarias/agricultura/calendarios-siembras-recoleccion). El MAPA no participa en esta aplicación ni la respalda.
- Temporadas de pescado de España: Mercasa, *Pescados: características básicas*.
- Nutrición de parte de los productos: U.S. Department of Agriculture, Agricultural Research Service, [FoodData Central](https://fdc.nal.usda.gov/).

Zonas climáticas derivadas de Kottek et al. (2006), *World Map of the Köppen-Geiger climate classification updated*, Meteorol. Z., 15, 259-263.
