# General
## Opcode Format
### Syntax:
CCCC IIIII Z DDDDD L SSSSSSSSSSSSSSSS
### Where:
C: Condition
I: Instruction
Z: Size Bit
D: Destination
L: Immediate Bit
S: Source 
### Detail:
* If Z = 0, instruction will only consider last 8 bits of destination and source.
* If Z = 1, instruction will consider whole 32 bits of destination and source.
* If L = 0, source will be register.
* IF L - 0, source will be immediate.
* If source is register, then last 5 bits will be used.

## Assembly Format
### Syntax:
{cond} instr {B} _src_ _dest_
### Where:
* cond:    condition
* instr:   instruction name
* _src_:   source register or 16 bit immediate
* _dest_ : destination Register
### Detail:
* If _src_ is a register, L bit won't be set.
* If _src_ is a 16 bit immediate, L bit will set.
* If the type of _dest_ is integer, instruction will be considered as integer type.
* If the type of _src_ is float, instruction will be considered as float type.
* Any immediate will be considered as integer type.
* It is not recommended to use different types for _src_ and _dest_. (WARNING)
* If B is used, Z bit will be set.
* If B is used, and _src_ is immediate greater than 256, than NOP will be generated. (WARNING)

# Instruction Specific
## ADD
### Detail:
* Carry will be stored in high bit register.

## SUB
### Detail:
* Carry will be stored in high bit register.

## DIV
## MUL
### Detail:
* If Z bit is 0 and the result is greater than 2^32-1, then the high bit will be stored in high bit register.   
* If Z bit is 1 and the result is greater than 2^8-1, then the high bit will be stored in high bit register.  

## MOD
### Detail:
* If the type of this instruction is float, NOP will be generated instead. 

## ASR
### Detail:
* If the type of this instruction is float, NOP will be generated instead. 

## ASL
### Detail:
* If the type of this instruction is float, NOP will be generated instead.

## CMP

