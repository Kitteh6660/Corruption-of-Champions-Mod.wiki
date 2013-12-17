We've added a number of conditional compilation flags that the Flex compiler now needs to have knowledge of during publication of the SWF file.

1. Open the CoC.FLA in FlashCC/CS6.
2. File -> Publish Settings
3. Press the cog icon next to "Profile: Default" and Duplicate the default profile. Call the new profile "Debug"
4. With "Debug" selected in the "Profile:" drop down, hit the spanner icon to the right of "Script: Actionscript 3.0"
5. Flip to the "Config constants" tab
6. Hid the "+" button
7. Add "CONFIG::debug" and "CONFIG::release"
8. Set the value of "CONFIG::debug" to true and "CONFIG::release" to false. Double-click to the right of the name part of the box.
9. Repeat 3 but for a profile named "Release".
10. Repeat step 5 through 7.
11. As step 8, but invert the true/false settings.
12. Save all dat shit.

![Publish settings window](http://i.imgur.com/oAaNHGw.png)

You can change the file name that's used for different release builds, but the UI won't update the value when you switch between profiles; it DOES work though. Open and close the publish settings window if you wanna make sure.

Now, when you're workin' on the game, use the "Debug" profile to build and test the game. When you're done and you want to push a build, switch over to the "Release" profile. It's a shitty method to do it, but hey, Flash is a piece of shit.
