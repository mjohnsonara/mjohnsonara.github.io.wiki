# Get LIO Parcels

Uses the extent of the first mapframe in the active layout to download LIO Data

[[LIO website | https://www.lioapplications.lrc.gov.on.ca/MakeATopographicMap/index.html?viewer=Make_A_Topographic_Map.MATM&locale=en-US]]

|Display Name|Data Type|Default |Notes |
|----|----|----|----|
|Token|String| | A token from the LIO website |
|Target|Workspace| | A GDB to add the LIOParcels layer, if the layer already exists the shape will be added to a layer with an incremented name, e.g. LIOParcels_1, LIOParcels_2 ...   |

