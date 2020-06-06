# Introduction
The template cog manages adding, editing, and viewing information on templates.

## Template
`g!template (-f)`

Aliases: `t`

This command lists info on the templates on the server that you are on. It displays as an embed, which has reactions which you can use to scroll to different pages. The max number of templates per page is 10.

### Optional Arguments:

`-f` or `--faction` - Check the templates of another faction by using this argument with that faction's name or alias.

`-p` or `--page` - Have the embed load a specific page first by using this argument with a valid page number. Defaults to 1.

## Template All
`g!template all (page)`

This command lists the templates of all public factions. The optional argument page defaults to 1, to see more pages give a different number.

## Template Add
`g!template add <name> <x> <y> (url)` + An Attachment

Aliases: `a`

This command adds a template to my database. The image must be a png. If the image is not quantized to the target canvas's palette, I will offer to quantize it for you. A guild can have up to 25 templates at any time. Templates must have unique names (max 32 chars, case sensitive). If you attempt to add a new template with the same name as an existing one, it will be replaced if you have permission to remove the old one (see [`g!template remove`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Template-Cog#template-remove)). I only store URLs to templates. If the message that originally uploaded a template is deleted, its URL will break and the template will be lost. Save backups to your computer just in case.

## Template Update
`g!template update <name> (-n|--name) (-x) (-y) (-i|--image)`

Aliases: `u`

Update an existing template.

### Optional Arguments:

`-n` or `--name` - Any text following this argument will be used to update the name of the template.

`-x` - A number after this argument will be used to update the x coordinate.

`-y` - A number after this argument will be used to update the y coordinate.

`-i` or `--image` - This argument can be used without any input after it to tell the bot to check for image attachments or with a discord image url to use that to update the image.

## Template Info
`g!template info <name> (-r) (-f)`

Aliases: `i`

Get information on a template. By default, only the current faction's templates are searched.

### Optional Arguments:

`-r` or `--raw` - Returns just the template image without extra information.

`-z` or `--zoom` - Zooms in the image by the factor you provide. Only works when `--raw` is enabled.

`-f` or `--faction` - Searches for the faction name that you provide and tries to find the template you specify in that faction.

## Template Remove
`g!template remove <name>`

Aliases: `rm`

Remove a template. This command can only be used if the template being removed was added by you, unless you are a Template Admin, Bot Admin, or have the Administrator permission (see [`g!role`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Configuration-Cog#role)).

## Template Snapshot
`g!template snapshot (template names)`
or `g!template snapshot (subcommand)`

Aliases: `s`

Update this guild's snapshots. By default all snapshots will be updated, if you only want to update specific templates, list them at the end of the command. See [`g!diff`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Canvas-Cog#diff)'s --snapshot argument for what a snapshot is. Templates and their corresponding snapshot templates need to be registered before this command can be used (see [`g!snapshot add`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Template-Cog#snapshot-add)). This command can only be used by Template Admins, Bot Admins or those with the Administrator permission (see [`g!role`](https://github.com/BrickGrass/StarlightGlimmer/wiki/Configuration-Cog#role)).

## Template Snapshot Add
`g!template snapshot add <base_template_name> <snapshot_template_name>`

Aliases: `a`

Register a template and it's corresponding snapshot. Base is what you want the template to look like, snapshot is what it looks like currently. Both template names you enter need to be templates that exist in my database already.

## Template Snapshot Remove
`g!template snapshot remove <base_template_name> <snapshot_template_name>`

Aliases: `r`

Remove a snapshot pair from my list. Does not delete the templates themselves.

## Template Snapshot List
`g!template snapshot list`

Aliases: `l`

List all pairs of templates and snapshot templates for the current faction.