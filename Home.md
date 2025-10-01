# Module Bootstrap Wiki

ModuleBootstrap provides a system to load a modular java environment leveraging the Java Platform Module System (JPMS).
It provides features such as nested jar loading, classloader isolation, which allows to load multiple versions of the
same class into same module layer and runtime transformation of classes.

ModuleBootstrap is published at [https://maven.tuxtown.eu/release](https://maven.tuxtown.eu/release).

Read [launch process](launch-process) for an introduction on how an application using ModuleBootstrap will start. The
section about the [gradle plugin](gradle-plugin) explains how to develop such an application using the
[Gradle](https://gradle.org/) build system. An overview over the artifacts provided by ModuleBootstrap can be found in
the [module overview](modules).
