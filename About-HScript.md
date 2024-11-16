_ik this is already in the official modding docs but eh why not_

# What is HScript?
HScript is basically Haxe if it was an interpreted scripting language. Dynamically typed, but allows all Haxe expressions apart from type declarations. Polymod uses this language to provide custom functionality via scripts to be added to games, including Friday Night Funkin'. The game detects scripts, which being `.HXC` (not `.HX` lmfao, FNF uses Polymod's scripted classes lol), interprets them. and execute them to perform the custom stuff from them in-game. 

Well, mods ain't the only thing to use this stuff, even the game itself uses scripts for playing animations & cutscenes, do some crazy shit with stage props. and even add some cool custom gameplay in such a way that allows for faster iteration. Also helps to edit the code without fucking around with the source code.

HScript, again, is basically like Haxe, heck even has nearly identical syntax, and provides access to almost all of the classes and variables accesible in the game, however like any other thing, it has some notes and limitations which being:

## Limitations
- Enums are not actually supported. (Vs. Freya does give abstract enums support via a macro, however.)
- You can only have **one** variable declaration per `var`.
- While the parser **does** support optional types for both `var` and `function`, the interpreter just ignores them anyways. This meant you can simply access private variables, be careful by the way.
- A handful of classes are blacklisted, y'know just to prevent malicious scripts. (DISABLED IN VS. FREYA, still tho dont make malware through here srsly hwy would do that???)
- Each scripted class must have an unique name from every other scripted class. If your mod has like two scripted classes with the same name, or even if you got two mods with scripted classes using the same name, one of them will get skipped, resulting in pretty abnormal behavior.

## Other Notes


HScript is an interpreted scripting language used by Polymod to provide custom functionality to Friday Night Funkin'. The game detects scripts provided in .hxc files, interprets them, and executes them to perform custom functionality in-game.

Mods are not the only thing that utilizes this functionality; the base game itself uses scripts to play animations and cutscenes, manipulate stage props, and even add custom gameplay, in a manner that allows for faster iteration than would be possible without scripts.

HScript is extremely similar to Haxe, and provides access to almost all the variables and classes available in the game, with a few notes:

Each scripted class must have a unique name from every other scripted class. If your mod has two scripted classes with the same name, or even if two different mods have scripted classes of the same name, one copy will be completely suppressed, which can result in unexpected behavior.
Private variables are simply accessible, be careful what you mess with.
Certain classes are blacklisted, to help protect users against malicious scripts.
abstract enums (a Haxe language feature which provides values which act like an Enum, but are actually some other type like a String or Integer) are inaccessible. Check the code for the abstract enum you want to use and find the ACTUAL underlying value, and use that instead.
abstracts (a Haxe language feature which applies additional methods to an existing class) are inaccessible. You will have to find some workaround to interact with these values