In Leaflet step 1 we will set up the basics to show a standard background map with Leaflet.

## Setting up the basics 

:arrow_forward: Open your text editor.

:arrow_forward: Create an empty file to make your basic HTML page. Copy the following into your file:

``` html
<!DOCTYPE html>
  <html>
    <head>
      <title> My title </title>
    </head>
  <body>
    <H1>Example</H1>
  </body>
</html>
```

:arrow_forward: Save the file in `yourDirectory` and call the file `index.html`.

:arrow_forward: Change the title to “My first Leaflet map".

:arrow_forward: Place a `<div>` in the `<body>` 


``` html
<div id="map"></div>
```

The `<div>` is a kind of frame where our map will come! This frame does not contain anything yet. We will have to give it some dimensions in order to show content. We will specify the width and height with CSS, so the `<div>` can be seen. Later, we will give content to the `<div>` with JavaScript. To be able to do that, we will need its **id** to be able to reference it.

:arrow_forward: Open a new file and save this as `main.css` in `yourDirectory`.

With CSS we will style our `<div>` object. In the `main.css` we will reference to the `<div>` with a "#map" selector which indicates a object with the `id="map"` in the HTML. Now set the rule height(and optional width). 

:arrow_forward: Copy this into your CSS file:

``` css
#map { 
  height: 500px; 
  width:100%;
} 
```

:arrow_forward: Change the amount of pixels and/or percentage to the map size you prefer.

To link our CSS file with our HTML objects we will have to put a link in our HTML file. 

:arrow_forward: Go back to your index.html file and put the link to your CSS file in the `<head>`.


``` html
<link rel="stylesheet" href="main.css"/>
```

Now we will add the JavaScrip Library Leaflet.js.

:arrow_forward: Go to http://leafletjs.com/download.html to use the Hosted Version of Leaflet.

:arrow_forward: Scroll down and copy the link of the newest leaflet library release:

``` html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.5.1/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.5.1/dist/leaflet.js"></script>
```
:arrow_forward: Place the `leaflet.css Link` in the `<head>` of your html file.

:arrow_forward: Place the `leaflet.js script` library in the `<body>`. 

> **JS** *JavaScript libraries are often placed in the head. However, it is best to place them as far as possible to the bottom of the body. This results in a faster page load because parsing the script doesn't block the loading of the rest of the page.*

Now you will have:

``` html
<!doctype html>
<html>
  <head>
    <title>My first Leaflet map</title>  
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.5.1/dist/leaflet.css" />
    <link rel="stylesheet" href="main.css"/>
  </head>
  <body>
    <H1>example</H1>
    <div id="map"></div>
    <script src="https://unpkg.com/leaflet@1.5.1/dist/leaflet.js"></script>
  </body>
</html>
```

The basics are done! 

## Adding a base layer

For a real map you need a base layer. This is the reference of your map application and consists of multiple PNG images, so-called 'tiles', which are quick to load!

:arrow_forward: Put the following script in the body and save your index.html file. 

``` js
<script>
  //initialize the map         
  const map = L.map('map').setView([51.9741, 5.6688], 15);

  //Create baselayer - tiles         
  const backgroundMap = L.tileLayer('http://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png',{
    attribution: '<a href="http://openstreetmap.org">OpenStreetMap</a>contributors, <a href="http://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>',
    maxZoom: 19
    }
  );
  
  backgroundMap.addTo(map);
</script>
```

:information_source: `const map =  L.map("map")` initializes the `map` variable and links it to our `<div id="map"></div>`. This will link the map content to the `<div>` content.

:information_source: `setView()` centres the map `([latitude, longitude], zoom level)`. The projection is Google Mercator. 

:information_source: Next we add our base-layer tiles. `L.tileLayer('http://...')` graps one from the internet. 

:information_source: `backgroundMap.addTo()` adds the tile layer to the map.


Now you have made your first web map!

:arrow_forward: Open your index.html file in your browser!

Do you see your map? Great! 


> ###  :bangbang: you do not see a map? 
> Open the debugger 
>
> * Click with your right mouse button, choose : `Inspect Element`
> * Or Press F12
> 
> The debugger shows you the content of your page. But also logs any errors or comments! 
> Go to the tab `Web Console` to see if it reports anything useful for you.
> 
> Do you get:
> 
> `ReferenceError: L is not defined`
> 
> Then shuffle around the order in your script. Put the `leaflet.js script` above your custom script!


## Customizing

Play around with your map to practice using different tiles, coordinates and zoom levels. For example make the map suite your own project you are currently working on.  

### Different tiles

There are many different tile providers! Just copy their example code, replacing your own code starting from `L.tileLayer (... );` Have a look at this [Leaflet provider preview](https://leaflet-extras.github.io/leaflet-providers/preview/) application.

:arrow_forward: Try out some different styles in your map! 

### Initial position and zoom level

:arrow_forward: Set the initial zoom level and center location of your map to the project area you are currently working on. 

:arrow_forward: Looking for a specific place to centre on? Find your coordinates here: [mapcoordinates.net](http://www.mapcoordinates.net/en)

### Plug-in Hash

Leaflet.js contains only the most basic task for making a web map. That why it is so light-weight and fast. Ideal for small maps on mobile applications with limited internet access. 

If you want to have more elaborate functionality in your map we will need to add plugins. 

A useful (and small) plugin for example is [Leaflet-hash](http://mlevans.com/leaflet-hash/) plugin. This plugin shows the position of your web map in the url of your web page. It gives the `z`: zoom level and the `x` and `y` coordinate. Now you can always return to the map where you last opened it, or share a specific location with someone else! 

Let's add this plug-in to your map! 

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet-hash/0.2.1/leaflet-hash.js"></script>
```
:arrow_forward: Add the Leaflet-hash plugin to your page by adding the  `<script>` tag in the html, just below the Leaflet library. 

:arrow_forward: In your custom code we will add the `hash` to our map. Put the code under the map variable: 

```js
// Hash in URL
const hash = new L.Hash(map);
```

:arrow_forward: Refresh your browser!  Do you see the `z/x/y` position of the map at the end of the url? 

> ###  :bangbang: NOTE! 
> The inital `z/x/y` map position set in your code only works when initializing the map for the first time. Refreshing the browser with the `z/x/y` hash in the url will re-open the map at this last location, not the inital location you set in your code!
>
> If you want to go back to your original location set in your code, remove the `z/x/y` hash from the url to refresh the map. 


:arrow_right: Continue to [[Leaflet Step 2]]