At the moment, the map is used solely to visualise the icons at their locations, even though the dataset contains additional information that is embedded in the icons themselves.
During development or debugging, this information can be inspected using `console.log`, which simply prints the data to the browser console for quick inspection. For a more useful and user‑friendly visualisation, we can introduce `popups` attached to individual icons to display the associated data directly on the map.


To make a layer interactive, we need to set the `pickable: true` property and then add the logic that controls how the data is visualised or inspected. In this case, we use an `onHover` handler, when the cursor hovers over an object in the layer, the object’s information is printed to the console for inspection.

```js
let sensorBench= new IconLayer({
  id:'sensor-bench-icons',

pickable:true,

  data:'./bench_nice.geojson',
  dataTransform:d=>d.features.filter(f=>f.geometry !=null), //just be sure that every feature has a geometry
  getPosition:f=>f.geometry.coordinates,
  getIcon: d => 'marker', //need to match the key in `iconMapping`
  getSize: 25,
  iconAtlas: 'https://upload.wikimedia.org/wikipedia/commons/e/ed/Map_pin_icon.svg',
  iconMapping: {marker: {x: 0, y: 0, width: 94, height: 128, anchorY: 128, mask:false}},

onHover: info => {
      const {coordinate, object} = info;
      if(object){map.getCanvas().style.cursor = 'pointer'; 
        console.log(object)}
      else{map.getCanvas().style.cursor = 'grab';}

    },
  })
```

We also need to add a line at the very bottom of our code to fix a visualisation issue with DeckGL

```js
map.__deck.props.getCursor = () => map.getCanvas().style.cursor;
```

![Bench Inspect](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/inspectBench.jpg)

>[!NOTE]
> In this specific example, we can observe that the properties provided for each item vary. There is no fixed standard defining which properties must be present, so some items contain more attributes than others.
This variability is important to consider if we plan to use this information for further visualisations or interactions. In particular, if the data needs to be completed or standardised manually, we must account for missing or inconsistent properties and handle them accordingly.


In most cases the data need to be visualised using a pop-up element on top of the map. The `Popup` function from MapLibre provides a solid starting point and allows further customisation. Add to the Popup module to the import { Map } from 'maplibre-gl';.

```js
import { Map, Popup } from 'maplibre-gl';
```

>[!NOTE]
> To use the Popup function, we need to set the layer that we want to interact with by using the parameter pickable: true.

The popup will be trigged by the `onHover` function. To make this works, we need to create a variable popup just before the `const deckOverlay`

```js

const popup = new Popup({closeOnClick: false, closeOnMove:true})

const deckOverlay = new MapboxOverlay({
  [....]
```

Change the entire `onHover` function with the following one

```js
onHover: info => {
  const {coordinate, object} = info;
    if(object){
      map.getCanvas().style.cursor = 'pointer';

      const {coordinate, object} = info;
      console.log(object);
      
    const description = `<div> 
      <p>${object.id?object.id:""}<br></p>
      <p>${object.properties?("Properties: "+JSON.stringify(object.properties)):""}<br></p>
      </div>`;   
//MapLibre Popup
    popup
    .setLngLat(coordinate)
    .setHTML(description)
    .addTo(map);
    }
    else{
      popup.remove()
      map.getCanvas().style.cursor = 'grab';}
    },
```


>[!NOTE]
> the `JSON.stringify` simply transform the JSON object in a string, it is not the best form of visualisation but it works for debug.


It is possible to customise the appearance of the popup by adding to the `style.css` the following style

```css
/* Deck.gl layer is added as an overlay, popup needs to be displayed over it */
.maplibregl-popup {
  z-index: 2;
  max-width: 400px;
  min-width: 150px;
  font-size:16px;
  font-family: 'Courier New', Courier, monospace;
}

/* Actual content box inside the popup */
.maplibregl-popup-content {
  box-sizing: border-box;      
  padding: 10px 12px;
  white-space: normal;         
  overflow-wrap: anywhere;     
  word-break: break-word;      
  line-height: 1.4;        
}

```