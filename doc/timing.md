Clock and Timing Unit
=====================

## Input Clock

The input clock is either 50kHz or 5Hz depending upon the setting of a
switch that selects between two multivibrator oscillators.  The output is
alternating T0 and T2 clock pulses that look like this:

<img src="timing-t0-t2.png" width="860"/>

Each instruction needs 32 clock pulses to execute, which is divided up
into four phases: &Phi;0, &Phi;1, &Phi;2, and &Phi;3.

## Timing Signals

The T2 clock is fed into a 5-bit counter that generates trains of pulses
at 1/2, 1/4, ..., 1/32 of the T2 rate, called B1, B2, B4, B8, and B16.  Two
extra signals called &Delta;<span style="text-decoration:overline">B</span>4
and &Delta;<span style="text-decoration:overline">B</span>16 are also
generated, which are short pulses after the negative-going edges of B4 and B16.

<img src="timing-b1-to-b16.png" width="860"/>

## Control

The timing signals are used to control what needs to happen at different
phases of the instruction fetch/execute cycle.  For example, bits are
shifted into the address register when the boolean equation
"P<sub>d</sub> = <span style="text-decoration:overline">B</span>8 &and;
<span style="text-decoration:overline">B</span>4 &and; T0" is true.
This occurs when B8 is low, B4 is low, and T0 is high, as shown here:

<img src="timing-b1-to-b16-Pd.png" width="860"/>

The first set of bars corresponds to shifting the contents of the program
counter into the address register.   The second set of bars corresponds to
shifting the address field of an instruction into the address register.
Other phases of instruction execution are treated similarly.

Multiple signals amongst T2, B1, B2, ..., B16 will be changing at once. 
Taking actions on these edges is dangerous because gate propagation delays
may lead to glitches and false clocking.  To address this, T0 is AND'ed
into the boolean equation for the control signal.  Because T0 doesn't change
when T2, B1, B2, ..., B16 change, the resulting control pulse is clean and
glitch-free.

The following table describes the higher-level control signals that are
used by the machine (T0 is implicitly AND'ed into all of these):

<table border="1">
<tr><td><b>Signal</b></td><td><b>B1</b></td><td><b>B2</b></td><td><b>B4</b></td><td><b>B8</b></td><td><b>B16</b></td><td><b>Other Condition</b></td><td><b>Description</b></td></tr>
<tr><td>P<sub>d</sub></td><td> </td><td> </td><td>0</td><td>0</td><td> </td><td> </td><td>Shift into the address register</td><tr>
<tr><td>R<sub>od</sub></td><td> </td><td> </td><td>1</td><td>1</td><td>0</td><td> </td><td>Shift into the opcode (order) part of the instruction register</td><tr>
<tr><td>R<sub>Ad</sub></td><td> </td><td> </td><td>0</td><td> </td><td> </td><td> </td><td>Shift into the address part of the instruction register</td><tr>
<tr><td><span style="text-decoration:overline">K</span>'</td><td> </td><td> </td><td> </td><td>0</td><td> </td><td> </td><td>Reset K flip-flop to zero</td><tr>
<tr><td><span style="text-decoration:overline">L</span>'</td><td> </td><td> </td><td> </td><td>0</td><td> </td><td> </td><td>Reset L flop-flop to zero (L is the carry flag)</td><tr>
<tr><td>K'</td><td> </td><td> </td><td> </td><td>1</td><td> </td><td>C<sub>0</sub></td><td>Set K flip-flop to one if C<sub>0</sub> is zero</td><tr>
<tr><td>L'</td><td> </td><td> </td><td> </td><td>1</td><td> </td><td> </td><td>Set L flop-flop to the current carry bit</td><tr>
<tr><td>C<sub>d</sub></td><td> </td><td> </td><td>0</td><td> </td><td> </td><td> </td><td>Shift into the counter register (program counter)</td><tr>
<tr><td>A<sub>d</sub></td><td> </td><td> </td><td> </td><td>1</td><td>1</td><td>R<sub>6</sub></td><td>Shift into the accumulator</td><tr>
<tr><td>S<sub>d</sub></td><td> </td><td> </td><td> </td><td>1</td><td>0</td><td>W<sub>15</sub></td><td>Shift into the store register if the address register is set to 15</td><tr>
</table>

Two additional control signals Z<sub>1</sub> and Z<sub>2</sub> are used to
halt the machine temporarily to prompt for input (instruction 0000) or to
display output (instruction 0001).  Pressing the resume button restarts
execution of the program.

* Z<sub>1</sub> = <span style="text-decoration:overline">R</span><sub>6</sub> &and; <span style="text-decoration:overline">R</span><sub>5</sub> &and; <span style="text-decoration:overline">R</span><sub>4</sub> &and; &Delta;<span style="text-decoration:overline">B</span>16
* Z<sub>2</sub> = <span style="text-decoration:overline">R</span><sub>6</sub> &and; <span style="text-decoration:overline">R</span><sub>5</sub> &and; R</span><sub>4</sub> &and; &Delta;<span style="text-decoration:overline">B</span>16

Note: Because R<sub>7</sub> is not mixed into these signals, instructions
1000 and 1001 are mirror copies of 0000 and 0001.  This isn't a problem
because 1000 and 1001 are unused by the 11 instructions in the instruction set.
