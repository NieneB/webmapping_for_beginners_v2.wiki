# Changing the projection

In this step we will change the map projection and add some Dutch reference maps. 

Publieke Dienstverlening Op de Kaart (PDOK) (or Public Service on the Map) is a Dutch government initiative to provide a wide range of geographic web services. Many of these services provide data sets that are available under an open license. Typically, you would use a desktop GIS application or the OpenLayers JavaScript library to use these services. This is the where the Open Geospatial Consortium (OGC) standards for geographic web services were first implemented. Nevertheless, there are a number of ways you can just as well use Leaflet to consume these geographic web services for your online mapping application and leverage the potential of the wealth of data available from PDOK.

There is one caveat: maps from Google, Bing, OpenStreetMap come in the Web Mercator projection, whereas for the Netherlands the projection used is Rijksdriehoekstelsel (RD) or Amersfoort New. Each spatial reference system is identified by a code. The code for Web Mercator is EPSG:3857. The code for Amersfoort New is EPSG:28992. A third spatial reference system to keep in mind is WGS-84, the coordinates used by GPS systems that are recorded in longitude and latitude, identified by the code EPSG:4326.

The geographic web services from PDOK come in the Amersfoort New projection by default, whereas Leaflet expects map tiles in the Web Mercator projection. Furthermore, the zoom levels for the [Dutch tiling scheme](http://www.geonovum.nl/sites/default/files/nederlandse_richtlijn_tiling_-_versie_1.1.pdf) are at different map scales.

We need some extra plugins to do the heavy lifting for us, Proj4js and Proj4Leaflet:

````html
<script src="https://cdnjs.cloudflare.com/ajax/libs/proj4js/2.5.0/proj4.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/proj4leaflet/1.0.2/proj4leaflet.js"></script>
````

:arrow_forward: In the`<body>`  of your HTML file, add the plugins of these 2 libraries: 

````html
<body>
    <h1>Voorbeeld</h1>
    <div id="map"></div>
    <script src="https://unpkg.com/leaflet@1.5.1/dist/leaflet.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet-hash/0.2.1/leaflet-hash.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/proj4js/2.5.0/proj4.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/proj4leaflet/1.0.2/proj4leaflet.js"></script>
    <script>
            //...
    </script>
</body>
````



Now, we can define the projection and the Dutch tiling scheme in our own code. 

:arrow_forward: Add the following code to your script:

````js
var RDnew = new L.Proj.CRS( 'EPSG:28992','+proj=sterea +lat_0=52.15616055555555 +lon_0=5.38763888888889 +k=0.9999079 +x_0=155000 +y_0=463000 +ellps=bessel +units=m +towgs84=565.2369,50.0087,465.658,-0.406857330322398,0.350732676542563,-1.8703473836068,4.0812 +no_defs',
    {
        resolutions: [3440.640, 1720.320, 860.160, 430.080, 215.040, 107.520, 53.760, 26.880, 13.440, 6.720, 3.360, 1.680, 0.840, 0.420, 0.210],
        bounds: L.bounds([-285401.92, 22598.08], [595401.9199999999, 903401.9199999999]),
        origin: [-285401.92, 22598.08]
    }
);
````

:information_source: With `var RDnew L.Proj.CRS` we make a variable for a new Coordinate Reference System. 

:information_source: The string we give is the official definition of the Rijksdriehoekstelsel.  See also the official documentation on [EPSG](https://epsg.io/28992)

:information_source: at `resolutions` are the scales per zoom level. (Which are different then the webmercator scales and zoom levels!! ) 


Now we only have to tell our `map` to use the custom defined Coorditate refernce system. 

:arrow_forward: Add the option of the CRS to your map object and point it to the RDnew variable. 

```js
var map = L.map('map', {
    crs: RDnew,
    zoom: 12, //Zoom scale RD new
    center: [51.9741, 5.6688] //webmercator coördinaten
});
```
:information_source: NOTE! The map will use the zoom levels of the RDnew projection but the coordinates of the center are still in Web Mercator. Leaflet will solve this automagically.  


Now we are ready to use a background map of PDOK, instead of the Open Street Map background. 

> ### PDOK
> Publieke Dienstverlening Op de Kaart
> Bij PDOK vind je open datasets van de overheid met actuele geo-informatie. Deze datasets zijn benaderbaar via geo webservices, RESTful API's en beschikbaar als downloads en linked data.
> Kijk ook eens op nlmaps.nl! 


We're all set to add the reference map _BRT Achtergrondkaart_ from PDOK using the TMS protocol.

:arrow_forward: Voeg een nieuwe achtergrond laag toe aan je Leaflet kaart: 

```js
var pdokachtergrondkaart = new L.TileLayer('http://geodata.nationaalgeoregister.nl/tms/1.0.0/brtachtergrondkaart/{z}/{x}/{y}.png', {
    minZoom: 0,
    maxZoom: 13,
    tms: true,
    attribution: 'Map data: <a href="http://www.kadaster.nl">Kadaster</a>'
});

pdokachtergrondkaart.addTo(map);
```
:arrow_forward: Refresh your browser. 

:arrow_forward: Adjust the zoom level to match with your chosen view again.

PDOK provides a few styles of the map:

- grijs
- kleur
- pastel
- water

See the [NGR](http://www.nationaalgeoregister.nl/geonetwork/srv/dut/catalog.search#/metadata/3373be8c-8539-4763-bc22-eba23ac1898f) for all the available tile urls. 

:arrow_forward: Which map do you want to use? 


:bang_bang: Did you see that your markers, circle and polygon are still on the right location? Even though you gave the coordinates in WGS84 system. Leaflet transforms these coordinates on the fly! How awesome is that?! 

:arrow_right: Go to [[Leaflet part 4]]