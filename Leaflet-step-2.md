In [[Leaflet step 2]] we will add markers, circles and polygons to our map.

### Vector Data vs Raster data
Our reference map consists of multiple tiles: static raster images. If you zoom or pan the map, new raster images are loaded into view. In this step, we will use native Leaflet JS functionality to draw markers, circles and polygons: vector objects. If you zoom or pan the map, these vector objects simply scale or move along. In [[Leaflet step 3]] we will even add more vector objects from a separate GeoJSON file.

**Raster** data is like a picture that you would take with a digital camera: at the lowest level of abstraction, it is a list of pixels with values. When you ‘zoom in’ and look closer at raster data using an image viewer application, at some point you’ll see these discrete pixels, and it will look pixelated.

![raster](img/raster_data.png)

**Vector data** stores basic geometries rather than pixel data. No matter how much you ‘zoom in’ on vector data, you won’t see pixels: the data stored is composed of geometric points and lines, and only converted into an image when necessary.

![vector](img/vector_data.png)

Loading in vector data to your map is much more extensive then raster data. Because it contains all the data on coordinates and attributions, depending also on how elaborate your geo data is. A set of points is already much smaller in size then a set of highly detailed polygons. 
Therefore it is wise to only add a limited amount of vector data to your web map. Otherwise you will use too much loading time, making your map slow, or even the browser could die of too much data been tried to load in..  

### Markers, circles and polygons
Now we will add custom markers, circles and polygons to your map. (for example your home address). 

:arrow_forward: Add the following to your Javascript:

``` js
let marker = L.marker([51.98514, 5.66647]).addTo(map);
```
> **JS** *`let` stands for variable. Variables store data so that they can be used later on in the program. 
> We also saw a `const` variable. A `let` variable can be reassigned and a `const` cannot be reassigned.
> Here the keyword `let` creates a new variable named `marker`. The value stored is a Leaflet marker which is immediately added to our map.*

:arrow_forward: Add another 4 markers. (friends, places you lived or visited?). **Note: give the `let` another name every time.** Example:

``` js
let forum = L.marker([ 51.98531, 5.66361]).addTo(map);
```

:arrow_forward: Provide the markers with a pop-up. For the Forum we add the following pop-up:

``` js
let popup = "Write your pop up text here";
forum.bindPopup(popup); 
``` 

> **JS** *Did you notice a `;` at the end of every statement? The semicolon tells the computer that the statement has ended.*

:arrow_forward: Now place a circle on the map, use your own coordinates:

``` js
let circle =  L.circle([51.98531, 5.66361], 500, {
  color: 'red',
  fillColor: '#f03',
  fillOpacity: 0.5
}).addTo(map);
``` 


:arrow_forward: Connect all previous markers with a polygon. Use all previous coordinates and combine them in the right order.

``` js 
let polygon = L.polygon(
  [[
    [51.98675, 5.66554], 
    [51.9875, 5.66832], 
    [51.98825, 5.66778], 
    [51.98779, 5.66602], 
    [51.98784, 5.66591], 
    [51.98758, 5.66501], 
    [51.98753, 5.66498], 
    [51.98675, 5.66554]
  ]]).addTo(map);
```
Your script should look like the following:

``` js
<script>
   //initialize the map
        const map = L.map('map').setView([51.9741, 5.6688], 15);

        //Create baselayer - tegels 
        const backgroundMap = L.tileLayer('http://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png', {
            attribution: '<a href="http://openstreetmap.org">OpenStreetMap</a>contributors, <a href="http://creativecommons.org/licenses/by-sa/2.0/">CC-BY-SA</a>',
            maxZoom: 19
        }
        );
        // Add base layer to map. 
        backgroundMap.addTo(map);

        // Hash in URL
        const hash = new L.Hash(map);

        //Add markers
        let forum = L.marker([ 51.98531, 5.66361]);
        forum.addTo(map);

        let atlas = L.marker([ 51.9864, 5.66801]);
        atlas.addTo(map);

        let uni = L.marker([ 51.98514, 5.66647]);
        uni.addTo(map);

        //Add pop-ups
        let popup = "The Forum Building.";
        forum.bindPopup(popup);

        let popup1 = "The atlas building";
        atlas.bindPopup(popup1)

        let popup2 = "What building is this? ";
        uni.bindPopup(popup2);

        //add a circle
        let circle = L.circle([51.98531, 5.66361], 500, {
            color: 'red',
            fillColor: '#f03',
            fillOpacity: 0.5
        }).addTo(map);

        //add a polygon   
        let polygon = L.polygon(
            [[
            [51.98675, 5.66554], 
            [51.9875, 5.66832], 
            [51.98825, 5.66778], 
            [51.98779, 5.66602], 
            [51.98784, 5.66591], 
            [51.98758, 5.66501], 
            [51.98753, 5.66498], 
            [51.98675, 5.66554]]]).addTo(map);
</script>
```

> **JS** *The double slashes `//` mark a Single line comment. Any text between `//` and the end of the line will be ignored by JavaScript (will not be executed). JavaScript comments can be used to explain JavaScript code, and to make it more readable.*

:arrow_forward: Have a look in your browser to see if you see all your markers and circles are on the map! If not, adjust the zoom and/or centre settings or change your coordinates! 

:arrow_forward: Also check the debugger in the browser to see if everything is correct: `F12`

This is what my example looks like:

![img](img/voorbeeld_l2.png)


:arrow_right: Continue to [[Leaflet step 3]]
