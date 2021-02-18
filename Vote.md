# VOTE
```
a boolean statement ,Ulam code block, return value

A boolenan statement:
vote x isa Wall

a Ulam code block:
vote x isa Wall {
. DebugUtils db;
. db.print("x isa Wall");
.}

a return value:
vote x isa Wall {
. return 9u;
.}

a return value
of zero will end the event
of > 0 the event progresses.

Note:
Vote can be thought of as an "if any"

Example:
with a vote if any of the three grid
points to the left of the self atom are
a Wall obj the rule will progress and the
Element will be removed.

== Rules
vote x isa Wall

 xxx@ -> ..._

 @  -> @


```