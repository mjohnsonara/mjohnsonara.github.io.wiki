# ExportRadio

Takes a mapframe and radio layer, and expects as many bookmarks as radio layers.

Cycles through bookmarks and outputs the map with the corresponding radio layer. Great for basemap series based on client maps.

|Display Name | Data Type|Default |Notes |
|----|----|----|----|
|template|String| |The name of the layout, will accept wildcards but will use the first (random) hit |
|radname|String| |The name of the radio layer, will accept wildcards but will use the first (random) hit  |
|target| Folder |  | The folder to output the maps |