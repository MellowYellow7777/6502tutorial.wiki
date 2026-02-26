# Registers

## What is a Register?

A register is a memory component that can hold multiple bits of data. Registers are typically connected to a data bus, and have control signals that can enable the register to be read to or written by the contents of the bus. With multiple registers/other components connected to a single data bus, data can be moved around and manipulated between components by sending multiple control signals at once. For instance, if you have registers A and X both connected to the data bus, sending both the A read enable and X write enable control signals will put the contents of A onto the bus, and on the next clock pulse, write the bus contents to the X register. Effectively transferring the contents of the A register to the X register.

## Registers in the 6502

### Accumulator

The accumulator, also called the A register, is the main register used for manipulating data via arithmetic and logical (bitwise) operations. For example, the instruction ```ADD 5``` would take the contents of the A register, add 5, and then store the result right back into the A register.

### Index Registers

The X and Y registers are mainly used as memory offsets. Here's an example of how they can be used:

```asm
LDA #$FF    ; load A with value 0xFF (255)
LDX #0      ; load X with value 0
loop:
STA $40,X   ; store A at address 0x40 + X
INX         ; increment X
CPX #$20    ; compare X to value 0x20
BNE loop    ; branch if not equal
```

This program will write 0xFF to every memory address from 0x40 up to but not including 0x60. It uses 0x40 as a base address and uses X (initialized to 0, incremented up to 0x20) as an offset.

Even though the X and Y registers are very similar, and have many of the same instructions, there are some nuances that set them apart. Particularly in the behavior of their indirect addressing modes. See [Addressing Modes](Addressing_Modes). todo: section link

### Stack Pointer

The stack pointer, also called the SP register, is used as a memory offset from the fixed base address $0100. The stack pointer is an 8 bit register, which can hold any value from $00 to $FF, making its effective range at memory addresses $0100 to $01FF. In this range, data can be pushed and pulled via stack instructions, and the stack pointer is automatically updated accordingly.

### Processor Status

The processor status, also called the PS register or P register, is an 8 bit register, with each of its bits representing a flag state. See [Flags](Flags).

### Program Counter

The program counter, also called PC or the PC register, is actually two 8 bit registers in hardware, that together effectively hold a 16 bit value. This covers the entire addressable memory range from $0000 to $FFFF. This register holds the memory address of the next instruction to be executed. This is kept track of automatically, but can also be set or modified via instructions such as the `JMP` (jump) instruction.