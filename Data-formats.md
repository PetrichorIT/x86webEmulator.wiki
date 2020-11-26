The data section of the source code provides the possibility to create constants, or variable that are the dynamically allocated in memory. 
This feature mimics the data-section (in e.g. ELF files) and the virtual memory.
All constant definitions must obey the following syntax rules.

```
<<Constants name> <<Size definition>> <<Literal>>, <<Literal>>, ...
```

## Naming restrictions
All names must start with a character [A-z], followed by any amount of characters, numbers, "_" or "-".

## Size definition
All variables can allocate n memory cells of size <<Size Definition >>. Available is DD (DataDouble = 4 bytes), DW (DataWord = 2 bytes) or DB (DataByte = 1 byte).

## Literals
The can be any positive number of literals as part of the constant. Literals can either be numbers (in the defined number formats), strings or undefined "?". Each literals will use a space of size <<Size Definition>> to save itself (strings are interpreted as <Length of string> bytes). If you want to repeat a literal multiply by the factors of repletion (factor is first operand).
Undefined literals a initialised as 0. 

## Examples

```
.data:
   segmentSymbols DB 0x33, 0x56, 0x89, 0x12, 0x1
   someWords DW 0x5619
   var1 DD ?
   arrayWith5Pointers DD 5*?
   str DB "Hello World"
```