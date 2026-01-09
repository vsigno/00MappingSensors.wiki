Deck.gl does not include a built‑in clustering function to clearly visualise points that are very close together. We can address this either with some additional JavaScript (e.g. [MapLibre Cluster](https://maplibre.org/maplibre-gl-js/docs/examples/create-and-style-clusters/)) or an external library (e.g. [Supercluster](https://github.com/mapbox/supercluster)), or by switching to a different layer that varies symbol size with zoom and offers a more legible representation, in this case the `IconLayer`.

The `IconLayer` is part of the core Deck.gl layers, so we just need to add it to the import statement and configure it to scale with the map zoom.

```js
import { ScatterplotLayer,GeoJsonLayer,IconLayer } from '@deck.gl/layers';
```

We can keep the same layer name by commenting out the existing one and then adding the new `IconLayer`.


```js
//Declaring the Bench/sensors Layer
// let sensorBench= new GeoJsonLayer({
//   id:'sensor-bench',
//   data:'./bench_nice.geojson',
//   filled: true,
//   pointRadiusScale: map.getZoom(),
//   getPointRadius: 2,
//     getFillColor: [200, 0, 80, 190],
//     updateTriggers: { pointRadiusScale: map.getZoom() }
// })

let sensorBench= new IconLayer({
  id:'sensor-bench-icons',
  data:'./bench_nice.geojson',
  dataTransform:d=>d.features.filter(f=>f.geometry !=null), //just be sure that every feature has a geometry
  getPosition:f=>f.geometry.coordinates,
  getIcon: d => 'marker', //need to match the key in `iconMapping`
  getSize: 20,
  iconAtlas: 'https://upload.wikimedia.org/wikipedia/commons/e/ed/Map_pin_icon.svg',
  iconMapping: {marker: {x: 0, y: 0, width: 94, height: 128, anchorY: 128, mask:false}},
  })
```

![Bench with IconLayer](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/benchIcon.jpg)

Icons can be loaded remotely, as shown in the example, or stored locally using SVG files or other image formats for the `iconAtlas` property.
The `iconMapping` must be configured to match the icons being used, specifically defining the icon size and anchor point.

> [!NOTE]
> An `iconAtlas` does not have to contain a single icon. It can be a larger image with multiple icons. Using `x` and `y` in the `iconMapping`, it is possible to define the starting position of each icon within the atlas, along with its size and anchor. In case of one single icon, the `x` and `y` will be `0`.