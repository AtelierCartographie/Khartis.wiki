At the end to work properly in Khartis, a basemap involve three type of files: geometry (topojson), dictionary (json) and config (js).

## Tools suggested
[QGIS](http://www.qgis.org/fr/site/), [Mapshaper](http://mapshaper.org/), [TopoJSON cli: geo2topo](https://github.com/topojson/topojson-server/blob/master/README.md#geo2topo)

## Geometry
All the geometry needed are combine in one topojson. We call it layers and five types can be recognize, three are essentials (`centroid`, `line` and `poly`), two are optionals (`line-up` and `poly-down`).

| Layer name | Required | Geometry type | Properties ? | Properties name        | remarks                           |
|------------|----------|---------------|--------------|------------------------|-----------------------------------|
| centroid   | yes      | point         | yes          | ID                     | standard identifier               |
| line-up    | no       | line          | possible     | featurecla: "Disputed" | = dash line for disputed borders  |
| line       | yes      | line          | posible      | featurecla: "Disputed" | = dash line for disputed borders  |
| poly       | yes      | polygon       | yes          | ID                     | standard identifier               |
| poly-down  | no       | polygon       | no           |                        |                                   |

### poly
This is the core layer of basemap, the other layers required can be derived from it. Each polygon as an ID who is a standard identifier (from National Geographic Institution or ISO code). Key idea is to have a result as light as possible: only keep essential properties and simplify geometry.

Steps and transformation process in mapshaper:

+   Check if you have all your polygon with properties (with QGIS or mapshaper)
+   Rename the main identifier as `ID`. With online console: `rename-fields ID=OLD-ID-NAME`
+   Keep only the `ID` property. `filter-fields ID`
+   Rename layer to `poly`. `rename-layers poly`
+   Export layer in geojson with mapshaper.
