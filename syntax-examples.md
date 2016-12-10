**Route feature (featureType _Journey_)**

Journey segments are geometries in GeometryCollection, with optionally sequenced "when" member for each. The Feature itself has a summative "when" member. All "when" members are optional.

```
"type": "Feature",
"featureType": "Journey"
"properties": {
  "prop01": "", prop02": ""
},
"when": {"timespan": ["629","","","645",""]},
"geometry": {
  "type": "GeometryCollection",
  "geometries": [
    {
      "type": "LineString",
      "coordinates": [[93.867,40.35],[108.9423,34.26]]
      "when": {
        "timespan": ["0645-01-01","","","0645-12-31","in 645"],
        "follows": "5001-79",
        "duration": "?"
      },
      "properties": {
        "segment_id": "5001-80",
        "label": "Jade Gate > Chang'an",
        "source": "367112",
        "target": "348203",
        "route_id": "5001",
        "follows": "5001-79",
        "notes": "In 645, Xuanzang passed back through the Jade Gate..."
        "collection": "xuanzang",
      },
    },
    { . . . }
  ]
}
```
**Place feature**

Generic GeoJSON-T Feature, with "when" member in a FeatureCollection (simplified gazetteer record)

```
{ "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": "60001",
      "label": "Abydos",
      "properties": {
        "gazetteer_uri": "http://mygaz.org/places/60001",
        "gazetteer_label": "Abydos",
        "toponym": "Abydos",
        "collection": "incanto",
        "notes": "",
        "close_matches": [ "", ... ],
        "exact_matches": [ "http://pleiades.stoa.org/places/501325", ... ]
      },
      "geometry": {
        "coordinates": [26.405553,40.190912],
        "type": "Point"
      },
      "when": {
        "timespan": ["-100-01-01","","","249-12-31","Roman (Early, Middle"],
        "duration": "",
        "periods": [{
          "name": "Early Roman Period", 
          "period_uri": "http://n2t.net/ark:/99152/p0mn2ndp7wn" 
          },{
          "name": "Middle Roman Period",
          "period_uri": "http://n2t.net/ark:/99152/p0m63njsqs7"
          }
        ]
    },
    { ... }
  ]
}
```