# Launch Process

This page explains the launch process of a ModuleBootstrap application and defines some terminology used throughout the
documentation.

The main module of every ModuleBootstrap application is `bootstrap.launcher`. It must be run from the
[module path](https://dev.java/learn/modules/intro#module-path) (ModuleBootstrap also provides a way to launch from the
classpath, see [legacy launcher](legacy-launcher) for details). As some parts of ModuleBootstrap need to access JDK
internal APIs, the `bootstrap.jar` module must have reflective access to the `java.lang.invoke` package. This can be
achieved using the `--add-opens java.base/java.lang.invoke=bootstrap.jar` argument to the java launcher.

For now, we assume there is a module layer containing ModuleBootstrap, the Java SE modules, and possibly some additional
modules. This layer is called the *boot layer*.

ModuleBootstrap first scans the *boot layer* for services implementing the `BootPlugin` interface. See the
[relevant page](boot-plugins) for more information on boot plugins.

Next, ModuleBootstrap uses the boot plugins to find a set of module references. By default, the system property
`bootstrap.classpath` is read and assembled into a module path. This module path is then used to resolve another module
layer, which we call the *bootstrap layer*. The *bootstrap layer* will have the *boot layer* as its parent.

Once the *bootstrap layer* has been constructed, the launcher scans for services that implement the `ProtocolProvider`
interface. These allow modules in the *bootstrap layer* to provide custom URL protocols despite not being loaded with
the system classloader.

To launch the actual program, the *bootstrap layer* is scanned for services that implement the `Entrypoint` interface.
If only one entrypoint is defined, its `main` method will be invoked. Otherwise, the system property
`bootstrap.entrypoint` must be set to the name of an entrypoint to launch.

The entrypoint receives an instance of the `ModuleSystem` interface as an argument, which allows it to modify the
*bootstrap layer* at runtime.
