The commands in this cog revolve around fetching and interpreting information from pixelcanvas.io or manipulating images.

## Diff
`g!diff <template_name> (-e|--errors) (-s|--snapshot) (-f|--faction) (-z|--zoom) (-t|--excludeTarget) (-oc|--onlyColors) (-ec|--excludeColors)` 

or `g!diff <x_coordinate> <y_coordinate> (-e|--errors) (-s|--snapshot) (-z|--zoom) (-t|--excludeTarget) (-oc|--onlyColors) (-ec|--excludeColors)` + An attachment 

Aliases: `d`

Diff checks the completion status of a template on canvas.

You can check a template either by registering it as a template ([see `g!t add`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Template-Cog#template-add)) and then using the template's name, or by providing the coordinates of the top leftmost pixel of the template and attaching it's image.

Images must be in PNG format. Error pixels will be marked in red. Pixels that do not match the canvas palette ('bad color') will be marked in blue ([see `g!quantize`.](https://github.com/BrickGrass/StarlightGlimmer/wiki/Canvas-Cog#quantize))

### Optional arguments:

`-e` or `--errors` - Sends the specific coordinates of 10 error pixels. I then monitor these pixels for 5 minutes and remove any from the list that are fixed, replacing them with other damage if there are more than 10 errors.

![](https://i.imgur.com/cNlXXJR.png)

`-s` or `--snapshot` - Sends a snapshot of a template. All correct pixels will be the colour they are on your template and all other pixels will be transparent. You can use these images to track what you have finished on a template.

![](https://i.imgur.com/99M4iJT.png)

`-f` or `--faction` - Searches for the faction name that you provide and tries to find the template you specify in that faction.

![](https://i.imgur.com/rJBwUkt.png)

`-z` or `--zoom` - Zooms in the diff by the factor you provide. You cannot zoom an image to contain more than 4 million pixels.

![](https://i.imgur.com/z5bFc80.png)

`-t` or `--excludeTarget` - Used with `-oc` or `-ec` to filter the results of `-e`. The **current** color is the color that is currently on canvas, the **target** color is the color that the template says should be there. This argument decides what the two filtering arguments look at to determine filtering. If you include this argument the bot will look at the **target** color, if you do not the bot will look at the **current** color.

![](https://i.imgur.com/eqOW6pd.png)

`-oc` or `--onlyColors` - Filters the results of the `-e` argument, so that only pixels of the colors you list here are shown. Colors are represented using numbers from 0 - palette length. Cannot be used while `-ec` is being used.

![](https://i.imgur.com/dd9sHU6.png)

`-ec` or `--excludeColors` - Filters the results of the `-e` argument, so that pixels of the colors you list here are not shown. Colors are represented using numbers from 0 - palette length. Cannot be used while `-oc` is being used.

![](https://i.imgur.com/ok8lNKL.png)

### Examples:

Diffing a template using an image and coordinates:

![](https://i.imgur.com/NrETsYH.png)

Diffing the same template by registering it first using the [`g!template add`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Template-Cog#template-add) command and then using it's name:

![](https://i.imgur.com/4trT6DF.png)

You can use all of the arguments but `-f` with the coords + image method:

![](https://i.imgur.com/TVFumlJ.png)

Here I first use just `-e` to show the full error list. Then I filter using `--excludeColors 0` to remove all pixels that are damaged to white from the list. Then I filter using `--excludeColors 8 --excludeTarget` to remove all pixels that the template says should be yellow from the list.

![](https://i.imgur.com/HpzIcHw.png)

Here I first use just `-e` to show the full error list. Then I filter using `--onlyColors 8` to only keep pixels that are damaged to yellow on the list. Then I filter using `--onlyColors 8 6` to only keep pixels that are damaged to yellow *or* orange on the list.

![](https://i.imgur.com/Uzsr2Zr.png)

## Preview
`g!preview <template_name> (-t|--templateRegion) (-f|--faction) (-z|--zoom)` 

or `g!preview <x_coordinate> <y_coordinate> (-z|--zoom)` + An attachment

Aliases: `p`

Preview captures an image of the canvas centered at a given coordinate or template ([see `g!t add`.](https://github.com/BrickGrass/StarlightGlimmer/wiki/Template-Cog#template-add)) When capturing from coordinates the image will be 240x400 px by default. Previews of templates will by default be the exact size of the template itself.

### Optional arguments:

`-t` or `--templateRegion` - Captures a preview that is 240x400 px centered on the template provided, instead of being the dimensions of the template.

![](https://i.imgur.com/8FVVSqh.png)

`-f` or `--faction` - Searches for the faction name that you provide and tries to find the template you specify in that faction.

![](https://i.imgur.com/yPy0W6v.png)

`-z` or `--zoom` - Zooms the preview by the factor you provide. Maximum zoom is 16. Minimum zoom is -8. You cannot zoom an image to contain more than 4 million pixels. The image has one pixel for each pixel on canvas as long as the zoom factor is 1 or less.

![](https://i.imgur.com/83Gmclg.png)

### Examples:

Doing a preview with coordinates, here I am capturing centered at (-2294, 600). No zoom was specified, so it defaulted to 1, which means the image is 240 by 400 px. This image could be used to create a template, as each pixel in it is equivalent to one pixel on canvas, and the colours are correct to the palette.
 
![](https://i.imgur.com/451jxYG.png)

## Quantize
`g!quantize <template_name> (-f|--faction) (-z|--zoom)`

or `g!quantize (-z|--zoom)` + An Attachment

Aliases: `q`

Converts images to canvas colors. *Not* recommended unless your image is already close to the colors needed and just needs slight fixing, as you will get funny looking results, try the [`g!dither`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Canvas-Cog#dither) command instead.

### Optional arguments:

`-f` or `--faction` - Searches for the faction name that you provide and tries to find the template you specify in that faction.

`-z` or `--zoom` - Zooms in the image by the factor you provide.

## Check
`g!check (-e|--onlyErrors) (-f|--faction) (-s|--sort)`

Aliases: `c`

Checks all of the templates of a faction at once, and produces a report on their completion status. By default it will check the guild you are currently in. If you have more than 25 or so templates, this can be a bit spammy if you don't utilise the `-e` option to filter a bit.

### Optional Arguments:

`-e` or `--onlyErrors` - Filters the results and only shows templates with errors.

`-f` or `--faction` - Searches for the faction name provided and tries to check it's templates.

`-s` or `--sort` - Select how the results are sorted, default is by template name, a-z. Options:
* name_az - sort by name from a to z.
* name_za - sort by name from z to a.
* errors_az - sort by number of errors from low to high.
* errors_za - sort by number of errors from high to low.
* percent_az - sort by percentage completion from low to high.
* percent_za - sort by percentage completion from high to low.

## Dither
`g!dither (subcommand) (-d|--ditherType) (-t|--threshold) (-o|--order)` + An attachment

The dither command uses dithering to convert an image's colour to a palette. Use it if your image is nowhere near close to the palette you wish it to be in. If your image is already close to the palette you want, consider using the [`g!quantize`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Canvas-Cog#quantize) command instead.

Images must be in PNG or JPEG format. Please be aware that the algorithms other than Bayer dithering can be quite slow, you may need to wait a while.

### Optional Arguments:

`-d` or `--ditherType` - This argument determines the type of dithering that will happen, the default is bayer. Options:
* `b` or `bayer` (max input image: 1500px by 1500px)
* `y` or `yliluoma` (max input image: 100px by 100px)
* `fs` or `floyd-steinberg` (max input image: 100px by 100px)

`-t` or `--threshold` - Change the threshold setting. (Note: only bayer dithering uses this option) Options:
* 2
* 4
* 8
* 16
* 32
* 64
* 128
* 256
* 512

`-o` or `--order` - Change the order setting. Options:
* 2
* 4
* 8
* 16

## Gridify
`g!gridify <template_name> (-f|--faction) (-c|--color) (-z|--zoom)`

or `g!gridify (-c|--color) (-z|--zoom)` + An attachment

Aliases: `g`

Gridify adds a grid to a template, which is useful as a reference when placing on a large piece.

### Optional Arguments:

`-f` or `--faction` - Searches for the faction name that you provide and tries to find the template you specify in that faction.

`-c` or `--color` - Uses the hexadecimal color value you provide for the grid lines of the final image.

`-z` or `--zoom` - Zooms in the image by the factor you provide. You cannot zoom an image to contain more than 4 million pixels.

## Ditherchart
`g!ditherchart (canvas)`

Gets a chart of canvas colors dithered together.

## Repeat
`g!repeat`

Aliases: `r`

Repeats the last used canvas command. Only works for g!diff and g!preview. The bot will search the last 50 messages in whatever channel you use repeat in for a diff or preview to repeat, and will fail if it cannot find one. It will also fail if you do not give it the `read message history` permission, as it will not be able to look for commands to repeat without it.

## Online
`g!online (canvas)`

Aliases: `o`

Shows how many players are currently online on a given pixel site. If a canvas is not provided it will default to the server's default canvas.