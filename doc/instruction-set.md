NIMBUS I Instruction Set
========================

## Instruction Format

Instructions have two 4-bit fields.  The 4-bit opcode is in the high bits,
and a memory address is in the low bits.

There are 11 valid instructions and 5 illegal instructions.  Due to how the
logic of the machine works, illegal instructions perform the effect of other
valid instructions.

There is a single writable memory location called the "store" at address 15.
All other addresses refer to read-only program memory.

## Example Program

The following example comes from David G. Wong's paper on the NIMBUS.
It plays a simple game of NIM:

<img src="../images/nim-program.png" width="860"/>

## 0000 - INPUT

Illuminates the Z1 light and stops the computer so that the user may
enter a new 8-bit value into the accumulator with the SET button.
The memory address field is ignored.

## 0001 - OUTPUT

Illuminates the Z2 light and stops the computer so that the user may
observe the value in the accumulator.  The memory address field is ignored.

## 0010 - TRANSFER IF NEGATIVE

Transfer control to the address in the instruction if the accumulator is
negative; that is, the MSB is set to 1.

## 0011 - UNCONDITIONAL TRANSFER

Transfer control to the address in the instruction.

## 0100 - STORE

Store the contents of the accumulator into the store register (address 15).
If the memory address field is set to anything other than 15, the store
request will be ignored.

## 0101 - BRING

Load the contents of the memory address in the instruction into the
accumulator, bringing it in from memory.

## 0110 - ADD

Adds the contents of the memory address in the instruction to the
accumulator, with the result stored in the accumulator.

## 0111 - SUBTRACT

Subtracts the contents of the memory address in the instruction from the
accumulator, with the result stored in the accumulator.

## 1000 - Illegal Instruction

Due to how the logic of the machine works, this will have the same
effect as "0000 - INPUT".

## 1001 - Illegal Instruction

Due to how the logic of the machine works, this will have the same
effect as "0001 - OUTPUT".

## 1010 - TRANSFER IF ZERO

Transfer control to the address in the instruction if the value in the
accumulator is zero.

## 1011 - Illegal Instruction

???

## 1100 - ACCUMULATE IN STORE

Adds the accumulator to the contents of the store and writes the result
back to the store.

If the memory address field is set to anything other than 15, the write
back to the store will be ignored.

## 1101 - Illegal instruction

Due to how the logic of the machine works, this will have the same
effect as "0101 - BRING".

## 1110 - EXTRACT

Bitwise AND of the contents of the memory address in the instruction
with the accumulator, with the result stored in the accumulator.

## 1111- Illegal instruction

Due to how the logic of the machine works, this will have the same
effect as "0111 - SUBTRACT".
