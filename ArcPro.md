# List of ArcPro Tools

*  AddRasters
    * Generates Prefield Maps
*  AddRotation
    * Translates text to numeric rotation and adds image style
*  AGOLDownload - TODO
    * Downloads all layers in a map to a folder as a GDB and associated Layer files, this is implemented as a Notebook on AGOL, rather than as a ArcPro Tool, the notebook may be migrated to here in the future
*  AGOLExtraction
    * Download Images from Heritage Project 
*  BidInfo - TODO
    * Automatically creates Bid Info from a project area - relies on old Bid Info Template
*  DrawGrid
    * Creates lines in a Grid Layer, and polygons in a units layer
*  ExtractPopupKML - from [[https://community.esri.com/t5/data-management-questions/extracting-attributes-from-kml-descriptions/m-p/1341955/highlight/true#M44753]]
    * converts Popup kml tables into fields
*  FoPtoXls
    * Copies FoPs from a layer into an xslx
*  GetLioParcels
    * Download parcel geometry from [[lioapplications.lrc.gov.on.ca | https://www.lioapplications.lrc.gov.on.ca/MakeATopographicMap/index.html?viewer=Make_A_Topographic_Map.MATM&locale=en-US]]
*  HeritageResults
    * Takes a Heritage Photo Layer with Report Nums and creates a Layout and Map with them
*  MapRepeater - Not a tool
    * Functions that can create batches of prefield maps. (Developed and used for City of Brampton - Update to Municipal Register)
*  ParseJson
    * Generalised tool for parsing JSON points to layers
*  ParseOASD
    * Import and combine OASD json and xlsx into layer
*  PIFExtentData
    * Generate PIF Extent Data from a shape
*  RectangularBuffer
    * Create squares around points for intensification mapping - uses map rotation
*  SiteDataADC - TODO
    * Early work on creating Site Data for the ADC, faltered on ambiguity of dimensions and centre
*  SiteDimensions - TODO
    * Early work on creating Site Data for the ADC, faltered on ambiguity of dimensions
*  Stage2Results - Buggy
    * Joins Artifact Catalog to Units 
*  Stage3Results
    * Joins Artifact Catalog to Units 
*  Unit2Gps
    * Creates a zipped shp of the points from a polygon
*  UpdateArea
    * Adds and fills Area_Ac and Area_Ha fields to a layer - gives a breakdown of methods where available