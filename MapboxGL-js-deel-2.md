# Los van Mapbox Studio Tokens! 

De stijl link `style: 'mapbox://styles/nieneb/cjg3h8yp80oi82rldxukpu0oi',` bevat alles wat nodig is om vector tiles te laten zien:

- Een link naar de Vector Tile set
- De stijl infromatie (welke laag krijgt welke kleur)
- Links naar Fonts en Glyphs

Als we dit alles door Mapbox laten hosten moeten we een access token gebruiken. 
Maar .. We kunnen dit alles ook zelf maken! 


## Een stijl bestand maken.

Kijk eens naar [mijn_stijl.json](mijn_stijl.json) in je tekst editor. Dit is een stijl bestand met extensie `.json`. 

The style definition is most commonly supplied in a `JSON` format. Mapbox provides good documentation on the [style specifications](https://www.mapbox.com/mapbox-gl-js/style-spec/)


Alles wat we moeten doen in onze Javascript code waar we de kaart maken is het stijl bestand toevoegen! De acces token kunnen we nu weghalen. 

De code voor de kaart wordt nu:

```js
var map = new mapboxgl.Map({
        container: 'map-container',
        style: 'mijn_stijl.json',
        hash: true,
        zoom: 11,
        pitch: 60,
        bearing: 62.4,
        center: [ 4.8, 52.4]
    });
```

:arrow_forward: Verander de code in [basemap.html](basemap.html) zodat je het stijl bestand gebruikt ipv een stijl url, en verwijder de lijn met de access token. 

:no_entry_sign: [Solution](extra/03_eigen_stijl.html)

## Het Stijl bestand.

Laten we eens goed kijken naar [mijn_stijl.json](mijn_stijl.json). Een stijl bestand bestaat uit de volgende bron gegevens: 

```js
{
    "version": 8,
    "name": "Mijn eigen Stijl",
    "sprite": "url",
    "glyphs": "url/{fontstack}/{range}.pbf",
    "sources": {...},
    "layers": [...]
}
```

The 2 most important for now are the `sources` and the `layers`. The sources tell us where our data is coming from. Vector Tiles or GeoJSON data for example. By setting `layers` we can style every separate layer available in the vector tiles and assigning it colours etc. 

## Sources

For now we start with 1 source, namely our vector tiles that are hosted by PDOK:

```
"sources": {
    "pdok":{
        "type": "vector",
        "tiles":  ["http://geodata.nationaalgeoregister.nl/beta/topotiles/{z}/{x}/{y}.pbf"]
    }
},
```

### Layers

Next we can create layers, accordingly on what layers are available in the vector data. The first layer is a background layer with the background fill color white. Then we call a `admin` layer which is available in the vector tiles. We apply a filter to the layer in order to get only the province boundaries. 

```
"layers":[ 
        { 
            "id":  "background",
            "type": "background",
            "paint": {
                "background-color":"#FFFFFF"
                }
        },
        {
            "id": "admin",
            "type": "fill",
            "source": "pdok",
            "source-layer": "admin",
            "maxzoom": 22,
            "minzoom": 0,
            "filter": ["==", "lod1", "province"],
            "paint": {
                "fill-color" :"#54D8CC",
                "fill-outline-color": "#ffffff"
            }
        }
    ]
```

:information_source: The `"id"` is a custom name you give to the layer. You can give it any name you like.

:information_source: The `"source"` is the name of the source provided in the beginning of the style object. We called it `"pdok"`.

:information_source: The `"source-layer"` is the name of the data layer in the vector tiles. This information is fixed. We provided all the names of the layers for you already. A bit further on we will explain how you can request the vector tile information. 

:information_source: `"type"` is the rendering type of the layer. It can be one of `fill`, `line`, `symbol`, `circle`, `fill-extrusion`, `raster` or `background`. 

:information_source: `"paint"` Default paint properties for this layer.

There are more options you can give to a layer. For example:

 - filter
 - minzoom
 - maxzoom


We can go on and on with adding layers. Have a look at http://geodata.nationaalgeoregister.nl/beta/topotiles-viewer/styles/achtergrond.json to see a complete styling JSON for getting a map of the Netherlands. 

Of kijk bij de documentatie over hoe de tegel set in elkaar zit.https://github.com/PDOK/vectortiles-bgt-brt 

## Gemeenten en aardbevingen als GeoJSON source

We can add multiple sources to our style spec. Let's add our points. 

```json
"aardbeving_points":{
    "type": "geojson",
    "data": "../cursusdata/aardbevingen_NL.geojson"
}
```
:arrow_forward: Voeg de bron toe aan `mijn_stijl.json` 

And define a point layer:

```
{
    "id": "aardbeving",
    "type": "circle",
    "source": "aardbeving_points",
    "maxzoom": 22,
    "minzoom": 0,
    "paint":{
        "circle-radius": 5,
        "circle-color":{
            "type": "categorical",
            "property": "TYPE",
            "stops":[
                ["ind", "#f3ec9c"],
                ["tec", "#F5CB5B"]
            ]
        }
    }
}
```
:arrow_forward: Voeg de data voor de punten en gemeenten toe aan `mijn_stijl.json` Als `source` en als `layer` !!

:no_entry_sign: [Solution](extra/03_mystyle.json)

## Gemeenten en aardbevingen als Vector tile set! 

Je merkt dat de geojson nog een beetje traag is.. 

Wij hebben voor jullie de gemeenten en aardbevingen klaar gezet als Vector Tiles.
Dit is de URL:

    https://vt1.maps.geocoders.nl/gmd/{z}/{x}/{y}.pbf

:arrow_forward: Kijk eens of je de geojson bron kan vervangen met de vector tile bron! Vergeet ook niet je `layer` aan te passen als dit nodig is!

De vector tile set bevat de volgende lagen:

* `gemeenten` (polygonen)
* `aardbevingen_point` (punten)
* `aardbevingen_buffer`  (polygonen)

:no_entry_sign: [ Solution](extra/04_mystyle.json)