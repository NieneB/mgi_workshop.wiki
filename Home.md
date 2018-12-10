# Welcome to the mgi_workshop into Vector Tiles!
## The future of web GIS 



## Presentation

This workshop will start with a [presentation](https://nieneb.github.io/Webmapping_for_beginners/) to introduce the basic concepts that are needed to do this workshop. 
We will start with a [presentation](https://maptime-ams.github.io/vector-tiles-workshop/)



## Short outline of the workshop


In the [workshop](https://github.com/maptime-ams/vector-tiles-workshop/wiki) we will give you:

- a full code example of how to make a map with the Mapbox GL js library
- a endpoint where to find your tiles 
- a standard style for you to edit

Optional: 

- How to make your own vector tiles
- How to donwload OSM vector tiles

Werk met de bestanden:

* [basemap.html](basemap.html)
* [mijn_stijl.json](mijn_stijl.json)

Bouw deze bestanden uit met de opdrachten tot het eind resultaat. Tussentijdse oplossingen staan in de map [extra](extra). Kom je er niet uit, kopieer dan de delen uit de oplossingen naar je eigen bestanden. 

De data om mee te werken staan in de map [cursusdata](../cursusdata).

**1. Mapbox Studio proberen.**

Probeer kort Mapbox Studio uit. Upload de gemeente data en aardbeving data. 
Publiceer je stijl en open het in de browser. 

* [01_mabox_studio.pdf](01_mabox_studio.pdf)

**2. Basis kaart zelf ontwikkelen (tekst editor + browser)**

Zet je basiskaart op met `html`, `css` en `js` . We gebruiken Mapbox stijlen en de stijl die je gemaakt hebt met Mapbox Studio.

* [02_mapbox_gl_js.pdf](02_mapbox_gl_js.pdf)
* [basemap.html](basemap.html)

**3. Eigen data toevoegen (gemeenten + aardbevingen geojson) &  Vector tile bron gebruiken.**

Zet een custom stijl op als `json` en probeer hierin  verschillende bronnen en lagen toe te voegen. GeoJson, Vector Tile bronnen. 

* [03_custom_stijl.pdf](03_custom_stijl.pdf)
* [basemap.html](basemap.html)
* [mijn_stijl.json](mijn_stijl.json)

**4. Fonts, Extrusion Interactie!** 

Breidt je stijl uit met labels, interactie en extrusie. Maak er een mooie kaart van!

* [04_fonts_extrusie_interactie.pdf](04_fonts_extrusie_interactie.pdf)
* [basemap.html](basemap.html)
* [mijn_stijl.json](mijn_stijl.json)


## Goal 

At the end of this workshop, you will have your own web page with an interactive map based on vector tiles! Custom styled by yourself! Your web page will be hosted on Github, so you can immediately share your progress of the day with all your family and friends!

## What do you need?

Your laptop with:

* a web browser, like Firefox, Chrome or Safari.
* a proper text editor, like [Visual Studio Code], [Nodepad ++](), [SublimeText](http://www.sublimetext.com/) or [Brackets](http://brackets.io/) with [Syntax Highlighting](https://en.wikipedia.org/wiki/Syntax_highlighting).
* a Github account. Create one at [www.github.com](https://github.com/join?source=header-home).
* internet.

>### Syntax Highlighting
>
> Syntax highlighting is a feature of text editors that are used for programming, scripting, or mark-up languages, such as HTML. It displays text, especially source code, in different colours and fonts according to the category of terms to make them more visually distinct. Highlighting does not affect the meaning of the text itself; it is intended only for human readers.

## How does this tutorial work?

Just follow the links. At the bottom of each step is the link to the next step. All the steps can also be seen in the Table of Contents on the right. 

:arrow_right: Takes you to the next step

:arrow_forward: This are the things that you should do, execute, get working! Hands on! 

:information_source: Indicates an explanation about the code blocks. 

Code is shown in code blocks or in-line. `this is in-line code` 

``` html
<h1> This is block code </h1>
```

Some background information, extra information or debug tips are shown in grey :

> This is some additional information
> or
> Some extra explanation

## Preparation

:arrow_forward: On your computer create a directory for yourself, where we can work in today. For example:

	/home/niene/Documents/MyFirstWebMap

We'll save everything we make and download today in this directory. During this workshop it is referred to as `yourDirectory`.

## Let's start!

:arrow_right: If you are not that comfortable with HTML, CSS and JavaScript yet, this **[[Making a web page ]]** tutorial will help you along!

:arrow_right: If you already know some HTML, CSS and JavaScript, you can start immediately with reading the introduction to [[Vector tiles]]