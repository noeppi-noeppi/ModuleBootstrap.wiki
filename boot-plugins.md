# Boot Plugins

As explained on the [launch process](launch-process) page, boot plugins are loaded very early in the launch process.
They are used to construct the *bootstrap layer*. The behaviour documented on the [launch process](launch-process)
page which loads modules from the `bootstrap.classpath` system property is implemented by a bundled boot plugin. It can
be disabled by setting the system property `bootstrap.defaultboot` to false.

The precise loading rules incorporating boot plugins are outlined below. At startup ModuleBootstrap, ModuleBootstrap
initialises all boot plugins one after another. The load order of boot plugins is not specified. During this phase, a
boot plugin should fetch the relevant data required for the assembly of the *bootstrap layer*.

After that, each boot plugin can provide a `ModuleFinder` as well as a set of root modules that are used to construct
the *bootstrap layer*. If multiple boot plugins provide the same module, the launcher will pick the one with the highest
version set in its module descriptor. If they are equal, one will be picked arbitrarily. If a more complex conflict
resolution strategy is required, this should be handled by the application itself after it has been started, leveraging
the API to [load modules](loading-modules) at runtime.

Once the *bootstrap* layer has been constructed, it is passed to each boot plugin for inspection. During this stage,
boot plugins can scan the *bootstrap layer* for additional services to trigger certain behaviour.

### Use cases

Possible uses for boot plugins are outlined below. Bear in mind that this list only provides a few examples and other
uses are possible.

- A boot plugin could be used as an auto-updater that downloads a new version of the software if available and then
  immediately places it in the *bootstrap layer*.
- As boot plugins are loaded from the system classloader, they can provide additional NIO file systems.
- A boot plugin could implement Jar-in-Jar resolution for modules in the *bootstrap layer*.
