# Loading Modules

This page gives a brief overview over the APIs provided by the `bootstrap.jar` module for loading jar files and modules.
It also documents the provided NIO file systems.

### Jar files

The jar file API is centered around the abstract representation of a jar file (the `Jar` interface). A jar file has
contents exposed as a NIO file system, a manifest and a module descriptor. Jar files can be created using the static
factory methods in the `Jar` interface.

Creating a jar file requires one or more source paths and optionally a metadata filter. The process of creating a jar
file from that is rather complex as it needs to be flexible and cover a lot of different cases, yet the `Jar` interface
tries to provide a simple unified API.

The exact process is documented in the javadocs of the `Jar` interface. A rough outline follows here:

- A union filesystem is constructed from all source paths (where source paths can be directory or zip/jar archive
  files). The final jar thus contains files from all source paths merged into a single file system. If the jar is a
  multi-release jar, the entries from `META-INF/versions` that match the running java are also included in the union
  filesystem.
- A module descriptor is read from the jar file. If it defines an explicit modules descriptor, that one is used.
  Otherwise, an automatic module descriptor is created that incorporates automatic module name and the provided
  services. The jar metadata filter gets the opportunity to alter the automatic module name in that case.
- The metadata filter gets the opportunity to alter the generated module descriptor. The final module descriptor is used
  to populate some manifest entries such as `Main-Class` and `Implementation-Version`. Once the module descriptor is
  built, the metadata filter also gets the opportunity to alter the jar manifest.

Instances of `Jar` can then be easily used to access its resources using the NIO APIs and can be loaded in a module
loader pool.

### Module Loader Pools

The primary concept in ModuleBootstrap for loading modules at runtime is the *module loader pool*. A loader pool holds
a set of classloaders where each classloader loads a set of modules. Module names must be unique in a loader pool and
class names must be unique in each classloader. Note that it is easily possible to have multiple classes of the same
name in a loader pool as long as they are loaded using different classloaders.

Module loader pools allow transforming classes as they are loaded. See the [corresponding page](class-transformers)
for more details.

Loader pools coordinate their classloaders so they provide exactly the view of class tree that is required by the module
graph in a resolved module configuration. A loader pool implements `Function<String,ClassLoader>` and can therefore be
directly used as an argument to `ModuleLayer.define`.

Loader pools can be created using the static factory methods in the `ModuleLoaderPool` class. These usually also define
a module layer and then return a controller that allows to alter the module layer at runtime.

To decide which modules should be placed together in a classloader, you can provide a clustering function. A clustering
functions maps each module to an identifier. Each fiber of that clustering function becomes a classloader, i.e. modules
are placed in the same classloader if and only if the clustering function maps them to the same identifier. Identifiers
can be arbitrary strings.

### NIO file systems

The `bootstrap.jar` module defines three filesystem types for NIO filesystems. It is usually not necessary to manually
interact with these. However, they might be useful in some cases, so they are briefly documented here.

The empty filesystem is a filesystem in with only the root directory exists. It is a read-only filesystem identified by
the URI `empty:/`.

Layered file systems provide access to resources in nested zip archives. The URI of a layered filesystem has the format
`layered:part1:part2:...:partN!/` where `part1` is a percent-escaped URI of the topmost zip file and `part2` to `partN`
are percent-escaped paths in nested zip files. Layered filesystems are read-only.

Union filesystems provide a merged view of multiple paths. A path in a union filesystem delegates to the path found by
resolving the path on top of the first filesystem root where the resolved path exists. Union file systems are read-only.
Their URI has the format `union:uri1:uri2:...:uriN!/` where `uri1` to `uriN` are percent-escaped URIs to the union
filesystem roots. Another way to create union filesystems is by using the URL `union::` and providing a list of `Path`
objects in the environment under the `paths` key. In this form, you can also give a list of `PathMatcher` objects under
the `filters` key to filter which paths are visible from each of the roots.
