---

title: "Nova Core"
author: "Jonathan"
description: "A 16-bit accumulator-based CPU designed and implemented in Verilog."
created_at: "2026-08-28"
------------------------

# Day 1: Starting Nova Core

I started designing Nova Core as a small 16-bit CPU. I decided to use an accumulator-based architecture to keep the design simple enough to understand and build myself.

I sketched out the main parts of the processor and how instructions would move through them.


# Day 2: Designing the ALU

Today I worked on the ALU and decided which operations Nova Core would support. I kept the instruction set fairly small rather than trying to add too many features.

I tested the basic arithmetic and logic operations separately before connecting them to the rest of the CPU.


# Day 3: Registers and Program Counter

I implemented the accumulator, instruction register and program counter. The program counter is 6 bits, giving the processor 64 possible instruction addresses.

Getting all the registers to update on the correct clock edge took some debugging.


# Day 4: Memory

I added the program ROM and a small RAM module. The ROM contains 64 words and the RAM is intentionally small because this is mainly a learning CPU rather than a practical computer.

I tested reading and writing values and fixed a couple of mistakes in the addressing logic.


# Day 5: Control Unit

Today I connected the instruction decoder to a control unit. This was probably the most confusing part so far because one instruction can require several different control signals.

I spent quite a bit of time tracing signals through the design to find why one instruction was not behaving correctly.



# Day 6: First Full CPU Simulation

I connected the main modules together and ran Nova Core as a complete CPU for the first time.

It did not work immediately. The program counter and accumulator were not changing as expected, so I went back through the simulation waveforms and found an error in the control logic.



# Day 7: Debugging

I focused mainly on debugging rather than adding new features. I tested individual instructions and watched the accumulator, program counter and instruction register during execution.

After fixing the control signals, the basic instruction sequence finally ran correctly.



# Day 8: FPGA Testing

I moved the design onto an FPGA and created a simple way of observing the CPU running.

Seeing the program counter and other signals change on real hardware was a big step because it showed that the design was not just working in simulation.


# Day 9: Preparing for Fabrication

I cleaned up the Verilog and prepared the design for Tiny Tapeout. I checked the modules and made sure the top-level design matched the required interface.

There were a few small synthesis issues to fix, but the core design was working by this point.



# Day 10: Final Nova Core

I finished the Nova Core design and submitted the final version for fabrication. Looking back, the hardest part was not writing the individual modules but getting all of them to work together correctly.

The project taught me a lot about how CPUs actually execute instructions and how much debugging is involved even in a relatively small processor.

![Final Nova Core](images/day10-final.png)
