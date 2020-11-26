**Typical File structure**
```
name: MyProjectName
globalTag: Some Other Global tag

#include "string.h"
; Some Comments

.text:
   MOV EAX, 123
   MOV EBX, OFFSET var1
   MOV [var2], 123123H

.data:
   var1 DB ?
   var2 DD ?
```

## Global section

You can define some global options (e.g. name) on the global level by typing the option name: <Value>.
Additionally you can include library code either from the preinstalled libraries, or you own (if locally saved).
Thirdly you can define the text and data sections of the program.

## Text section

This is the section where you write your code. The [[available commands|Supported Commands]] are listed in the wiki. Labels are defined by a label name followed by a ":". Comments are allowed everywhere.

## Data section

This is the section to defined variables and constant as described in [[Data formats]]. Comments are allowed as well.