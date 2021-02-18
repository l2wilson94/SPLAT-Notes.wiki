# LET
```
Declare a composite typed variable for use in a rule

Example:
== Rules:
given n  isa Number
given w  isa Wall

let x = w|n

    @x  -> x@

swap with Number and Wall objects.

```