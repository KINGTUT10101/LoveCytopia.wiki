This page describes the file structure of Love, Cytopia. It should help new contributors get acquainted with the game files and their functions. Files are **bolded**, folders are plain text, and descriptions are _italicized_.

*   assets
    *   audio
        *   _Contains music and sound effects._
    *   data
        *   _Contains JSON files and game settings._
    *   fonts
        *   _Contains all the game's fonts with their licenses._
    *   graphics
        *   _Contains all the game's graphical assets, such as logos, tiles, and buildings._
*   source
    *   content\_manager
        *   **cat.lua**
            *   _Handles categories that will appear within the build menu._
        *   **file.lua**
            *   _Handles content saving and loading._
            *   _It should be the last file that's required in the module._
        *   **init.lua**
            *   _Initializes the module and requires the other files within the folder._
        *   **script.lua**
            *   _Handles script files made by modders._
        *   **tile.lua**
            *   _Handles all the tile types, including terrain, residential, police, etc._
        *   **tool.lua**
            *   _Handles tools that can be used to interact with the in-game map._
        *   **util.lua**
            *   _Provides various content-related utilities._
    *   handlers
        *   _Contains many files that control the in-game behavior of the game's tile types._
        *   _Handlers also help verify and initialize tiles that are loaded from JSON._
        *   _Tile types include terrain, residential, police, etc._
        *   _The default handler is tile.lua._
    *   libraries
        *   [json](https://github.com/actboy168/json.lua/tree/master)
            *   _A small JSON library that supports JSONC._
            *   _It is used to save/load game content._
            *   _It had to be modified to work with Lua 5.1, since it uses local directories to require other files._
        *   [moonshine](https://github.com/vrld/moonshine)
            *   _Adds many screen effects that can be combined together._
        *   [**lovelyToasts.lua**](https://github.com/Loucee/Lovely-Toasts)
            *   _Allows the game to send the user brief toast messages._
            *   _This functionality is commonly found in Android apps._
        *   [**push.lua**](https://github.com/Ulydev/push)
            *   _Automatically scales the game's graphics to fit a custom resolution._
        *   [**requireExt.lua**](https://github.com/KINGTUT10101/LuaRequireExtended/tree/main)
            *   _Gives extra functionality to the require function._
            *   _Require can now pass parameters to files._
            *   _Files can also now return multiple values._
            *   _This is used in some of the game's own modules._
        *   **sceneMan.lua**
            *   _A basic scene/state manager that's used to keep functional parts of the game separate and organized._
            *   _The initial version of this was copied from Just Another Sand Game._
        *   [**shack.lua**](https://github.com/Ulydev/shack)
            *   _Adds screen shaking and screen rotation effects._
    *   map\_manager
        *   **act.lua**
            *   _Handles asynchronous map interaction, like spawning tiles onto the map._
        *   **data.lua**
            *   _Stores and manages raw map data and map-specific properties._
        *   **draw.lua**
            *   _Handles any map rendering logic._
            *   _Includes several constants that describe the pixel width, pixel height, and height factor of a 1x1 tile._
        *   **file.lua**
            *   _Handles map saving and loading._
        *   **init.lua**
            *   _Initializes the module and requires the other files within the folder._
        *   **update.lua**
            *   _Used to execute game ticks._
            *   _A game tick is a specific unit of time between map updates._
        *   **util.lua**
            *   _Provides various map-related utility functions._
    *   **camera.lua**
        *   _Controls the in-game camera and provides various camera-related utilities._
*   **main.lua**
    *   _The starting point for the game's execution._
    *   _Most of the initialization and file loading is done here._
*   **conf.lua**
    *   _Contains settings used by LOVE2D._
    *   _Some of these settings may be changed at runtime, so treat this like a set of default settings_.
*   **credits.txt**
    *   _Contains a list of contributors._
    *   _This should be updated after every major update, at the very least._
*   **README.md**
    *   _Contains info about the game that will be displayed on its GitHub page._
    *   _Try to keep the links up to date._