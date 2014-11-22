Having a problem? Hopefully the information on this page will help.

### I've found a bug!

*I know you're excited, but please avoid the urge to just e-mail us!*
especially sending mail to Ben or Casey directly. This includes sending
us "Private Messages" on the [Forum](http://forum.processing.org/) (we
have to ignore these, sorry). While you may prefer the privacy of a
personal message, it's much quicker for you to write to the forum, where
you'll find all sorts of helpful people who are also often at all hours
of the night. If you e-mail us directly, we'll either not respond or
just ask you to use the forum anyway.

*We spend a lot of our time helping people with Processing, so reading
and following these instructions means that you respect our time and
don't want to waste it.*

First, read through this page and maybe the [Supported
Platforms](Supported Platforms "wikilink") page too in case it's
something specific to your operating system (or your Java installation).

Second, search the [bug
database](https://github.com/processing/processing/issues?state=open) to
see if your problem has already been reported. Most often, this will
contain background on the problem, a workaround, or hopefully a bit
about its status. The bugs database is unfortunately incomplete so it
doesn't cover everything, but it will get better with time.

If you don't find your bug, enter it as a new bug in the database, this
will help us keep track of the issue.

When reporting please include information about

1.  the revision number (i.e. 1.5.1)
2.  the operating system you're using (Windows, Mac, Linux, etc.), and
    on what kind of hardware
3.  a copy of the smallest possible piece of code that will produce the
    error you're having trouble with
4.  details of the error, either the red spew that you see in the
    console, or the last few lines from the files stdout.txt or
    stderr.txt from the 'lib' folder.

For stranger errors during compile time, you can also look inside the
build folder which contains an intermediate (translated into Java)
version of your code. The build folder will be located inside a
temporary directory on your machine, probably /tmp/buildNNNN on Mac OS X
and Linux, or on Windows, in one of its many "TEMP" folders, inside a
buildNNNN folder (the Ns will be numbers or letters). The more details
you can post, the better, because it helps us figure out what's going
on. Useful things when reporting:

-   We want the minimum amount of code that will still replicate the
    bug. The worst that can happen is we get a report with a subject
    saying "problem!" along with a three page program. Sure, everyone
    likes a puzzle, but simpler code will receive a faster response.
-   Occasionally we may need you to pack up a copy of your sketch folder
    or something similar so that we can try and replicate the weirdness
    on our own machine. Rest assured, we have no interest in messing
    with your fancy creations or stealing your ideas. The Processing
    team is a pair of straight-laced boys who hail from the midwestern
    U.S. who were brought up better than that. And as we often lack
    enough time to build our own projects, we have even less time to
    spend figuring out other peoples' projects to rip them off.

### Processing won't start! Nothing (or something strange) happens when I click “Run”!

**All Platforms**

-   With the release of Processing 2+ we've seen more "Processing won't
    start!" issues. As of October 2013, we've only been able to verify
    this issue in relation to a Library, Tool, or Mode stopping
    Processing from starting up. Try the fix below as the first step. If
    that doesn't work, please look for help on the [Processing
    Forum](http://forum.processing.org). We've tested the releases and
    thousands of people are able to start Processing. We clearly want to
    fix this, so please engage in the Forum discussions. If you find
    that a specific Tool, Mode, or Library is the problem after
    following the steps below please write to the author of that
    extension.

-   Try moving or renaming your Sketchbook. Sometimes a Mode or Tool
    conflicts with opening Processing. This will disable all Modes and
    Tools and a new Sketchbook will be created in the default location.
    Once Processing is opening again, code can be moved back into the
    new Sketchbook.
    -   The sketchbook on Windows XP is Documents and Settings →
        username → Application Data → Processing.
    -   On Windows 7 (or Vista) it's Users → username → AppData →
        Roaming → Processing.
    -   For Mac OS X, it's Users → username → Library → Processing.

-   An alternate approach to moving or renaming the Sketchbook is to
    change the name of each Mode and Library inside the Sketchbook one
    at a time. When the name of the Mode or Library that is causing the
    issue is changed, Processing will start and you'll know where the
    issue is.

-   Errors inside code that is outside of setup() or draw() may just
    hang/freeze Processing. For instance, with this code, if "blah.vlw"
    is not in the "data" folder, it may just hang (and won't work in any
    case). Never use loadXxxx() methods outside setup() and draw().

``` {.processing}
PFont font = loadFont("blah.vlw");

void setup {
  // your awesome code
}
```

**Windows**

-   Try deleting your preferences file. On Windows XP this is located in
    Documents and Settings → username → Application Data → Processing →
    preferences.txt. On Windows 7 (or Vista), it's in Users → username →
    AppData → Roaming → Processing → preferences.txt. Sometimes a bad
    preferences file can prevent the application from running. If you've
    recently hand-edited preferences.txt, that's also a likely suspect.
    Only delete the preferences file when Processing is not running. And
    do not modify the preferences.txt file inside the Processing "lib"
    folder.

-   Next try running from a command prompt with the following:
    > .\\processing.exe --l4j-debug

    This will create a launch4j.log file which will describe what's
    happening during the startup. Then you can post on the discourse
    section of the site to inquire for help, or the bugs database if you
    think it's a bug.

-   An exceptionally large sketchbook folder (especially on a slower
    machine/disk) can sometimes cause startup problems. The launcher
    starts, but times out because it assumes something is broken (the
    Processing code is still indexing the sketchbook) and says there's a
    launch4j error.

-   If you're having trouble with P2D or P3D (which use OpenGL
    graphics), update your graphics drivers. This is almost always the
    cause of problems in P2D and P3D.

-   Try disabling any overly protective virus scanning software. It
    might be holding things up, especially when libraries have been
    imported.

**Mac OS X**

-   Make sure your version of OS X is supported. See the [Supported
    Platforms](Supported Platforms "wikilink") page for more
    information.

-   Open Console.app, found in Applications → Utilities → Console.app
    and see if there are any messages. If you don't know what they mean,
    post them to the [forum](http://forum.processing.org) where someone
    can help you out.

-   A very slow file menu can mean that you have too many sketches in
    your sketchbook. This is unfortunately not something we can fix
    because it's happening at the OS level. ([Isssue
    1202](http://code.google.com/p/processing/issues/detail?id=1202))

-   OpenGL sketches on Mac OS X will print an error message upon
    starting (or when changing the smooth level with
    *smooth()*/*noSmooth()*) that looks like:

`2012-03-27 16:25:12.317 java[5741:1707] invalid drawable''. `

This is [an issue with Apple's Java
plugin](http://lwjgl.org/forum/index.php?topic=4460.new) which seems to
have no effect.

-   As of a recent (2012) update, Apple's joyless Java implementation
    now reports

`java[15074] <Error>: CGContextGetCTM: invalid context 0x0`\
`java[15074] <Error>: CGContextSetBaseCTM: invalid context 0x0`

several times when using Processing, starting a sketch, etc. It appears
to be an Apple bug that arrived with a recent Java update or the OS X
10.7.4 update. This is not something that we can fix, and if your sketch
isn't working, it has nothing to do with these messages. Because this is
so frequently thought to be a Processing bug, or a source of anything
wrong in one's sketch, the messages will be hidden starting with
Processing 2.0 alpha 7.

-   Using developer pre-releases of Java from Apple or Oracle is
    strongly discouraged. These will usually cause problems and we can't
    possibly support them.

**Linux**

See the Linux section of [Supported
Platforms](Supported Platforms "wikilink") for additional notes.

### This used to work and now it doesn't

Read the [Changes](Changes "wikilink") section of the reference.

### Export Troubles

<!-- As of 2.0 alpha 7, we're starting to remove support for applets, in part
because of some of the issues below. See the
[Changes](Changes "wikilink") section for more details, and this section
will be removed soon.

Sketches (applets) often have trouble once exported that will cause
errors in a browser. -->

To figure out what your problem is, you should first check the Java (not
JavaScript!) console. On Windows, right-click the coffee cup at the
right of the task bar, and select "Open Console". On Mac OS X, go to
Applications → Utilities → Console.app and see what the last few error
messages were.

<!--

#### Flicker

Approaching 2011, Java support in most browsers (and on Mac OS X) went
into serious decline. Browser makers have been going backwards in their
support for Java applets, so high-framerate work like Processing has
become almost unusable in many cases. The result is a self-fulfilling
"Java sucks in the browser" argument. It's especially pronounced on
64-bit versions of browsers.

With the Processing 2.0 release, and Apple's most recent Java update,
we'll have some of these issues fixed, but we're really, really getting
screwed by the browser makers, most of whom hate Java applets and are
disinclined to make fixes. You can also see the issues in non-Processing
Java applets that use animations with a high framerate or a lot of
interactivity. (Lower framerate, non-continuous animations, and others
have less trouble.)

If you're experiencing flicker in your browser, look at some [older
examples](http://processing.org/exhibition/curated_page_1.html) of
Processing work that was completely flicker-free on machines that were
10x slower and underpowered. If those sketches work properly, and a more
recent sketch does not, please file a bug. Otherwise, it's something
that's quite out of our control.

#### Security Issues

Security issues are frequent went exporting to the web. Java applets
aren't allowed to do things like the following:

-   Applets cannot open or write to files on the local machine. So
    things like saveFrame() will cause an error when run from an applet.
    To read files, make sure that you use "Add File..." to add the file
    to your sketch (or place it in the data folder yourself) so that it
    will be included when exported. Then, only use functions like
    loadStrings(), loadImage(), openStream(), etc. to read data from
    your file.

-   Applets may not connect to servers other than the one from which
    they came. If you need to redirect things from another server, you
    can write a short script that will do it, understanding the possible
    security consequences for your own machine.

-   Applets are also not allowed to do things like capture video or
    audio. You don't want a malicious applet that turns on your webcam
    and starts sending things back to their server.
-->

#### Other Common Problems

-   Another common problem is placing images or files into the sketch
    folder by hand, rather than placing them in the data folder (or
    using "Add File..." to do so automatically). This will work from the
    PDE, but on export, the files won't be in included with your sketch
    because they're not in the data folder.

-   Watch out for issues with capitalization! Windows and Mac OS don't
    care about capitalization, so "blah.JPG" looks just the same as
    "blah.jpg". However, since most servers run on Unix, capitalization
    becomes a huge problem, because it must be exact. We've added some
    checks to try and catch this (at least for images) but they're not
    perfect. This can especially be a problem when the .JPG extension is
    not even visible (the default on Windows), so you don't know whether
    it's upper or lower case.

<!-- -   Your browser may be using an old version of an applet. Unfortunately
    it's often difficult to get your browser to flush its cache. You may
    need to quit all instances of the browser, use alt-reload (or ctrl
    or shift or option, who knows) to get the new version to show up. On
    Windows, clicking the Java coffee cup at the right of the task bar
    can bring up a control panel that will let you flush the Java cache
    too. This is different across all platforms, but if someone wants to
    write a good explanation for any platform they're familiar with,
    please post on the [forum](http://forum.processing.org/) area of the
    site and we'll add it to the FAQ.

#### Libraries

Some libraries simply don't work with the Web (at least not for now):

-   ~~You cannot use the OpenGL library from the Web.~~([Bug
    166](http://dev.processing.org/bugs/show_bug.cgi?id=166)) As of
    revision 0113, it's possible for applets that use the OPENGL
    renderer setting to run from the Web. As of the 2.0 alpha releases,
    JOGL support is very up and down, and it's not clear if the final
    version of 2.0 will support OpenGL applets or not.

-   ~~The video library (both Capture and Movie) cannot be used on the
    Web.~~ As of release 0115, it's possible to play back movies via the
    Web, however you still cannot capture video without a signed applet
    (see above).
-->

### Out Of Memory Errors (java.lang.OutOfMemoryError)

If you get a OutOfMemoryError while running your program, use the
Preferences window to increase the amount of available memory. Check the
box next to "Increase maximum available memory" and enter an amount.

Depending on your OS and available RAM, there are limits on how much
memory you can ask for.

32-bit operating systems and software are usually limited to addressing
somewhere around either 2GB and 4GB of RAM at a time. This means that
even if you have 8GB of RAM installed in your machine, you may only be
able to use shy of 2GB per application. Most Windows systems seem to be
limited to 2 or 3GB, while Mac OS X and Linux can usually access shy of
4GB. Upcoming 64-bit operating systems get around this restriction and
increase the amount of available memory significantly. However, even if
you're running a 64-bit OS like Mac OS 10.5, or a 64-bit Linux, a
combination of factors (version of Java, etc.) may mean that you're
still limited by the 32-bit boundary of 2GB or 4GB.

*Use this preference with caution,* because if you set the memory too
high, programs will no longer run in Processing. When you hit run,
you'll get error messages.

If this message appears after you hit Run, then you're trying to use
more memory than the machine has installed:

`Error occurred during initialization of VM`\
`Could not reserve enough space for object heap`

The following messages mean that you're trying to use more memory than
the Operating System allows (regardless of how much RAM you have):

`Invalid maximum heap size: -Xmx5000m`\
`Could not create the Java virtual machine.`

`Invalid maximum heap size: -Xmx5g`\
`The specified size exceeds the maximum representable size.`\
`Could not create the Java virtual machine.`

On Windows with 1G of RAM, the limit seems to be in the neighborhood of
1.5GB. Mac OS X and Linux seem to allow up to just shy of 4GB, depending
on how much RAM you have installed. Usually you can allocate almost 50%
more RAM than you have installed. i.e. for a machine with 1 GB of
physical memory, about 1.5GB is the maximum that can be used. Your
mileage will also vary with different versions of Java (1.3, 1.4, 1.5,
1.6...) and your operating system.

On the other hand, Java on Windows XP, for instance, cannot address more
than 2GB properly. So with OS and JVM overhead, the total possible
memory available is in the neighborhood of 1.5GB (no matter how much RAM
you have).

Unfortunately the memory limitations of Java set an upper bound that is
outside our control. If you're having trouble creating very large images
for this reason, you might look into the PDF or DXF libraries that are
included with Processing, or the contributed Illustrator or SVG vector
export libraries that can be found on the libraries page as another
alternative for creating large format images.

Memory is like any constraint found in other media, you simply need to
be more clever about how to deal with the limitations.

To check the amount of memory that's used so far, or how much is
available, use Java's Runtime object:

`// The amount of memory allocated so far (usually the -Xms setting)`\
`long allocated = Runtime.getRuntime().totalMemory();`

`// Free memory out of the amount allocated (value above minus used)`\
`long free = Runtime.getRuntime().freeMemory();`

`// The maximum amount of memory that can eventually be consumed`\
`// by this application. This is the value set by the Preferences`\
`// dialog box to increase the memory settings for an application.`\
`long maximum = Runtime.getRuntime().maxMemory();`

There are also some known bugs that eat memory that can be found in the
[bugs](http://dev.processing.org/bugs/) database.

### Why don't these Strings equal?

Comparing a string (quoted text) is different in Processing (Java) than
it is in ActionScript or some other languages, which often confuses
people. For instance, while this might make sense:

``` {.processing}
String[] lines = loadStrings("sometext.txt");
for (int i = 0; i < lines.length; i++) {
  if (lines[i] == "hello") { 
    println("hello found on line: " + i); // you'll never see this
  }
}
```

You'll never see the message, even if "hello" is in the list. This is
because a String is an object in Java, comparing them with == will only
compare whether the two things are pointing at the same memory, not
their actual contents. Instead, use equals() or one of the other String
methods (eg. equalsIgnoreCase):

``` {.processing}
String[] lines = loadStrings("sometext.txt");
for (int i = 0; i < lines.length; i++) {
  if (lines[i].equals("hello")) {
    println("hello found on line: " + i); // happiness
  }
}
```

"*But if I write the following code, it works!*"

``` {.processing}
final String HELLO = "Hello";
String hello = "Hello";
println(hello == HELLO);
```

That's because Java compiler detects two identical constant strings, so
it groups them together, and their references (memory location) are
identical. If you write instead:

``` {.processing}
final String HELLO = "Hello";
String hell = "Hell";
println(hell + "o" == HELLO);
```

It no longer works. Same for strings coming from an external source
(file, Internet, etc.).

### Why does 2 / 5 = 0 instead of 0.4?

The result of dividing two integers will always be another integer:

``` {.processing}
int a = 2;
int b = 5;
int result = a / b;
// result is zero
```

While somewhat confusing at first, this is later useful for more
advanced programming.

To get fractions, use a 'float' instead:

``` {.processing}
float a = 2.0;
float b = 5.0;
float result = a / b;
// 'result' will be 0.4
```

It is not enough to just divide two integers and set them to a float:

``` {.processing}
 float y = 2 / 5;
```

In this case, integer 2 is divided by 5, which is zero, and then zero is
assigned to a float. The number doesn't become a float until the left
hand side of the = sign. On the other hand, this:

``` {.processing}
float y = 2.0 / 5;
```

will work just fine. In this case, Java sees that 2.0 is a float, so it
also converts the 5 to a float so that they can be divided, which makes
it identical to:

``` {.processing}
float y = 2.0 / 5.0;
```

and because floats are being used on the right hand side, the result
will be a float, even before it gets to the left hand side.

### Number Trouble (NaN and Infinity)

NaN is shorthand for "Not a number", which means the result of a
calculation is undefined. This is caused by dividing 0.0 by 0.0 or
taking the square root of a negative number. Infinity is the result of a
calculation that is too large to be normally represented by a
floating-point number. It's commonly seen as the result of dividing a
number by 0.0. Its opposite value, -Infinity, is the result of dividing
a negative number by 0.0. These unexpected results are often hidden by
variables. Check the value of your variables with print() to search for
these and similar numerical problems.

### color(0, 0, 0, 0) is black

The reason this doesn't work is that color(0, 0, 0, 0) creates an int
that is simply '0'. Which means that fill(color(0, 0, 0, 0)) is the same
as fill(0), which is...black. This is a problem of 'color' not being a
real type, but just an int, plus the fact that we overload fill() to use
both int/color for a color, and also an int for a gray. Since this is
unlikely to be fixed anytime soon (if ever), there are multiple
workarounds that you can use:

-   use fill(0, 0, 0, 0)
-   fill(c, 0) where c = color(0, 0, 0);
-   color almostTransparent = color(0, 0, 0, 1);
-   color almostBlack = color(1, 1, 1, 0);

### Problems with Video

See the [Video Issues](Video Issues "wikilink") page

### Problems with the Serial Port

See the [Serial Issues](Serial Issues "wikilink") page

### Problems with OpenGL

See the [OpenGL Issues](OpenGL Issues "wikilink") page

### Common Issues (not bugs)

Things that are often perceived as bugs, but aren't actually 'broken'.

- Typing a semicolon after an `if()` statement and before its associated code block nullifies the `if()` statement! (Lesson learned: Be careful when placing semicolons!) For example, see the sample code below. The semicolon immediately following `if()` should *not* be present here, as it effectively closes the `if()` logic, so the code block beneath it will *always* run (regardless of whether or not `somethingAmazing` is `true` or `false`).

``` {.processing}
if (somethingAmazing == true);
{
  println("This happens, whether or not something is amazing.");
}
```

-   If you write informal code (some test lines, no setup()) and want to
    add a function (eg. `void foo() { println("Foo"); }`) you will get
    an error: *unexpected token: void*. You need to wrap your lines of
    code (not the functions!) in setup(). Technically, that's because if
    your code has no setup() method, Processing will wrap it in a
    generated setup(). But Java doesn't allow nested methods, hence the
    error.

-   If your code has methods (it's not just in static mode) or needs to
    run over time, it must have a draw() method, otherwise nothing will
    happen. For instance, without a draw(), this code will stop after
    the setup() method:

``` {.processing}
void setup() {
  size(400, 400);
}
 
void keyPressed() {
  println(key);
}
  
```

-   An UnsupportedClassVersionError means that you're using code that
    was compiled for a later version of Java than is supported by
    Processing. As of the 2.0 releases, Processing supports Java 1.6. A
    message like

`java.lang.UnsupportedClassVersionError: (Unsupported major.minor version 51.0)`

means that the code was compiled for Java 1.7, which is not currently
used with Processing.

-   Any code that accesses the pixels[] array should be placed inside
    loadPixels() and updatePixels(). This can be confusing because it
    was not required in older code, i.e. with some alpha/beta releases
    in the 1.0 series. A complete description can be found in the
    reference for the
    [pixels](http://processing.org/reference/pixels.html) array.

-   Unless you know what you're doing, *you should not have a method in
    your sketch that's called run()* (with no parameters, at least).
    This will break your sketch. Unfortunately, we can't explicitly
    disallow it, because some advanced programmers may need to write
    their own run().

-   *Why doesn't saveFrame (or saveStrings or saveBytes) write things to
    the data folder?* All saveXxxx() functions use the path to the
    sketch folder, rather than its data folder. Once exported, the data
    folder will be found inside the jar file of the exported application
    or applet. In this case, it's not possible to save data into the jar
    file, because it will often be running from a server, or marked
    in-use if running from a local file system. With this in mind,
    saving to the data path doesn't make sense anyway. If you know
    you're running locally, and want to save to the data folder, use
    `saveXxxx("data/blah.dat")`.

-   Objects with alpha (lines or shapes with an alpha fill or stroke,
    images with alpha, all fonts) are displayed in P3D and OpenGL based
    on their drawing order. This creates some annoying effects like
    making things opaque if they're drawn out of order with objects
    above or beneath them. This is simply how most 3D rendering works,
    but is something that we'd like to hide from users in the future. As
    of revision 0114, the situation can be improved by adding
    `hint(ENABLE_DEPTH_SORT)` to setup(). However, the implementation is
    far from perfect. It may improve things or it may not, better
    support will arrive in a future release. ([Bug
    176](http://dev.processing.org/bugs/show_bug.cgi?id=176))

-   Names of sketches cannot start with a number, or have spaces inside.
    This is mostly because of a restriction on the naming of Java
    classes. I suppose if lots of people find this upsetting, we could
    add some extra code to unhinge the resulting class name from the
    sketch name, but it adds complexity, and complexity == bugs. :)

-   Mind the capitalization of built-in functions. If a method or
    variable name is two words, usually the first word is lowercase and
    the first letter of the second word will be capitalized. For
    instance: keyPressed, movieEvent, mouseX, etc. If you have a
    function called mousepressed(), it won't be called when mouse events
    occur, because it needs the capital P on 'pressed'.

-   On Mac OS X, the error message:

`## Component Manager: attempting to find symbols in a component alias of type (regR/carP/x!bt)`

is not something from Processing, it is a bug in Roxio Toast 5.2's Video
CD Support extension. To suppress the messages, move "Toast Video CD
Support.qtx" out of /Library/QuickTime (at least until you need to do
Video CD work).

-   On Windows, sometimes your programs will run in a window that has a
    Java coffee cup icon, instead of the usual Processing icon. This
    simply means that the application is being run outside of Processing
    as an external application. This happens when extra libraries,
    multiple source code files (more than one tab), or extra code files
    in the 'code' folder are employed.

-   PSound has been removed as of release 0112. Getting sound to work
    with Java is a total headache, and therefore something better left
    to a
    [library](http://processing.org/reference/libraries/index.html). We
    recommend using the Minim library.

-   As of release 0116, Processing sketches have a default frameRate
    setting of 60. This prevents sketches from needlessly running too
    fast and throttling the CPU. However, this is only the "maximum"
    frame rate, if a lot of computation is in the code, the sketch will
    attempt to use as much CPU as is available. On Windows, this can
    sometimes cause audio hiccups when an MP3 player is running at the
    same time, or another application is trying to do something
    simultaneously. To fix the audio issue, add a delay(5) or delay(10)
    to your code, which will give five or ten milliseconds to other
    applications so they can breathe. For other applications, you may
    have to set the frameRate() lower, or use a longer delay().

-   If your sketch is based on "Java mode", where you explicitly say
    that the class extends PApplet, then the preprocessor assumes that
    you know what you're doing. You'll have to make sure that your code
    is named properly. This means that if you have "public class PooTime
    extends PApplet" at the beginning of your sketch, you bet your a--
    the tab will need to be named PooTime. If not, your code isn't gonna
    run. I mean, c'mon... You know what you're doing, right? This is
    also true when exporting to an application.

-   Don't name your sketch the same thing as a library or other class
    that's used in your sketch. For instance, your sketch shouldn't be
    named "Server" if you've imported the net library, because it
    already has something called Server. You can be more creative than
    that.

### Things that we probably can't fix

Some things are out of our control, or not actually bugs...

#### All Platforms

-   A long sketch menu that goes off the edge of the screen? Doesn't
    scroll properly? There's not much we can do. This is a java issue
    which happens on most platforms. To get around it, you can organize
    your sketches into subfolders which will appear as submenus (be sure
    to quit before reorganizing, and then restart when finished). ([Bug
    391](http://dev.processing.org/bugs/show_bug.cgi?id=391))

-   If you're seeing a sun.dc.pr.PRException, it's because you're trying
    to draw something that's waaaaay off screen (like an x coordinate of
    -100,000 or something nutty like that). ([Bug
    104](http://dev.processing.org/bugs/show_bug.cgi?id=104))

#### Windows

-   The system clock sometimes goes weird, especially when using
    frameRate() or delay(). This is a [long-standing
    bug](http://bugs.sun.com/bugdatabase/view_bug.do?bug_id=4500388)
    with the Windows version of the Java VM. According to someone on the
    Sun web site: “This bug has been fixed in bug no 4500388 and one
    requires a PRODUCT FLAG to use the fix. This flag and fix are
    available in 1.3.1\_4, 1.4.0\_2, 1.4.1 and 1.4.2. But for Java to
    actually use the fix, open your Java Plug-in Control Panel in the
    section 'Java Runtime Parameters' just enter:
    -XX:+ForceTimeHighResolution”

-   Create Font sometimes crashes on Windows, bringing down the whole
    environment. This seems to be a Java bug, because it's not a Java
    exception, but a full crash. ([Bug
    99](http://dev.processing.org/bugs/show_bug.cgi?id=99)).

-   An error starting with "hs\_err\_pid10XX.txt" sometimes shows up.
    This is something within the Sun's Java VM that we can't fix. It's
    not clear what the problem is, but it seems to have shown up with
    Java 1.4.

#### Mac OS X

-   An error that reads something like

`2005-05-19 14:20:44.209 java[875] _initWithWindowNumber: error creating graphics ctxt object for ctxt:72059, window:26969 `

is a known bug in Apple's Java implementation. ([Bug
53](http://dev.processing.org/bugs/show_bug.cgi?id=53))

-   Sometimes something like the following will come up:

`*** malloc[438]: Deallocation of a pointer not malloced: 0xffffffff; This could be a double free(), or free() called with the middle of an allocated block; Try setting environment variable MallocHelp to see tools to help debug`

it seems to be a bug in Apple's OS X Java. It doesn't appear to hurt
anything but there also doesn't appear to be anything we can do to fix
it. ([Bug 52](http://dev.processing.org/bugs/show_bug.cgi?id=52))

#### Linux

-   The following message (or messages like it) on startup:

`Warning: Cannot convert string "-b&h-lucida-medium-r-normal-sans-*-140-*-*-p-*-iso8859-1" to type FontStruct. `

This is just a Java issue, but doesn't seem to affect anything.

### Known Issues

<!-- The links to google code are outdated. -->

This section is incomplete, but contains some links to the bug
database's Greatest Hits collection.

The current [list of known
issues](https://github.com/processing/processing/issues). These are the
things that are on our radar to be fixed. (That list does not include
feature requests or things slated for a much later release). And of
course, if these and others give you a burr in the saddle, join us and
help!

-   Sketches that size(..., OPENGL) and do not clear the background on
    each frame can cause major flickering or problems when the screen
    clears anyway. There are several possible solutions:

1.  You may need to disable the default 2x smoothing by using
    hint(DISABLE\_OPENGL\_2X\_SMOOTH).
2.  Update the drivers for your graphics card.
3.  Get a decent graphics card — the OpenGL renderer is for advanced
    use, we don't support using it with cheaper built-in graphics
    hardware like the Intel GMA 950.
4.  If you're running Windows Vista, try disabling the Aero theme.

<!-- This flickering issue is being tracked
[here](http://code.google.com/p/processing/issues/detail?id=146).

-   With P2D, P3D, and OPENGL, series of connected lines (such as the
    stroke around a polygon, triangle, or ellipse) produce unattractive
    results when strokeWeight is set. ([Issue
    123](http://code.google.com/p/processing/issues/detail?id=123))

-   Sketches that use the video library plus OpenGL have a problem on
    some OS X machines. The workaround is listed
    [here](http://dev.processing.org/bugs/show_bug.cgi?id=882#c16).

-   Command line support arrived in a recent release, but is not working
    yet. ([Issue
    142](http://code.google.com/p/processing/issues/detail?id=142))

-   The first few frames of OpenGL sketches on Windows sometimes run
    slowly. ([Issue
    107](http://code.google.com/p/processing/issues/detail?id=107))

-   When used with P3D, strokeWeight does not interpolate the
    Z-coordinates of the lines, which means that when rotated, these
    flat lines may disappear. (Since, uh, lines are, you know, flat.)
    The OPENGL renderer setting does not share this problem because it
    always draws lines perpendicular to the screen (which we hope to do
    in a future release). ([Issue
    124](http://code.google.com/p/processing/issues/detail?id=124))

-   Error messages after you hit Run are often too long to read or too
    weird to understand ([Issue
    18](http://code.google.com/p/processing/issues/detail?id=18)) 

-   Lots of little UI things like proper key shortcuts ([Issue
    12](http://code.google.com/p/processing/issues/detail?id=12) and
    many others) -->