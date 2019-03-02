# LibMaps
LibMaps is a standalone, library add-on that is used to dynamically create and/or update Maps information tables. Because it is a library add-on, it has been designed for use by developers rather than by users.

WARNING: You must be running ESO game code for the Wrathstone API (100026), or greater, for this add-on to function correctly.
## What It Is
LibMaps uses API functions to automatically create and maintain sets of Maps information tables to eliminate the rather tedious and time-consuming manual updates required by hard coded Maps reference tables. LibMaps creates its Maps tables every time the game adds new maps, deletes old maps and/or changes its APIVersion number; otherwise, every time the game loads it, LibMaps scans and updates the Maps tables retrieved from its saved variables file.

LibMaps uses Map Indexes and Map Identifiers just like the game does. In fact, most if not all of the LibMaps index and identifier values are the same values that the game uses. The difference is that LibMaps creates several index to identifier and identifier to index reference and cross-reference tables that the game API functions currently do not make visible to the add-on developer.
* A Map Index is the ordinal position of an entry in a game Maps table. Its value is the same as the values in many LibMaps tables. Although is does not happen often, the Map entry an index points to can change when the game changes API versions. Indexes are often used to reference maps when the game needs to place objects, markers, icons, and/or subdivisions (i.e. zones, subzones, etc.) at x,y location coordinates on a specific map. "mapIndex" is the variable name LibMaps uses most often and the name is often shortened to "inx" or "mdx". 
* A Map Identifier is the ordinal position of an entry in a game Maps table. Its value is the same as the values in many LibMaps tables. However, identifiers differ from indexes in both usage and purpose. Identifiers point to the same Map and rarely, if ever, change when the game changes API versions. Identifiers are often used to reference map content like texture tables or .dds files so the graphics engine can "draw" them on your monitor screen (See the [Textures](https://wiki.esoui.com/Texture_List) in the wiki). "mapId" is the variable name LibMaps uses most often and the name is often shortened to "id" or "mid". 

LibMaps uses relatively simple .lua modules to build the tables needed to support its API functions. This design approach allows the Libmaps support team and other developers to add additional tables and API functions as the game provides their information or as developers need the information.

"Standalone" means that LibMaps should not be embedded. Please load only one instance of LibMaps from the "/Addons" directory and use a "##DependsOn: LibMaps" directive in the manifest file for your add-on to instruct the game to verify that a LibMaps exists and is running before the game loads your add-on.

Do NOT embed a LibMaps folder within your add-on!
## What It Does
LibMaps uses game API functions to automatically create and maintain Maps information tables for each and every Map in the game. LibMaps uses the LibGPS2 global positioning add-on to determine what the global x,y location coordinates for the top left corner should be for each and every map.
* It creates new or updates existing Maps table entries by iterating through every Map index (e.g. 1 (Tamriel) through the current maximum number of Maps in the game (See the GetNumMaps() API Function).
* It creates new or updates existing LibMaps tables for which the game's API functions return game information that the LibMaps API functions can use.
* It creates cross-reference tables between Map Indexes and Map Names, Map Names and Map Indexes, Map Indexes and Zone Identifiers, and it provides global location coordinates for the top left corner of every Map.
* It creates Map Identifier to Map Name and Map Name to Map Identifier tables that the game does not provide currently.
* It creates Map Index to Map Identifier and Map Identifier to Map Index cross-reference tables that the game does not provide currently.
LibMaps uses three criteria to determine when to create its Maps tables or when to update an existing set of tables.
1. If a saved variables file (.../SavedVariables/LibMaps.lua) exists that contains LibMaps table information for one of the NA, EU, or PTS megaservers, then the tables in that saved variables file will be used unless...
2. The value returned from the GetAPIVersion() API function must be equal to the apiVersion value in the saved variables file; if the values are not equal, LibMaps will create a new set of Maps tables for every Map index the game returns to it.
3. The value returned from the GetNumMaps() API function must be equal to the numMaps value in the saved variables file; if the values are not equal, LibMaps will create a new set of Maps tables for every Map index the game returns to it.

So, Maps tables are updated only when a saved variables file exists and its GetAPIVersion() and GetNumMaps() values equal the values returned by the current game API functions. Missing tables and/or table entries are created from the latest game values.
## What It Needs
* LibMaps depends on the AddonStub stub add-on to return a control entry or to create a control entry on LibMaps' behalf.  Because LibMaps is a standalone library add-on, it has been coded to not allow older or duplicate versions of itself to continue to execute.
* LibMaps depends on the LibStub(r5 version) standalone, stub add-on to start up the latest version of the LibGPS2 library add-on.
* LibMaps depends on the LibGPS2 add-on to generate and return global x, y location coordinates for the top left corner of each map according to its relative position within (or outside of) the Tamriel map.
## History:
LibMaps has no ancestors. It is the result of our examining hard coded table data and the cooperation and assistance we received from other add-on authors who support the game. We would like to take this opportunity to thank them for their kindness and their efforts to assist us.
## API Functions:
Be aware that because the game handles the "Tamriel" and "The Aurbis" maps differently than it does other maps, it is possible for the LibMaps API functions to return nil or zero (0) values because corresponding Map values do not exist or they default to zero (invalid) values; however, please remember that 0,0 are valid default values for the x,y location coordinates of the top left corner of any Map. For those reasons, I believe you will find that some Maps cross-reference table are missing entries for indexes (1) and (24) which are the Maps indexes for the "Tamriel" and "The Aurbis" maps. You will, however, find these indexes in the Map Indexes, Map Information, and Map Names tables because these tables do not cross-reference to anything else.
### Definitions:
* MAJOR := Contains "LibMaps", the addonName of this add-on enclosed in quotation marks.
* MINOR := Contains the AddOnVersion number for this add-on. 
_Note: This number must exist in the add-on code and it must be the same as the number in the AddOnVersion: directive in the manifest file._
### LibMaps:GetMapIdbyIndex( mapIndex: number )
#### Description:
Get the Map Identifier cross-reference for this Map Index.
#### Input:
mapIndex := A positive integer whose value ranges from 1 through the value returned by the GetNumMaps() API function.
#### Returns:
nil := There is no Map Identifier for the mapIndex you used. Check the value for 0,1,24, or > GetNumMaps() API function.

mapId = The Map Identifier for the Map Index.
### LibMaps:GetMapIndex( mapName: string )
#### Description:
Get the index of this Map
#### Input:
mapName := A string enclosed within quotation marks (") containing the name of the Map whose mapIndex you want to retrieve.
#### Returns:
nil := There is no Map Index for the mapName you used. Check the string for spelling, single quotes, and case.

mapIndex := The Map Index of the Map.
### LibMaps:GetMapIndexbyId( mapId: number )
#### Description:
Get the Map Index cross-reference for this Map Identifier
#### Input:
mapId := A positive integer whose value ranges from 1 through a value approximating that returned by the GetNumMaps() API function. There is no GetNumMapIds() API function documented within the game at present.
#### Returns:
nil := There is no Map Index for the mapId you used. Check the value for 0,1,24 or > GetNumMaps() API function.

mapIndex := The Map Index for the Map Identifier.
### LibMaps:GetMapInfo( mapIndex: number )
#### Description:
Get the map and content types for this map
#### Input:
mapIndex := A positive integer whose value ranges from 1 through the value returned by the GetNumMaps() API function.
#### Returns:
nil := There is no Map content for the mapIndex you used. Check the value for 0 or > GetNumMaps() API function.

mapType, contentType := Indices into game CONSTANTS tables defining the what kind of map this is and what kind of data this map contains (See the "ESOUIDocumentation.txt" file for the current APIVersion for more information).
### LibMaps:GetMapName( mapIndex: number )
#### Description:
Get the name of this Map
#### Input:
mapIndex := A positive integer whose value ranges from 1 through the value returned by the GetNumMaps() API function.
#### Returns:
nil := There is no mapName for the mapIndex you used. Check the value for 0 or > GetNumMaps() API function.

mapName := The name of the Map.
### LibMaps:GetMapTopLeft( mapIndex: number )
#### Description:
Get the global x,y coordinates for the top left corner of this Map
#### Input:
mapIndex := A positive integer whose value ranges from 1 through the value returned by the GetNumMaps() API function.
#### Returns:
nil := There are no location coordinates for the mapIndex you used. Check the value for 0 or > GetNumMaps() API function.

x, y := the location point values for this map. _Note that 0,0 return values indicate you probably have found a "Tamriel" or "The Aurbis" type of map._
### LibMaps:GetMapZoneId( mapIndex: number )
#### Description:
Get the Zone Identifier cross-reference for this Map
#### Input:
mapIndex := A positive integer whose value ranges from 1 through the value returned by the GetNumMaps() API function.
#### Returns:
nil := There is no Zone Identifier for the mapIndex you used. Check the value for 0,1,24, or > GetNumMaps() API function.

zoneId := The corresponding Zone Identifier for the Map.
## Examples
This code snippet illustrates the interactions between LibMaps, AddonStub, and the resultant LibMaps error messages.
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
These code snippets illustrate the interactions between LibMaps, LibStub(r5), LibGPS2, and the resultant LibMaps error messages.
```
--[[--------------------------------------------------------------------------------------------------------------------------------
Obtain a local link to "LibGPS2" and define a local measurements table for it to use.
----------------------------------------------------------------------------------------------------------------------------------]]
local GPS = LibStub:GetLibrary( "LibGPS2", SILENT )
assert( GPS, "LibMaps: LibStub refused to create a link to LibGPS2!" )

local measurement = {
	scaleX = 0,
	scaleY = 0,
	offsetX = 0,
	offsetY = 0,
	mapIndex = 0,
	zoneIndex = 0,
}
```
```
-- LibGPS2 cannot perform measurements before a player becomes active
EVENT_MANAGER:RegisterForEvent( MAJOR, EVENT_PLAYER_ACTIVATED,
	function( event, initial )
		EVENT_MANAGER:UnregisterForEvent( MAJOR, EVENT_PLAYER_ACTIVATED )
	end
)
assert( GPS:IsReady(), "LibMaps: LibGPS2 cannot function until a player is active!" )
```
