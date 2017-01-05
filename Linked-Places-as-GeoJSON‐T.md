###Journeys, Flows, and hRoutes 
GeoJSON-T can be used to represent each of these types of historical movement data as a FeatureCollection, the structure of which will necessarily vary according to type. All will have two or more **Place** features; some will also include **Segment** features corresponding to paths (edges) between places (nodes). Segments are at this stage represented as geometries within a GeometryCollection. Whether to make them individual Features unto themselves in the case of Flows and hRoutes is an open question. 

All forms are compliant with the existing GeoJSON standard; they constitute an extension in that they introduce a number of custom elements that will be ignored by exisitng GeoJSON-compatible software.

####Journeys
A _Journey_ is a particular event of one or more persons traversing the earth surface. The actual geographic path taken may be known, estimated, unknown, or ignored. If it is unknown or ignored, its FeatureCollection will be composed only of Place features. If the path or course traveled is known or estimated, the FeatureCollection will include a single feature for the path, having a geometry of type GeometryCollection.  

_example: one segment of a journey (two places and single line indicating connection)_

``` 
"type": "FeatureCollection",
"@type": "Journey",
"features": [
	{
		"type": "Feature"
		"@featureType": "Place"
		"properties": {
			"id": "367112"
			"label": "Jade Gate"
		}
		"geometry": {
			"type": "Point"
			"coordinates": [93.867,40.35]
		},
		"when": {...}
	}, {
		"type": "Feature"
		"@featureType": "Place"
		"properties": {
			"id": "348202"
			"label": "Chang'an"
		}
		"geometry: {
			"type": "Point"
			"coordinates": [108.9423,34.26]
		},
		"when": {...}
	}, {
		"type": "Feature"
		"featureType": "Path"
		"properties": {}
		"geometry": {
			"type": "GeometryCollection"
			"geometries": [{
		      "type": "LineString",
		      "coordinates": [[93.867,40.35],[108.9423,34.26]]
			      "when": {
			        "timespans": [["0645-01-01","","","0645-12-31","in 645"]],
			        "follows": "5001-79",
			        "duration": "3d"
			      },
			      "properties": {
			        "segment_id": "5001-80",
			        "label": "Jade Gate > Chang'an",
			        "source": "367112",
			        "target": "348203",
			        "notes": "In 645, Xuanzang passed back through the Jade Gate..."
			      },
		    	}
			]
		}
	}
]

```

####Flows
A _Flow_ is an aggregated record of the movement of something (e.g. commodities, people, documents) between two places over some period of time. A _Flow_ FeatureCollection will include two or more Place features and as many Segment features as there are records of flow. Places and Segments correspond to the nodes and edges of the traditional network model.

_example: the flow of 12 ships between Abydos and Acre during a 170-year period_

```
  "type": "FeatureCollection",
  "@type": "Flow",
  "features": [
    {
      "type": "Feature",
      "featureType": "Place",
      "label": "Abydos",
      "id": "60001",
      "properties": {
        "gazetteer_uri": "http://topotime.org/places/60001",
        "gazetteer_label": "Abydos"
      },
      "geometry": {
        "coordinates": [26.405553,40.190912],
        "type": "Point"
      },
		"when": {...}
    }, {
      "type": "Feature",
      "featureType": "Place",
      "label": "Acre",
      "id": "60002",
      "properties": {
        "gazetteer_uri": "http://topotime.org/places/60002",
        "gazetteer_label": "Acre"
      },
      "geometry": {
        "coordinates": [35.072046,32.918629],
        "type": "Point"
      },
		"when": {...}
    }, {
      "type": "Feature",
      "featureType": "Path"
      "properties": { . . . },
    	"geometry": {
	      "type": "GeometryCollection",
	      "geometries": [
	        {
	          "coordinates": [[],[],[],...],
	          "type": "MultiLineString",
	          "properties": {
	            "segment_id": "2552-12",
	            "target": "60001",
	            "source": "60002",
	            "label": "Abydos > Acre",
	            "num_journeys": "12"
	          },
	          "when": {
	            "timespans": [["1283","","1453","betw. 1283 and 1453"]]
	          }
	        }
	      ]
    	}
    }
  ]
}
```

####hRoutes
A hRoute is a named historical route or route system that represents the course(s) of the repeated traversal (by unspecified actors) between a series of places over time. An hRoute may be relatively simple (e.g. Via Salaria between the Adriatic and Rome) or composite (e.g. The Silk Road; the routes converging on Santiago de Compostela, Spain; Ming Dynasty Courier route system).

As with *Journeys*, the actual geographic paths taken may be known, estimated, unknown, or ignored. In the first two cases, the FeatureCollection will have a set of Place features and individual features for each Segment. In the latter two cases--where only Places are known (or considered)--Segment features may have actual path geometry or simple lines to indicate connection over unspecified paths.

_example: single segment of the historical route described on Vicarello Beaker #1_

```
{
"type": "FeatureCollection",
"features": [
	{
		"type": "Feature",
		"featureType": "Place",
		"label": "GADES",
		"id": "vb0106",
		"properties": {...},
		"geometry": {
		    "type": "Point"
		    "coordinates": [-6.2944,36.5284]
	  	},
		"when": {...}
	}, {
		"type": "Feature",
		"featureType": "Place",
		"label": "AD PORTVM",
		"id": "vb0104",
		"properties": {...},
		"geometry": {
			"type": "Point",
			"coordinates": [-6.1613,36.6271]
		},
		"when": {...}
	}, 	{
	    "type": "Feature"
	    "featureType": "Path"
	    "label": "",
	    "id": "",
	    "geometry": {
			"type": "GeometryCollection",
			"geometries": [{
		     	"type": "LineString"  
		     	"coordinates": [[-6.2944,36.5284],[-6.1613,36.6271]],
		      	"when": {
			      	"timespans": [["","","","",""]],
			      	"follows": "",
			  		"duration": "" 
			  	},
				"properties": {
					"segment_id": "3001-104",
					"label": "GADES <> AD PORTVM",
					"source": "vb0106",
					"target": "vb0104",
					"follows": "",
					"distance": "20",
				}
			}]
	    }
	} 
]
}
```