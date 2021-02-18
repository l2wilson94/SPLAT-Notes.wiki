# GIVEN
a boolean statement, Ulam code block, return value

```
A boolean statement:
given x isa Wall

a Ulam code block:
given x isa Wall {
. DebugUtils db;
. db.print("x isa Wall");
.}

a return value:
given x isa Wall {
. return true;
.}

a return value
of false will end the event
of true the event progresses.

Given can be thought of as an "if"

use with curatom
given n : !($curatom is Wall)

  n@  -> @n

  @ -> @

this Element will move through anything that is not a Wall.

```