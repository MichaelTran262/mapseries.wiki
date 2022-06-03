# Cataloging application

This is the Catalog part of Mapseries application.

What does this page consist of?
* Basic description
* Description and documentation of source code

## Basic usage description

Users can retrieve map metadata templates based on selected series.

Users can filter templates of series by Regions (currently only Europe or World), by grids and by series. 

## Source code description, documentation and implementation
Cataloging application uses coffeescript and javascript for programming, html and less css preprocessor and gulp for application building.
The source code hierarchy is as follows:
```
src
│   index.html 
│
└───css
│    │   autocomplete.less
│    │   combobox.less
│    │   main.less
│    │   menu.less
│    │   menuitem.less
│    │   panel.less
│    │   template-dialog.less
│   
└───js
│   │   autocomplete.js
│   │   clipboard.coffee
│   │   ebus.coffee
│   │   languages.coffee
│   │   layout.coffee
│   │   loader.coffee
│   │   loading.coffee
│   │   main.coffee
│   │   search.coffee
│   │   texts.js
│   │ 
│   └───closure
│   │   │   latlng.js
│   │   │  
│   │   └───template
│   │       │ combobox.js
│   │       │ template.js
│   │       │ valueitem.js   
│   │
│   └───model
│   │   │   grid.coffee
│   │   │   series.coffee
```

### index.html

Here lies the html template/skeleton of cataloging application. 

#### body

 - map
 - container right-panel 
     - row 
         - logo, languages
         - title
         - subtitle
         - search-label
         - search-location
         - main, about, tab-help
         - choose serie, region selection, grid selection, series selection

### main.coffee
 - imports Search, languages and layout classes
 - loads config from config.js stored in mapseries-data repository
 - loads search object from Search class
 - call init method of languages and init classes 

<a/>
we will only discuss the Search class, because it works with everything from config.js. The Search class is located in 'search.coffee' file.


### search.coffee

**The constructor**:
 - Initializes map from mapbox library 
 - Creates a new loader object, which is also a class attribute 
 - Array of series `seriess`, which loads json array with title 'series' from config file and regions, which is a set of regions derived from titles of individual values from `seriess` array.

**initMap**:
 - initializes map object from MapBox library with specific configuration

**updateRegions**:
 - updates #regionSelect tag with values in regions variable

**setRegion**:
 - sets region based on selection from #regionSelect
 - first it check if here is a series which starts with region inside series' title, if series exists, return all grids which belongs to the series

**updateGrids**:
 - gets `grids` and `region` as params
 - loops through `grids` and generates it's title
 - title should always be between start of a string to ':'
 - grid.title x visTitle
 - line 294?
 - then it creates trigger on change

