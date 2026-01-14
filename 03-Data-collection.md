In this exercise, we will design a synthetic data layer representing benches equipped with pressure sensors. The goal is to understand pattern utilisation of the benches and visualize this information on a map.
Currently, these sensors do not exist. Therefore, the first step is to collect the baseline data we need, specifically, the locations of benches in the city. Start by verifying whether this information is provided by the municipality or any public agencies. Many cities maintain open data portals where datasets can be downloaded in open formats (e.g. CSV, GeoJSON, Shapefile). We usually need to search for datasets related to street furniture or amenities.
If the municipality does not provide this data, check other administrative levels such as provincial, regional, or national government portals. Sometimes these entities publish aggregated or thematic datasets that include benches or public seating.
It is possible that this information is not publicly available or is restricted. 

If so, we have two main options:

## Option A: Use Existing Crowdsourced Data

Platforms like [OpenStreetMap](https://www.openstreetmap.org/#map=9/43.427/6.518) offer community-generated data. Tools such as [Overpass Turbo](https://overpass-turbo.eu/) allow you to query and extract features (e.g. benches tagged as `amenity=bench`) in a specific area.

## Option B: Create Your Own Dataset

It is possible to create our won dataset via remote mapping, using tools like [geojson.io](geojson.io) to manually digitize benches based on satellite imagery for example. Or via field survey, by collecting data on-site using GPS-enabled devices and mobile mapping apps (e.g. [QField](https://qfield.org/); [SMASH](https://www.geopaparazzi.org/smash/)).


### Option A, Overpass Turbo

What is [Overpass Turbo](https://overpass-turbo.eu/)?
[Overpass Turbo](https://overpass-turbo.eu/) is a web-based tool that allows you to query and extract data from OpenStreetMap (OSM) using the [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API). It provides a map interface and a query editor where you can write custom queries to retrieve specific amenities and features such as benches, trees, or street furniture.

#### Identifying Tags in OpenStreetMap

Before writing a query, you need to know which tags describe the feature you want.
In [OpenStreetMap](https://www.openstreetmap.org/#map=9/43.427/6.518) website, click the info icon (arrow) on the map and select a feature (e.g. `a bench`). This will display the tags associated with that feature, such as `amenity=bench`.

These tags are what you use to build your Overpass query.

```bash
[out:json][timeout:600];
(area['name'='Nice'];)->.a;
(
  node["amenity"="bench"](area.a);
);
out body;
>;
out skel qt;
```

- `area['name'='Nice']` selects an area named `Nice`;
- `nwr"amenity"="bench"` retrieves all nodes, ways, and relations tagged as benches within that area.
- `out body; >; out skel qt;` outputs the data and its geometry.

![OverpassTurbo](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/overpassturbo.jpg)

> [!NOTE]
> `Nodes` are single points defined by latitude and longitude. They represent specific locations (e.g. a tree, a bus stop). `Ways` are ordered lists of nodes forming a line or an area (e.g. roads, rivers, paths) or closed shapes (e.g. buildings, lakes). `Relations` are logical groupings of nodes, ways, and/or other relations (e.g. routes, administrative boundaries, or multipolygons).

The above query will match any area named "Nice", including places outside France (e.g. a city called Nice in the United States). To avoid this we need to use a more specific identifier such as [Wikidata](https://wiki.openstreetmap.org/wiki/Key:wikidata?uselang=en-GB).
`OpenStreetMap` features often include a Wikidata tag that uniquely identifies the entity. For Nice (France), the Wikidata ID is `Q33959`. Using this tag ensures we select the correct city. Also, to ensure that just the node (so a point) is found, change `nwr` into `node`:

```bash
[out:json][timeout:600];
(area['name'='Nice']['wikidata'='Q33959'];)->.a;
(
  node["amenity"="bench"](area.a);
);
out body;
>;
out skel qt;

```
This guarantees that we are getting benches from Nice in France, not from other cities with the same name.

Using the `Export` button, we can export the dataset in the format we need (e.g. `GeoJSON`). We will used this information later on to place the urban sensors:

![GeoJson Export](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/exportGeoJson.jpg)

We can even be more specific using smaller areas

```bash
[out:json][timeout:600];
(area['name'='Vieux Nice'];)->.a;
(
  node["amenity"="bench"](area.a);
);
out body;
>;
out skel qt;
```

Or even a custom area using the filter `poly`

```bash
[out:json][timeout:600];
(
  node["amenity"="bench"]
(poly:"43.683207491977385 7.203045657180411
43.682005514068436 7.19869100708766
43.67992603541762  7.1994555639736575
43.678687930083385 7.1942200113807075
43.6770891737514   7.195100913880935
43.67567069262108  7.196413957229879
43.675021546004956 7.197195134917337
43.676031326595336 7.198823973502101
43.676776629941514 7.201516543407109
43.678002754014614 7.205505535859601
43.68312335430784  7.2035276604348155
43.683207491977385 7.203045657180411");
);
out body;
>;
out skel qt;

```

### Data check using KeplerGL

A quick way to test the collected data and its metadata, and, in many cases enough to create simple visualisations, is to use [kepler.gl](https://kepler.gl), a user‑friendly, web‑based tool that allows interactive mapping without complex setup, although it is more limited in terms of customisation and integration into more advanced visualisation systems.

![kepler](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/kepler.jpg)


Simply click `Add Data` on the [kepler.gl](https://kepler.gl) website and drag and drop the GeoJSON file created using Overpass Turbo. [kepler.gl](https://kepler.gl) will automatically recognise the file and visualise it on the map.
By hovering over each point, additional information can be displayed depending on the metadata contained in the original dataset. In this case, the metadata includes attributes such as the material of the bench and a Boolean value indicating whether or not the bench has a backrest.

![kepler](https://github.com/vsigno/00MappingSensors/blob/main/assets/img/bench_kepler.jpg)


> [!NOTE]
> [kepler.gl](https://kepler.gl) offers multiple visual customisation options and supports the simultaneous visualisation of multiple datasets. It can efficiently handle large files by leveraging [DuckDB](https://duckdb.org/) for in‑browser querying and processing, enabling scalable, high‑performance exploration of geospatial data without server‑side setup.