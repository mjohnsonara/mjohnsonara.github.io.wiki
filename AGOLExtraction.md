# AGOL Extraction

This script will **delete** anything already in the chosen folder *be careful*!
This script assumes the following fields are available on AGOL and will fail if they are not.

- OBJECTID
- Address
- ViewOf *or* View_Of
- Direction
- Notes

Only these fields will be added to the csv, in this order.

## Parameters


|Display Name|Data Type|Default |Notes |
|----|----|----|----|
|Source|String||The URL of the image layer on AGOL, e.g. https://services7.arcgis.com/UlqZ8foJvx549vo0/arcgis/rest/services/2023_0582_FieldMap/FeatureServer|
|Target|Folder||The folder that the images and csv will be downloaded into |

