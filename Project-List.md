This page documents a list of projects and how you can help contribute to the project.

For all projects, it's incredibly important that things are kept as simple and user-friendly as possible. The PDE is not for developers, it's for people who are less familiar with code, and/or just want to get things done. We're far less interested in features to make the environment more powerful for advanced users than we are in features that make it easier to handle tasks that are common for a wide range of our audience.

In addition to this list, we are also tracking specific bugs and enhancements for Processing in the [github issues list](https://github.com/processing/processing/issues?state=open).  In particular, you might take a look through all of the [issues tagged enhancement](https://github.com/processing/processing/issues?labels=enhancement&page=1&state=open) as well as those [tagged help](https://github.com/processing/processing/issues?q=is%3Aopen+is%3Aissue+label%3Ahelp).

## GSOC 2015!

In 2015, Processing is applying again to be mentoring organization for GSOC. If you have an idea for a proposal, let us know by [engaging on the Processing forum](http://forum.processing.org/two/categories/summer-of-code-2015).  If we are accepted we'll add a link to where you can apply here. 
Anything is fair game and we're especially excited to hear about ideas for libraries, tools, and modes.  If you are looking for inspiration for your proposal, following are many ideas we're thinking about.

### GSOC Key Links:
* Application submission: pending acceptance
* [Processing forum for proposal questions and discussion](http://forum.processing.org/two/categories/summer-of-code-2015)
* [GSOC FAQ](http://www.google-melange.com/gsoc/document/show/gsoc_program/google/gsoc2015/help_page#)
* [Application timeline](http://www.google-melange.com/gsoc/events/google/gsoc2015)
* [GSOC Student Guide](http://en.flossmanuals.net/GSoCstudentguide/)

### Previous year GSOC reports
To get a sense of the kinds of project we work on via GSOC, take a look at these reports.
* [GSOC 2014](http://shiffman.net/2014/11/01/gsoc-2014/)
* [GSOC 2013](http://shiffman.net/2013/09/24/gsoc/)

### p5.js

* Over the past couple years, we have been developing [p5.js](http://p5js.org), a JavaScript library that starts with the original goal of Processing, to make coding accessible for artists, designers, educators, beginners, and reinterpets this for today's web. Using the original metaphor of a software sketchbook, p5.js has a full set of drawing functionality. However, you’re not limited to your drawing canvas, you can think of your whole browser page as your sketch! For this, p5.js has addon libraries that make it easy to interact with other HTML5 objects, including text, input, video, webcam, and sound. p5.js is a new interpretation, not an emulation or port, and it is in active development. The beta version of the library went live this past August, and since there has been much excitement and there is much to do!

     * Implementing the WebGL renderer and adding shader support (right now only canvas renderer is supported). The underlying structure for switching between renderers is pretty much there, but the WebGL drawing functions need to be implemented.
     * Adding SVG support: create a system to create, load, and manipulate SVG files in p5.js. (See this [issue](https://github.com/lmccart/p5.js/issues/458) for more info.)
     * We are currently in the process of building an IDE, both browser-based and standalone versions. You can read the current info about it [here](https://github.com/antiboredom/jside). If you are interested in working on this, or dreaming up new features for it, we'd love to hear.


### Libraries

* Is there something you think Processing should do, but it currently doesn't?  Processing can be extended through [libraries](http://processing.org/reference/libraries/) and we're always looking for contributions.  Instructions for building libraries are here on the [GitHub wiki](https://github.com/processing/processing/wiki).
* The libraries that allow Processing to communicate with the MS Kinect are out of date and in need of updating. This includes [openkinect](http://shiffman.net/p5/kinect/) and [https://code.google.com/p/simple-openni/](simpleopenni).
* Processing needs an Oculus Rift library! Someone has [already started one](http://forum.processing.org/two/discussion/2223/riftit-oculus-rift-for-processing), but says it's in pre-alpha and won't have time to update anytime soon. [ofxOculusRift](https://github.com/obviousjim/ofxOculusRift) has lots of features and could be a good starting point.
* Many useful 1.x libraries still have not been updated for Processing 2:
  * [Traer.Physics](http://murderandcreate.com/physics/)
  * [MSAFluid](http://www.memo.tv/ofxmsafluid/)
  * [toxiclibs](http://toxiclibs.org/)
  * [UnzipIt](http://libraries.seltar.org/unzipit/)
  * ~~[gifAnimation](http://www.extrapixel.ch/processing/gifAnimation/)~~
  * [TUIO Client](http://www.tuio.org/?processing)
  * [SurfaceMapper](http://www.ixagon.se/surfacemapper/)
  * Invent your own idea for a library!

### Processing Development Environment (PDE)

* Tool Chest: We've build a system that allows the PDE to be extended to enhance the action of programming. There's an [extensive list of potential tools](http://wiki.processing.org/w/Create_Tools) on the Processing Wiki that are waiting to be programmed. Instructions for building tools are here on the [GitHub wiki](https://github.com/processing/processing/wiki).
* Internationalization and localization: We need to do the i18n and l10n work for Processing and its GUI. We need something very, very simple on the i18n side so that it's easy to deal with in code, and easy for people to add new languages. Not terribly difficult work, but just needs to be handled in a way that doesn't change every instance of text in the source code into five lines of confusing mess.

### Video
The video library for Processing 2.0 uses an engine built on top of [GStreamer](http://gstreamer.freedesktop.org/). The library is complete for 2.0 but there is always room for improvement:
* We could use help with updating the GStreamer binaries bundled with the video library to the 1.0 version. The ones currently in use correspond to the 0.10 series, which is [no longer maintained](http://lists.freedesktop.org/archives/gstreamer-announce/2013-March/000273.html). Furthermore, GStreamer 1.0 introduced [several improvements](http://tinyurl.com/pqok8t8), like embedded processors support, video decoding/encoding using GPUs, and capture using the [Rpi camera module](https://github.com/thaytan/gst-rpicamsrc). The GStreamer project has been releasing binary builds for [Windows](http://gstreamer.freedesktop.org/data/pkg/windows/) and [OSX](http://gstreamer.freedesktop.org/data/pkg/osx/) of the 1.x series, which could be useful in the update of the video library. However, in order to use GStreamer 1.x in Processing, we need to update the [gstreamer-java](https://code.google.com/p/gstreamer-java/) bindings since they are currently compatible only with GStreamer 0.10. There is ongoing discussion about re-writing the gstreamer-java bindings in order to support 1.x, check the [gstreamer-1.x-java](https://github.com/codeanticode/gstreamer-1.x-java) repo and [this thread](http://tinyurl.com/ot3lm9w) on the gstreamer-java Google Group.
* As a entirely different direction of work, we could look into alternative low-level libraries for video playback and capture, ideally lighter than GStreamer. Some options that appear to be actively developed right now: [Webcam capture](http://webcam-capture.sarxos.pl/), [jlibav](https://code.google.com/p/jlibav/), the FFmpeg components in [JavaCV](https://code.google.com/p/javacv/) and its capture modules (libdc1394, FLYCapture, etc.)
* The two previous items are quite ambitious in their scope (updating to gstreamer 1.0, replacing the underlying video toolkit altogether), but there are plenty of smaller tasks/project ideas that are still very important:
  * We'd also like to support for as many capture devices as possible, this requires substantial amount of testing and could lead to write/improve gstreamer plugins for video capture. The wiki entry for the [Video Library](https://github.com/processing/processing/wiki/Video-Library) has some relevant information for capture plugins on OSX, specifically related to the issue of listing available capture devices which might be problematic given some changes in the gstreamer API in the 1.0 release.
  * The property-probe interface in gstreamer 0.10 that allowed to retrieve the list of available capture devices has been [removed in 1.0](https://bugzilla.gnome.org/show_bug.cgi?id=661348), but there is now [a replacement](https://bugzilla.gnome.org/show_bug.cgi?id=678402) that is already included in GStreamer 1.2. Making use of this new device discovery/listing API would require changes in the video library as well as in gstreamer-java.
  * Investigate ways of improving playback to allow for smoother scrubbing of a video. The Processing Forum contains some [discussion](http://forum.processing.org/topic/processing-2-0-video-new-api) about this issue.
  * From an [old GSoC 2012 thread](http://forum.processing.org/topic/gsoc-2012-processing-video), we could consider the following (relatively) simpler tasks: better error handling (showing descriptive warnings when there are no cameras available, or the selected framerate is not supported), clean-up the GStreamer plugins that are bundled with the video library from those that only support esoteric codecs and functionality that are not needed in Processing, and thus making the library smaller.
    
### OpenGL 

* The Shader API in Processing 2.0 is completed (as of release 2.1.1), so this could be a good time to start compiling shader examples and effects in a centralized location. Also, an advanced shader tutorial following the introductory one [here](http://processing.org/tutorials/pshader/) is also needed.
* Right now, editing of GLSL shaders is not supported by the PDE. An external tool allowing to code shaders side by side with the sketch code could be very useful.
* Working in collaboration with the p5.js team to implement the shader API in a webGL renderer for p5, that ideally can share GLSL shaders seamlessly between Processing 2 and p5.js
* Visual quality fine-tuning: although the OpenGL renderer primary aim is performance rather than quality, work has been done in Processing 2.0 to make the output of P2D and P3D as good as possible - within the constrains of OpenGL - and specially when comparing P2D with the default renderer (JAVA2D). There are still several bugs related to visual quality that could be taken care of, for example: [#115](https://github.com/processing/processing/issues/115), [#1185](https://github.com/processing/processing/issues/1185), [#1997](https://github.com/processing/processing/issues/1997), [#2014](https://github.com/processing/processing/issues/2014), [#2018](https://github.com/processing/processing/issues/2018), [#2065](https://github.com/processing/processing/issues/2065).
* There is a new core library begin developed called [GLW](https://github.com/processing/processing/tree/master/java/libraries/glw) that renders the sketch into a native OpenGL window. Besides improving performance notably on [OSX](https://github.com/processing/processing/issues/1089), this should allow using the OpenGL renderers (P2D, P3D) on the raspberry pi (because OpenGL output through AWT is not possible), but needs some work.
* A library to do calculations on the GPU using the OpenCL API. This library could work in coordination with the OpenGL renderers to allow handling large particles systems, very complex dynamic meshes, etc. A prototype OpenCL library for an early Processing 2.0 alpha release, which implemented traer.physics solvers with OpenCL kernels, is available [here](https://code.google.com/p/clphysics/).

### Processing for Android

* Additional Libraries to extend support to mobile device APIs for networking, mapping, and reading sensor data. We'd like to start with simple examples for different features (as we've done in the most recent release), and as these are ironed out, make them into libraries. We are not looking for a monolithic library to support all types of sensors, but lots of small examples of how to use different features. These libraries are not intended to be comprehensive, but rather focus on simple ways of using devices.
* Video/Media library for Processing Android? This would probably wrap the [media engine](http://developer.android.com/reference/android/media/package-summary.html) and [player](http://developer.android.com/reference/android/media/MediaPlayer.html) already available in Android.
* Interface/back-end: In release 0194, the run/stop/cancel interface took a step backwards, as changes were made to get things working under the new 'mode' system. This needs some care. It involves staring at some difficult multi-threaded code that handles the build and run cycle, launching an emulator, making sure that an AVD is setup and installed, and so on. In addition, on Windows in particular, we aren't getting very helpful errors out of the ant build scripts. Some tinkering should improve the situation. All this is very important for Android development.

### Bugs

* Bug Exterminator: The software always has [issues](https://github.com/processing/processing/issues?direction=desc&sort=updated&state=open) to be dealt with.  In addition, there are web site and reference [https://github.com/processing/processing-web/issues?state=open](issues).  Contributions are always welcome!
* Bug Evaluator: Our [http://forum.processing.org/two/](forum) tends to fill up with reports of actual bugs, while the [issues](https://github.com/processing/processing/issues) list fills with nitpicks that aren't really bugs. Someone to deal with these things and assess the real situation would be huge.

## Smaller, Isolated Projects and Fixes

There are a number of smaller projects that could be handled by someone who doesn't necessarily want to dive all the way in to the code. These are isolated things that I've just never had the time to get around to. Any help is appreciated!

### Most Important

* The Auto Format needs some love. A motivated person with a couple free hours could take care of a number of issues, including: [placement of else statements](https://github.com/processing/processing/issues/364), [extra indents](https://github.com/processing/processing/issues/1041), [switch blocks](https://github.com/processing/processing/issues/1042), better maintenance of cursor position, and being able to select a portion of code to be formatted. Someday we'll replace the entire editor, and with it, the formatter, but for now these simple fixes would be huge.
* Undo is not behaving properly ([issue 707](https://github.com/processing/processing/issues/707)). Also related is how sketches are being set modified: sometimes too aggressively, because some key events are coming through as text being typed when they're just modifiers like the alt key. Oh the embarrassment.
* We've encountered some difficulty supporting all the OS features for Apple retina displays.  We could use some help in tracking problems related retina displays and providing fixes. For example, see [issue 2116](https://github.com/processing/processing/issues/2116) and [issue 2117](https://github.com/processing/processing/issues/2117).

### Other Quickies

* Prepare a Debian package for the project. [Issue 114](https://github.com/processing/processing/issues/114) covers the attempts so far.
* ~~Wrap Jonathan Feinberg's awesome [Python](https://github.com/jdf/processing.py) version of Processing as a proper mode so that it can be run from inside the PDE instead of just the command line.~~ The Python Mode is available through the Mode Manager in the PDE.

## Projects in Progress

This section tracks projects that are undergoing development by members of the Processing community as well as students from Google Summer of Code 2012 and 2013.  While these projects have active interest and dedicated developers, please feel free to get in touch if you'd like to help out.

### PDE

* PDE X ([processing-experimental](https://github.com/processing/processing-experimental)) is an experimental Processing Mode which aims to bring advanced IDE features to the PDE. Initial work was started in 2012 in the form of two GSoC '12 projects: [XQMode](https://github.com/Manindra29/XQMode)(live error checker) and [Debug Mode](https://github.com/martinleopold/DebugMode)(Debugger). In GSoC 2013 these two projects were combined into a single mode and further work was done to introduce features such as intelligent code completion, refactoring, import suggestions and more. It is currently under development.

### Video

* <del>While there are many contributed libraries for computer vision (including a few for OpenCV), we would like to investigate the feasibility of a better-supported OpenCV library to give Processing built-in features such as face detection, blob detection, etc. At the moment, getting OpenCV to work is a tricky proposition due to cross-platform differences, build instructions, and 32- vs 64-bit problems. It should be possible to make a single library that covers OpenCV and a simple Processing layer to it, but that can be contained in a single library (requiring no additional installation steps), the way we've done with gstreamer.  **This is now under development and we are currently investigating the pros and cons of using [JavaCV](https://code.google.com/p/javacv/) vs the [new OpenCV desktop bindings for Java](http://www.willowgarage.com/blog/2013/02/19/opencv-now-supports-desktop-java)**.</del> The new [OpenCV-Processing library](https://github.com/atduskgreg/opencv-processing) by [Greg Borenstein](https://github.com/atduskgreg) is already usable and available through the Library Manager.

### User interface
* Someday, somewhere, Processing might include classes for user interface elements as a core library.  Martin Leopold created a new [Graphical User Interface Library](http://martinleopold.com/pui/) for GSOC 2013 and we're interested in continuing this work and further contributions.  