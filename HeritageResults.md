# Heritage Results

Takes a Heritage Photo Layer with Report Nums and creates a Layout and Map with them

|Display Name|Data Type|Default |Notes |
|----|----|----|----|
|Photo Source|String| |The URL of the image layer on AGOL, e.g. https://services7.arcgis.com/UlqZ8foJvx549vo0/arcgis/rest/services/2023_0582_FieldMap/FeatureServer/0|
|Target|Workspace||A gdb to add the image locations to|
|Style|Folder| |A folder containing style files|
|Destination|Folder| |Output folder for image files |
|Number Column|String|ReportNum |The field containing the number with which to label the layer |
