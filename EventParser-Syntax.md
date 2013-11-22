The text-parser supports a fairly distinct syntax. This document is intended to reflect the current state of the parser supported language.

General Text:
---

If you want normal, printed brackets (`[``]`), you must escape the brackets first. Unfortunately, because actionscript is annoying, you need to escape the backslashes *as well*.  

Therefore, to use a literal bracket in text, you must write ` \\\] ` or ` \\\[ `.

Any `[``]` immediately preceeded by a backslash will then be ignored by the parser.

~~Text is passed through a [markdown compatible](http://daringfireball.net/projects/markdown/basics) text-parser ([Showdown](https://gist.github.com/cstrahan/648771)) before being displayed.~~   
~~(Hopefully in the future, would require considerable text reformatting to introduce into the current codebase).~~  
Ok, all text that uses the scene-event-parser is parsed with a [markdown compatible](http://daringfireball.net/projects/markdown/basics) text-parser ([Showdown](https://github.com/herp-a-derp/Showdown.as)) now.


Parser Syntax:
----

### Control Flow ###

* Conditional statements:
  * Simple if statement:  
	`[if (condition) OUTPUT_IF_TRUE]`  
  * If-Else statement  
	`[if (condition) OUTPUT_IF_TRUE | OUTPUT_IF_FALSE]`  
	Note - Implicit else indicated by presence of the `|`

Conditional supported syntax and nouns to be written.

### PC/NPC Aspect access ###

* Querying simple PC stat nouns:  
	`[noun]`

	Currently supported `[noun]`s:  
	 * `armor`
	 * `armorname`
	 * `weapon`
	 * `weaponname`
	 * `name`
	 * `pg`	
	 * `asshole`
	 * `butthole`
	 * `hair`
	 * `face`
	 * `legs`
	 * `leg`
	 * `feet`
	 * `foot`
	 * `sack`
	 * `balls`
	 * `sheath`
	 * `chest`
	 * `fullchest`
	 * `hips`
	 * `butt`
	 * `ass`
	 * `nipple`
	 * `nipples`
	 * `tongue`
	 * `evade`
	 * `misdirection`
	 * `agility`
	 * `master`
	 * `master`
	 * `he`	
	 * `him`
	 * `his`
	 * `pussy`
	 * `vagina`
	 * `vag`
	 * `clit`
	 * `cock`
	 * `cocks`
	 * `eachcock`
	 * `onecock`
	 * `cockhead`
	 * `vagorass`
	 * `hairorfur`: Returns "hair" if the PC does not have fur, "fur" if the PC *does* have fur.




* Object aspect descriptions   

	`[object aspect]`  

	Gets the description of aspect "aspect" of object/NPC/PC "object"    
	Eventually, I want this to be able to use introspection to access class attributes directly.    
	Potentially even manipulate them, though I haven't thought that out much at the moment.  

	Currently supported `object`s:

	// PC
	 * `pc`		: singleArgConverters,  
	 Note that `[pc aspect]` is functionally identical to just `[aspect]`, where aspect is treated as any of the above supported `[noun]`s.
	
	// NPCs:  
	 * `rubi`  and  `arian`  
	supported aspects:
	
		 * `man`
		 * `ey`
		 * `em`
		 * `eir`
		 * `eirs`
		 * `emself`

	 * `Arian` specific

		 * `chest`
		 * `chestAdj`

	 * `Rubi`   specific
		 * `cock`
		 * `breasts`
	
	// PC Attributes:  
	 * `cock`  
	supported aspects:  

		 * `all`		  
		 * `each`		  
		 * `one`		  
		 * `largest`  
		 * `biggest`  
		 * `smallest`  
		 * `longest`  
		 * `shortest`  
		 * numeric Indices (1-*n*)  

	 * `cockhead`  
	supported aspects:  

		 * `biggest`  
		 * `largest`  
		 * `smallest`  
		 * `longest`  
		 * `shortest`  
		 * numeric Indices (1-*n*)  


> Gender Pronoun Weirdness:  
> PRONOUNS: The parser uses Elverson/Spivak Pronouns specifically to prevent the injection of implicit gender assumptions in characters written with non-specific genders.  
> http://en.wikipedia.org/wiki/Spivak_pronoun
>
> Cheat Table:
```
          | Subject    | Object       | Possessive Adjective | Possessive Pronoun | Reflexive         |
Agendered | ey laughs  | I hugged em  | eir heart warmed     | that is eirs       | ey loves emself   |
Masculine | he laughs  | I hugged him | his heart warmed     | that is his        | he loves himself  |
Feminine  | she laughs | I hugged her | her heart warmed     | that is hers       | she loves herself |
```

* Therefore, NPC gender access is via the syntax:  
	`[NPC_NAME ey/em/eir/eirs/emself]`  
	note that capitalization is automatically determined by the case of aspect.  
	`[object aspect]`  will return a lower case word, and   
	`[object Aspect]`  will return an Upper Case word.  


In Alpha release status:
----

### Event implementation within the parser ###

	`[screen (SCREEN_NAME) | screen text]`  
	// creates a new screen/page. 

	`[change_screen (SCREEN_NAME)| button_text]`  
	// Creates a button which jumps to SCREEN_NAME when clicked