# General
The following number formats are sorted according to priority (if ambiguity should be a problem). In general numbers Base 10, Base 16 and Base 2 are supported in various formats.

## Suffixed Hexadecimal
```js
/[0-9][0-9a-f]*h/i
```
```
9afH, 2H, 0123H, 69420H, 0ABCDEFH
```
Numbers of this format must start with a digit, when followed by any number of Hex-Symbols concluded by a "H".

## Prefixed Hexadecimal
```js
/0x[0-9a-f]+/i
```
```
0x123, 0x2, 0x0, 0xaffaf, 0x1f1af
```
Numbers of this format must start with "0x", when followed by any positive number of Hex-Symbols.

## Prefixed Binary
```js
/0b[01]+/i
```
```
0b0, 0b0101010101, 0b11110, 0b0001
```
Numbers of this format must start with "0b", when followed by any positive number of Bin-Symbols.

## Suffixed Binary
```js
/[01]+b/i
```
```
01010B, 0B, 1B, 0101B
```
Numbers of this format contain any positive number of Bin-Symbols followed by a "B".

## Default Decimal
```js
/[\d]+/i
```
