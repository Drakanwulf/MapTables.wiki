# LibMaps
LibMaps is a standalone, library add-on that is used to dynamically create and/or update Maps information tables. Because it is a library add-on, it has been designed for use by developers rather than by users.

WARNING: You must be running ESO game code for the Wrathstone API (100026), or greater, for this add-on to function correctly.
## What It Is
LibMaps uses API functions to automatically create and maintain sets of Maps information tables to eliminate the rather tedious and time-consuming manual updates required by hard coded Maps reference tables. LibMaps creates its Maps tables every time the game adds new maps, deletes old maps and/or changes its APIVersion number; otherwise, every time the game loads it, LibMaps scans and updates the Maps tables retrieved from its saved variables file.

LibMaps uses relatively simple .lua modules to build the tables needed to support its API functions. This design approach allows the Libmaps support team and other developers to add additional tables and API functions as the game provides their information or as developers need the information.

"Standalone" means that LibMaps should not be embedded. Please load only one instance of LibMaps from the "/Addons" directory and use a "##DependsOn: LibMaps" directive in the manifest file for your add-on to instruct the game to verify that a LibMaps exists and is running before the game loads your add-on.

Do NOT embed a LibMaps folder within your add-on!
## What It Does
LibMaps uses game API functions to automatically create and maintain Maps information tables for each and every Map in the game. LibMaps uses the LibGPS2 global positioning add-on to determine what the top left x,y location coordinates should be for each and every map where the top left corner of every map starts at a theoretical 0,0 and the bottom right corner ends at a theoretical 1,1. LibGPS2 corrects the top left location coordinates by using a consistent, mathematically derived, scaling algorithm and LibPing map measurements to determine the actual x, y points.
* It creates new or updates existing Maps table entries by iterating through every Map index (e.g. 1 (Tamriel) through the current maximum number of Maps in the game by using the return value from the GetNumMaps() API Function.
* It creates new or updates existing LibMaps API tables for each Map index that the game returns table information for that the LibMaps API calls can use.
* It creates cross-reference tables between Map Indexes and Map Names, Map Names and Map Indexes, Map Indexes and Zone Identifiers, and it provides global location coordinates for the top left corner of every Map.
* It creates Map Index to Map Identifier and Map Identifier to Map Index cross-reference tables that the game does not provide currently. My guess is that these cross-references do not exist because of the inconsistencies between Map Indexes and Map Identifiers; although Map Indexes exist, there are no corresponding Map Identifiers for the "Tamriel" and "The Aurbis" map names.
 
LibMaps uses three criteria to determine when to create its Maps tables or when to update an existing set of tables.
1. If a saved variables file (.../SavedVariables/LibMaps.lua) exists that contains LibMaps table information for one of the NA, EU, or PTS megaservers, then the tables in that saved variables file will be used unless...
2. The value returned from the GetAPIVersion() API function must be equal to the apiVersion value in the saved variables file; if the values are not equal, LibMaps will create a new set of Maps tables for every Map index the game returns to it.
3. The value returned from the GetNumMaps() API function must be equal to the numMaps value in the saved variables file; if the values are not equal, LibMaps will create a new set of Maps tables for every Map index the game returns to it.

So, Maps tables are updated only when a saved variables file exists and its GetAPIVersion() and GetNumMaps() values equal the values returned by the current game API functions. Missing tables and/or table entries are created from the latest game values.
## History:
LibMaps has no ancestors. It is the result of our examining hardcoded table data, and the cooperation and assistance we received from the add-on authors who support the game. We would like to take this opportunity to thank them.
## API Functions:
### Definitions:
* MAJOR := Contains the "addonName" of this add-on enclosed in quotation marks.
* MINOR := Contains the AddOnVersion number for this add-on. 
_Note: This number must exist in the add-on code and it must be the same as the number in the AddOnVersion: directive in the manifest file._
### LibMaps:GetContentType( mapIndex: number )
Get the content type index for this map.
#### Input:
mapIndex: a value between 1 and n where n is the value returned from the GetNumMaps() API function.
#### Returns:
nil = no Map for this mapIndex or no valid content type index for this Map.
contentType = a numeric value representing an index into an ESO constants table of content types.
### LibMaps:GetMapIdByMapIndex( mapIndex: number )
Get the Map Identifier for this Map Index. _Note: All Map Identifiers have Map Indexes but not all Map Indexes have Map Identifiers. The "Tamriel" and "The Aurbis" maps are notorious for not being like the other maps._
#### Input:
mapId := a numeric value between 1 and n where n is the value returned from the GetCurrentMapId() API function.
#### Returns:
nil := no Map Index for this mapId.
mapIndex = a valid index into the game Maps tables. You can use this value for other game API functions.
### LibMaps:GetMapIndexByMapId( mapId: number )
Get the Map Index for this Map Identifier. _Note: All Map Identifiers have Map Indexes but not all Map Indexes have Map Identifiers._
#### Input:
mapId := a numeric value between 1 and n where n is the value returned from the GetCurrentMapId() API function.
#### Returns:
nil := no Map Index for this mapId.
mapIndex = a valid index into the game Maps tables. You can use this value for other game API functions.
### LibMaps:GetMapIndexByName( mapName: string )
Get the Map Index for this Map Name.
#### Input:
mapName: a string value containing the Map Name for which you want a mapIndex.
#### Returns:
nil = no Map for this mapName.
mapIndex = a valid index into the game Maps table. You can use this value for other game API functions.
### LibMaps:GetMapNamebyIndex( mapIndex: number )
Get the Map Name for this Map Index.
#### Input:
mapIndex: a value between 1 and n where n is the value returned from the GetNumMaps() API function.
#### Returns:
nil = no Map for this index or no valid map content type for this index.
return nameByIndex[mapIndex] or nil
### LibMaps:GetMapTopLeft( mapIndex: number )
Get the global x,y coordinates for the top left corner of this Map.
#### Input:
mapIndex: a value between 1 and n where n is the value returned from the GetNumMaps() API function.
#### Returns:
nil = no Map for this index or no valid map content type for this index.
return coordsByIndex[mapIndex][1] or nil, coordsByIndex[mapIndex][2] or nil
### LibMaps:GetMapType( mapIndex: number )
Get the map type index for this map.
#### Input:
mapIndex: a value between 1 and n where n is the value returned from the GetNumMaps() API function.
#### Returns:
nil := no Map for this index or no valid map type index for this Map.
mapType := a numeric value representing an index into an ESO constants table of map types.
### LibMaps:GetMapZoneId( mapIndex: number )
Get the equivalent Zone Identifier for this Map Index.
#### Input:
mapIndex: a value between 1 and n where n is the value returned from the GetNumMaps() API function.
#### Returns:
nil = no Map for this index or no valid map content type for this index.
return mapToZoneByIndex[mapIndex] or nil
## Dependencies:
* The AddonStub add-on to return a control entry or to create a control entry on its behalf.  Because LibMaps is a standalone library add-on, it has been coded to not allow older or duplicate versions of itself continue to execute.
* The LibGPS2 add-on to generate and return global x, y location coordinates for the Maps in its tables. The LibGPS2 add-on determines where the top left x,y location coordinates should be for each and every map by starting at a theoretical 0,0 and by ending at a theoretical 1,1 (the bottom right corner). LibGPS2 corrects the top left location coordinates by using a consistent, mathematically derived, scaling algorithm and LibPing map measurements to determine where the actual x, y points should be on each Map (or something like that).
## Examples
This code snippet illustrates the interactions between AddonStub, LibMaps and the resultant LibMaps error messages.
```
--[[--------------------------------------------------------------------------------------------------------------------------------
Same variables for AddonStub as for LibStub except MINOR must match the AddOnVersion number in the manifest.
----------------------------------------------------------------------------------------------------------------------------------]]
local MAJOR, MINOR = "LibMaps", 100

--[[--------------------------------------------------------------------------------------------------------------------------------
Bootstrap code to either load or update this add-on.
----------------------------------------------------------------------------------------------------------------------------------]]
local addon, version
addon, version = AddonStub:Get( MAJOR )
if addon then
	assert( version < MINOR, "LibMaps: Add-on is already loaded. Do NOT load LibMaps multiple times!" )
end

addon, version = AddonStub:New( MAJOR, MINOR )
assert( addon, "LibMaps: AddonStub failed to create a control entry!" )
--[[--------------------------------------------------------------------------------------------------------------------------------
... And LibMaps initialization continues on from here...
----------------------------------------------------------------------------------------------------------------------------------]]
```
