FeatureCollection {
  Features [
    { @type: Place
      type: Feature,
      geometry: {
        type: Point,
        coordinates: [[  ], [  ]]
      }},
    { . . . },

    { @type: [ Journey | Flow | hRoute ]
      type: Feature,
      geometry: {
        type: GeometryCollection
        geometries: [
          { type: LineString,
            coordinates: [[  ],[  ]]
            when: { per Topotime },
            properties: {
              origin: Place123-uri,
              destination: Place234-uri,
              directional: [ y | n ],
              who_what: { per CBDB, SNAP, e.g. },
              . . .

            }
          },
          {
            . . .
          }
        ]
      }
    }
  ]
}
