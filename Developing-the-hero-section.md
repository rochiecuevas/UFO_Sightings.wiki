The **hero** section serves as the landing page. This features a photo of an [alien](https://github.com/rochiecuevas/UFO_Sightings/blob/master/Aliens.jpg) from a [New York Post](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwid1ovmsajfAhUObawKHWynDIQQjRx6BAgBEAU&url=https%3A%2F%2Fnypost.com%2F2017%2F08%2F01%2Fnasa-job-opening-to-protect-earth-from-aliens-has-6-figure-salary%2F&psig=AOvVaw2HH0a8zzg-bB5in8NPUvyO&ust=1545188480247086) article as the hero image (also known as the oversized banner image designed to span the whole page) for screens larger than 600px. For smaller screens, a [photo](https://github.com/rochiecuevas/UFO_Sightings/blob/master/Galaxy.jpg) of a [galaxy](https://thewallpaper.co/wp-content/uploads/2016/09/stars-galaxy-free-download-earth-wallpapers-iphone-wallpapers-astro-amazing-1920x1080.jpg) is shown instead.

To get the hero image section to work involves creating content in HTML (below the opening `<body>` HTML tag) and then formatting in CSS.

## HTML
The title was assigned to the header `<h1>` HTML tag. The text that went into right below the title was assigned to the paragraph `<p>` tag.

    <h1>Aliens Among Us</h1>
    <br>
    <p>They want to keep the truth hidden. But we <i>know</i> the truth: Aliens are here.</p>
    <p><b>Aliens-R-Real</b> presents eyewitness testimonials.</p>
    <p>Let the truth set you free.</p>

A link that would lead to the data-table section and one that would go to the data-graphs section were subsequently added as buttons. Hence, the anchor `<a>` tag was used. The eyes emoji was copied and pasted from [emojipedia](https://emojipedia.org/).

    <a href = "#data-table" class = "btn">👀 Testimonials</a>
    <a href = "#data-graphs" class = "btn"><span class = "glyphicon glyphicon-stats"></span> Trends</a>

After the content was created, it was time to apply some CSS formatting.

## CSS