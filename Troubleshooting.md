# Troubleshooting tips

The Allegro library must be loadable to use the jalleg-binding. Jalleg uses [JNA](https://github.com/java-native-access/jna) to load the library and tries multiple ways to find the Allegro library.

The simplest way is one of the following:

1. Include a jalleg-rt, such as jalleg-rt-win32-x86-64, which includes a pre-built Allegro library that jalleg will unpack and use. Currently only a Windows 64-bit version exists.
1. On Linux, install Allegro from a repository such as the [Ubuntu PPA for Allegro](https://wiki.allegro.cc/index.php?title=Install_Allegro_from_Ubuntu_PPAs) or [Fedora repository](https://wiki.allegro.cc/index.php?title=Fedora_and_Allegro_5).

You can also [compile Allegro from source](https://wiki.allegro.cc/index.php?title=Getting_Started#Installing_From_Sources) and install as normal.

When JNA tries to find a library, it follows the process described [here](http://java-native-access.github.io/jna/4.2.1/com/sun/jna/NativeLibrary.html). In short, it tries to load the unpacked library first from `jna.library.path`, then from normal OS paths, then will look in JARs.

If you have an Allegro "monolith" library, you can set Java property or environment variable `AL_NAME` to point to it, and jalleg will attempt to load it first.

## JNA Native Loading

If you see `Exception in thread "main" java.lang.UnsatisfiedLinkError: Can't obtain updateLastError method for class com.sun.jna.Native`, this may be related to [JNA issue 281](https://github.com/java-native-access/jna/issues/281), the solution being to add `-Djna.nosys=true`.