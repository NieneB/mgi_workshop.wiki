# Fonts, Extrusions en interactie! 

Nu de gave dingen! 


## Fonts

In order to add labels we need a font. Fonts have also to be converted to `pbf`, in order to render them with WebGL. Mapbox provides some fonts but then you need the Mapbox token again.
We add the `glyphs` reference at the top of our style specification. 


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

Using Mapbox fonts is possible by adding the glyphs to the style.json:

    "glyphs": "mapbox://fonts/openmaptiles/{fontstack}/{range}.pbf",

But you do need your mapbox access token again. 

If you do not want to depend on the Mapbox token we can use free providers or make our own. For example using fonts from openmaptiles:

    "glyphs": "http://fonts.openmaptiles.org/{fontstack}/{range}.pbf",

Making a font `pbf` range ourself is also possible: https://github.com/mapbox/fontmachine

Now we can add a label layer of type `symbol` :

```json
{
            "id": "high_prior_labels",
            "type": "symbol",
            "source": "pdok",
            "source-layer": "label",
            "maxzoom": 20,
            "minzoom": 5,
            "filter": ["==", "z_index", 1000000],
            "layout": {
                "visibility": "visible",
                "symbol-placement": "point",
                "symbol-avoid-edges" : false,
                "text-field":"{name}",
                "text-font": ["Open Sans Regular"],
                "text-size": 20,
                "text-max-width": 5,
                "text-anchor": "center",
                "text-line-height": 1,
                "text-justify": "center",
                "text-padding": 20,
                "text-allow-overlap": false
            },
            "paint":{
                "text-opacity": 1,
                "text-color": "#535353"
            }
        }
```

There are a lot of options to style your labels. Have a look at :https://www.mapbox.com/mapbox-gl-js/style-spec#layers-symbol 

The most important is `"text-field" : "{name}"`. This takes the `name` attirubute to assign the label text.

Then `"text-font":"["Open Sans Regular"]` gets the Open Sans font which is available at our glyphs link.

`"text-size"` and `"text-color"` are also very important! 

:arrow_forward: Voeg labels toe aan je kaart! We gebruiken de PDOK bron hiervoor. https://github.com/PDOK/vectortiles-bgt-brt kan je vinden in welke laag de labels zitten.

:no_entry_sign: [Solution](extra/05_mystyle.json)

##  Extrusion

A fill-extrusion is only possible on polygons! Therefore our points have to be pre-processed to make it into polygons. This is allready done for you with Qgis buffers. 

The type of layer is `fill-extrusion`:

```
   {
            "id": "aardbeving_extrusion",
            "type": "fill-extrusion",
            "source": "aardbeving_buffer",
            "maxzoom": 22,
            "minzoom": 11,
            "paint":{
                "fill-extrusion-height": [
                        "interpolate",["linear"],["zoom"],
                        11, ["*", 10, ["get", "DEPTH"]],
                        15, [ "*", 100 , ["get", "DEPTH"]]
                ],
                "fill-extrusion-color":{
                    "type": "categorical",
                    "property": "TYPE",
                    "stops":[
                        ["ind", "#f3ec9c"],
                        ["tec", "#F5CB5B"]
                    ]
                },
                "fill-extrusion-opacity": 0.9
            }
        },
```

:arrow_forward: Probeer 1 of meer lagen te in 3D te krijgen! (extrusion == 2,5D )

:no_entry_sign: [ Solution](extra/06_mystyle.json)

## Interactie
Het leuke van zelf een kaart ontwikkelen is dat we de hele applicatie kunnen uitbouwen met JavaScript. Dit geeft je heel veel vrijheid met de interactiviteit. Je kan ook andere libraries gebruiken zoals D3.js en deze samen combineren. Denk aan grafieken, pop-ups, interactieve side panels, scroll stories etc. 

Laten we een simpele muis actie toevoegen met Javascript

```js
 //Adding hover effect
     map.on("mousemove", "admin", function(e) {
        panel.innerHTML = e.features[0].properties.name;
        map.setFilter("admin-hover", ["==", "name", e.features[0].properties.name]);
    });

    // Reset the state-fills-hover layer's filter when the mouse leaves the layer.
    map.on("mouseleave", "admin", function() {
        map.setFilter("admin-hover", ["==", "name", ""]);
    });
```

:arrow_forward: Voeg dit toe in `basemap.html` tussen de ` <script> </script> ` tags, na het maken van het `map` object. 

:no_entry_sign: [Solution html](extra/07_interactie.html)

In Stijl bestand een laag toevoegen. De laag heeft een leeg filter. Dus het laat niets zien. totdat de javascript het filter aanpast op een muis beweging! 

```json
 {
    "id": "admin-hover",
    "type": "fill",
    "source": "pdok",
    "source-layer": "admin",
    "maxzoom": 22,
    "minzoom": 0,
    "filter": ["==", "name", ""],
    "paint": {
        "fill-color" :"#3fa39a"
    }
},
```

:arrow_forward: Voeg dit toe in `mijnstijl.json` 

:no_entry_sign: [Solution json](extra/07_mystyle.json)

## Maak een mooie kaart!

Verander de map settings zodat je een mooi beeld krijgt.
Werk aan de kleuren, de extrusion.

Kijk of je je eigen filters kan toe voegen. 

Gebruik de data van PDOK! Kijk voor inspiratie hier eens [inspiratie](extra/inspiratie.json)

En gebruik de Mapbox Style Spec!! 

https://www.mapbox.com/mapbox-gl-js/style-spec/ 

er staan ook veel voorbeelden. https://www.mapbox.com/mapbox-gl-js/example/simple-map/