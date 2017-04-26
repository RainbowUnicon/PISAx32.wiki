# Arithmetic Instructions
## Opcode
### Syntax:
CCCC IIIII DDDDD X L SSSSSSSSSSSSSSSS

## Format
### Syntax:
{cond} {instr} _src_ _dest_
### Where:
* cond:    condition
* instr:   instruction name
* _src_:   source register or 16 bit immediate
* _dest_ : destination Register
### Detail:
* If _src_ is a register, L bit will be 0.
* If _src_ is a 16 bit immediate, L bit will set.
