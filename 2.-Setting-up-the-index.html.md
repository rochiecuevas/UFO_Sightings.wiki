In the **index.html** file, the header section contains links to the CSS stylesheets and to the Javascript libraries for [d3.js](https://d3js.org/) and [plotly.js](https://plot.ly/javascript/). 

    <head>
    <!-- Bootstrap -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">
    
    <!-- CSS -->
    <link rel = "stylesheet" type = "text/css" href = "main.css">
    
    <!-- Javascript -->
    <script src = "https://d3js.org/d3.v5.min.js"></script>
    <script src="https://cdn.plot.ly/plotly-latest.min.js"></script>
    </head>

Just before the closing `</body>` tag, links to the [UFO Sightings data](https://github.com/rochiecuevas/UFO_Sightings/blob/master/data.js) and to the [app.js](https://github.com/rochiecuevas/UFO_Sightings/blob/master/app.js) were included. 

    <body>
    <!-- Add the rest of the code here -->
    
    <!-- More Javascript script -->
    <script src = "data.js"></script>
    <script type = "text/javascript" src = "app.js"></script>
    </body>

Three sections were created between the body HTML tags. These corresponded to the hero section (the landing page), the data-table section (where data from **data.js** file is presented in a HTML table), and the data-graphs section (where the data is presented as bar plots.

    <body>
    <section class = "hero" id = "hero"></section>
    <section id = "data-table"></section>
    <section id = "data-graphs"></section>