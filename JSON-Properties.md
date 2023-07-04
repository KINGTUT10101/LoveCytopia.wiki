This page contains a list of all JSON attributes for each content type. However, keep in mind that some attributes may be ignored depending on certain factors (eg: the type of a tile).

### Tiles

Tiles include everything that can be built onto the map, like buildings, terrain, trees, roads, etc. These defaults are only 100% accurate for the generic “tile" type. Other types may use different default values (eg: “liquid” types will change the default values inside the “placedOn” object).

| Property | Description | Required | DataType | Default |
| --- | --- | --- | --- | --- |
| id | A unique identifier for the tile. | Yes | String |   |
| type | The tile's type. This will determine its in-game behavior. | Yes | String |   |
| name | The name of the tile. | No | String | filename |
| desc | A description of the tile. | No | String | filename |
| author | The person or group that made this tile. | No | String | “Unknown” |
| w | The width of the tile. | Yes | Int |   |
| h | The height of the tile. | Yes | Int |   |
| rotation | The number of rotation frames.  
Possible values include 0, 2, and 4. | No | Int | 0 |
| cost | The price of building the tile. | No | Int | 0 |
| frames | An array of image objects (see below). | Yes | Array |   |
| slopeFrames | An array of image objects that are used when the tile is built onto slopes. Only works for terrain and liquid tiles. | No | Array | Blank array |
| foundation | If true, the building will create foundations underneath itself if it is built on a slope. | No | Bool | True |
| validTerrain | An object containing a list of terrain tile IDs and/or tile types, which dictates what terrain this tile can be built on (see below). | No | Object | Object containing “type\_land: true” |
| tags | An array containing a list of tags that describe the tile. These tags will be used within the in-game searchbar. | No | Array | Blank array |
| style | The region that the building was inspired by (see below for possible values). | No | String | “all” |
| density | The population density of a building. Possible values are 1, 2, and 3, with 1 being the least dense. Only applies to RCI buildings that can appear in zones. | No | Int | 1 |
| effects | An object containing effect IDs and their corresponding values. The value is the power of the influence (ie: its radius). | No | Object | Blank object |
| menu | An object that will define how the tile appears in menus (see below). | No | Object | (See below) |
| load | If false, the game will not load this tile. | No | Bool | True |