The commands in this cog revolve around fetching and interpreting information from pixelcanvas.io or manipulating images.

## Diff
`g!diff <template_name> (-e|--errors) (-s|--snapshot) (-f|--faction) (-z|--zoom) (-oc|--onlyColors) (-ec|--excludeColors)` or `g!diff <x_coordinate> <y_coordinate> (-e|--errors) (-s|--snapshot) (-z|--zoom) (-oc|--onlyColors) (-ec|--excludeColors)` + An attachment 

Aliases: `d`

Diff checks the completion status of a template on canvas.

You can check a template either by registering it as a template ([see `g!t add`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Template-Cog#template-add)) and then using the template's name, or by providing the coordinates of the top leftmost pixel of the template and attaching it's image.

Images must be in PNG format. Error pixels will be marked in red. Pixels that do not match the canvas palette ('bad color') will be marked in blue ([see `g!quantize`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Canvas-Cog#quantize)). You cannot zoom an image to contain more than 4 million pixels.

### Optional arguments:

`-e` or `--errors` - Sends the specific coordinates of 10 error pixels. I then monitor these pixels for 5 minutes and remove any from the list that are fixed, replacing them with other damage if there are more than 10 errors.

![](https://i.imgur.com/cNlXXJR.png)

`-s` or `--snapshot` - Sends a snapshot of a template. All correct pixels will be the colour they are on your template and all other pixels will be transparent. You can use these images to track what you have finished on a template.

![](https://i.imgur.com/99M4iJT.png)

`-f` or `--faction` - Searches for the faction name that you provide and tries to find the template you specify in that faction.

![](https://i.imgur.com/rJBwUkt.png)

`-z` or `--zoom` - Zooms in the diff by the factor you provide.

![](https://i.imgur.com/z5bFc80.png)

`-oc` or `--onlyColors` - Filters the results of the `-e` argument, so that only pixels damaged to the colors you list here are shown. Colors are represented using numbers from 0-paletteLength.

![](https://i.imgur.com/dd9sHU6.png)

`-ec` or `--excludeColors` - Filters the results of the `-e` argument, so that pixels damaged to the colors you list here are not shown. Colors are represented using numbers from 0-paletteLength.

![](https://i.imgur.com/ok8lNKL.png)

All of these arguments are non-positional, which means you can use them in any order as long as they are after the required arguments (template_name or x_coord+y_coord)

### Examples:

Diffing a template using an image and coordinates:

![](https://i.imgur.com/NrETsYH.png)

Diffing the same template by registering it first using the [`g!template add`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Template-Cog#template-add) command and then using it's name:

![](https://i.imgur.com/4trT6DF.png)

You can use all of the arguments but `-f` with the coords + image method:

![](https://i.imgur.com/TVFumlJ.png)

## Preview
`g!preview (-t) (-f) <template_name> (zoom)` or `g!preview <x_coordinate> <y_coordinate> (zoom)` + An attachment

Aliases: `p`

## Quantize
`g!quantize` + An Attachment or `g!quantize (-f) <template_name>`

Aliases: `q`

## Check
`g!check (-p|--page) (-a|--all) (-e|--onlyErrors)`

Aliases: `c`

## Dither
`g!dither <canvas> <-b|-y|-fs> (threshold) (order)` + An attachment

## Gridify
`g!gridify (-c) (zoom)` + An attachment or `g!gridify (-f) (-c) <template_name> (zoom)`

Aliases: `g`

## Ditherchart
`g!ditherchart (canvas)`

## Repeat
`g!repeat`

Aliases: `r`

## Online
`g!online`

Aliases: `o`