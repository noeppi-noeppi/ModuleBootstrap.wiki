# Legacy Launcher

Legacy launcher is a system that enables ModuleBootstrap to be run from the classpath instead of the module path. It is
intended for environments that do not (yet) support the module system or can only declare a single set of dependencies.
If you are not required to use legacy launcher, you are strongly encouraged not to do so.

legacy launcher works by replacing the system classloader with a custom classloader that hides the built-in system
classloader and loads the classpath using custom rules. To use legacy launcher, the following arguments need to be
passed to the java launcher:
```
-Djava.system.class.loader=bootstrap.launcher.LegacyLauncher --add-opens java.base/java.lang=ALL-UNNAMED
```
Legacy launcher should never be used when launching from the module path. Replacing the system classloader from a named
module is not even supported.

If used, legacy launcher will run before the main method is invoked. It will inspect each element of the classpath,
filtering out all jar files that meet all the following criteria:

* The jar file provides a module descriptor (i.e. it is a named, non-automatic module).
* The jar file is one of ModuleBootstraps own modules or provides a service that implements the `BootPlugin` interface.

All these jar files will be placed into a module layer that will then become the *boot layer* to continue the remaining
[launch process](launch-process). All other entries in the classpath will be assigned to the `bootstrap.classpath`
system property, so they can be loaded into the *bootstrap layer*.

Legacy launcher also simulates the `--add-opens java.base/java.lang.invoke=bootstrap.jar` setting, which should not be
set explicitly when using legacy launcher.
