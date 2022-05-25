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

## index.html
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

## main.coffee
 - imports Search, languages and layout classes
 - loads config from config.js stored in mapseries-data repository
 - loads search object from Search class
 - call init method of languages and init classes
we will only discuss the Search class, because it works with everything from config.js