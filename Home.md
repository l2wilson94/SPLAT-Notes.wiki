My personal notes and docs for the SPLAT language.<br>
Please feel free to edit/update/correct/add anything.

# Introduction
_todo: What is SPLAT?_

# Installation
_todo: Improve this section: Review, test and write specific instructions for installation_

I followed this [quick start script](https://github.com/striderssoftware/T2SplatCode/blob/e41d2af8c4cb4ed4f6da239d93863560cff5ef97/Docs/quickStartScript).<br>
Some things didn't go smoothly, so I used these [notes](https://github.com/striderssoftware/T2SplatCode/blob/e41d2af8c4cb4ed4f6da239d93863560cff5ef97/Docs/notes.txt#L67) to help me through.

# File Structure
Make a new folder in `SPLAT/demos` for your project named whatever you want.<br>
Copy and paste the [MakeFile file](https://github.com/DaveAckley/SPLAT/blob/develop/demos/FB/Makefile) from another demo into your folder.<br>
Write your code in various `.splat` files, named after the main element in each file.<br>
To try out your code, write `make` in the terminal in your folder.<br>
This also makes a `.mfz` file in your folder. You can run this file directly with the `mfzrun` script that you can find in `MFM/bin`. For example: `./MFM/bin/mfzrun Sand.mfz`

# Comment
Use `#` to write line comments:
```
# This is a comment.
```

# Element
Make a barebones element with `= element`.<br>
It needs to have the same name as its file.<br>
This is inside `Sand.splat`:
```
= element Sand
```
You can have more than one element in a file.<br>
One element needs to be named the same as the file:
```
= element Sand
= element Water
```

# Class Keys
You can give your element keys to specify some of its properties.<br>
For example:
```
= element Sand
\symbol S
\color #FC0
\symmetries normal, flipx
```

Here is a [list of all class keys](Class-Keys) (work-in-progress).

# Rules
Rules specify how an element behaves.<br>
Write them inside rules sections.<br>
Make a rules section by writing a section title with "rule" somewhere in it.<br>
For example:
```
= element Sand
\color #FC0

== Rules

  @ -> _
  _    @
```
A rules section title only needs "rule" somewhere in it.<br>
This means your section title is quite flexible.<br>
These are all examples of valid section titles:<br>
`== Rules` `== Rule` `== Rule: Fall Down` `== My Amazing Rules`

# Diagram Syntax

# Givens, etc

# Global Default Characters
_eg: @, ?, ._

# `isa`

# Writing ULAM

# Dollars
_eg: $curatom_

# EventWindow
_eg: ew.swap and other functions_

# Other Sections
