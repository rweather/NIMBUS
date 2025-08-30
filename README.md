NIMBUS Computer
===============

NIMBUS was a training device designed by David G. Wong in the 1960's at
The University of Sydney for teaching students the fundamentals of
digital computer design.

The logical design is described in Wong, D.G., <a href="papers/WongDG-NIMBUS-Logical-Design-1965.pdf">Laboratory Equipment for Teaching Digital Computer Fundamentals</a>, Proceedings of I.R.E.E. Australia, February 1965, (Special Issue on Education), pp 77-83.

A longer treatment of the design of SNOCOM, NIMBUS, and Arcturus can be
found in [Wong's PhD thesis](https://ses.library.usyd.edu.au/handle/2123/28518).

Here is a picture of the NIMBUS from Wong's paper:

<img src="images/nimbus-computer.png" width="860"/>

The machine had panels with prefabricated components.  The sloped panels
in the front had collections of NOR gates and flip-flops.  The six vertical
panels from left to right are:

* Control and timing unit for the multi-phase system clock.
* Function toggle switches and a 4-bit shift register for the program counter.
* Address register and the "fixed store" (ROM).
* Instruction register with two 4-bit shift registers for the opcode and
memory address from the 8-bit instruction.
* Accumulator 8-bit shift register.
* Spare 8-bit shift register for the "store" (RAM).

Using these components, students could experiment with all manner of digital
circuits by connecting components with taper pin leads.

The "fixed store" provided fifteen 8-bit words of program "ROM" for the
machine.  Special plugs containing a minature geranium diode could be
inserted to set bits to 1, creating a "diode ROM".

In his paper, Wong provides a set of boolean equations that can be implemented
on the machine to build a simple computer:

<img src="images/nimbus-equations.png" width="860"/>

The symbols are described in the paper.  As an example, A<sub>d</sub> is the
"drive signal" or clock for the accumulator, and A'' is the value to
clock in every time the drive signal goes high.  Here is a summary
of the notation:

* A - Accumulator
* &alpha; - Signal that goes high when the accumulator is set to zero
* b - Sum output of the full adder
* C - Program counter
* K - Carry bit that is used when incrementing the program counter
* L - Carry output of the full adder
* P - Memory address register
* R - Instruction register
* S - Store register (RAM)
* V0 - Current output bit from the fixed store (ROM)
* V - Current output bit from either the fixed store or the store register
* B1, B2, B4, B8, B16 - Timing signals from the Clock and Timing Unit
* T0, T2 - Main clock from the Clock and Timing Unit with interleaved phases
* Z1, Z2 - Stop signals to halt execution temporarily for input and output

The [instruction set](doc/instruction-set.md) consists of 11 opcodes.
Wong's paper provides an example program for playing the game NIM,
which was a favourite of his.  Hence why he called the machine "NIMBUS".

## NIMBUS II

There was a successor machine called the NIMBUS II.  The shift registers
were upgraded from 8 bits to 12 bits and more memory was available.
There isn't much information online about the NIMBUS II, only a few
photographs of some of the NIMBUS II panels:

* [Control Panel](images/nimbus2-control-panel.jpg)
* [Accumulator](images/nimbus2-accumulator.jpg)
* [Shift Register Front](images/nimbus2-shift-register-front.jpg)
* [Shift Register Back](images/nimbus2-shift-register-back.jpg)
* [NOR Gate Panel Front](images/nimbus2-nor-gate-front.jpg)
* [NOR Gate Panel Back](images/nimbus2-nor-gate-back.jpg)
* [NOR Gate Panel Back Close-Up](images/nimbus2-nor-gate-closeup.jpg)
* [Kevin Rosolen holding the NOR Gate Panel](images/nimbus2-nor-gate-kevin.jpg)

Kevin Rosolen worked on the construction of the NIMBUS computers.

These photographs come from the [State of Electronics YouTube video on the NIMBUS I and NIMBUS II](https://www.youtube.com/watch?v=GQKT7O6EMRk).

## Links, Documentation, and Notes

* [Photograph of David G. Wong](images/david-g-wong.jpg)
* [David G. Wong's original paper on NIMBUS](papers/WongDG-NIMBUS-Logical-Design-1965.pdf)
* [David G. Wong's PhD thesis describing SNOCOM, NIMBUS, and ARCTURUS](https://ses.library.usyd.edu.au/handle/2123/16005)
* [State of Electronics YouTube video on the NIMBUS I and NIMBUS II](https://www.youtube.com/watch?v=GQKT7O6EMRk)
* [Control and Timing Unit](doc/timing.md)
* [Instruction Set](doc/instruction-set.md)
* [Simulation file for Logisim Evolution](logisim/Nimbus.circ)

## Contact

For more information on this project, to report bugs, or to suggest
improvements, please contact the author Rhys Weatherley via
[email](mailto:rhys.weatherley@gmail.com).
