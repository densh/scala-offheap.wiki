Our main long-term priority for stable `1.0` release of scala-offheap is to provide
stronger static guarantees in the following areas:

1. Annotate all of the unsafe parts of the api and make them useable only in special
   explicitly delimited unsafe blocks. Undefined behaviour situations should only
   be possible inside those blocks.

1. Provide region checker that statically ensures that there is no
   use-after-free situations in your code. This will effectively provide temporal
   memory safety through static checks rather than dynamic ones we have now.

Apart from that we have a number of other prospective
[feature suggestions](https://github.com/densh/scala-offheap/labels/Feature)
listed in our issue tracker.
