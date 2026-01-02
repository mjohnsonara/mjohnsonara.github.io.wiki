# Parse OASD

Takes a JSON file in the schema used by PastPortal and outputs a gdb feature class layer. 
It also creates a buffer layer based on the Study Area and calculates the distance from the Study Area.
Text for the teams message will be suggested in the add message box.

|Display Name|Data Type|Default |Notes |
|----|----|----|----|
|Source|File| |A JSON file from PastPortal |
|Target|Workspace| |The Destination|
|Style Path| Folder | D:\Users\michael.johnson\GISData\\ | Path to a folder containing 'OASD Site.lyr' and 'DistancefromStudyArea.lyr' for styling|