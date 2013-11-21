_If you just want to compile the game, go to the bottom section, **Building CoC**_

# Overview
The UI, what we leet coderzers like to refer to as _The View_, is stored in a separate FLA from CoC proper.  While this may seem overwrought for such an unassuming game as CoC, having the UI code and assets separate from the main game code means that, theoretically, anyone can contribute directly and that only people who want to push buttons around or change the color of the arrows have to pay Adobe for the privilege to do so.

## Files
All of the UI code and assets are contained in the _lib_ folder.  Inside that lib folder are a _bin_ folder, a _fla_ folder, and a _src_ folder.
* The _bin_ folder contains any SWCs that then get referenced by the main program.
* The _fla_ folder has any FLAs that get compiled into SWCs in the _bin_ folder.
* The _src_ folder contains all the AS class files that are used by FLAs.

Currently, there is only one FLA: MainView.fla.

# Editing the UI
> _Do not use Ctrl-Enter/Cmd-Enter to publish MainView.fla.  Instead, in the menus, go to `File > Publish`._

As of writing, MainView.fla is almost just a resave of the original CoC.fla.  Almost.  There is one key difference: All of the stuff that used to be just on the stage is now inside of a movieclip which is on the stage.  Inside that movieclip is all of the buttons and textfields you've come to know and ... acknowledge the existence of.

Once you've finished editing MainView, probably to nudge the text fields around, you tell Flash to publish, and Flash will build a new SWC.  _Do not use Ctrl-Enter/Cmd-Enter.  Instead, in the menus, go to `File > Publish`._  Be sure to commit your changes to both the FLA _and_ the SWC to Git, naturally with a message stating what you did.  To then see the changes in CoC proper, you rebuild CoC using the instructions in the section **Building CoC**.  The CoC FLA itself won't have any changes made to it, though.

# Building CoC
* **Building in Flash CC/CS** - Open CoC.fla, hit Publish.
* **Building in Flash Builder** - Open the project, which here is the repo dir, and tell it to Build.
* **Building in FlashDevelop** - Same as Flash Builder.

CoC can still be compiled in pretty much the same way.  The only difference is that CoC.fla is empty, and instead points to ./lib/bin as a Library Folder, and it pulls in the UI in the form of MainView from the MainView.swc file.  However, if you prefer a pure AS approach, you can use Flash Builder.  Or if you're poor, or just don't like Eclipse, you can use FlashDevelop.  (Unless you're on a Mac, then you're just SOL.)  Project files for both of those IDEs exist and work.

## Building CoC on the Command Line
I haven't yet tested this, but it should be possible.  Theoretically you should need to do just this:
* 1. Ensure you have a 32 bit JVM somewhere.  The Flex SDK requires it.
* 2. Download and install somewhere the Flex SDK from Adobe.  This is a free beer download.  (If you use FlashDelevop, you probably already have the Flex SDK downloaded.)
* 3. Build the app with the appropriate settings.  (Need to find out what these would be, or what project file you could use if that's a thing.)