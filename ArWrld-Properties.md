# ArWrld Properties Spec

Here we will outline how properties are created and managed in the ArWrld.

## Data

At face value, property metadata may not appear to be human readable. Properties will only leverage open source location tooling to assign values, thus removing any external dependencies. This metadata will be minimized to keep as lightweight as possible.

### Payload

- **geojson** : This data refers to the property boundaries. 

- **open location code** : This data refers to an 'address' of the property. It will be derived from the center point of the geojson property boundary. 


### Example Payload
```json
{
  "geojson": {
    "type": "FeatureCollection",
    "features": [
      {
        "type": "Feature",
        "properties": {},
        "geometry": {
          "type": "Polygon",
          "coordinates": [
            [
              [
                -77.03943729400635,
                38.9002179997498
              ],
              [
                -77.03945875167847,
                38.89215181113758
              ],
              [
                -77.0336651802063,
                38.89211840886598
              ],
              [
                -77.03362226486205,
                38.9002179997498
              ],
              [
                -77.03943729400635,
                38.9002179997498
              ]
            ]
          ]
        }
      }
    ]
  },
  "olc": "VXW7+C9"
}
```
## References
[GeoJson](http://geojson.org/)

[Open Location Code](https://github.com/google/open-location-code)