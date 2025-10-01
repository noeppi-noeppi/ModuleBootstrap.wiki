# Module Overview

This page provides an overview over the artifacts/modules provided by ModuleBootstrap.
 
### bootstrap.launcher

This is the main module for ModuleBootstrap applications. It executes the actions described in the
[launch process](launch-process). It does not define any public API.

### bootstrap.jar

This module provides NIO file systems, and an API for loading jar files, as well as a classloader implementation for
modular classloaders. Its features are documented on the [loading modules](loading-modules) page.

### bootstrap.spi

The `bootstrap.spi` module (*service provider interfaces*) contains the service provider interfaces for services loaded
from the *boot layer* and the *bootstrap layer*. It is the only API you need to compile against to implement boot
plugins or entrypoints. However, in most cases, you will probably also want to use the APIs provided by the
`bootstrap.jar` module for your implementations.

### bootstrap.entrypoint

This is a sample entrypoint that simply prints `Hello, world!`. Its main uses are demonstration and/or testing purposes.

### bootstrap.gradle

This is the [Gradle](https://gradle.org/) plugin that should be used instead of the `application` plugin for
ModuleBootstrap applications. It is documented on a [separate page](gradle-plugin). 
