Welcome to the Corruption-of-Champions wiki!

Check out the IRC channel on irc.rizon.net, #CoC-dev for fast (maybe) help and feedback with issues.

[Link to web-based chat.](https://qchat.rizon.net/?nick=HelpSeeker&channels=CoC-dev)

## List of Image IDs
The list of supported image names are listed [[here.|Currently-Added-Image-IDs]]

## List of Flags
The list of all the flags currently in the game are listed [[here.|List-of-Flags-and-Descriptions]]

## FAQ
### How do images work?
Images are integrated into the game through the ImageManager class. How is works in the game is a call to the image.showImage() method. 

Including a new image into a scene is as easy as calling 
`outputText(images.showImage("(image key)", "(left|right alignment)"), false);`

_(image key)_ is the filename (without the extension!) of an image in the img/ folder. The files types supported and JPG and PNG.  
_(alignment)_ can be "left" or "right" and will determine if the image appears on the left hand side or right hand side of the textbox. Very handy for multiple image scenes.

Images are automatically scaled to fit into the text box, with the maximum height or width being 400px. If the image is larger than this, ImageManager will proportionally scale the image down so the largest dimension will be equal to 400px.

The XMLImageFileBuilder program is used to build the XML file of images that is used to load the images locations into the game. XMLImageFileBuilder scans the img/ folder and creates the images.xml file using the filename as the key. If is therefore essential that the image filenames are the same as the key used in the (image key) above.
The source for the XMLImageFileBuilder program can be found in the difProc folder.

### Why do images work like this?
Two reasons:  
1. The biggest reason is choice. People have very different ideas of how characters should appear. People envision characters with certain aspects that others might now see. This system allows people to choose the images they want to appear in the scenes.  
2. Permission issues. It would be an absolute pain to get the permission of artists for the amount of images that can be used in the game. We are looking for artists right now though to include in a "base pack" of images that will demonstrate how the system works. [Post here](http://forum.fenoxo.com/thread-7716.html) if this is you!