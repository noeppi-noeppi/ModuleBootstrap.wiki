# ModuleBootstrap Gradle Plugin

ModuleBootstrap provides a plugin for the [Gradle](https://gradle.org/) build system that can be used instead of the
`application` plugin when developing ModuleBootstrap applications. The plugin can be made available by placing the
following code in your `settings.gradle` file:
```groovy
pluginManagement {
    repositories {
        maven { url = 'https://maven.tuxtown.eu/release' }
    }
}
```
The plugin can then be applied using the following code in your `build.gradle` file:
```groovy
plugins {
    id 'eu.tuxtown.bootstrap.gradle' version '<version>'
}
```

The ModuleBootstrap Gradle plugin behaves similarly to the `application` gradle plugin in that it creates run tasks and
a distribution with start scripts suited to running the application. The `application` configuration block has been
replaced with a `bootstrap` configuration block containing the following properties/functions:

- `applicationName`: The name of the executable when building a distribution. Defaults to the project name.
- `mainModule`: The main module to run. Defaults to `bootstrap.launcher`.
- `entrypoint`: The entrypoint to be started. This is an optional value and is not set by default.
- `bootModules`: A configuration containing the modules for the boot classpath. Defaults to a new configuration of the
  same name.
- `bootstrapClasspath`: A configuration containing the modules for the bootstrap classpath. Defaults to the
  `runtimeClasspath` configuration.
- `jvmArgs`: Additional JVM arguments. The default is the `add-opens` arguments required by ModuleBootstrap.
- `builtBy(<task dependency>)`: Adds the provided task as a dependency to resolve the bootstrap classpath.
- `copy(<copy spec action>)`: Copies additional files into the app home of the application.

The Gradle plugin does not automatically add modules to the boot classpath, so in most cases, you will need to specify a
dependency like
```groovy
dependencies {
    bootModules 'eu.tuxtown.bootstrap:launcher:<version>'
}
```

When running the application, the regular runtime classpath becomes the bootstrap classpath and should therefore provide
an entrypoint. The gradle plugin also ensures, that the `bootstrap.home` system property is set to a path containing the
resources copied with the `bootstrap.copy` method, both when running with the `run` task and when running the binary
from a built distribution.
