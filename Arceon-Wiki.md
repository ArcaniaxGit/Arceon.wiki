**# [Arceon Download](https://www.patreon.com/arcaniax)**

## **Revolve Tool and Brush**

uses cuboid selection.

`//revolve <amount> [start] [end] [heightDiff] `

`/brush revolve <amount> [start] [end] [heightDiff] `

`worldedit.revolve`

Start and end = angle of start and end in degrees.

HeightDiff = Height difference between start and end.

Flags:
 -p flag makes the rotations regular polygon shapes

## **Type Replace**

`//typereplace [from] [to]`

`worldedit.typereplace`

replaces one block type to another one.

## **Boulder Brush**

`/brush boulder <block> [size] [amount] [height]`

`worldedit.brush.boulder`

Block = Worldedit Pattern

Size = diameter of the rock
Amount = smoothness from 0 to 5 (0 is low poly)
Height = height of the rock

Flags:
 -h flag makes the rocks hollow
 -f makes the rocks "fall" to the ground
 
## Text Tool
 
`//font [font] `

If you want to use unicode for the text use the font "unicode"

`//text <block> <size> <text>`

`worldedit.text`

Use 155 or quartzblock for the system to use slabs for more detailing 

## River Tool

uses convex selection.

`//river <block> <start> <end> [decline]`

`worldedit.river`

Start and end are the depth.

Decline is the steepness of the edges of the river (default = 1).

Flags:
 -s flag smooths out the liquid
 -n flag adds noise to the river shape