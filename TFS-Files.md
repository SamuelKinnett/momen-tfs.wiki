[[assetts/img/tfs-diagram.png]]  

TFS files are formed of three main components:
* The header (8 bytes)
* CLUT Data (an arbitrary number of 512 byte chunks)
* Tile Data (an arbitrary number of 16388 byte chunks, each representing a 128x128px tile)

## Header

The header forms the first 8 bytes of the file. I don't understand some of the fields here, as I've yet to see them be used, but i'll include them in the list anyway.
1. The image width (in tiles)
2. RW [?] (possibly tile width in pixels?)
3. The image height (in tiles)
4. RH [?] (possibly tile height in pixels?)
5. The number of palettes for the image
6. RP [?]
7. Resl [?]

## CLUT Data

Immediately following the header is the CLUT (Colour LookUp Table) data. Based on the palette count provided in the header, this section will consist of 1 to many 512 byte chunks that each describe a palette. Each palette contains 256 colours which are defined by two bytes. Colours are 15 bit with 5 bits for red, green and blue. The most significant bit is not used.

## Tile Data

Finally, there is the tile data itself. Each tile contains four bytes that describe first the X position of the tile and then the y position of the tile, then 16384 bytes that each contain a value between 0 and 255 corresponding to the index in the CLUT. Something to note is that the X position of the tile is always halved, i.e. a tile that would be placed at [256, 128] would have an X position of 128. Why? No idea at the moment.