{ "type": "FeatureCollection",
  "features": [
    { "type": "Feature",
      "featureType": "Place",
      "geometry": {"type": "Point", "coordinates": [102.0, 0.5]},
      "when": {"timespans":[ {  }, ... ]},
      "properties": {"uri": "http://abc.org/places/place01",
        "prop0": "value0"}
    },
    { . . . },
    { "type": "Feature",
      "featureType": ["Journey" | "Flow" | "NamedRoute"],
      "properties": {"prop0": "value0"},
      "when": {"timespans":[
        {
          "label": "one month in spring, 629 C.E.",
          "type": "during",
          "start": {"earliest": "0629-03-22". "latest": "0629-05-21"},
          "end": {"earliest": "0629-04-22" ,"latest": "0629-06-21"},
          "duration": "30d"
        }
      ]},
      "geometry": {
        "type": "GeometryCollection",
        "geometries": [
          { "id": "segment0"
            "type": "LineString",
            "origin": "http://abc.org/places/place01",
            "destination": "http://abc.org/places/place02",
            "coordinates": [[102.0, 0.0], [103.0, 1.0]]},
            "when": {"timespans":[ {  }, ... ]},
            "properties": {"prop0": "value0"},
          { "id": "segment1"
            "type": "LineString",
              . . . }
        ]
      }
    },
    { . . . }
  ]
}
