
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

Off-heap classes come in two varieties: `@data` classes and `@enum` classes. Both of
them desugar down to value classes over underlying physical address. Due to that they
can only be defined in statically accessible locations, may not define custom equals
or hashCode, have limited subset of possible members and can only extend universal traits.
This is a price one has to pay for efficient unboxed representation.

### @data classes

Data classes are a close equivalent of on-heap case classes. For example:

```scala
@data class Point(x: Int, y: Int)
```

Defines a data class with two immutable publicly accessible fields `x` and `y`. Apart
from field accessors such classes get following automatically generated methods

1. `isEmpty`, `nonEmpty`. `isEmpty` returns true whenever current point value is
   a null reference.
1. `get`, `_1`, ..., `_N`. These are necessary for name-based pattern
   matching support that lets us avoid intermediate on-heap allocations like
   tuples and options.
1. `copy`. Similarly to `copy` on case classes it lets one create a new instance of
   a class by overriding values of some fields. Also takes an implicit allocator that
   is going to be used to allocate new instance.
1. `as`. An equivalent of `asInstanceOf` within off-heap hierarchy.
1. `is`. An equivalent of `isInstanceOf` within off-heap hierarchy.
1. `addr`. Underlying physical address that corresponds to this instance.
1. `toString`. With sane automatic implementation.

One also gets following methods generated into companion of the class:

1. `apply`. Takes values for all fields and an implicit allocator.
1. `unapply`. Adds support for destructuring of off-heap classes.
1. `empty`. Canonical null reference of data class type.
1. `fromAddr`. Reinterpret given physical address as an instance of given class.

Data classes may contain following members in their body:

1. Methods.
1. Type aliases.
1. Extra field definitions.
1. Initialization statements.

### @enum classes

WIP

