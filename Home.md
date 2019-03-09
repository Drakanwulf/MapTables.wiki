# LibMaps
LibMaps is a standalone, library add-on that is used to dynamically create and/or update Maps information tables. Because it is a library add-on, it has been designed for use by developers rather than by users.

WARNING: You must be running ESO game code for the Wrathstone API (100026), or greater, for this add-on to function correctly.
## What It Is
Because the game does not guarantee that the ordinal table positions of Map table entries accessed by a "Map Index" are static, the Map table entry that a Map Index points to in this version may not be the same Map table entry that it pointed to in the previous version or that it will point to in the next version. This is the primary reason why hard coded Maps tables are such a time-consuming pain to maintain. To get around this problem, the game developers designed additional Maps tables whose ordinal table positions are static and named these indexes "Map Identifiers"; however, Map Identifiers are not the same as, and do not interchange well with, Map Indexes because identifiers differ from indexes in both usage and purpose.

Recently, however, the game developers have provided sufficient information via game API return values to make implementation of a LibMaps add-on feasible; thus, LibMaps uses these game API functions to create and maintain sets of Maps reference tables thereby eliminating the rather tedious and time-consuming manual updates required by hard coded Maps reference tables.

LibMaps creates its Maps tables dynamically every time the game changes its APIVersion number, or LibMaps changes its AddOnVersion number, or LibMaps detects missing or empty Maps tables, or the game adds new or deletes old maps; otherwise, every time the game loads it, LibMaps scans and updates Maps table entries and reloads any missing Maps tables it retrieves from its saved variables file.

LibMaps uses modular .lua modules to build the tables it needs to support its API functions. This design approach allows the support team and other developers to add additional tables and API functions as the game provides the information or as developers request the information.

"Standalone" means that LibMaps should not be embedded. Please load only one instance of LibMaps from the ".../Addons" directory and use a "##DependsOn: LibMaps" directive in the manifest file for your add-on to instruct the game to verify that a LibMaps exists and is running before the game loads your add-on.

Do NOT embed a LibMaps folder within your add-on!
## What It Does
LibMaps uses Map Indexes and Map Identifiers to access its Maps tables just like the game does. In fact, most if not all of the LibMaps index and identifier values have the same values the game uses. The difference is that LibMaps creates several index to identifier and identifier to index reference and cross-reference tables that are not visible to the add-on developer in the game version 100026 API functions.
* A Map Index is the ordinal position of an entry in a game Maps table. Index values can change when the game APIVersion changes. Indexes are often used to reference maps when the game needs to place objects, markers, icons, and/or subdivisions (i.e. zones, subzones, etc.) at x,y location coordinates on a specific Map. "mapIndex" is the variable name LibMaps uses most often and the name is often shortened to "inx" or "mdx". 
* A Map Identifier is the ordinal position of an entry in a game Maps table. Identifier values do not change when the game version changes. Identifiers are often used to reference map content like textures, icons, widgets, or .dds files so the graphics engine can "draw" them on your monitor (See [Texture List](https://wiki.esoui.com/Texture_List) in the ESOUI wiki). "mapId" is the variable name LibMaps uses most often and the name is often shortened to "id" or "mid".

Although Map Indexes and Map Identifiers may appear to be interchangeable, they are not because their purpose and usage differ and because they reference different tables for different reasons; however, what indexes and identifiers have in common, for example, is where the Map Index (1) for the Tamriel map refers to map data points, the Map Identifer (27) for the Tamriel map refers to the textures, icons, and .dds files for the Tamriel map. Think of it this way: identifiers reference tables that tell the game "what to draw"; indexes reference tables that tell the game "where to draw".

LibMaps determines when to create its Maps tables or when to update an existing set of tables based on these criteria; if a Saved Variables file (i.e. .../SavedVariables/LibMaps.lua) exists that contains LibMaps table information for this NA, EU, or PTS megaserver, then the tables in that Saved Variables file will be used unless...
1. The value returned from the GetAPIVersion() API function is not be equal to the apiVersion value in the Saved Variables file; then, LibMaps will create a new set of Maps tables for every Map index the game returns to it.
2. The addonVersion value in the Libmaps control entry (See the [AddonStub](https://github.com/Drakanwulf/AddonStub/wiki) wiki) is greater than the addonVersion value in the Saved Variables file; then, LibMaps will create a new set of Maps tables for every Map index the game returns to it.
3. The value returned from the GetNumMaps() API function is not equal to the numMaps value in the Saved Variables file; then, LibMaps will create a new set of Maps tables for every Map index the game returns to it.
4. Any Maps table in the Saved Variables file is missing or is empty; then, LibMaps will create a new set of Maps tables for every Map index the game returns to it.

LibMaps uses game API functions to automatically create and maintain Maps tables for each and every Map in the game:
* It creates new or updates existing Maps table entries by iterating through every Map index (e.g. 1 (Tamriel) through the current maximum number of Maps in the game (See the game GetNumMaps() API function).
* It creates new or updates existing LibMaps tables for which the game API functions return information that the LibMaps API 
functions need.
* It creates Map Information and Map Location reference tables for every Map.
* It creates Map Index to Map Name and Map Name to Map Index reference tables.
* It creates a Map Index to Zone Identifier cross-reference table.
* It creates Map Identifier to Map Name and Map Name to Map Identifier reference tables that the game does not provide currently.
* It creates Map Index to Map Identifier and Map Identifier to Map Index cross-reference tables that the game does not provide 
currently.
## What It Needs
* LibMaps needs AddonStub to return a control entry or to create a control entry on LibMaps' behalf.  Because LibMaps is a 
standalone library add-on, it has been coded to fail all older or duplicate versions of itself so they cannot continue to execute.
* LibMaps needs LibDebugLogger to log any error messages it generates from its "assert()" and "error()" .lua functions. You can find the log file(s) in your .../SavedVariables/LibDebugLogger.lua/... directory.
* LibMaps needs LibStub(r5 version) to start up the latest version of the LibGPS2 library add-on.
* LibMaps needs LibGPS2 to generate and return global x, y location coordinates for the top left corner of each map according to 
its relative position within (or outside of) the Tamriel map.
## History:
LibMaps has no ancestors. It is the result of our examining hard coded table data and the cooperation and assistance we received 
from other add-on authors who support the game. We would like to take this opportunity to thank them for their kindness and their 
efforts to assist us.
## API Functions:
LibMaps does not duplicate any game API functions; please use these game API functions:
* Game API functions that use Map Indexes
    * Line 10260: GetCyrodiilMapIndex()
    * Line 10263: GetImperialCityMapIndex()
    * Line 10272: GetMapNameByIndex(*luaindex* _mapIndex_)
    * Line 10377: GetAutoMapNavigationCommonZoomOutMapIndex()
* Game API functions that use Map Identifiers
    * Line 10306: GetMapNumTilesForMapId(*integer* _mapId_)
    * Line 10309: GetMapTileTextureForMapId(*integer* _mapId_, *luaindex* _tileIndex_)
* Game API functions for retrieving Map identifiers, indexes, and names from the current Map
    * Line 10254: GetCurrentMapId()
    * Line 10251: GetCurrentMapIndex()
    * Line 10312: GetMapName()
LibMaps uses the "SetMapToMapListIndex(*luaindex* _index_)" game API function to change current game Maps by their Map Indexes.

Be aware that because the game handles the "Tamriel" and "The Aurbis" maps differently than it does other maps, it is possible for LibMaps API functions to return nil or zero (0) values because corresponding Map values do not exist or they default to zero (invalid) values; however, please remember that 0,0 are valid defaults for the x,y location GPS coordinates of the top left corner of any Map. For those reasons, I believe you will find that some Maps cross-reference tables are missing entries for indexes (1) and (24) (i.e. the Maps indexes for the "Tamriel" and "The Aurbis" maps).
### Definitions:
* MAJOR := Contains "LibMaps", the addonName of this add-on enclosed in quotation marks.
* MINOR := Contains the AddOnVersion number for this add-on. _Note: This number must exist in the add-on code and it must be the same as the number in the AddOnVersion: directive in the manifest file._
### LibMaps:GetContentType( mapIndex: number )
#### Description:
Get the content type for this map. Content type defines what is in the Map.
#### Input:
mapIndex := A positive number between 1 and numMaps (the maximum number of Maps in the World)
#### Returns:
nil := No values to return.

contentType := an index into a CONSTANTS table of Map Content definitions.
### LibMaps:GetCoord( mapIndex: number )
#### Description:
Get the global x,y coordinates for this Map
#### Input:
mapIndex := A positive number between 1 and numMaps (the maximum number of Maps in the World)
#### Returns:
nil := No values to return.

number, number := The global x,y location coordinates of the top left corner of this Map's position inside (or outside) of the 
Tamriel map.
### LibMaps:GetIdByIndex( mapIndex: number )
#### Description:
Get the Map Identifier for this Map Index
#### Input:
mapIndex := A positive number between 1 and numMaps (the maximum number of Maps in the World)
#### Returns:
nil := No values to return.

mapId := A positive number whose values range between 1 and ?. There appears to be no visible maximum value for MapId.
### LibMaps:GetIdByName( mapName: string )
#### Description:
Get the Map Identifier for this Map Name
#### Input:
mapName := A string composed of case sensitive letters, numbers, and apostrophe characters (').
#### Returns:
nil := No values to return.

mapId := A positive number whose values range between 1 and ?. There appears to be no visible maximum value for MapId.
### LibMaps:GetIndexByName( mapName: string )
#### Description:
Get the Map Index for this Map Name
#### Input:
mapName := A string composed of case sensitive letters, numbers, and apostrophe characters (').
#### Returns:
nil := No values to return.

mapIndex := A positive number between 1 and numMaps (the maximum number of Maps in the World)
### LibMaps:GetIndexById( mapId: number )
#### Description:
Get the Map Index for this Map Identifier
#### Input:
mapId := A positive number whose values range between 1 and ?. There appears to be no visible maximum value for MapId.
#### Returns:
nil := No values to return.

mapIndex := A positive number between 1 and numMaps (the maximum number of Maps in the World)
### LibMaps:GetMapType( mapIndex: number )
#### Description:
Get the map type for this Map. A map type is how you verify that a game table entry is a Map, a Zone, a Subzone, or something else.
#### Input:
mapIndex := A positive number between 1 and numMaps (the maximum number of Maps in the World)
#### Returns:
nil := No values to return.

mapType := a numerical index into a CONSTANTS table that defines the type of map.
### LibMaps:GetNameById( mapId: number )
#### Description:
Get the Map Name for this Map Identifier
#### Input:
mapId := A positive number whose values range between 1 and ?. There appears to be no visible maximum value for MapId.
#### Returns:
nil := No values to return.

mapName := A string composed of case sensitive letters, numbers, and apostrophe characters (').
### LibMaps:GetZoneId( mapIndex: number )
#### Description:
Get the equivalent Zone Identifier for this Map
#### Input:
mapIndex := A positive number between 1 and numMaps (the maximum number of Maps in the World)
#### Returns:
nil := No values to return.

zoneId := A positive number whose values range between 1 and ?. There appears to be no visible maximum value for zoneId.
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
