
## Getting started

### Build setup

To use scala-offheap one has to add following lines to their sbt build:

```scala
resolvers += "Sonatype OSS Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots"

libraryDependencies += "sh.den" % "scala-offheap_2.11" % "0.1-SNAPSHOT"

addCompilerPlugin("org.scalamacros" % "paradise" % "2.1.0-M5" cross CrossVersion.full)
```

This includes scala-offheap's latest snapshot release and current (as of this writing)
release of macro paradise. Macro paradise is only necessary to expand `@data` and `@enum`
annotations and can be ommited if those features are not used.

Example sbt project with simple setup is
[available on github](https://github.com/densh/scala-offheap-example).

### Example repl setup

All examples in this guide assume the following wildcard import:

```scala
scala> import offheap._
```

### Supported environments

At the moment scala-offheap supports Oracle and Open JDK 6, 7 and 8 running on Intel x86-x64
hardware. The library hasn't been tested on other JVMs and hardware
architectures and might not work properly due to the fact that it uses internal APIs
such as `sun.misc.Unsafe` that are not well specified and might behave differently on
those software/hardware configurations (or be absent at all.)

If you've managed to successfully use the library on other JVM and/or hardware configurations
let us now so that we can mention it here.

## Off-heap classes

Off-heap classes are core abstraction that lets one define custom data structures to
be allocated in off-heap memory. Unlike regular classes they are completely opaque
to JVM's garbage collector (which sees them just as values of `Long` primitive type.)

To allocate an off-heap class one has to provide an (potentially implicit) instance of
`Allocator` type that defines memory management strategy for current allocation. Allocators
are going to be covered in detail in [the next section](#allocators) and for now we just
assume that there is one available in the scope. E.g.:

```scala
scala> implicit val alloc: Allocator = malloc
alloc: offheap.Allocator = offheap.malloc$@23d230db
```

Off-heap classes come in two varieties: `@data` classes (that roughly correspond to case
classes) and `@enum` classes (that correspond to sealed abstract classes.)

### @data classes

### @enum classes

## Off-heap arrays

### Regular (reference) arrays

### Embed arrays

## Allocators

Allocators come as implementations of the `Allocator` trait:

```scala
trait Allocator {
  def allocate(size: Size): Addr
  def reallocate(addr: Addr, size: Size): Addr
  def free(addr: Addr): Unit
}
```

This trait defines low-level details of how memory allocations are performed. Whenever
an off-heap class or array is allocated it's going to claim memory using `allocate` method
on the allocator it has been given.

De-allocation strategy depends on the allocator that is being used.
Managed allocators like regions might automatically perform resource clean up whenever
some condition is met (e.g. region is closed.) It's also typical for managed allocators
to not support `reallocate` and `free` as those are performed automatically.
Unmanaged allocators like `malloc` and `jemalloc` require user to manually
call `free` whenever the allocated object is not needed any longer.

### Unmanaged allocators

Canonical unmanaged allocator is system-provided `malloc`.

```
scala> implicit val alloc: Allocator = malloc
alloc: offheap.Allocator = offheap.malloc$@23d230db

scala> val arr = Array(1, 2, 3)
arr: offheap.Array[Int] = offheap.Array@a0978d6a

scala> arr.foreach(println)
1
2
3

scala> alloc.free(arr.addr)
```

All unmanaged allocators require one to explicitly call `free`. If it's not called the
applications is going to leak memory. It's highly recommended to only use such allocators
for data that has to be permanently available throughout application lifetime. Regions
provide much safer interface for temporary allocations.

### Region allocators

Region allocators are a family of semi-automatic memory allocators that are based upon
the idea of tying resource management to some particular scope in the program. They have
been largely inspired by previous work done in
[Cyclone programming language](http://dl.acm.org/citation.cfm?id=512563).

For example:

```scala
scala> implicit val props = Region.Props()
props: offheap.PoolRegion.Props = Props(offheap.Pool@5773b847)

scala> Region { implicit r =>
     |   val arr = Array(1, 2, 3)
     |   arr.foreach(println)
     | }
1
2
3
```

Here we allocate an array of three elements in region `r`. As long as execution stays
within region block the array will stay in memory and will be available. Once the execution
leaves the block all of the allocations performed in region are going to be cleaned up
at once.

Unlike unmanaged allocators regions do not require one to micro-manage allocations on
allocation-by-allocation basis. Moreover standard scoped syntax ensures that resources
are going to be eventually cleaned up. Apart from minimized syntactical and mental overhead
regions can also significantly improve allocation performance over regular
unmanaged allocators (see [performance section](#performance) for details.)

General concept of region does is not tied to the specific memory management strategy.
`Region.Props` provide configuration necessary to instantiate specific implementation.
At the moment we provide two memory management strategies:
[memory-pool-based](#memory-pool-based-regions) and
[direct](#direct-regions) regions.

Apart from scoped syntax one can also call `Region.open` and `close` manually to integrate
them into situations with undetermined lifetimes:

```scala
scala> implicit val props = Region.Props()
props: offheap.PoolRegion.Props = Props(offheap.Pool@7f71be69)

scala> implicit val r = Region.open
r: offheap.Region = offheap.PoolRegion@70bb5afe

scala> ...

scala> r.close
```

This is helpful if one wants to close region at GC-collected object finalization time.
Not closing region is going to leak memory so it's generally recommended to use scoped
syntax whenever possible.


#### Memory-pool-based regions

#### Direct regions

## Safety

### Memory safety

### Null safety

### Thread safety

## Performance

## Future work
