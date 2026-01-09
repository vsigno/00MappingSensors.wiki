[DeckGL](https://deck.gl) is a _WebGL-powered framework for visual exploratory data analysis of large datasets_. Based on [Luma.GL](https://luma.gl/), `DeckGL` provides high-performance visualisations of large datasets using GPU computation and a [Layer Approach](https://deck.gl/docs/api-reference/layers).

In this first section, `GeoJsonLayer` will be used. 

In `VSCode` open a `New Terminal`, if it is not open yet, and execute the command `npm run dev` to start the local server.

To get started with `DeckGL`, select the `index.html` file. Add an element `div` with `id="map"` as child of another element `div` with `id="container"` inside the existing `div` with `id="app"`. 

```HTML
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mapping</title>
</head>
<body>
  <div id="app">
    <div id="container">
      <div id="map"></div>
    </div>
    <script type="module" src="/src/main.js"></script>
</body>
</html>
```

We need to update the `style.css` file in the `src` folder, remove all the content and add the following minimal style

```css
body {
margin: 0;
padding: 0;
}

#container {
position: fixed;
top: 0;
left: 0;
right: 0;
bottom: 0;
}

#map {
position: absolute;
top: 0;
bottom: 0;
width: 100%;
}
```

The next step is to add the JavaScript code to initialise a _basemap_, in this case provided by [CARTO](https://carto.com/basemaps) and served by [MapLibre](https://maplibre.org/).

>[!NOTE]
> There are various [basemaps](https://deck.gl/docs/api-reference/carto/basemap) that `CARTO` provides with different style. These can be easily be access using the `BASEMAP` module of the `@deck.gl/carto` package (e.g. `VOYAGER`, `POSITRON`, `DARK_MATTER`). `CARTO Basemaps` can be used for free for non-commercial application. In addition to these, it is possible to use other map providers such as [MapBox](https://www.mapbox.com/) and [Google Maps](https://developers.google.com/maps/documentation/javascript/webgl).

Among the parameters that are used to visualise the _basemap_ we have the _style_, the _center_ of the map, as an array of _longitude_ and _latitude_ and the _zoom_ of the map itself.

We are going to use the file `main.js` that has been created by `Vitejs`. Delete all the content except the first line `import './style.css'` and save the file. You'll notice that the page in the browser, if the live server is running, will be completely blank. This is because Vitejs provides a function of hot reload that shows immediately the content of the code we are writing.


```js
import './style.css'
import { BASEMAP } from '@deck.gl/carto';
import { Map } from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';

//Initialise Maplibre BaseMap
const map = new Map({
  container: 'map',
  style: BASEMAP.POSITRON,
  interactive: true,
  center:[7.2460465,43.7054715],
  zoom: 13
})
```
![maplibre with carto positron basemap](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/maplibre_00b.jpg)

Let's add some data. `DeckGL` uses a `Layer Approach` to visualise data. The layers are passed in form of [array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) to the _parameters_ of the `DeckGL` object:

>[!NOTE]
> The list of all available layers can be found on the [Deck.GL API reference website](https://deck.gl/docs/api-reference/layers)

In order to overlay a `DeckGL` layer over the `MapLibre basemap` we need to use the `MapboxOverlay` module. 
`ScatterplotLayer` to place a circle at the centre of the map. 
While the layers can be added directly to the layers array, it is more effective and easier to manage, especially as the number of layers grows—by, to first declaring the layer and then adding it to the array. 

```js
import './style.css'
import { BASEMAP } from '@deck.gl/carto';
import { Map } from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';

import { MapboxOverlay } from '@deck.gl/mapbox';
import { ScatterplotLayer } from '@deck.gl/layers';

//Initialise Maplibre BaseMap
const map = new Map({
  container: 'map',
  style: BASEMAP.POSITRON,
  interactive: true,
  center:[7.2460465,43.7054715],
  zoom: 12
})

//before loading any data, wait until the map is fully loaded
await map.once('load');

//Declaring the layers
let layerCircle = new ScatterplotLayer({
      id: 'deckgl-circle',
      data: [
        {position: [7.2460465,43.7054715]},
      ],
      getPosition: d => d.position,
      getFillColor: [242, 133, 0, 200],
      getRadius: 1000,
    })

//Overlay DeckGL layers on MapLibre: Overlaid - Deckgl on a separate element | Interleaved - Same WebGL context
const deckOverlay = new MapboxOverlay({
  interleaved: true,
  layers: [
    layerCircle
  ]
});

map.addControl(deckOverlay);
```
![maplibre with scatterplot layer](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/maplibre_01.jpg)

Another common way to load data into our visualisation is to use [GeoJson](https://geojson.org/) datasets and the `GeoJsonLayer`, as it is part of the _Core layers_ we can added it to the `ScatterplotLayer import`.

```js
import { ScatterplotLayer,GeoJsonLayer } from '@deck.gl/layers';
```

>[!NOTE]
> The list of all available Layers, and their usage, can be found on the [Deck.GL API reference website](https://deck.gl/docs/api-reference/layers).

Ensure that the GeoJSON file containing the benches, obtained via [Overpass Turbo](https://overpass-turbo.eu/), is placed in the website `public` folder. Then, add a new GeoJSON layer that points to the file. There is no need to reference the public folder explicitly in the path, as this is the default directory used by `ViteJs` to serve static assets.


```js
//Declaring the Bench/sensors Layer, just after the Scatterplot Layer
let sensorBench= new GeoJsonLayer({
  id:'sensor-bench',
  data:'./bench_nice.geojson',
  filled: true,
  pointRadiusScale: 1,
        getPointRadius: 15,
        getFillColor: [200, 0, 80, 190],
})
```

and add it to the layer array

```js
//Overlay DeckGL layers on MapLibre: Overlaid - Deckgl on a separate element | Interleaved - Same WebGL context
const deckOverlay = new MapboxOverlay({
  interleaved: true,
  layers: [
    layerCircle,
    sensorBench
  ]
});
```

![maplibre with GeoJson layer](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/GeoJsonLayer.jpg)