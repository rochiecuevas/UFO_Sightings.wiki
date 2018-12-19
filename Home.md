# Welcome to the UFO Sightings wiki!

![landing-page](https://github.com/rochiecuevas/UFO_Sightings/blob/master/Screenshots/index-screenshot.png)

**Aliens Among Us** is the product of converting the [UFO Sightings](https://github.com/rochiecuevas/UFO_Sightings/blob/master/data.js) dataset, which is presented as an array of objects, into a HTML table through the use of [d3.js](https://d3js.org/) and plotting the data into bar graphs using [plotly.js](https://plot.ly/javascript/). 

The table is filterable based on date, country, state, city, and alien ship shape (in that order; see Note). Hovering over the graphs show the number of sightings. These visualisations allow one to develop insights about the UFO sightings eyewitnesses have reported in the first half of January 2010.
    
There are three files containing the codes used in creating the page:
1. [index.html](https://github.com/rochiecuevas/UFO_Sightings/blob/master/index.html): the table containing UFO sightings. It has been made viewable for big screens, mobile phones, and tablets.
1. [app.js](https://github.com/rochiecuevas/UFO_Sightings/blob/master/app.js): the code used to put the data provided (as a list of dictionaries; in Javascript referred to as an array of objects) into tables and to create bar charts.
1. [main.css](https://github.com/rochiecuevas/UFO_Sightings/blob/master/main.css): the customised styles that were not included in Bootstrap CSS.

The following pages detail how the UFO sightings data was converted from an array of objects into a HTML table and into graphs.

--

**Note:** There are 24 possible orders for filtering the table 
 
![eqn P(n,r)= \frac{n!}{\left (n-r!  \right )}](https://latex.codecogs.com/png.latex?P%28n%2Cr%29%3D%20%5Cfrac%7Bn%21%7D%7B%5Cleft%20%28n-r%21%20%5Cright%20%29%7D)

Hence, there are 24 possible ways of filtering the table using the four select fields.

![eqn P(4,4)= \frac{4!}{\left (4-4!  \right )} =\frac{4!}{1!}=4!=4\times3\times2\times1=24 ](https://latex.codecogs.com/png.latex?P%284%2C4%29%3D%20%5Cfrac%7B4%21%7D%7B%5Cleft%20%284-4%21%20%5Cright%20%29%7D%20%3D%5Cfrac%7B4%21%7D%7B1%21%7D%3D4%21%3D4%5Ctimes3%5Ctimes2%5Ctimes1%3D24)

As of December 20, only one of the permutations have been successfully implemented in the code. More permutations will be added.