###Fake-Name/Herp-a-Derp
* Refactor out `doEvent.as` entirely
* Convert PC attributes to a proper, structured mechanism, so saving doesn't have to touch every element.


###Fenoxo's List:
* Code Uma, Loppe's mom.
* Code Izmael.
* Code Izumi.
* ????

###Gedan:
* Add control bindings to the options somewhere. Lefties need some lovin'. 

 >Fenoxo's Note: This would be really good. I've meant to do this for ages!
* Alternative to Low Standards mode: List potential requirements that have been failed? Toggle?

   >  (Note by fake-name: Seems more like an additional option, rather then an alternative.)

* Play around with a generic class structure for NPCs. (Longterm :V)
* Run some codecoverage tools to see if I can find a way to detect dead/isolated code that's never called/unreachable.  

   >  (Note by fake-name: Those exist for AS? Do want!)

* Investigate pushing the project to be AS3 based with SWC resources vs FLA based with as3 includes. (tldr, remove dependance on having an installed copy of flash to actually *compile* the game).  

   > (Note by fake-name: Amygdaloidnucleus is in the process of doing exactly this. See his fork: https://github.com/herp-a-derp/Corruption-of-Champions/tree/break-out-ui ). Have you two talked?
  
 > (Note from Fen: If you break my ability to use flash, Ima shank you.)

###Yoffy/Hoffledop:

* Continue to break out object types into classes to increase encapsulation, for ease of maintainability and extensibility. Currently moving Appearance.

* I'd like to break out the Creature types (body, hair etc) to the enum system. Fake-name and I will talk about this to find a good solution that works for saving. 

* Writing in images. Always more images.

###Amygdaloidnucleus/Amygdala:

* Test current break-out-ui build to make sure things haven't broken too much.

* Merge branch into master once everyone (Fenoxo) is satisfied with build process.
> (Note: Currently buildable with Flash CS/CC, Flash Builder, and FlashDevelop.)

----

Add your own:

More?