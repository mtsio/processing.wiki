This page documents a list of ideas and how you can help contribute to the foundation's work on [Processing](http://processing.org), [p5.js](http://p5js.org), and [processing.py](http://py.processing.org).

For all of our projects, it's incredibly important that things are kept as simple and user-friendly as possible. Our work is not for developers, it's for people who are less familiar with code, and/or just want to get things done. We're far less interested in features to make the environments more powerful for advanced users than we are in features that make it easier to handle tasks that are common for a wide range of our audience.

In addition to this list, we are track specific bugs and enhancements via github issues:
* [Processing](https://github.com/processing/processing/issues)
* [Processing documentation](https://github.com/processing/processing-docs/issues)
* [p5.js](https://github.com/processing/p5.js/issues)
* [p5.js documentation](https://github.com/processing/p5.js-website/issues)
* [processing.py](https://github.com/jdf/processing.py/issues)
* [processing.py documentation](https://github.com/kazimuth/processing-py-site/issues)

In particular, you might take a look through all of the [issues tagged enhancement](https://github.com/processing/processing/issues?labels=enhancement&page=1&state=open) as well as those [tagged help](https://github.com/processing/processing/issues?q=is%3Aopen+is%3Aissue+label%3Ahelp) in any of our repos.

## Welcome to GSOC 2015!

For our fifth year, Processing is a mentoring organization for GSOC. If you have an idea for a proposal, let us know by [engaging on the Processing forum](http://forum.processing.org/two/categories/summer-of-code-2015) and [submitting to GSOC](https://www.google-melange.com/gsoc/org2/google/gsoc2015/processing) (**Deadline: March 27 at 19:00 UTC**).  Anything is fair game and we're especially excited about this list below.  If you are looking for inspiration for your proposal, check out all of the ideas below.

### GSOC Key Links:
* [Application submission](https://www.google-melange.com/gsoc/org2/google/gsoc2015/processing).  First register for a student account at [google melange](https://www.google-melange.com/gsoc/homepage/google/gsoc2015).  (The deadline is March 27 at 19:00 UTC.)
* [Processing forum for proposal questions and discussion](http://forum.processing.org/two/categories/summer-of-code-2015)
* [GSOC FAQ](http://www.google-melange.com/gsoc/document/show/gsoc_program/google/gsoc2015/help_page#)
* [Application timeline](http://www.google-melange.com/gsoc/events/google/gsoc2015)
* [GSOC Student Guide](http://en.flossmanuals.net/GSoCstudentguide/)

### Previous year GSOC reports
To get a sense of the kinds of project we work on via GSOC, take a look at these reports.
* [GSOC 2014](http://shiffman.net/2014/11/01/gsoc-2014/)
* [GSOC 2013](http://shiffman.net/2013/09/24/gsoc/)

## p5.js

* Over the past couple years, we have been developing [p5.js](http://p5js.org), a JavaScript library that starts with the original goal of Processing, to make coding accessible for artists, designers, educators, beginners, and reinterpets this for today's web. Using the original metaphor of a software sketchbook, p5.js has a full set of drawing functionality. However, you’re not limited to your drawing canvas, you can think of your whole browser page as your sketch! For this, p5.js has addon libraries that make it easy to interact with other HTML5 objects, including text, input, video, webcam, and sound. p5.js is a new interpretation, not an emulation or port, and it is in active development. The beta version of the library went live this past August, and since there has been much excitement and there is much to do!
     * Implementing the WebGL renderer and adding shader support (right now only canvas renderer is supported). The underlying structure for switching between renderers is pretty much there, but the WebGL drawing functions need to be implemented.
     * Adding SVG support: create a system to create, load, and manipulate SVG files in p5.js. (See this [issue](https://github.com/lmccart/p5.js/issues/458) for more info.)
     * Developing the [p5.sound.js](https://github.com/therewasaguy/p5.sound) library further. See the [todo list](https://github.com/therewasaguy/p5.js-sound/blob/master/todo.md) and [issues list](https://github.com/therewasaguy/p5.sound) for ideas.
     * Creating an addon for other functionality that could be integrated with p5.js. Serial, OSC? Local storage, database?
     * We are currently in the process of building an IDE, both browser-based and standalone versions. You can read the current info about it [here](https://github.com/processing/p5.js-editor). If you are interested in working on this, or dreaming up new features for it, we'd love to hear. See the [future plans](https://github.com/processing/p5.js-editor#future-plans) section and the [issues list](https://github.com/processing/p5.js-editor/issues) for ideas.
     * Adding and improving p5.js documentation and examples.
     * Fixing [bugs](https://github.com/processing/p5.js/issues)!
     * Extending the [file I/O](https://github.com/processing/p5.js/issues/40) capabilities of p5.js and thinking about [data objects](https://github.com/processing/p5.js/issues/422).
     * Thinking about community, outreach, and diversity. How can we make contributing and using p5.js more friendly and inclusive? The goal of this project would be to focus on these aspects of p5.js and setup some structure to keep making progress on this even after the summer ends.

## Python Mode
* [Python Mode for Processing](http://py.processing.org/) allows you to write Processing sketches using the Python programming language.  We are looking for help with [the implementation of Python Mode](https://github.com/jdf/processing.py) and [its documentation](https://github.com/kazimuth/processing-py-site).
* Python mode is not currently compatible with the 3.0x releases due to recent changes in `PApplet`. This is one major task we are looking for help with.

## Processing

### Libraries
* Is there something you think Processing should do, but it currently doesn't?  Processing can be extended through [libraries](http://processing.org/reference/libraries/) and we're always looking for contributions.  Instructions for building libraries are here on the [GitHub wiki](https://github.com/processing/processing/wiki).
* The libraries that allow Processing to communicate with the MS Kinect are out of date and in need of updating. This includes [openkinect](http://shiffman.net/p5/kinect/) and [simpleopenni](https://code.google.com/p/simple-openni/).
* Some useful 1.x libraries still have not been updated for Processing 2/3:
  * [MSAFluid](http://www.memo.tv/ofxmsafluid/)
  * [toxiclibs](http://toxiclibs.org/)
  * [TUIO Client](http://www.tuio.org/?processing)
  * [SurfaceMapper](http://www.ixagon.se/surfacemapper/)
* Invent your own idea for a library!

### Tools for the Processing Development Environment (PDE)
* We've build a system that allows the PDE to be extended to enhance the action of programming. There's an [extensive list of potential tools](https://github.com/processing/processing/wiki/Tool-Ideas) on the Processing Wiki that are waiting to be programmed. Instructions for building tools are here on the [GitHub wiki](https://github.com/processing/processing/wiki/Tool-Overview).

### Video
* The video library for Processing uses an engine built on top of [GStreamer](http://gstreamer.freedesktop.org/). During [GSOC 2014](http://shiffman.net/2014/11/01/gsoc-2014/), [Roland Elek](https://github.com/octachoron) created a [system](https://github.com/octachoron/gir2java) to generate the Java bindings for GStreamer 1.x automatically from the [.gir](https://wiki.gnome.org/action/show/Projects/GObjectIntrospection) files. Although the major hurdle has been solved, some issues still need to be addressed (memory management, higher level API) in order to make the new bindings usable from Processing.  
* As a entirely different direction of work, we could look into alternative low-level libraries for video playback and capture, ideally lighter than GStreamer. Some options that appear to be actively developed right now: [Webcam capture](http://webcam-capture.sarxos.pl/), [jlibav](https://code.google.com/p/jlibav/), the FFmpeg components in [JavaCV](https://code.google.com/p/javacv/) and its capture modules (libdc1394, FLYCapture, etc.)
* The two previous items are quite ambitious in their scope (updating to gstreamer 1.0, replacing the underlying video toolkit altogether), but there are plenty of smaller tasks/project ideas that are still very important:
  * We'd also like to support for as many capture devices as possible, this requires substantial amount of testing and could lead to write/improve gstreamer plugins for video capture. The wiki entry for the [Video Library](https://github.com/processing/processing/wiki/Video-Library) has some relevant information for capture plugins on OSX, specifically related to the issue of listing available capture devices which might be problematic given some changes in the gstreamer API in the 1.0 release.
  * The property-probe interface in gstreamer 0.10 that allowed to retrieve the list of available capture devices has been [removed in 1.0](https://bugzilla.gnome.org/show_bug.cgi?id=661348), but there is now [a replacement](https://bugzilla.gnome.org/show_bug.cgi?id=678402) that is already included in GStreamer 1.2. Making use of this new device discovery/listing API would require changes in the video library as well as in gstreamer-java.
  * Investigate ways of improving playback to allow for smoother scrubbing of a video. The Processing Forum contains some [discussion](http://forum.processing.org/topic/processing-2-0-video-new-api) about this issue.
  * From an [old GSoC 2012 thread](http://forum.processing.org/topic/gsoc-2012-processing-video), we could consider the following (relatively) simpler tasks: better error handling (showing descriptive warnings when there are no cameras available, or the selected framerate is not supported), clean-up the GStreamer plugins that are bundled with the video library from those that only support esoteric codecs and functionality that are not needed in Processing, and thus making the library smaller.
    
### OpenGL 
* The Shader API in Processing 3.0 will be complete (after implementing [#2963](https://github.com/processing/processing/issues/2963)), so this could be a good time to start compiling shader examples and effects in a centralized location. Also, an advanced shader tutorial following the introductory one [here](http://processing.org/tutorials/pshader/) is also needed.
* Right now, editing of GLSL shaders is not supported by the PDE. An external tool allowing to code shaders side by side with the sketch code could be very useful.
* Working in collaboration with the p5.js team to implement the shader API in a webGL renderer for p5, that ideally can share GLSL shaders seamlessly between Processing 3 and p5.js
* Visual quality fine-tuning: although the OpenGL renderer primary aim is performance rather than quality, work has been done in Processing 3.0 to make the output of P2D and P3D as good as possible - within the constrains of OpenGL - and specially when comparing P2D with the default renderer (JAVA2D). There are still several bugs related to visual quality that could be taken care of, for example: [#115](https://github.com/processing/processing/issues/115), [#1185](https://github.com/processing/processing/issues/1185), [#1997](https://github.com/processing/processing/issues/1997), [#2014](https://github.com/processing/processing/issues/2014), [#2018](https://github.com/processing/processing/issues/2018), [#2065](https://github.com/processing/processing/issues/2065).
* A library to do calculations on the GPU using the OpenCL API. This library could work in coordination with the OpenGL renderers to allow handling large particles systems, very complex dynamic meshes, etc. A prototype OpenCL library for an early Processing 2.0 alpha release, which implemented traer.physics solvers with OpenCL kernels, is available [here](https://code.google.com/p/clphysics/).

### Processing for Android
* Additional Libraries to extend support to mobile device APIs for networking, mapping, and reading sensor data. We'd like to start with simple examples for different features (as we've done in the most recent release), and as these are ironed out, make them into libraries. We are not looking for a monolithic library to support all types of sensors, but lots of small examples of how to use different features. These libraries are not intended to be comprehensive, but rather focus on simple ways of using devices.
* Video/Media library for Processing Android? This would probably wrap the [media engine](http://developer.android.com/reference/android/media/package-summary.html) and [player](http://developer.android.com/reference/android/media/MediaPlayer.html) already available in Android.
* Interface/back-end: In release 0194, the run/stop/cancel interface took a step backwards, as changes were made to get things working under the new 'mode' system. This needs some care. It involves staring at some difficult multi-threaded code that handles the build and run cycle, launching an emulator, making sure that an AVD is setup and installed, and so on. In addition, on Windows in particular, we aren't getting very helpful errors out of the ant build scripts. Some tinkering should improve the situation. All this is very important for Android development.

### Bugs
* Bug Exterminator: The software always has [issues](https://github.com/processing/processing/issues?direction=desc&sort=updated&state=open) to be dealt with.  In addition, there are [web site and reference issues](https://github.com/processing/processing-web/issues?state=open).  Contributions are always welcome!
* Bug Evaluator: Our [http://forum.processing.org/two/](forum) tends to fill up with reports of actual bugs, while the [issues](https://github.com/processing/processing/issues) list fills with nitpicks that aren't really bugs. Someone to deal with these things and assess the real situation would be huge.

### Smaller, Isolated Projects and Fixes

There are a number of smaller projects that could be handled by someone who doesn't necessarily want to dive all the way in to the code. These are isolated things that I've just never had the time to get around to. We track many of these with the [help label](https://github.com/processing/processing/issues?q=is%3Aopen+is%3Aissue+label%3Ahelp).  Here are a couple to point out here:
* Undo is not behaving properly ([issue 707](https://github.com/processing/processing/issues/707)). Also related is how sketches are being set modified: sometimes too aggressively, because some key events are coming through as text being typed when they're just modifiers like the alt key. Oh the embarrassment.
* We've encountered some difficulty supporting all the OS features for Apple retina displays.  We could use some help in tracking problems related retina displays and providing fixes. For example, see ~~[issue 2116](https://github.com/processing/processing/issues/2116) and~~ [issue 2117](https://github.com/processing/processing/issues/2117).