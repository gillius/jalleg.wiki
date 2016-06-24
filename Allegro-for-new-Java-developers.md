Allegro for New Java Developers
===============================

This page will eventually be a full tutorial on how to start working with Allegro and Java given some basic programming knowledge. For now it is just some links to get started.

The current state of jalleg includes a pre-built Allegro for Windows 64-bit Java, other OS runtimes will come soon.

Try out the example project
---------------------------

1. Download the jalleg repository. You can clone with git or download a zip from https://github.com/gillius/jalleg, just click the "clone or download button"
1. Download and install Java 64-bit JDK from http://www.oracle.com/technetwork/java/javase/downloads/index.html. Get the latest version, Java 8 update 92 at the time of writing. On Linux machines you can work with OpenJDK 8 available from standard repositories.
1. At this point, you should be able to open a command window and run `java -version` and `javac -version` and see Java installed.
1. Enter the jalleg directory, and you can now run gradlew script if your machine is connected to the Internet. Gradle will download itself and required dependencies such as JNA. Total download will probably be a few 10s of MB the first time you ever run Gradle (downloads will be cached and not repeat on later runs). Run the example via `gradlew run`. You should see the example start up.

Develop with an IDE
-------------------

I suggest using the very excellent and free IntelliJ community edition. All of the features you might need for jalleg development are available in the free community edition. It can be downloaded here: https://www.jetbrains.com/idea/

After installing and running the IDE, simple open the "gradle.build" in the top level jalleg directory as a project. Everything will be set up for you and everything you need will be downloaded for you via Gradle if not already downloaded when running example earlier.

In the IDE's project tab on the left, navigate to the directory jalleg-examples/src/main/java/org/gillius/jalleg/example folder and in there you will see the examples. You can double click on a file to open and edit it. You can right click on a file and pick run to actually run it. IntelliJ will compile and run the example for you automatically. If you make code changes, just pick "run" again and IntelliJ will compile any changes then run.