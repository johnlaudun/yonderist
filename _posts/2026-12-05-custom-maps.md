---
layout: post
title: "Creating a Custom Map"
date: 2026-12-05
---

I spent a part of this morning trying to find a way to create a custom map of the Durham, Chapel Hill, Carrboro area. I wanted the ability to display locations of grocery stores, book stores, coffee shops, and other amenities, each category in a different color. Google Maps seems indifferent to and Apple Maps unaware of such features. So I turned to [Open Street Map](https://www.openstreetmap.org/). 

While you can’t, it turns out, add such data to OSM directly, you can add layers to [uMap](https://umap.openstreetmap.fr/). 

But you can’t query uMap, but you can query [OverPass Turbo](https://overpass-turbo.eu). And you can export, or simply copy and paste, the query results from OPT into uMap. And it’s surprisingly easy. 

In the data view of OverPass Turbo, you create  and run a query — to be fair, I relied on an LLM for the first few instances and eventually got the hang of the lingo and structure:

```json
[out:json][timeout:180];
(
  nwr["shop"~"^(art|craft|hardware|doityourself)$"](35.84,-79.16,36.10,-78.82);
  nwr["amenity"~"^(arts_centre|makerspace)$"](35.84,-79.16,36.10,-78.82);
);
out geom;
```

This outputs `geojson` in the righthand pane which is a list of elements, each a node:

```json
{
  "type": "node",
  "id": 308664871,
  "lat": 36.0077946,
  "lon": -78.9219833,
  "tags": {
    "addr:city": "Durham",
    "addr:housenumber": "700",
    "addr:postcode": "27705",
    "addr:state": "NC",
    "addr:street": "Ninth Street",
    "amenity": "arts_centre",
    "name": "Ninth Street Dance",
    "source:addr": "Durham Open Data"
  }
},
```

You then copy and paste into uMap, using **Import Data** in the righthand toolbar. Once you’ve done that, you can use the lefthand toolbar’s **Layer** tool to give the layer a human-friendly name as well as give each of the layers distinctive colors and symbols. (Don’t get your hopes up on symbols: you have 6 options.)

With any luck, [the map is publicly viewable](https://umap.openstreetmap.fr/en/map/durham-ch-carrboro_1494175).
