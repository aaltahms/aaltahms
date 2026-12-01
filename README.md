<picture>
  <source media="(max-width: 1000px)" srcset="./assets/blueprint-compact.svg">
  <img src="./assets/blueprint.svg" width="100%" alt="Aymen Al-Tahmschi’s engineering notebook. FPGA matrix multiplier, 106 to 34 clock cycles.">
</picture>

I’m **Aymen Al-Tahmschi**, an Engineering Systems & Computing co-op student at the **University of Guelph**. I expect to graduate in May 2028. I like figuring out what a system is waiting for. Sometimes it’s an FPGA waiting on memory. Sometimes it’s a sensor reading that arrives just after the software has counted it as missing.

[Engineering portfolio](https://aaltahms.github.io/) · [Résumés](https://aaltahms.github.io/#resumes) · [LinkedIn](https://www.linkedin.com/in/aymen-al-tahmschi-605750219/)

## Where the 72 cycles went

In a ZedBoard lab, our team compared **21 FPGA matrix-multiplier configurations**. Unrolling the product loop let the hardware do several multiplications at once. Splitting both input arrays into banks let it read the operands in parallel, too. With both changes, worst-case latency fell from **106 to 34 clock cycles** in C/RTL co-simulation.

Those 72 cycles came at a cost. The optimized design used **three DSP blocks**, up from **one** in the baseline.

## Projects you can try

### SignalForge · Can you tell a late reading from a lost one?

In the simulated recording, sequence 39 is followed by 50. Step through that gap, then open the delayed-reading example to see what changes when a sample comes back. The Python collector timestamps arrivals and the browser keeps them in their original order during replay. [Open the recording](https://aaltahms.github.io/signal-forge/) · [Source](https://github.com/aaltahms/signal-forge)

### VoicePrep · What does 5 ms buy a limiter?

I built a native Mac app and Audio Unit for spoken audio. In the live processor, a 5 ms delay gives the limiter time to respond to an incoming peak. The C++ audio callback uses preallocated storage and takes no locks. You can compare the original and processed takes at the same playback position. [Mac app and plug-in](https://github.com/aaltahms/voiceprep/releases/tag/v0.1.0) · [Verification notes](https://github.com/aaltahms/voiceprep/blob/main/docs/verification.md)

### ResolveAI · How do you know a repair worked?

A successful command is one clue. In my local troubleshooting lab, the app also writes a fresh value to a sample service and reads it back. That check sits alongside 12 read-only Mac diagnostics and 17 guided procedures. [Explore the diagnostics and repair tests](https://github.com/aaltahms/resolveai)

<details>
<summary><strong>More from my bench</strong> · digital logic, test tools, and firmware</summary>

- **FPGA adder.** I reconstructed a six-bit VHDL adder from coursework and tested every pairing of operands with both carry-in values. That’s all 8,192 combinations, with the GHDL checks available to rerun. [Source and simulation](https://github.com/aaltahms/hierarchical-6-bit-fpga-adder)
- **ReverseLab.** Two bytes, `12 34`, are enough to show how a Python rewrite and its C reference can disagree on byte order. The viewer preserves the exact input and both outputs so you can inspect the difference. [Open the replay](https://aaltahms.github.io/reverse-lab/) · [Source](https://github.com/aaltahms/reverse-lab)
- **Incident reporting.** My Python CLI turns incident records into reproducible HTML and JSON reports. It rejects duplicate IDs before computing backlog age and closure times. GitHub Actions runs the same 19 tests on three Python versions. [Source and pipeline](https://github.com/aaltahms/gitlab-cicd-incident-report)
- **STM32 control.** Our real-time systems team ran a 200 ms PID loop on an STM32F429 against a simulated hot-air plant. Raising the plant gain by 25% changed estimated settling time from 2.0 to 3.6 seconds. Both recorded trials met every loop deadline.

</details>

## Engineering at work

### Outlier · Machine Learning Engineer, freelance

March 2025–present. I’ve developed and evaluated speech-recognition and conversational AI models across 20+ projects in Python, C++, and Java. I’ve also reviewed 250+ AI-generated code samples and reworked 100+ implementations with logic defects. A large part of the job is explaining why a solution fails and what a better implementation does differently.

### City of Guelph · IT Service Desk Support Co-op

January–August 2026. I built a troubleshooting agent that ran locally on a user’s computer and diagnosed common software issues. I also debugged hardware, Windows, and network problems, wrote PowerShell and Python tools for account checks and device inventory, and presented software solutions to the City IT team.

## At Guelph

My coursework spans digital systems design, computer architecture, real-time systems, wireless sensor networks, signal processing, and large-scale software architecture. In hardware labs I work with **VHDL, Verilog, SystemVerilog, Vivado, and HLS**. For modelling and controls I use **MATLAB and Simulink**.

<details>
<summary><strong>Three more lab notes</strong> · processors, profiling, and language tools</summary>

- **Restoring a CPU.** I integrated recovered ALU and decoder logic with a 16-register datapath, then ran a 15-instruction program in simulation. Three testbenches checked the rebuilt CPU, including overflow, reset, and program-counter wrap.
- **Finding the bottleneck.** On a Zynq Cortex-A9, our team profiled matrix multiplication at different sizes. At 16 × 16, UART output took 93% of sampled execution time. At 64 × 64, multiplication itself took the largest share at 60%.
- **Testing a language pipeline.** On a course team building a Python tokenizer and part-of-speech tagger, I owned QA and documentation. I tested both stages individually and checked what happened when tokens flowed from one to the other.

</details>

I’m interested in co-op opportunities across embedded systems, digital hardware, and software engineering. [Connect on LinkedIn](https://www.linkedin.com/in/aymen-al-tahmschi-605750219/)
