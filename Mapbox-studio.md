# Mapbox studio

Mapbox is dé plek voor vector tiles en gave visualisaties! Maar let op, je moet een account aanmaken en een key gebruiken. Dit is leuk om persoonlijke dingen te maken, maar voor commercieel gebruik moet je gaan betalen. 


:arrow_forward: Ga naar [https://www.mapbox.com/studio/](https://www.mapbox.com/studio/) en meld je aan!

Hulp nodig? > [https://www.mapbox.com/help/studio-manual/](https://www.mapbox.com/help/studio-manual/)

## Tiles
:arrow_forward: Ga naar `Tilesets` en voeg `gemeenten2017.geojson` en `aardbevingen.geojson` toe. Je moet alles 2 keer doen.. 

Mapbox gaat nu je geojson omzetten naar een vector tile set. Het kan even duren. Maar na een paar minuten zie je dat je upload is geslaagd. Laten we kijken!

![](img/notification.png)

:arrow_forward: Klik op je Gemeenten tile set in de lijst. 

Nu zie je de details van de set die je gecreerd hebt: 

![](img/details.png)

En de details van de laag die in de tegels zit, met de attributen:

![](img/layer_details.png)


> #### Datasets vs. tilesets
> Datasets and tilesets are two different types of files that you can create when uploading data to your Mapbox account.
> Datasets provide access to feature geometries (points, lines, and polygons) and properties (attributes), both of which can be edited in the Mapbox Studio dataset editor or through the Mapbox Datasets API.
> Tilesets are lightweight collections of vector data that are optimized for rendering and are not editable but can be styled in the Mapbox Studio style editor.

## Style

Nu moeten we data nog stylen! 

:arrow_forward: Ga naar `Styles` en creeer een nieuwe stijl. 

Basseer deze op een lege stijl of een bestaande stijl. In Mapbox Studio is alle Open Street Map data ook beschikbaar. 

Ik heb gekozen voor een lege stijl:

![](img/new_style.png)

:arrow_forward: Voeg de lagen toe. 1 voor de gemeenten en 1 voor de aardbevingen. 

Let op, de geometrien van de gemeenten zijn polygonen, de aardbevingen zijn punten. Geef ze een kleurtjes. 

:arrow_forward: Zet je positie op Nederland! Anders zien we niks!

![](img/map_position.png)

:arrow_forward: Maak nu je eigen mooie stijl. (5 min)

Voeg wat meer OSM lagen toe. 
Voeg labels toe. 

Speel even met de opties in Mapbox Studio maar we gaan hier niet te veel mee doen.

## Publish! Share Develop use

Als je de stijl af hebt kun je er vanalles mee doen! 
Het makkelijkste is om de stijl te publiceren. 

:arrow_forward: Ga nu naar `Styles` en dan naar het `Menu` van de stijl die je wilt gebruiken. klik op > `Share, develop & use` . 

![](img/share.png)

Mapbox geeft je hier verschillende opties om je stijl verder te gebruiken. Zo krijg je bij `Share` een werkende Url zodat je jouw kaart met iedereen kan delen!

:arrow_forward: Kopieeer en plak deze Url in je browser. 

Mijn url:

    https://api.mapbox.com/styles/v1/nieneb/cjg3h8yp80oi82rldxukpu0oi.html?fresh=true&title=true&access_token=pk.eyJ1IjoibmllbmViIiwiYSI6IlR6NWEzdmMifQ.dRVGdAluvTb9EIXVBREbzw#7.5/52.885332/6.282427/2


Bij `Develop with this style` krijg je lijnen code die we ook gaan gebruiken met Mapbox-GL.js library.  

In de volgende stap gaan we een basis web pagina met kaart maken. Laten we dus beginnen met onze eigen applicatie te bouwen!
 
![](img/mapboxgljs.png)

:arrow_forward: We gaan naar stap 2!
