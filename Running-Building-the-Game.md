Love, Cytopia is built upon the [LOVE2D framework](https://love2d.org/) version 11.4. Thus, running and packaging the game is incredibly easy (which was actually one of the motivations for remaking the original game). Technically, the game should work on any platform supported by LOVE2D (although the game's control scheme might complicate things). Check out the [README](https://github.com/KINGTUT10101/LoveCytopia#supported-platforms) to see what platforms the game officially supports.

### Running the Game

Love, Cytopia only requires two things to run: LOVE2D v11.4 and itself! It does not require contributors to download extra libraries or modules, since they are already packaged with the game.

##### Releases Section

The simplest way to run the game is to download the game from the [releases section](https://github.com/KINGTUT10101/LoveCytopia/releases).

##### Dragging the ZIP

If you'd like to “build” the game yourself, start by downloading the ZIP file from the main GitHub page:  
 

![image](https://github.com/KINGTUT10101/LoveCytopia/assets/45105509/fdd6b404-a99b-4287-a564-1e9a6397ef1d)

After that, you should extract the contents of the zip file into a folder. Next, you'll need to [download](https://love2d.org/) LOVE2D, install it on your PC, and find its installation folder.

![image](https://github.com/KINGTUT10101/LoveCytopia/assets/45105509/7932fab1-3b7b-4dd2-a35b-f0c1c78d052c)

Now navigate to the inside of the LoveCytopia-master folder. You should see another folder of the same name. Simply drag this folder onto "love.exe" in the LOVE2D installation folder and the game should start!

![image](https://github.com/KINGTUT10101/LoveCytopia/assets/45105509/54eae72a-3dfb-4b81-a7a3-1808eef30ed3)

##### Inside an IDE

*   Visual Studio Code
    *   [https://marketplace.visualstudio.com/items?itemName=pixelbyte-studios.pixelbyte-love2d](https://marketplace.visualstudio.com/items?itemName=pixelbyte-studios.pixelbyte-love2d)
*   Zerobrane Studio
    *   [https://sheepolution.com/learn/book/1#ZeroBrane%20Studio](https://sheepolution.com/learn/book/1#ZeroBrane%20Studio)
    *   [http://notebook.kulchenko.com/zerobrane/love2d-debugging](http://notebook.kulchenko.com/zerobrane/love2d-debugging)

### Packaging the Game

Love, Cytopia can be packaged for any platform that is supported by LOVE2D. Simply follow one of the processes outlined in this [wiki post](https://love2d.org/wiki/Game_Distribution), or use the online tool [LOVE Builder](https://2dengine.com/p/builder) instead.

### Recommended Tools

Technically, all you need to work on Love, Cytopia is a text editor and your trusty file manager. However, non-cavemen usually use apps to make their lives easier. It's recommended that you download at least one option from each list, but feel free to experiment!

##### Coding

The best tools for coding support lots of plug-ins and customization. Visual Studio Code (not to be confused with Visual Studio) offers tons of customization and add-ons, including many related to Lua and LOVE2D. Zerobrane Studio was made specifically for Lua, so definitely check it out if you like the language. Notepad++ is relatively lightweight, which is great if you want to do light coding or write JSON files.

*   [Visual Studio Code](https://code.visualstudio.com/)
    *   [https://marketplace.visualstudio.com/items?itemName=pixelbyte-studios.pixelbyte-love2d](https://marketplace.visualstudio.com/items?itemName=pixelbyte-studios.pixelbyte-love2d)
    *   [https://marketplace.visualstudio.com/items?itemName=sumneko.lua](https://marketplace.visualstudio.com/items?itemName=sumneko.lua)
    *   [https://marketplace.visualstudio.com/items?itemName=CodingJinxx.love2d-snippets&utm_source=VSCode.pro&utm_campaign=AhmadAwais](https://marketplace.visualstudio.com/items?itemName=CodingJinxx.love2d-snippets&utm_source=VSCode.pro&utm_campaign=AhmadAwais)
*   [Zerobrane Studio](https://studio.zerobrane.com/)
*   [Notepad++](https://notepad-plus-plus.org/)

##### Graphics

Although using almost any image editor to make pixel art is possible, dedicated pixel art apps usually offer a better experience. Pixel art editors are focused purely on pixel-art, which “trims the fat” that more general image editors would have. Regardless of what app you use, make sure it supports transparency (aka opacity). Without it, you will be unable to make clear backgrounds and shadows for tiles. For this reason, you can't use apps like MS Paint for making art for Love, Cytopia.

Aseprite is a great option that was built specifically for making pixel art on PC. However, it is not free, which may turn many users away. Paint.net and GIMP can also make pixel-art, although they are intended for regular image editing. There are also a few mobile apps included here for people who find touchscreens more intuitive to draw on. We used to recommend Pixly to Android users, but the app is no longer maintained and has picked up some nasty bugs over the years.

*   [Aseprite](https://www.aseprite.org/) (PC, Paid)
*   [Paint.net](https://www.getpaint.net/) (PC)
*   [GIMP](https://www.gimp.org/) (PC)
*   [Novix](https://play.google.com/store/apps/details?id=io.anuke.novix&hl=en_US&gl=US) (Android)
*   [Pixel Studio](https://play.google.com/store/apps/details?id=com.PixelStudio) (Android)