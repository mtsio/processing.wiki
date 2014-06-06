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
   * Memory management [exp#1](https://github.com/processing/processing-experimental/issues/1)
   * Breakpoints in classes [exp#47](https://github.com/processing/processing-experimental/issues/47)
   * ~~Matching offsets between PDE Code and Java code~~
      * Initial implementation complete. Now on the look out for related bugs.
   * build instructions wiki for PDE X. no longer relevant when PDE X takes over?
* PDE Menu items prior to Alpha Release
* Transition PDE X to 3.0 Alpha Release (June 1 target date)

## Joel / Florian
* Existing PDE Problems (Do these get fixed in 2.x or in PDE X at first?)
    * ~~list of open sketches in the menu (a la photoshop)~~
        * Submitted Pull Request [2551](https://github.com/processing/processing/pull/2551)
    * code syntax highlighting (all goes to gray), also [1681](https://github.com/processing/processing/issues/1681)
    * undo [707](https://github.com/processing/processing/issues/707)
    * auto-format [364](https://github.com/processing/processing/issues/364), [2271](https://github.com/processing/processing/issues/2271)
    * add present mode (fullscreen) background color to preferences window [69](https://github.com/processing/processing/issues/69), 
    * auto-save [2286](https://github.com/processing/processing/pull/2286)
* Contribution Manager
   * fail more gracefully if no internet connection [2426](https://github.com/processing/processing/issues/2426) or a proxy server is in use
   * Show installed/available versions of modes in modes list [2561](https://github.com/processing/processing/issues/2561)
   * go through existing tool contributions with Elie (are there outdated tools?)
   * manage example packages through contribution manager
   * Include dates for last update? [2498](https://github.com/processing/processing/issues/2498)
   * Guidelines for modes [1656](https://github.com/processing/processing/issues/1656)
   * help / reference for contrib libraries [943](https://github.com/processing/processing/issues/943)
* Pattern Sketchbook after Examples window
   * The new Open menu is:
       * Open
       * Examples
       * Sketchbook
* Recent (as a list of most recent after a line)
* Language stuff [2173](https://github.com/processing/processing/issues/2173)
* Internationalization [632](https://github.com/processing/processing/issues/632)

## Gal / Dan
* Java2D PShape should work like P2D [1623](https://github.com/processing/processing/issues/1623)
* Tweak mode integration [exp#42](https://github.com/processing/processing-experimental/issues/42).  Let's explore how much work this is, if it proves to be overly complicated or a distraction from core PDE 3.0 development, we would maybe table it for later.  But would be great to happen if we can.

## More PDE
* `return` keyword not treated as such when followed by a bracket 
[2099](https://github.com/processing/processing/issues/2099)
* IllegalArgumentException when clicking between editor windows
[2530](https://github.com/processing/processing/issues/2530)
* "String index out of range" error [1940](https://github.com/processing/processing/issues/1940)

## Other To do for Later in GSOC?

### Preprocessor
* using a processing keyword as a variable name gives unhelpful error message [93](https://github.com/processing/processing/issues/93)
* Functions reference for set() need to go to PImage or main set() reference by context

### Fantasy PDE X features (we likely won't get to these)
* Auto brackets/quotes closing [exp#60](https://github.com/processing/processing-experimental/issues/60)
* Tracing tool? [exp#56](https://github.com/processing/processing-experimental/issues/56)
* REPL in console [exp#55](https://github.com/processing/processing-experimental/issues/55)
* Line numbers

## June Meeting Discussion

* This has moved to a google doc