# List of ArcPro Tools

Some are listed in more than one category

## Bid Info
*  [[BidInfo]] - TODO
    * Automatically creates _Bid Information.docx_ from a project area - relies on the old Bid Info Template
*  [[DrawGrid]]
    * Creates lines in a Grid Layer, and polygons in a units layer
*  [[GetLioParcels]]
    * Download parcel geometry from [[lioapplications.lrc.gov.on.ca | https://www.lioapplications.lrc.gov.on.ca/MakeATopographicMap/index.html?viewer=Make_A_Topographic_Map.MATM&locale=en-US]]
*  [[ParseOASD]]
    * Import and combine OASD json and xlsx into layer
*  [[UpdateArea]]
    * Adds and fills Area_Ac and Area_Ha fields to a layer - gives a breakdown of methods where available

## Archaeology
*  [[AddRasters]]
    * Generates Prefield Maps
*  [[AddRotation]]
    * Translates text to numeric rotation and adds image style
*  [[FoPtoXls]]
    * Copies FoPs from a layer into an xslx
*  [[ParseOASD]]
    * Import and combine OASD json and xlsx into layer
*  [[PIFExtentData]]
    * Generate PIF Extent Data from a shape
*  [[RectangularBuffer]]
    * Create squares around points for intensification mapping - uses map rotation
*  [[Stage2Results]] - Buggy
    * Joins Artifact Catalog to PTPs and Test Units
*  [[Stage3Results]] - Buggy
    * Joins Artifact Catalog to Units
*  [[Unit2Gps]]
    * Creates a zipped shp of the points from a polygon
*  [[UpdateArea]]
    * Adds and fills Area_Ac and Area_Ha fields to a layer - gives a breakdown of methods where available

## Heritage
*  [[AGOLExtraction]]
    * Download Images from Heritage Project 
*  [[HeritageResults]]
    * Takes a Heritage Photo Layer with Report Nums and creates a Layout and Map with them
*  [[GetLioParcels]]
    * Download parcel geometry from [[lioapplications.lrc.gov.on.ca | https://www.lioapplications.lrc.gov.on.ca/MakeATopographicMap/index.html?viewer=Make_A_Topographic_Map.MATM&locale=en-US]]

## General
*  [[ExportMaps]]
    * Export multiple maps based on a string search
*  [[ExportRadio]]
    * Export multiple versions of a map based on bookmarks and a radio layer
*  ExtractPopupKML
    * converts Popup kml tables into fields
*  MapRepeater - Not a tool
    * Functions that can create batches of prefield maps. (Developed and used for City of Brampton - Update to Municipal Register)
*  ParseJson
    * Generalised tool for parsing JSON points to layers

## Work in Progress
*  AGOLDownload - TODO
    * Downloads all layers in a map to a folder as a GDB and associated Layer files, this is implemented as a Notebook on AGOL, rather than as a ArcPro Tool, the notebook may be migrated to here in the future
*  SiteDataADC - TODO
    * Early work on creating Site Data for the ADC, faltered on ambiguity of dimensions and centre
*  SiteDimensions - TODO
    * Early work on creating Site Data for the ADC, faltered on ambiguity of dimensions