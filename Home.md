Welcome to the Corruption-of-Champions wiki!

Check out the IRC channel on irc.rizon.net, #CoC-dev for fast (maybe) help and feedback with issues.

[Link to web-based chat.](https://qchat.rizon.net/?nick=HelpSeeker&channels=CoC-dev)

## Parser Syntax:
[[EventParser-Syntax]]

[[Scene Parser Syntax]]

## Roadmap for planned changes
[[Planning Roadmap]]

## List of Image IDs
The list of supported image names are listed [[here.|Currently-Added-Image-IDs]]

## List of Flags
The list of all the flags currently in the game are listed [[here.|List-of-Flags-and-Descriptions]]

## FAQ

### I want to play the *absolutely latest* version of CoC

You can do that! We have the technology!

The latest builds are available at https://github.com/herp-a-derp/CoC-Alpha  
Note that there are two `CoC-{numbers}-ALPHA-{more numbers}` files. One is a `.apk` file, which is a version of the game for android devices. The other is a plain `.swf`, which is for browsers, desktop, etc... You will *almost* certainly want the `.swf` version.

Unfortunately, because github is lame, the filenames are truncated, so you need to mouse-over the links to determine which is which.

Once you've found the `swf` link, click it, and then hit "view raw" on the next page to download the game.

### I found a bug. How do I submit a proper bug-report?

See [how to write a great bug-report.](https://github.com/herp-a-derp/Corruption-of-Champions/wiki/How-to-write-a-great-bug-report)

### How do images work?
1. To use images in the game, you must have downloaded the SWF file.
2. Create a img folder in the same folder where the swf file is.
3. Name your files according to the [[Currently Added Image IDs page.|Currently-Added-Image-IDs]]
4. Enjoy images in your game!

### How do images work, technically?
Images are integrated into the game through the ImageManager class. How it works in the game is a call to the images.showImage() method. 

Including a new image into a scene is as easy as calling 
`outputText(images.showImage("[image key]", "[left|right alignment]"), false);`

_(image key)_ is the filename (without the extension!) of an image in the img/ folder. The files types supported and jpg and gif and png. If you have multiple images of the same name, the png is chosen above the gif, and the gif above the jpg. 
_(alignment)_ can be "left" or "right" and will determine if the image appears on the left hand side or right hand side of the textbox. Very handy for multiple image scenes.

Images are automatically scaled to fit into the text box, with the maximum height or width being 400px. If the image is larger than this, ImageManager will proportionally scale the image down so the largest dimension will be equal to 400px.

The AvailableImagesDict program is used to build the XML file of images that is used to load the images locations into the game. AvailableImagesDict scans the code, looking for mentions of the `outputText` code. It then creates the images.xml with the _(image key)_ as the ID. If is therefore essential that the image filenames are the same as the key used in the _(image key)_ above.
The source for the AvailableImagesDict program can be found in the devTools folder. **This tool is only necessary to run if you've added new images into the game using the above `outputText etc` code!**

### Why do images work like this?
Two reasons:  
1. The biggest reason is choice. People have very different ideas of how characters should appear. People envision characters with certain aspects that others might now see. This system allows people to choose the images they want to appear in the scenes.  
2. Permission issues. It would be an absolute pain to get the permission of artists for the amount of images that can be used in the game. We are looking for artists right now though to include in a "base pack" of images that will demonstrate how the system works. [Post here](http://forum.fenoxo.com/thread-7716.html) if this is you!