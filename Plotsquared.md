- [PlotSquared](#plotsquared)
  - [Basics](#basics)
    - [HELP](#help)
  - [CONFIRM](#confirm)
  - [INFO](#info)
  - [LIST](#list)
  - [TARGET](#target)
  - [CAPS](#caps)
  - [Teleport](#teleport)
    - [HOME](#home)
    - [Visit](#visit)
    - [MIDDLE](#middle)
  - [Chat](#chat)
    - [COMMENT](#comment)
    - [INBOX](#inbox)
    - [CHAT](#chat-1)
  - [Claiming](#claiming)
    - [CLAIM](#claim)
  - [Settings](#settings)
    - [ADD](#add)
    - [TRUST](#trust)
    - [REMOVE](#remove)
    - [DENY](#deny)
    - [GRANT](#grant)
    - [KICK](#kick)
    - [SETHOME](#sethome)
    - [ALIAS](#alias)
    - [SETDESCRIPTION](#setdescription)
    - [SETFLAG](#setflag)
    - [DONE](#done)
    - [CONTINUE](#continue)
    - [TOGGLE](#toggle)
    - [CLEAR](#clear)
    - [DELETE](#delete)
  - [Rating](#rating)
    - [LIKE](#like)
    - [Dislike](#dislike)
    - [RATE](#rate)

# PlotSquared

## Basics

### HELP

Get this help menu

Usage: /plot help [category|#]

Aliases: [ ? ]

## CONFIRM

Confirm an action

Usage: /plot confirm

## INFO

Display plot info

With -f you get the administrative override to bypass the hide-info flag.

Usage:

Primary:

/plot [[world;]X;Z] info [-f]

/plot info [[world;]X;Z] [-f]

Secondary:

/plot [[world;]X;Z] info [-f] <categorie: members, alias, biome, seen, denied, flags, id, size, trusted, owner, rating>

/plot info [[world;]X;Z] [-f] <categorie: members, alias, biome, seen, denied, flags, id, size, trusted, owner, rating>

Aliases: [ i ]

## LIST

List plots

Usage:

Primary:

/plot list <forsale | mine | shared > [#]

Secondary:

/plot list fuzzy <search...> [#]

Aliases: [ l, find, search ]

## TARGET

Target a plot with your compass

Usage: /plot target <<X;Z> | nearest>

## CAPS

Show plot mob and entity caps

Usage: /plot [[world;]X;Z] caps

## Teleport

### HOME

Teleport to your plot(s).

Usage:

normal:

/plot home

/plot home <#>

/plot home <area/world> <#>

alias:

/plot home <alias>

coordinates:

/plot home <X>;<Z>

/plot home <area/world> <X>;<Z>

/plot home <area/world>;<X>;<Z>

Aliases: [ h ]

### Visit

Visit someones plot.

normal:

/plot visit <player>

/plot visit <player> <#>

/plot visit <player> <area/world>

/plot visit <player> <area/world> <#>

alias:

/plot visit <alias>

coordinates:

/plot visit <X>;<Z>

/plot visit <area/world>;<X>;<Z>

Aliases: [ v, tp, teleport, goto, warp ]

### MIDDLE

Teleports you to the center of the plot.

Usage: /plot [[world;]X;Z] middle

Aliases: [ center, centre ]

## Chat

### COMMENT

Comment on a plot

Usage: /plot [[world;]X;Z] comment <message-type: owner | public | report (= for staff)> <comment>

Aliases: [ msg ]

### INBOX

List the comments for a plot / delete a message or clear the list

Usage:

Primary:

/plot [[world;]X;Z] inbox

Secondary:

/plot [[world;]X;Z] inbox <message-type: owner | public | report> [delete <index> | clear | page]

### CHAT

Toggle plot chat on or off

Usage: /plot chat

## Claiming

### CLAIM

Claim the current plot you are standing on, if you’re not activated the economy feature in the worlds.yml for this world. If you activated the "specify_on_claim" option in the worlds.yml you can define a plot-schematic.

Usage:

Primary:

/plot [[world;]X;Z] claim

Secondary:

/plot [[world;]X;Z] claim <schematic>

Aliases: [ c ]

## Settings

### ADD

Whith this command you "add him" to the whitelist of the plot. Allow a user to build in a plot while the plot owner is online.

Usage: /plot [[world;]X;Z] add <player | \*>

### TRUST

Whith this command you "add him" to the whitelist of the plot. It gives the added user more permissions as the normal ADD command: it allow a user to build in a plot every time and use WorldEdit while the plot owner is offline.

Usage: /plot [[world;]X;Z] trust <player | \*>

Aliases: [ t ]

### REMOVE

Remove a player from a plot. This include the player whitelist (ADD, TRUST) and the blacklist (DENY) of the plot.

Usage: /plot [[world;]X;Z] remove <player | \*>

Aliases: [ r, untrust, ut, undeny, ud, unban ]

### DENY

Deny a user from entering a plot. With this command you "add him" to the blacklist of the plot.

Usage: /plot [[world;]X;Z] deny <player | \*>

Aliases: [ d, ban ]

### GRANT

Manage plot grants.

Usage: /plot grant <check | add> [player]

### KICK

Kick a player from your plot.

Usage: /plot [[world;]X;Z] kick <player | \*>

Aliases: [ k ]

### SETHOME

Set the plot-home you’re standing on. The plothome is the position where the player will teleported if he use the /plot home or /plot visit command. With the argument none you reset the position.

Usage: /plot [[world;]X;Z] set home [none]

Aliases: [ sh, seth, sethome ]

### ALIAS

Set the plot name

Usage:

/plot [[world;]X;Z] alias set <alias>

/plot [[world;]X;Z] alias remove <alias>

Aliases: [ setalias, sa, name, rename, setname, seta, nameplot ]

### SETDESCRIPTION

Set the plot description

Usage: /plot [[world;]X;Z] desc <description>

Aliases: [ setdescription, setdesc, setd, description ]

### SETFLAG

Manage plot flags.

Usage:

Primary:

/plot [[world;]X;Z] flag

Secondary:

/plot [[world;]X;Z] flag info <flag>

/plot [[world;]X;Z] flag set <flag> <value>

/plot [[world;]X;Z] flag add <flag> <values>

/plot [[world;]X;Z] flag remove <flag> [values]

Aliases: [ f, flag ]

Eine Liste mit den verfügbaren Flags folgt in kürze.

### DONE

Mark a plot as done

Usage: /plot [[world;]X;Z] done

Aliases: [ submit ]

### CONTINUE

Continue a plot that was previously marked as done

Usage: /plot [[world;]X;Z] continue

### TOGGLE

Toggle per user settings

Usage: /plot [[world;]X;Z] toggle <chat | chatspy | clear-confirmation | time | titles >

SET
Set a plot value

Usage: /plot [[world;]X;Z] set <desc | alias | home > <value...>

Aliases: [ s ]

### CLEAR

Clear the plot you stand on. It doesn’t reset any plot settigns or flag (with exception of the biome setting).

Usage: /plot [[world;]X;Z] clear

Aliases: [ reset ]

**Nicht umkehrbar!!!!!!**

### DELETE

Delete the plot you stand on.

Usage: /plot [[world;]X;Z] delete

Aliases: [ dispose, del ]

## Rating

### LIKE

Like a plot

Usage: /plot [[world;]X;Z] like [next | purge]

### Dislike

Dislike a plot

Usage: /plot [[world;]X;Z] dislike [next | purge]

### RATE

Rate the plot

Usage: /plot [[world;]X;Z] rate [# | next | purge]

Aliases: [ rt ]
