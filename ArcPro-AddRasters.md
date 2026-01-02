# Prefield Mapping

This script works through the maps for standard mapping, choosing which set based on the boolean "Subject Property" if it is checked then it will do the Heritage set

Target is the gdb where we will put the map specific Study Areas. The script will output mxd and png into folders assuming this structure:

```
  Project
  |_geodatabase.gdb
  |_GraphicOutput
    |_Map 1.png
  |_MapDocuments
    |_Map 1.mxd
```

Heritage maps 
 Map 2 - Historic Townships
 Map 3 - Historic Surveys
 Map 4 - Historic Topographics
        
Archaeology maps
 Map 2: Historic Townships
 Map 3: Historic Surveys
 Map 5: AO Patent Plans
 Map 6: Archaeological Management Plans
 Map 8: Historic Topographics
 
The Parameters are:

| Display Name | Data Type    | Default                     |
|--------------|--------------|-----------------------------|
| Target       | Workspace    | Blank                       |
| Subject Property | Boolean  | False                       |
| gdbpath      | Folder       | Change this to point to your GDB folder e.g. `D:\Users\michael.johnson\Geodatabases\` |
| stylepath    | Folder       | Change this to point to your lyr folder e.g. `D:\Users\michael.johnson\GISData\` |
| output       | Folder       | Change this to point to your output folder e.g. `D:\Projects\2025-0XXX\Grapic Output` |
 
gdbpath should point to a folder containing:
- Indexes.gdb
- UofT_1954AerialPhotos.gdb
- Historic_Townships.gdb 
- Historic_Surveys.gdb 
- AO_PatentPlans.gdb 
- ArchaeologicalManagementPlans.gdb 
- Historic_Topographics.gdb
 
Indexes.gdb should contain:
- Historic_Townships_bbox
- Historic_Surveys_bbox
- AO_PatentPlans_bbox
- ArchaeologicalManagementPlans_bbox
- Historic_Topographics_bbox

UofT_1954AerialPhotos.gdb contains its own index

stylepath should contain the following layers:
- StudyArea.lyr
- RBG.lyr
- Ohn Waterbody.lyr
- Ohn Watercourse.lyr
- ORN_SEGMENT_WITH_ADDRESS_2021.lyr
 
The last three layers should source the data from the MNR
