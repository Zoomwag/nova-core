---

title: "Nova Core"
author: "Jonathan"
description: "A 16-bit accumulator-based CPU designed and implemented in Verilog."
created_at: "2026-08-28"
------------------------

# Day 1: Starting Nova Core

I started designing Nova Core as a small 16-bit CPU. I decided to use an accumulator-based architecture to keep the design simple enough to understand and build myself.

I sketched out the main parts of the processor and how instructions would move through them.

<img width="475" height="648" alt="image" src="https://github.com/user-attachments/assets/f9811907-7727-4aaf-a338-246a6b2f5a9f" />
This is the accumulator



# Day 2: Designing the ALU

Today I worked on the ALU and decided which operations Nova Core would support. I kept the instruction set fairly small rather than trying to add too many features.

I tested the basic arithmetic and logic operations separately before connecting them to the rest of the CPU.
<img width="492" height="882" alt="image" src="https://github.com/user-attachments/assets/7396de48-13b8-43dc-9402-43fd81f82a8b" />
this is the 16 bit alu


# Day 3: Registers and Program Counter

I implemented the accumulator, instruction register and program counter. The program counter is 6 bits, giving the processor 64 possible instruction addresses.

Getting all the registers to update on the correct clock edge took some debugging.

<img width="440" height="682" alt="image" src="https://github.com/user-attachments/assets/10246b7d-7d75-4973-8038-e52f54849217" />

the prgram counter

# Day 4: Memory

I added the program ROM and a small RAM module. The ROM contains 64 words and the RAM is intentionally small because this is mainly a learning CPU rather than a practical computer.


<img width="466" height="481" alt="image" src="https://github.com/user-attachments/assets/dd3f8cf4-f06a-4044-ab71-308f1c88fbe5" />
the ROM just runnning a simple program rn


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
<img width="518" height="946" alt="image" src="https://github.com/user-attachments/assets/dd0ddc10-b904-48f6-b5a5-81c3a4810412" />



# Day 8: FPGA Testing

I moved the design onto an FPGA and created a simple way of observing the CPU running.

Seeing the program counter and other signals change on real hardware was a big step because it showed that the design was not just working in simulation.

<img width="204" height="192" alt="image" src="https://github.com/user-attachments/assets/f0a04153-e9a9-4138-8056-f409929f392f" />


# Day 9: Preparing for Fabrication

I cleaned up the Verilog and prepared the design for Tiny Tapeout. I checked the modules and made sure the top-level design matched the required interface.

There were a few small synthesis issues to fix, but the core design was working by this point.


<img width="1609" height="1116" alt="image" src="https://github.com/user-attachments/assets/c79d51e5-2415-4e3f-8bd1-06697c2d3915" />



# Day 10: Final Nova Core

I finished the Nova Core design and submitted the final version for fabrication. Looking back, the hardest part was not writing the individual modules but getting all of them to work together correctly.

The project taught me a lot about how CPUs actually execute instructions and how much debugging is involved even in a relatively small processor.

<img width="2443" height="1684" alt="image" src="https://github.com/user-attachments/assets/21960aa0-2a92-442b-96e2-2886ff6c2607" />

