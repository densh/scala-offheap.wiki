
## Getting started

## Setup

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

## Supported environments

At the moment scala-offheap supports Oracle and Open JDK 6, 7 and 8 running on Intel x86 and
Intel x86-x64 hardware. The library hasn't been tested on other JVMs and hardware
architectures and might not work properly due to the fact that it uses internal APIs
such as `sun.misc.Unsafe` that are not well specified and might behave differently on
those software/hardware configurations (or be absent at all.)

If you've managed to successfully use the library on other JVM and/or hardware configurations
let us now so that we can mention it here.

## Offheap classes

### @data classes

### @enum classes

### @embed fields

## Offheap arrays

### Standard (reference) arrays

### Embed arrays

## Allocators

### Region allocators

### Unmanaged allocators

## Safety

### Memory safety

### Thread safety

## Future work

## References

1. Cyclone
1. Apache memory pools
1. jemalloc
