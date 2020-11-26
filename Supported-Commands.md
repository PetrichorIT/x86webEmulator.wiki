This is a list of all the supported commands and their respective operands.
Note that this emulator is a 32bit emulator and thus only supports 32bit registers.

| Command name | Operand configuration | Additional information |
|-|-|-|
| MOV | MOV _destination_, _origin_ | No memory to memory; if _origin_ is a string literal then _destination_ must be memory |
| PUSH | PUSH _value_ | _value_ must either be a 32bit register, or a constant |
| POP | POP _destination_ | _destination_ must be a mutable 32bit register |
| IN | IN AL, _port_ | _port_ must either be a constant or DX |
| OUT | OUT _port_, AL | _port_ must either be a constant or DX |
| AND | AND _lhs_, _rhs_ | No 2 memory operands. _lhs_ must be mutable |
| OR | OR _lhs_, _rhs_ | No 2 memory operands. _lhs_ must be mutable |
| XOR | XOR _lhs_, _rhs_ | No 2 memory operands. _lhs_ must be mutable |
| NOT | NOT _operand_ | _operand_ must be mutable |
| SHL | SHL _register_, _const_ | _const_ must not exceed 32 |
| SHR | SHR _register_, _const_ | _const_ must not exceed 32 |
| ROL | ROL _register_, _const_ | _const_ must not exceed 32 |
| ROR | ROR _register_, _const_ | _const_ must not exceed 32 |
| BT | BT _value_, _const_ | _const_ must not exceed 32 |
| ADD | ADD _lhs_, _rhs_ | No 2 memory operands. _lhs_ must be mutabel |
| ADC | ADC _lhs_, _rhs_ | No 2 memory operands. _lhs_ must be mutabel |
| SUB | SUB _lhs_, _rhs_ | No 2 memory operands. _lhs_ must be mutabel |
| SBB | SBB _lhs_, _rhs_ | No 2 memory operands. _lhs_ must be mutabel |
| INC | INC _register_ | Fill increase register content by 1, even ESP or EIP |
| DEC | DEC _register_ | Fill decrease register content by 1, even ESP or EIP |
| STC | STC | - |
| CLC | CLC | - |
| CMC | CMC | - |
| CMP | CMP _lhs_, _rhs_ | No 2 memory operands. Constants allowed |
| MUL | MUL _...operands_ | ! Currently Missing ! |
| DIV | DIV _...operands_ | ! Currently Missing ! |
| ALERT | ALERT _operand | Custom command triggers a JS alert, shows Operand state |
| CALL | CALL _label_ | _label_ must be a public label |
| RET | RET | - |
| JMP | JML _label_ | - |
| JE / JZ / JC | JMP _label_ | Jumps if flag is set |
| JNE / JNC / JNC | JMP _label_ | Jumps if flag is not set |
| NOP | NOP | - |
| EXIT | EXIT | Stops the emulator |

