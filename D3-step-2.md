## Interactivity: Mouse over action!

Wouldn't it be cool to add some animation to your map? Make it react to our mouse actions?

Let's see, when the mouse moves over the world map, we can create a function for it.
This is a function for the things that have to happen when the mouse moves over a country:

```js
// Create Event Handlers for mouse
function handleMouseOver(d, i) {  // Add interactivity
// Use D3 to select element, change color 
  d3.select(this)
    .style("fill", "orange");
};
```

A JavaScript function is a block of code designed to perform a particular task. A JavaScript function is executed when "something" invokes it (calls it).
A JavaScript function is defined with the `function` keyword, followed by a `name`, followed by parentheses `()`. The parentheses may include parameter names separated by commas `(parameter1, parameter2, ...)`. The code to be executed, by the function, is placed inside curly brackets: `{}`

The code inside the function will execute when "something" invokes (calls) the function:

* When an event occurs (when a user clicks a button)
*  When it is invoked (called) from JavaScript code
*  Automatically (self invoked)

Let's explain our function

:information_source: Our function is called `handleMouseOver` and takes has no arguments.  

:information_source: The code to be executed is a d3 function. With d3 we select the object the mouse is on and give it a new style property. `"fill" , "orange"`

So this is only the function. You can add it to your code, but nothing will happen until you ivoke the function somewhere else.

We want to evoke this function when the mouse is on a path. With D3 we can add a action to the objects. 

:arrow_forward: Add `.on("mouseover", handleMouseOver) to the world map paths! 

```js
layerWorld.selectAll("path")
           .data(json.features)
           .enter()
           .append("path")
           .attr("d", path)
           .style("fill", "#313030")
           .style("stroke", "#5a5959")
           .on("mouseover", handleMouseOver);
```

Now see what happens on your map when you move your mouse around!
Of course we also want the color to disappear again. For this we need a new function for the mouse-out action.
We call this function `handleMouseOut`.

:arrow_forward: Add it to your code. 

```js
function handleMouseOut(d, i) {
// Use D3 to select element, change color back to normal
  d3.select(this)
    .style("fill", "#313030")
};
```
:arrow_forward: And add the action to our layerWorld! 

```js
  .on("mouseout", handleMouseOut);
```

:arrow_forward: See if you can find any other mouse actions by using the internet.  For example `.on("mousedown", ..)` 

Tip: any DOM event type supported by your browser may be used.

:arrow_forward: Also see if you can adjust the code to be executed in the function! What do you want to make happen? 

## Data Driven Styling

The world data actually has a lot of attributes. We can use these attributes for styling the data! To see what attributes are available in the data set we can do 3 things.

1. Open the GeoJSON file with your text editor to see the raw data.
2. Let the browser print your data set in the console. 
2. Open the GeoJSON file in Qgis for example.

Let's try the first 2!

:arrow_forward: 1. Open the GeoJSON file with your text editor. This might take a little while because the dataset is quite big. 
This is what it looks like:

``` json
{
"type": "FeatureCollection",
"name": "world_simple",
"crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:OGC:1.3:CRS84" } },
"features": [
{ "type": "Feature", "properties": { "scalerank": 1, "labelrank": 3, "sov_a3": "AFG", "name_long": "Afghanistan", "brk_name": "Afghanistan", "abbrev": "Afg.", "formal_en": "Islamic State of Afghanistan", "pop_est": 28400000, "pop_year": -99 }, "geometry": { "type": "Polygon", "coordinates": [ [ [ 61.21082, 35.65007 ], [ 62.23065, 35.27066 ], [ 62.98466, 35.40404 ], [ 63.19354, 35.85717 ], [ 63.9829, 36.00796 ], [ 64.54648, 36.31207 ], [ 64.74611, 37.11182 ], [ 65.58895, 37.30522 ], [ 65.74563, 37.66116 ], [ 66.21738, 37.39379 ], [ 66.51861, 37.36278 ], [ 67.07578, 37.35614 ], [ 67.83, 37.14499 ], [ 68.13556, 37.02312 ], [ 68.85945, 37.34434 ], [ 69.19627, 37.15114 ], [ 69.51879, 37.609 ], [ 70.11658, 37.58822 ], [ 70.27057, 37.73516 ], [ 70.3763, 38.1384 ], [ 70.80682, 38.48628 ], [ 71.34813, 38.25891 ], [ 71.2394, 37.95327 ], [ 71.54192, 37.90577 ], [ 71.44869, 37.06564 ], [ 71.84464, 36.73817 ], [ 72.19304, 36.94829 ], [ 72.63689, 37.04756 ], [ 73.26006, 37.49526 ], [ 73.9487, 37.42157 ], [ 74.98, 37.41999 ], [ 75.15803, 37.13303 ], [ 74.57589, 37.02084 ], [ 74.06755, 36.83618 ], [ 72.92002, 36.72001 ], [ 71.84629, 36.50994 ], [ 71.26235, 36.07439 ], [ 71.49877, 35.65056 ], [ 71.61308, 35.1532 ], [ 71.11502, 34.73313 ], [ 71.15677, 34.34891 ], [ 70.8818, 33.98886 ], [ 69.93054, 34.02012 ], [ 70.32359, 33.35853 ], [ 69.68715, 33.1055 ], [ 69.26252, 32.50194 ], [ 69.31776, 31.90141 ], [ 68.92668, 31.62019 ], [ 68.55693, 31.71331 ], [ 67.79269, 31.58293 ], [ 67.68339, 31.30315 ], [ 66.93889, 31.30491 ], [ 66.38146, 30.7389 ], [ 66.34647, 29.88794 ], [ 65.04686, 29.47218 ], [ 64.35042, 29.56003 ], [ 64.148, 29.34082 ], [ 63.55026, 29.46833 ], [ 62.54986, 29.31857 ], [ 60.87425, 29.82924 ], [ 61.78122, 30.73585 ], [ 61.69931, 31.37951 ], [ 60.94194, 31.54807 ], [ 60.86365, 32.18292 ], [ 60.53608, 32.98127 ], [ 60.9637, 33.52883 ], [ 60.52843, 33.67645 ], [ 60.80319, 34.4041 ], [ 61.21082, 35.65007 ] ] ] } },
....
]
}
```

:arrow_forward: 2. Put a `console.log(data);` line in your code, inside the promise. So you get:

``` js
Promise.all([data]).then(function (values) {
  console.log(data)
  //Bind data and create one path per GeoJSON feature
  ...
});
```

:arrow_forward: Go to the browser, refresh and open the debugger. Go to the `Web console` tab. Here you will see your Promise printed with the geojson object in the `<value>`. Click on the little arrows to unfold the content. 

> * Click with your right mouse button, choose : `Inspect Element`
> * Or Press F12

:arrow_forward: Click the object and go through the nice drop down view of your dataset to explore what it contains! 

The GeoJSON FeatureCollection contains Features which each exist out of properties and a geometry. 

We can use this properties to do some data driven styling! 

## Data Driven Styling

We can use these attributes to style the map. Let's try to make a Choropleth out of our world map. 

:arrow_forward: First, center the map in your browser, so you can view the whole world in your screen!!
This is difficult, but go ahead and try!

:arrow_forward: First we need to define our color range.

``` 
var color = d3.scaleSequential(d3.interpolateYlOrRd)
  .domain([0, 1338612970]);
```

:information_source: the `.domain` is the data range, the attribute we use only has values from 0 to 1338612970. Note! If you take another attribute you should also adjust the domain accordingly!

:information_source: We choose a Sequential scale. Though this might not be cartographically correct.. And give it a interpolated color ramp from yellow to red. 

:information_source: The `d3.scaleSequential()` function converts our domain to our color range.  


:arrow_forward: Now we still need to add a function to our paths that gives it the right color on the attributes. Change the `.style("fill", "#313030")` to:

```js
.style("fill", function(d){
      return color(d.properties.pop_est)
    })
```

Do you notice that our mouse-out action resets the color of the countries to grey again? 

:arrow_forward: Let's try to fix this! Make sure the countries get their right color back. If you can't manage, ask for help. 


The scale we used is not yet cartographic correct and not very pretty... Have a look at https://github.com/d3/d3-scale for all the D3 scales available. We can define the color scale in a lot of ways. Let's try another scale.

The threshold scale allows you to specify arbitrary breaks in continuous data. 

:arrow_forward:  Change your color function: 

```js
var color = d3.scaleThreshold()
  .domain([16700000, 50000000, 112000000, 314000000 ])
  .range(  d3.schemeReds[5])

```

:information_source: the .`domain()` contains the data breaks. The `d3.schemeReds[5]` gives 5 colors from the red color scheme of d3. 

Have a look at https://github.com/d3/d3-scale-chromatic/blob/v1.5.0/README.md for available color schemes you could use. 

:arrow_right: Continue to [[D3 step 3]] if you feel really confident! If you are almost running out of time it might be nice to spend the last bit of the workshop on putting your map on-line! Go to the [[Hosting on Github]] to learn how! 
