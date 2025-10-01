# Runtime Class Transformation

Runtime class transformations are implemented through the `ClassTransformer` interface. Whenever a module loader pool
is constructed, a class transformer can be provided. Every class loaded in the loader pool is handed to the class
transformer in advance. If the class files are requested using the `getResource` methods on a classloader, they will
also be transformed using the class transformer.

The transformer interface is rather simple. ModuleBootstrap intentionally does not provide a transformer framework, as
it is difficult to get this right, and the requirements can differ greatly depending on the type of application. A class
transformer receives the class to be loaded as a byte array, along with the class name, the module name and a reason
why the transformation happens. The transformer then returns a byte array that is used to load the class.

The transformation reason can be `classloading` if the class is transformed due to classloading, or `resource` if the
class was requested using one of the `getResource` methods on a classloader. Other reasons can be provided by a class
transformer requesting transformed class bytes of other classes.

Custom reasons are useful, for example, for computing frames after transforming a class. Frame computations require the
class bytes of other transformed classes. However, computing frames for these as well might produce an infinite loop.
The reason allows the transformer to determine whether the class was requested to compute frames for another class, and
skip frame computation in that case.
