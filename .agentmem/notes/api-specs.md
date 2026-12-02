## Services géographiques utilisés
Tags: ign, cadastre, gpu · 2026-11-27
- Géocodage : `https://data.geopf.fr/geocodage/search?q=…&limit=1` (et `/reverse`).
- Parcelle : `https://apicarto.ign.fr/api/cadastre/parcelle?geom=<Point GeoJSON>`.
- Zonage, prescriptions, servitudes : apicarto GPU (zone-urba, secteur-cc, prescription-*, sup).
- PLUi du Grand Périgueux : `idurba` commence par `200040392` ; secteur déduit du nom de commune.
