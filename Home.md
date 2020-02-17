My personal notes and docs for the SPLAT language.<br>
Please feel free to edit/update/correct/add anything.

# Introduction
_todo: What is SPLAT?_

# Installation
_todo: Improve this section_

I followed this [quick start script](https://github.com/striderssoftware/T2SplatCode/blob/e41d2af8c4cb4ed4f6da239d93863560cff5ef97/Docs/quickStartScript).<br>
Some things didn't go smoothly, so I used these [notes](https://github.com/striderssoftware/T2SplatCode/blob/e41d2af8c4cb4ed4f6da239d93863560cff5ef97/Docs/notes.txt#L67) to help me through.

# File Structure
I made a new folder in `SPLAT/demos` named whatever I want.<br>
I copied and pasted the [MakeFile file](https://github.com/DaveAckley/SPLAT/blob/develop/demos/FB/Makefile) from another demo into my folder.<br>
I wrote my code in various `.splat` files, named after the main element you want to write in that file.<br>
To try out my code, I write `make` in the terminal in this folder.<br>
This also makes a `.mfz` file in my folder. I can run this file directly with the `mfzrun` command.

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

# Keys
You can give your element keys to specify some of its properties.<br>
For example:
```
= element Sand
\symbol S
\color #FC0
\symmetries normal, flipx
```

_todo: more info on keys_

# Diagram
eg: `@_ -> @@`

# Givens, etc?

# ULAM

# Dollar Words
