# Flags

Flags are stored in the [Processor Status](Registers#processor-status) register. Several of these flags have dedicated set/clear instructions. There are also several branch instructions that conditionally jump the program depending on the state of a flag. Both of the ```PLP``` (pull processor status from stack) and ```RTI``` (return from interrupt) affect all flags as they overwrite the entire contents of the processor status.

Table:

| Bit | * | Name              | Description |
|:---:|:-:|-------------------|-------|
| 0   | C | Carry             | carry in/out of arithmetic operations |
| 1   | Z | Zero              | set if an operation result is zero |
| 2   | I | Interrupt Disable | blocks maskable interrupts |
| 3   | D | Decimal Mode      | enables decimal mode |
| 4   | B | Break             | set during a `BRK` sequence |
| 5   | U | Unused            | |
| 6   | V | Overflow          | set if an operation caused a signed overflow |
| 7   | N | Negative          | set if an operation result is negative |

\* Mnemonic

### Carry Flag

The carry flag is affected by the following instructions:

- ```CLC```, ```SEC``` (clear/set carry)
- ```ADC```, ```SBC``` (add/subtract with carry)
- ```CMP```, ```CPX```, ```CPY``` (compare A/X/Y)
- ```ASL```, ```LSR``` (arithmetic left/logical right shift)
- ```ROL```, ```ROR``` (rotate left/right through carry)
- ```PLP``` (pull PS from stack)
- ```RTI``` (return from interrupt)

The following instructions are affected by the carry flag:

- ```ADC```, ```SBC``` (add/subtract with carry)
- ```ROL```, ```ROR``` (rotate left/right through carry)
- ```BCC```, ```BCS``` (branch if carry clear/set)

### Zero Flag

The zero flag is affected by the following instructions:

- ```LDA```, ```LDX```, ```LDY``` (load A/X/Y)
- ```TAX```, ```TAY```, ```TXA```, ```TYA```, ```TSX``` (transfer instructions)
- ```ADC```, ```SBC``` (add/subtract with carry)
- ```CMP```, ```CPX```, ```CPY``` (compare A/X/Y)
- ```INC```, ```INX```, ```INY``` (increment memory/X/Y)
- ```DEC```, ```DEX```, ```DEY``` (increment memory/X/Y)
- ```AND```, ```ORA```, ```EOR``` (bitwise and/or/xor)
- ```BIT``` (bit test)
- ```ASL```, ```LSR``` (arithmetic left/logical right shift)
- ```ROL```, ```ROR``` (rotate left/right through carry)
- ```PLA```, ```PLP``` (pull A/PS from stack)
- ```RTI``` (return from interrupt)

The following instructions are affected by the zero flag:

- ```BNE```, ```BEQ``` (branch if zero clear/set)

### Interrupt Disable Flag

The interrupt disable flag is affected by the following instructions:

- ```CLI```, ```SEI``` (clear/set interrupt disable)
- ```PLP``` (pull PS from stack)
- ```RTI``` (return from interrupt)

The interrupt disable flag affects only the ```IRQ``` (maskable interrupt request) routine, disabling it if set.

### Decimal Mode Flag

The decimal mode flag is affected by the following instructions:

- ```SED```, ```CLD``` (clear/set decimal mode)
- ```PLP``` (pull PS from stack)
- ```RTI``` (return from interrupt)

The following instructions are affected by the decimal mode flag:

- ```ADC```, ```SBC``` (add/subtract with carry)

### Break Flag

The break flag has no affect on any instruction. It may be affected by ```PLP```/```RTI```, but there is no instruction that can actually read the break flag. ```PHP``` (push PS to stack) and ```BRK``` (break) actually share much of the same circuitry on the chip, and both of these instructions push the PS to stack, but the value pushed will always have the break flag bit set, regardless of whether its set in the PS or not.

### Unused Flag

This bit always appears high when the PS is pushed to the stack, and has no affect on any instruction.

### Overflow Flag

The overflow flag is affected by the following instructions:

- ```CLV``` (clv overflow)
- ```ADC```, ```SBC``` (add/subtract with carry)
- ```BIT``` (bit test)
- ```PLP``` (pull PS from stack)
- ```RTI``` (return from interrupt)

The following instructions are affected by the overflow flag:

- ```BVS```, ```BVC``` (branch if overflow clear/set)

### Negative Flag

The negative flag is affected by the following instructions:

- ```LDA```, ```LDX```, ```LDY``` (load A/X/Y)
- ```TAX```, ```TAY```, ```TXA```, ```TYA```, ```TSX``` (transfer instructions)
- ```ADC```, ```SBC``` (add/subtract with carry)
- ```CMP```, ```CPX```, ```CPY``` (compare A/X/Y)
- ```INC```, ```INX```, ```INY``` (increment memory/X/Y)
- ```DEC```, ```DEX```, ```DEY``` (increment memory/X/Y)
- ```AND```, ```ORA```, ```EOR``` (bitwise and/or/xor)
- ```BIT``` (bit test)
- ```ASL```, ```LSR``` (arithmetic left/logical right shift)
- ```ROL```, ```ROR``` (rotate left/right through carry)
- ```PLA```, ```PLP``` (pull A/PS from stack)
- ```RTI``` (return from interrupt)

The following instructions are affected by the negative flag:

- ```BPL```, ```BMI``` (branch if negative clear/set)