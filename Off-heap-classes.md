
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

Defines a data class with two immutable publicly accessible fields `x` and `y`.

**Automatically generated members.** Apart from field accessors such
classes get following automatically generated methods:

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
1. `equals` and `hashCode` that are based on the underlying physical address.

One also gets following methods generated into companion of the class:

1. `apply`. Takes values for all fields and an implicit allocator.
1. `unapply`. Adds support for destructuring of off-heap classes.
1. `empty`. Canonical null reference of data class type.
1. `fromAddr`. Reinterpret given physical address as an instance of given class.

**Data layout.** Fields of data class are laid out in memory in the same order
as they were declared. Appropriate padding is inserted between the fields so that
each field is aligned according to the size of its type. For example:

```scala
cala> @data class XYZ(x: Byte, y: Char, z: Long)
defined class XYZ
defined object XYZ
```

Is going to take 16 bytes, not 9. 1-byte padding is going to be inserted after `x` and
4-byte padding is going to be inserted after `y`. Reordering the fields can sometimes
reduce the size of the data structure.

One can inspect layout of the data class using `sizeOfEmbed` and `offsetOf` helper
functions:

```scala
scala> sizeOfEmbed[XYZ]
res1: offheap.Size = 16

scala> offsetOf[XYZ]("x")
res2: offheap.Size = 0

scala> offsetOf[XYZ]("y")
res3: offheap.Size = 2

scala> offsetOf[XYZ]("z")
res4: offheap.Size = 8
```

**Limitations.** Even though data classes share declaration syntax with regular classes
they have a few limitations that are often caused by limitations of values classes
and macros:

* Data classes may only contain following statements in their body:
  1. Methods.
  1. Extra field declarations with explicitly annotated types.
  1. Type aliases.
  1. Initialization statements.
* Data classes may only inherit from universal traits.
* Data classes may not define their own implementations of pre-generated methods.
* Data classes may not have type parameters.
* Data classes may not have early initializers.
* Data classes may not have more than 64 constructor arguments.
* Data classes may not have more than one constructor argument list.
* Data classes may not have implicit arguments.
* Data classes may not have secondary constructors.
* Data classes may not have fields that refer to on-heap classes
  (i.e. all fields should either be of primitive or off-heap object types.)

### @enum classes

Enum classes are an off-heap equivalent of sealed abstract class hierarchy. For example:

```scala
@enum class Figure
object Figure {
  @data class Segment(from: Point, to: Point)
  @data class Circle(center: Point, radius: Float)
}
```


**Automatically generated members.** Enum classes generates a subset of methods
we've seen before with the same semantics as in data classes:

1. `isEmpty`, `nonEmpty`.
1. `as`.
1. `is`.
1. `addr`.
1. `toString`.
1. `equals` and `hashCode`.

And corresponding companion members:

1. `empty`. Canonical null reference of data class type.
1. `fromAddr`. Reinterpret given physical address as an instance of given class.
1. An implicit coercion from child class types to parent class types that corresponds
   to regular upcasting semantics.

**Data layout.**  In-memory enum classes are represented as a tagged unions of
the nested off-heap classes. Layout-wise this is equivalent to prepending of the hidden
tag field (of the smallest numeric type appropriate to cover all nested classes)
to each and every children data class. This field is used to implement pattern matching
and safe casting.

**Limitations.**

* Enum classes may only contain methods in their body.
* Enum classes may only inherit from universal traits.
* Enum classes may not have any constructors
* Enum classes may not define their own implementations of pre-generated methods.
* Enum classes may not have type parameters.
* Enum classes may not have early initializers.
