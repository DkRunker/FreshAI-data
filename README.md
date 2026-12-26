# FreshAI-data

Paquetes de datos de temporada por región que descarga la app FreshAI: productos, cultivos, ventanas de siembra y cosecha, climatología y recetas (ES/EN).

- `manifest.json`: índice con versión, tamaño y SHA-256 de cada paquete.
- `<región>.db.gz`: SQLite comprimido con gzip.

Son ficheros generados: no se editan a mano.

**Aviso:** los datos son aproximados. Solo están contrastadas las temporadas, las ventanas de siembra y cosecha y la climatología de España que citan una fuente en su paquete. El resto está pendiente de contrastar, incluidos los demás países, los alérgenos y la duración de los cultivos.

## Fuentes

- Temporadas de huerta, fruta y frutos secos y ventanas de siembra y cosecha de España: elaboración propia a partir de Ministerio de Agricultura, Pesca y Alimentación (MAPA), [*Calendario de siembra, recolección y comercialización, años 2014-2016*](https://www.mapa.gob.es/es/estadistica/temas/estadisticas-agrarias/agricultura/calendarios-siembras-recoleccion). El MAPA no participa en esta aplicación ni la respalda.
- Temporadas de pescado de España: Mercasa, *Pescados: características básicas*.
- Nutrición de parte de los productos: U.S. Department of Agriculture, Agricultural Research Service, [FoodData Central](https://fdc.nal.usda.gov/).
- Climatología de España: información elaborada utilizando, entre otras, la obtenida de la Agencia Estatal de Meteorología ([valores normales 1981-2010](https://www.aemet.es/es/serviciosclimaticos/datosclimatologicos/valoresclimatologicos)).
- Duración de los cultivos, elaboración propia a partir de datos de: FAO, [*Irrigation and Drainage Paper 56*](https://www.fao.org/4/x0490e/x0490e0b.htm); Oregon State University Extension, [EM 9305](https://extension.oregonstate.edu/catalog/em-9305-vegetable-degree-day-models-introduction-farmers-gardeners); Midwestern Regional Climate Center, [Growing Degree Day Description](https://mrcc.purdue.edu/resources/growing-degree-day-description); SERIDA, [*Fichas de cultivos hortícolas*](https://ria.asturias.es/RIA/bitstream/123456789/10688/1/Fichas%20cultivos.pdf).

Zonas climáticas derivadas de Kottek et al. (2006), *World Map of the Köppen-Geiger climate classification updated*, Meteorol. Z., 15, 259-263.
