# LibMaps
LibMaps is a standalone, library add-on that is used to dynamically create and/or update Maps information tables. Because it is a library add-on, it has been designed for use by developers rather than by users.

WARNING: You must be running ESO game code for the Wrathstone API (100026), or greater, for this add-on to function correctly.
## What It Is
LibMaps uses game API functions to create and maintain sets of Maps information tables; thus, it eliminates the rather tedious and time-consuming manual updates required by hard coded Maps reference tables. LibMaps creates its Maps tables dynamically every time its AddOnVersion number changes, it detects missing LibMaps tables, or, the game adds new maps, deletes old maps and/or the game changes its APIVersion number; otherwise, every time the game loads it, LibMaps scans and updates Maps table entries and reloads any missing Maps tables it retrieves from its saved variables file.

LibMaps uses modular .lua modules to build the tables it needs to support its API functions. This design approach allows the Libmaps support team and other developers to add additional tables and API functions as the game provides their information or as developers request the information.

"Standalone" means that LibMaps should not be embedded. Please load only one instance of LibMaps from the "/Addons" directory and use a "##DependsOn: LibMaps" directive in the manifest file for your add-on to instruct the game to verify that a LibMaps exists and is running before the game loads your add-on.

Do NOT embed a LibMaps folder within your add-on!
## What It Does
LibMaps uses Map Indexes and Map Identifiers to access its Maps tables just like the game does. In fact, most if not all of the LibMaps index and identifier values have the same values that the game uses. The difference is that LibMaps creates several index to identifier and identifier to index reference and cross-reference tables that the game API functions currently do not make visible to the add-on developer.
* A Map Index is the ordinal position of an entry in a game Maps table. Index values may change when the game APIVersion changes. Indexes are often used to reference maps when the game needs to place objects, markers, icons, and/or subdivisions (i.e. zones, subzones, etc.) at x,y location coordinates on a specific Map. "mapIndex" is the variable name LibMaps uses most often and the name is often shortened to "inx" or "mdx". 
* A Map Identifier is the ordinal position of an entry in a game Maps table. Identifier values do not change when the game APIVersion changes. Identifiers are often used to reference map content like textures, icons, widgets, or .dds files so the graphics engine can "draw" them on your monitor screen (See [Texture List](https://wiki.esoui.com/Texture_List) in the wiki). "mapId" is the variable name LibMaps uses most often and the name is often shortened to "id" or "mid".

Although Map Indexes and Map Identifiers appear to be interchangeable, they are not, because their purpose and usage differ and because they reference different tables for different reasons; however, what they have in common, for example, is where the Map Index (1) for the Tamriel map refers to data points on the Tamriel map, the Map Identifer (27) for the Tamriel map refers to the textures, icons, and .dds files for the Tamriel map. Think of it this way: identifiers reference tables that tell the game "what to draw"; indexes reference tables that tell the game "where to draw".

LibMaps uses game API functions to automatically create and maintain Maps information tables for each and every Map in the game. LibMaps uses the LibGPS2 global positioning add-on to determine what the global x,y location coordinates for the top left corner should be for each and every map.
* It creates new or updates existing Maps table entries by iterating through every Map index (e.g. 1 (Tamriel) through the current maximum number of Maps in the game (See the game GetNumMaps() API Function).
* It creates new or updates existing LibMaps tables for which the game API functions return information that the LibMaps API functions need.
* It creates Map Information and Map Location reference tables for every Map.
* It creates Map Index to Map Name and Map Name to Map Index reference tables.
* It creates a Map Index to Zone Identifier cross-reference table.
* It creates Map Identifier to Map Name and Map Name to Map Identifier reference tables that the game does not provide currently.
* It creates Map Index to Map Identifier and Map Identifier to Map Index cross-reference tables that the game does not provide currently.

LibMaps uses these criteria to determine when to create its Maps tables or when to update an existing set of tables.
1. If a saved variables file (.../SavedVariables/LibMaps.lua) exists that contains LibMaps table information for one of the NA, EU, or PTS megaservers, then the tables in that saved variables file will be used unless...
2. The value returned from the GetAPIVersion() API function is not be equal to the apiVersion value in the saved variables file; then, LibMaps will create a new set of Maps tables for every Map index the game returns to it.
3. The value returned from the GetNumMaps() API function is not equal to the numMaps value in the saved variables file; then, LibMaps will create a new set of Maps tables for every Map index the game returns to it.
4. The value in the Libmaps.manifest table is greater than the AddOnVersion value in the saved manifest file; then, LibMaps will create a new set of Maps tables for every Map index the game returns to it.
5. Any Maps table in the saved variables file is missing or is empty; then, LibMaps will create a new set of Maps tables for every Map index the game returns to it.
## What It Needs
* LibMaps depends on the AddonStub stub add-on to return a control entry or to create a control entry on LibMaps' behalf.  Because LibMaps is a standalone library add-on, it has been coded to not allow older or duplicate versions of itself to continue to execute.
* LibMaps depends on the LibStub(r5 version) standalone, stub add-on to start up the latest version of the LibGPS2 library add-on.
* LibMaps depends on the LibGPS2 add-on to generate and return global x, y location coordinates for the top left corner of each map according to its relative position within (or outside of) the Tamriel map.
## History:
LibMaps has no ancestors. It is the result of our examining hard coded table data and the cooperation and assistance we received from other add-on authors who support the game. We would like to take this opportunity to thank them for their 
kindness and their efforts to assist us.

Because the game does not guarantee that the ordinal table position of Map table entries accessed by a "Map Index" is static, the Map table entry that a LibMaps Map Index points to in this release may not be the same Map table entry that it pointed to in the previous release. This is the primary reason that static, hard coded Maps tables are such a time-consuming pain to maintain. To get around this problem, the game developers designed Maps tables whose ordinal table positions were assigned static values and named these values "Map Identifiers"; however, identifiers are not the same as, and do not interchange well with, indexes because identifiers differ from indexes in both usage and purpose. Eventually, the game developers made enough API information available to add-on developers to allow the development of this add-on.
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
