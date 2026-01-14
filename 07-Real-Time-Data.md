Deck.gl can be used to effectively visualize real‑time data streams from a variety of sources, including REST APIs and MQTT brokers. In this example, we will work with simulated sensor data; however, the same approach can be extended to other real‑time urban data sources such as CCTV systems, noise meters, and environmental sensors. 

To support real‑time data handling and visualization, we first need to add two additional modules to the project, [MQTT.js](https://github.com/mqttjs) and [D3](https://d3js.org/).
MQTT.js is a lightweight JavaScript client that allows web applications to connect to MQTT brokers. It is commonly used to subscribe to real‑time data streams produced by sensors and IoT devices, making it suitable for receiving live updates such as occupancy states, environmental readings, or system heartbeats directly in the browser.

D3.js is a data‑driven visualization library that provides low‑level control over how data is mapped to visual attributes. In this workflow, D3 is used to process and scale incoming sensor values—such as normalising ranges or mapping values to colour and size—which are then passed to Deck.gl layers for geographic visualization.


Stop the server using `Ctrl+C` or `Option+C` and add the two libraries and restart the server

```bash
npm install d3 mqtt
```

Create a new JavaScript file in the `src` folder named `mqttClient.js`. This file will handle the connection to the MQTT broker

```js
import mqtt from 'mqtt';
// Use your broker's WS or WSS endpoint:
const WS_PROTOCOL = location.protocol === 'https:' ? 'wss' : 'ws';
const BROKER_URL = `${WS_PROTOCOL}://your-broker-host:port`;

const OPTIONS = {
  keepalive: 60,
  reconnectPeriod: 2000,
  connectTimeout: 30_000,
  clean: true
};

const client = mqtt.connect(BROKER_URL, OPTIONS);

client.on('connect', () => console.log('[MQTT] connected'));
client.on('reconnect', () => console.log('[MQTT] reconnecting…'));
client.on('error', err => console.error('[MQTT] error', err));

/**
 * Subscribe to all topics under a prefix.
 * Calls onMessage(Id, payloadString) whenever a message arrives.
 */
export function subscribe(prefix, onMessage) {
  const wildcard = `${prefix}/+`;
  client.subscribe(wildcard, err => {
    if (err) console.error('[MQTT] subscribe error', err);
    else console.log(`[MQTT] subscribed to ${wildcard}`);
  });

  client.on('message', (topic, payload) => {
    if (!topic.startsWith(prefix + '/')) return;
    const Id = topic.split('/').pop();
    onMessage(Id, payload.toString());
  });
}

export default client;

```

> [!NOTE]
> Remember to change the address of the MQTT broker

While in the `main.js` we are going to import the module just created using

```js
import { subscribe } from './mqttClient';
```

This will be sufficient to enable the connection; whether it is successful or not will be shown in the browser console.

To change the colours of the icons according to the values received by the sensors, we use [D3](https://d3js.org/) as a colour‑mapping utility. In this case, a `scaleThreshold` is used to divide the data into discrete ranges and assign a specific colour to each range. Lower values are mapped to red, indicating low occupation, while higher values progressively shift towards green. 

* add the import of `d3` and after that the `colorScaleFunction`

```js
import * as d3 from 'd3';

const colorScaleFunction = d3.scaleThreshold()
  .domain([0, 1, 2, 3, 4]) //% of free bikes
  .range([ //RGB format
    [255, 13, 13,220], //red
    [255, 78, 17,220],
    [255, 142, 21,220],
    [172, 179, 52,220],
    [105, 179, 76,220], //green
]);
```

Next, we update how the layer is created. In Deck.gl, colours are computed by accessor functions and cached for performance, so changing sensor values alone is not enough to trigger a visual update. To reflect new data, the layer must be recreated (or cloned) so that Deck.gl re‑evaluates the colour accessor. At the same time, we update the logic so both the icon colour and the popup text read the occupancy value from the MQTT broker.

Just before the `let sensorBench` add the following variables

```js
const benchState = new globalThis.Map(); //store the data of each sensor when received by the MQTT broker using the build in Map function
let benchStateVersion=0 //a simple counter used to trigger the update of the colours
```

Comment out or remove the entire `let sensorBench` and add the following function

```js
function createBenchLayer() {
  return new IconLayer({ //the function is used to create a new IconLayer
    id: 'sensor-bench-icons',
    pickable: true,
    data: './bench_nice.geojson',
    dataTransform: d => d.features.filter(f => f.geometry),//just be sure that every feature has a geometry
    getPosition: f => f.geometry.coordinates,
    getIcon: () => 'marker', //need to match the key in `iconMapping`
    getSize: 25,
    getColor: (f) => colorScaleFunction(benchState.get(f.id) ?? 0), //the colour is defined by D3 function and the state of the sensor
    iconAtlas: 'https://upload.wikimedia.org/wikipedia/commons/e/ed/Map_pin_icon.svg',
    iconMapping: { marker: { x: 0, y: 0, width: 94, height: 128, anchorY: 128, mask: true } }, //mask is set to true
    
 updateTriggers: {getColor: benchStateVersion}, //this attribute is used to update the colour of the icons, everytime the benchStateVersion change

    onHover: info => {
      const { coordinate, object } = info;
      if (object) {
        const id = object.id;
        const occ = benchState.get(id) ?? 0; //if the value is found get it, otherwise set 0
        popup.setLngLat(coordinate)
             .setHTML(`<b>${id}</b><br/>Occupancy: ${occ}`)
             .addTo(map);
        map.getCanvas().style.cursor = 'pointer';
      } else {
        popup.remove();
        map.getCanvas().style.cursor = 'grab';
      }
    }
  });
}

// Create initial layer
let sensorBench = createBenchLayer(); //trigger the function

```

Finally, at the bottom of `main.js` we add the subscribe call from `mqttClient.js` to listen to the defined MQTT topics. Each incoming message updates the `benchState` dictionary with the latest sensor values (keyed by bench ID). After updating `benchState`, we trigger a layer refresh by recreating the Deck.gl layer so that the colour accessor re-runs and the icon colours and the popup’s occupancy text reflect the newest data.

```js
// Subscribe to MQTT wildcard for all benches
const TOPIC_PREFIX = 'personal/ucfnvsi/dabo/benchNice';

subscribe(TOPIC_PREFIX, (Id, msg) => {
  const parsed=JSON.parse(msg);
// Update sensors state and redraw
  benchState.set(Id, parsed.occupied);
  
  benchStateVersion++
  
  deckOverlay.setProps({ layers: [layerCircle, createBenchLayer()] });
});

```

![Bench Real Time](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/benchIconRT.jpg)