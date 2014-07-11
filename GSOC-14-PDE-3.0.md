# PDE GSOC

## Rough Schedule
* May 19 - June 1: PDE work in 2.x, 3.0 work in PDE X
* ~~June 5: shallow fork Github repo into processing3?~~
* June 5: split to 3.0, all work happens in 3.0 from now on
* June 6: first alpha release
 * PDE X as the default (called "Java")
 * old Java mode still available (called ??)
 * PApplet no longer subclasses Applet
 * PVector chaining
 * video as its own library
 * sound library swap
* June 23: GSOC Midterm
* July 7: beta code deadline
* July 14: Release 3.0 beta, make it the default download
* Aug 11: GSOC Final
* Aug ???: 3.0 release?

## Manindra / Dan
* PDE X Robustness
   * ~~Code completion doesn't always work for local variables [exp#68](https://github.com/processing/processing-experimental/issues/68)~~
   * ~~Memory management [exp#1](https://github.com/processing/processing-experimental/issues/1)~~
   * Breakpoints in classes [exp#47](https://github.com/processing/processing-experimental/issues/47)
       * Florian to help get in touch with Martin
   * ~~Matching offsets between PDE Code and Java code~~
       * Initial implementation complete. Now on the look out for related bugs.
       * Updated scroll to definition, show usage and refactoring implementations to use the new offset matching. Initial tests look good.
       * Precise error highlighting is here!
   * build instructions wiki for PDE X. no longer relevant when PDE X takes over?
   * 256 MB Heap Size -- Fry to do
* PDE Menu items prior to Alpha Release
   * ~~Separate Debug Menu for Debugger related items. Shall remain hidden on first start up. [exp #71](https://github.com/processing/processing-experimental/issues/71)~~
   * ~~Move PDE X menu items into one of the default menus [exp #72](https://github.com/processing/processing-experimental/issues/72)~~
* Transition PDE X to 3.0 Alpha Release (June 15 target date)
   * ~~processing-experimental code base merged into processing~~
   * ~~Make PDE X the default mode for next alpha release~~
* Added option to disable auto code completion. It can be triggered manually by Ctrl(Cmd) + Space, via a Preference toggle.
* Better error messages
   * Dan to help in identifying the common error types, messages would be converted to something simpler and jargon free.
   * ~~Error message substitution implemented~~
   * Find and convert more messages

## Joel / Florian
* Small items
    * ~~list of open sketches in the menu (a la photoshop)~~ Merged: [2551](https://github.com/processing/processing/pull/2551)
    * ~~add present mode (fullscreen) background color to preferences window [69](https://github.com/processing/processing/issues/69)~~
      * Submitted Pull Request [2568](https://github.com/processing/processing/pull/2568)
    * ~~auto-save [2286](https://github.com/processing/processing/pull/2286)~~ Merged: [70](https://github.com/processing/processing-experimental/pull/70)
* Contribution Manager: add anything related to [this milestone](https://github.com/processing/processing/issues?milestone=1&state=open) please
    * contributions should be able to live in multiple categories [1970](https://github.com/processing/processing/issues/1970)
    * “starred” / “recommended” libraries
    * post last release date w/ each library in the manager and website [2498](https://github.com/processing/processing/issues/2498)
    * different lists for different versions of processing
    * examples manager needed for books, courses, workshops
    * modes can't be updated?
    * fail more gracefully if no internet connection [2426](https://github.com/processing/processing/issues/2426) or a proxy server is in use
    * Show installed/available versions of modes in modes list [2561](https://github.com/processing/processing/issues/2561)
    * go through existing tool contributions with Elie (are there outdated tools?)
    * Guidelines for modes [1656](https://github.com/processing/processing/issues/1656)
    * help / reference for contrib libraries [943](https://github.com/processing/processing/issues/943)

## Gal / Dan
* Tweak mode integration [exp#42](https://github.com/processing/processing-experimental/issues/42).
    * tweak mode has to be an option (not by default)
    * tweak mode will disable editor
    * tweak mode will merge into the repo after PDE X does
    * Interface process idea:
        * Turn on/off tweaking (in Toolbar or Menu)
        * All values that can be tweaked are highlighted
        * Individual numbers can be selected and tweaked
* Java2D PShape should work like P2D [1623](https://github.com/processing/processing/issues/1623)

## Text Editor
* Try [RTextArea](https://github.com/bobbylight/RSyntaxTextArea) maybe it's actually be worth it, will it fix code syntax highlighting, undo, etc problems?

## Preprocessor
* Antlr 4?
* using a processing keyword as a variable name gives unhelpful error message [93](https://github.com/processing/processing/issues/93)
* Functions reference for set() need to go to PImage or main set() reference by context
* Started a little collection of issues [here](https://github.com/processing/processing/issues?labels=preprocessor)
  
## Sketchbook
* Pattern Sketchbook after Examples window
   * The new Open menu is:
       * Open
       * Examples
       * Sketchbook
* Recent (as a list of most recent after a line)

## More PDE
* souped up version of the code folder called “libraries”
* code syntax highlighting (all goes to gray), also [1681](https://github.com/processing/processing/issues/1681)
* undo [707](https://github.com/processing/processing/issues/707)
* auto-format [364](https://github.com/processing/processing/issues/364), [2271](https://github.com/processing/processing/issues/2271)
* `return` keyword not treated as such when followed by a bracket 
[2099](https://github.com/processing/processing/issues/2099)
* IllegalArgumentException when clicking between editor windows
[2530](https://github.com/processing/processing/issues/2530)
* "String index out of range" error [1940](https://github.com/processing/processing/issues/1940)

## Internationlization
* Language stuff [2173](https://github.com/processing/processing/issues/2173)
* Internationalization [632](https://github.com/processing/processing/issues/632)

## Fantasy PDE X features (we likely won't get to these)
* Auto brackets/quotes closing [exp#60](https://github.com/processing/processing-experimental/issues/60)
* Tracing tool? [exp#56](https://github.com/processing/processing-experimental/issues/56)
* REPL in console [exp#55](https://github.com/processing/processing-experimental/issues/55)
* Line numbers

# Other GSOC

## Imil / Andres
* Command-line jarsign, no programmatic
* add device and sdk selector under Android menu in the PDE: code is in AndroidEditor.java, buildModeMenu() method
* Automatic SDK download: only the SDK default required by Processing (10 or anything newer we update to).
* Manifest editor is low priority

## Levente / Roland / Andres
* Solving low-level issues now
https://github.com/ochafik/nativelibs4java/issues/511
https://github.com/ochafik/nativelibs4java/issues/503
Olivier Chafik (JNAerator) is very happy to help, so we are optimistic about getting the low-level bindings working by the end of next week, following our original schedule. GObject will probably need some manual changes to add all the required API
* Use of JGIR/BridJ to regenerate gstreamer-java seems tricky, but Olivier is willing to help with this as well.
* Ultimately, the high-level gstreamer-java API won’t change much, so it should be fairly straightforward to 
* update the video library to use the new bindings.