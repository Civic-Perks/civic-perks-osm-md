# Moldova — OpenStreetMap places and cities

The named places and the cities of **Moldova** (MD), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 94,339 places in 8 part(s) of this repository
- 2,318 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 4,891 transport stops and 384 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **17 cities**, **61 towns** and 2,240 smaller settlements, 2,318 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bălți | city | 47.7624 | 27.9286 |
| Cahul | city | 45.9044 | 28.1947 |
| Ceadîr-Lunga | city | 46.0572 | 28.8250 |
| Chișinău | city | 47.0245 | 28.8323 |
| Comrat | city | 46.3011 | 28.6559 |
| Edineț | city | 48.1684 | 27.2985 |
| Hîncești | city | 46.8282 | 28.5889 |
| Orhei | city | 47.3764 | 28.8252 |
| Orhei | city | 47.3782 | 28.8247 |
| Soroca | city | 48.1571 | 28.2996 |
| Soroca | city | 48.1587 | 28.2884 |
| Strășeni | city | 47.1474 | 28.6150 |
| Ungheni | city | 47.2060 | 27.7989 |
| Бендеры | city | 46.8218 | 29.4819 |
| Вулкэнешть | city | 45.6833 | 28.4032 |
| Рыбница | city | 47.7661 | 29.0073 |
| Тирасполь | city | 46.8371 | 29.6110 |
| Anenii Noi | town | 46.8788 | 29.2291 |
| Basarabeasca | town | 46.3325 | 28.9761 |
| Biruința | town | 47.8115 | 28.0664 |
| Briceni | town | 48.3613 | 27.0849 |
| Bucovăț | town | 47.1885 | 28.4622 |
| Cantemir | town | 46.2775 | 28.2005 |
| Cimișlia | town | 46.5215 | 28.7833 |
| Codru | town | 46.9689 | 28.8277 |
| Cornești | town | 47.3682 | 28.0014 |
| Costești | town | 47.8582 | 27.2582 |
| Cricova | town | 47.1369 | 28.8618 |
| Criuleni | town | 47.2133 | 29.1599 |
| Cupcini | town | 48.1190 | 27.3895 |
| Căinari | town | 46.6810 | 29.0465 |
| Călărași | town | 47.2519 | 28.3178 |
| Căușeni | town | 46.6495 | 29.4068 |
| Dondușeni | town | 48.2375 | 27.6109 |
| Dondușeni | town | 48.2414 | 27.6084 |
| Drochia | town | 48.0318 | 27.8157 |
| Drochia | town | 48.0338 | 27.8172 |
| Durlești | town | 47.0228 | 28.7642 |
| Florești | town | 47.8938 | 28.2996 |
| Frunză | town | 48.4121 | 27.5943 |
| Fălești | town | 47.5735 | 27.7068 |
| Ghindești | town | 47.8624 | 28.3870 |
| Glodeni | town | 47.7744 | 27.5044 |
| Ialoveni | town | 46.9438 | 28.7767 |
| Iargara | town | 46.4275 | 28.4348 |
| Leova | town | 46.4806 | 28.2563 |
| Lipcani | town | 48.2650 | 26.8077 |
| Mărculești | town | 47.8693 | 28.2415 |
| Nisporeni | town | 47.0776 | 28.1778 |
| Ocnița | town | 48.4103 | 27.4788 |
| Otaci | town | 48.4376 | 27.7917 |
| Rezina | town | 47.7489 | 28.9566 |
| Rîșcani | town | 47.9536 | 27.5514 |
| Stăuceni | town | 47.0958 | 28.8684 |
| Sîngera | town | 46.9140 | 28.9725 |
| Sîngerei | town | 47.6361 | 28.1455 |
| Taraclia | town | 45.8980 | 28.6687 |
| Telenești | town | 47.5031 | 28.3638 |
| Tvardița | town | 46.1540 | 28.9661 |
| Vadul lui Vodă | town | 47.0879 | 29.0798 |
| Vatra | town | 47.0770 | 28.7361 |
| Vulcănești | town | 45.6824 | 28.4022 |
| Șoldănești | town | 47.8136 | 28.7932 |
| Ștefan Vodă | town | 46.5156 | 29.6621 |
| Григориополь | town | 47.1472 | 29.2940 |
| Днестровск | town | 46.6231 | 29.9123 |
| Дубоссары | town | 47.2655 | 29.1616 |
| Каменка | town | 48.0322 | 28.7042 |
| Красное | town | 46.6410 | 29.8289 |
| Лиманське | town | 46.6651 | 29.9724 |
| Маяк | town | 47.2388 | 29.3838 |
| Новотираспольский | town | 46.8302 | 29.5664 |
| Первомайск | town | 46.7316 | 29.9545 |
| Серпневе | town | 46.3030 | 29.0202 |
| Слободзея | town | 46.7276 | 29.7087 |
| Слободзея | town | 46.7288 | 29.7030 |
| Чобручи | town | 46.6839 | 29.7487 |
| Ямпіль | town | 48.2433 | 28.3035 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
