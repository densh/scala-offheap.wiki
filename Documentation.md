
## Getting started

### Build setup

To use scala-offheap one has to add following lines to their sbt build:

```scala
resolvers += "Sonatype OSS Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots"

libraryDependencies += "sh.den" % "scala-offheap_2.11" % "0.1-SNAPSHOT"

addCompilerPlugin("org.scalamacros" % "paradise" % "2.1.0-M5" cross CrossVersion.full)
```

This includes scala-offheap's latest snapshot release and current (as of this writing)
release of macro paradise. Macro paradise is only necessary to expand `@data` and
`@enum` annotations and can be omitted if those features are not used.

Example sbt project with simple setup is
[available on github](https://github.com/densh/scala-offheap-example).

### Example repl setup

All examples in this guide assume the following wildcard import:

```scala
scala> import offheap._
```

### Supported environments

At the moment scala-offheap supports Oracle and Open JDK 6, 7 and 8 running on Intel
x86-x64 hardware and recent Linux, Mac OS and Windows operating systems. The library
hasn't been tested on other software/hardware configurations and might not work
properly due to the fact that it uses internal APIs such as `sun.misc.Unsafe`
that are not well specified and might behave differently or be absent at all.

If you've managed to successfully use the library on other environments let us now.

## Off-heap classes

Off-heap classes are core abstraction that lets one define custom data structures to
be allocated in off-heap memory. Unlike regular classes they are completely opaque
to JVM's garbage collector (which sees them just as values of `Long` primitive type)
and incur no typical GC overhead that regular classes do.

To allocate anything off-heap one has to provide an instance of
`Allocator` type that defines memory management strategy for current allocation.
Allocators are going to be covered in detail in [the corresponding section](#allocators)
and for now we just assume that there is one available in the scope. E.g.:

```scala
scala> implicit val alloc: Allocator = malloc
alloc: offheap.Allocator = offheap.malloc$@23d230db
```

Off-heap classes come in two varieties: `@data` classes (that roughly correspond to case
classes) and `@enum` classes (that correspond to sealed abstract classes.)

### @data classes

### @enum classes

## Off-heap arrays

### Reference arrays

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
an off-heap class or array is allocated it's going to claim memory using `allocate`
method on the allocator it has been given.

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
applications is going to leak memory. It's highly recommended to only use such
allocators for data that has to be permanently available throughout application
lifetime. Regions provide much safer interface for temporary allocations.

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
within region block the array will stay in memory and will be available. Once the
execution leaves the block all of the allocations performed in region are going
to be cleaned up at once.

Unlike unmanaged allocators regions do not require one to micro-manage allocations on
allocation-by-allocation basis. Moreover standard scoped syntax ensures that resources
are going to be eventually cleaned up. Apart from minimized syntactical and mental
overhead regions can also significantly improve allocation performance over regular
unmanaged allocators (see [performance section](#performance) for details.)

General concept of region does is not tied to the specific memory management strategy.
`Region.Props` provide configuration necessary to instantiate specific implementation.
At the moment we provide two memory management strategies:
[memory-pool-based](#memory-pool-based-regions) and
[direct](#direct-regions) regions.

Apart from scoped syntax one can also call `Region.open` and `close` manually to
integrate them into situations with undetermined lifetimes:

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

Main goal of memory-pool-based regions is to deliver consistently good allocation
performance that doesn't depend on quality of underlying system allocator.

This is achieved by allocating reasonably large chunks of memory (1M by default) and
re-using that memory throughout the lifetime of memory pool. In this scheme regions
borrow memory from memory pool in fixed-size pages (4k by default) and return them
back once they are closed.

In the end we get significantly improved performance over allocations from system
allocator at expense of a few limitations:

1. One can not allocate objects larger than a memory pool page.
2. Memory pool allocated memory is not reclaimed back to underlying allocator until
   pool is finalized.

Pool-based region management is default implementation strategy that you when you
instantiate `Region.Props` through default factory method. This method can also take
an optional existing memory pool, if no pool is given a new one with default
configuration is going to be created for you:

```scala
scala> val default = Region.Props()
props: offheap.PoolRegion.Props = Props(offheap.Pool@3598c99)

scala> val explicit = Region.Props(Pool())
props: offheap.PoolRegion.Props = Props(offheap.Pool@136afba1)
```

Here `default` and `explicit` both instantiate a new memory pool with default
configuration. Pools can also be given following (optional) arguments that let
one tune pooling for their application needs:

1. `alloc: Allocator` that is set to `malloc` by default.
2. `pageSize: Size` that defaults to undelying OS virtual page size (which is
    usually 4K.)
3. `chunkSize: Size` that defaults to the size of 256 virtual pages (which is
    usually 1M.)

#### Direct regions

Direct regions rely on underlying system allocator to perform all of the memory
management for them. Whenever an allocation is performed, it's redirected to
system allocator, recorded and reclaimed back once region is closed.

This scheme lacks limitations present in memory-pooled regions but you get significantly
slower performance (see [performance](#performance)) in situations when lots of small
allocations are to be performed.

To instantiate a direct region one needs to provide props that are instantiated through
`direct` method on `Region.Props`:

```
scala> val default = Region.Props.direct()
default: offheap.DirectRegion.Props = Props(offheap.malloc$@2316c097)

scala> val explicit = Region.Props.direct(malloc)
explicit: offheap.DirectRegion.Props = Props(offheap.malloc$@2316c097)
```

It's also possible to specify desirable underlying allocator (that defaults to
`malloc`.)

## Safety

### Memory safety

There are two common classes of memory safety:

1. **Spatial memory safety** that guarantees that one can not get out of bounds of
   the claimed memory blocks.
2. **Temporal memory safety** that ensures that it's impossible to dereference memory
   that has already been freed.

scala-offheap's typed off-heap classes and bounds-checked arrays provide the first
guarantee as long as you stay in typed world and don't use lower level parts of
the api: `malloc`, `addr/fromAddr`, `Memory`, `asInstanceOf` etc.

At the moment we do not guarantee temporal safety by default.

It's possible to enable checked memory mode that provides temporal safety for region
allocations at expense of 1.6-2x slowdown of memory accesses and 65k limit on
the number of open regions at any given time.
Under this mode dereferencing of pointers to regions that has already been closed
throws `InaccessibleMemoryException`.

One can enable memory checked mode by passing `-Doffheap.checked.memory` to the JVM
that runs your scala-offheap application. The setting is global and applies to all
memory accesses in the application. This mode is only intended for
development and debugging and is not recommended for production use.

### Null safety

scala-offheap does provide basic dynamic checks that ensure that null pointers
are never dereferenced and appropriate `NullPointerException` is thrown.

It's possible to disable this checks by passing `-Doffheap.unchecked.null` flag to
the JVM that runs your application for minor (often insignificant) performance gain.
The setting is global.

### Thread safety

All of the standard allocators in scala-offheap are thread-safe and can be safely
shared between multiple running threads.

Allocated objects on the other hand do not provide any guarantees in situations
when they are mutated from multiple threads. Therefore it's highly recommended to
never share mutable off-heap allocations between multiple threads.

## Performance

## Future work

Our main priority for future released of scala-offheap is to provide stronger
static guarantees in the following areas:

1. Annotate all of the unsafe parts of the api and make them useable only special
   explicitly delimited unsafe blocks. Undefined behaviour situations should only
   be possible inside those unsafe blocks.

1. Provide region checker that statically ensures that there is no
   use-after-free situations in your code. This will effectively provide temporal
   memory safety through static checks rather than dynamic ones we have now.

Apart from that we have a number of other prospective
[feature suggestions](https://github.com/densh/scala-offheap/labels/Feature)
listed in our issue tracker.
