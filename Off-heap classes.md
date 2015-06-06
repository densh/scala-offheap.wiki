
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


