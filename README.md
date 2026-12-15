<picture>
  <source media="(max-width: 1000px)" srcset="./assets/profile-blueprint-compact.svg">
  <img src="./assets/profile-blueprint.svg" width="100%" alt="Aymen Al-Tahmschi · Engineering Systems &amp; Computing at the University of Guelph">
</picture>

<p align="center">
  <a href="https://aaltahms.github.io/"><img alt="Portfolio" src="./assets/portfolio.svg"></a>&nbsp;<a href="https://www.linkedin.com/in/aymen-al-tahmschi-605750219/"><img alt="LinkedIn" src="./assets/linkedin.svg"></a>
  <a href="mailto:aaltahms@uoguelph.ca"><img alt="Email Aymen" src="./assets/email.svg"></a>&nbsp;<a href="https://aaltahms.github.io/software-resume.pdf"><img alt="Download my software résumé" src="./assets/resume.svg"></a>
</p>

## Hi, I’m Aymen

I’m an **Engineering Systems & Computing co-op student at the University of Guelph**, and I expect to graduate in May 2028. I like being able to follow a problem across hardware and software. I’ve traced missing readings in sensor logs, written C++ that processes live microphone audio, and helped people get a Windows laptop working again.

- **At Outlier**, I’m a freelance **Machine Learning Engineer**. I’ve developed and evaluated speech-recognition and conversational AI models across 20+ projects in Python, C++, and Java. I’ve also reviewed 250+ AI-generated code samples and fixed logic errors in 100+ implementations.
- **At the City of Guelph**, I spent eight months on the IT service desk. I built a troubleshooting agent that ran on a user’s computer, wrote PowerShell and Python tools for the team, and presented software solutions to City IT staff.
- **For my next co-op**, I’m interested in embedded systems, digital hardware, and software engineering. [Résumés by role](https://aaltahms.github.io/#resumes)

## Featured projects

<table>
  <tr>
    <td width="50%" valign="middle">
      <a href="https://aaltahms.github.io/#water-leak-intro"><img src="https://aaltahms.github.io/water-leak/intro.jpg" width="100%" alt="Watch the 15-second overview of the wireless leak detector"></a>
    </td>
    <td width="50%" valign="top">
      <h3>Wireless leak detector</h3>
      <p>I built the browser receiver and integrated two Arduino nodes. Our team’s prototype identified the right room in <strong>48 of 48</strong> leak tests, including eight with both rooms wet.</p>
      <p><code>Arduino</code> <code>ZigBee</code> <code>Web Serial</code></p>
      <p><a href="https://aaltahms.github.io/water-leak/intro.mp4">15s intro</a> · <a href="https://www.youtube.com/watch?v=pDxrRaRuCJU">2:52 demo</a> · <a href="https://github.com/aaltahms/wireless-sensor-network-labs/tree/main/leak-detector">Code &amp; data</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>VoicePrep</h3>
      <p>A Mac app and Audio Unit for speech. Compare a take before and after processing. In live use, the limiter looks 5 ms ahead to catch peaks.</p>
      <p><code>C++</code> <code>AppKit</code> <code>Audio Unit</code></p>
      <p><a href="https://github.com/aaltahms/voiceprep/releases/tag/v0.1.0">Get the app &amp; plug-in</a> · <a href="https://github.com/aaltahms/voiceprep">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>SignalForge</h3>
      <p>A tool for finding gaps in sensor logs. Replay a simulated jump from sample 39 to 50, or follow a late reading back to its place in the sequence.</p>
      <p><code>Python</code> <code>JavaScript</code> <code>Serial I/O</code></p>
      <p><a href="https://aaltahms.github.io/signal-forge/">Replay a recording</a> · <a href="https://github.com/aaltahms/signal-forge">Code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>ResolveAI</h3>
      <p>A Mac support app with 12 read-only checks and 17 guided procedures. Its repair lab writes a value to a sample service and reads it back to verify the fix.</p>
      <p><code>React</code> <code>TypeScript</code> <code>SQLite</code></p>
      <p><a href="https://github.com/aaltahms/resolveai/blob/main/docs/screenshots/mac-checks.png">See the diagnostics</a> · <a href="https://github.com/aaltahms/resolveai">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Six-bit FPGA adder</h3>
      <p>I rebuilt a VHDL adder and its board display from coursework. The testbench checks all 8,192 inputs, including both carry-in values for each pair of operands.</p>
      <p><code>VHDL</code> <code>GHDL</code> <code>Nexys A7</code></p>
      <p><a href="https://github.com/aaltahms/hierarchical-6-bit-fpga-adder/actions">Simulation runs</a> · <a href="https://github.com/aaltahms/hierarchical-6-bit-fpga-adder">Code</a></p>
    </td>
  </tr>
</table>

**More to explore.** ReverseLab lets you replay the exact input where a C function and a Python rewrite disagree. My incident-reporting CLI turns ticket records into reproducible HTML and JSON reports. [ReverseLab demo](https://aaltahms.github.io/reverse-lab/) · [Incident reporting code](https://github.com/aaltahms/gitlab-cicd-incident-report)

## My toolkit

- **Languages** · Python, C, C++, Java, TypeScript, JavaScript, SQL, PowerShell
- **Hardware & firmware** · VHDL, Verilog, SystemVerilog, Vivado, Vitis HLS, STM32, FreeRTOS
- **Applications & testing** · React, Node.js, AppKit, SQLite, GitHub Actions, NVC, GHDL
- **Signals & modelling** · MATLAB, Simulink, audio DSP, real-time control

## Course projects at Guelph

- **Wireless sensor networks.** I measured the time from water contact to an alert. The median was **1.19 s across 24 trials**. You can [reproduce the timing results](https://github.com/aaltahms/wireless-sensor-network-labs/tree/main/leak-detector#reproduce-the-timing-results) or explore [a 100-node routing simulation](https://github.com/aaltahms/wireless-sensor-network-labs/tree/main/grid-routing).
- **Embedded reconfigurable computing.** Our team carried a four-bit VHDL ALU into a two-lane SIMD processor. You can rerun the original testbench, check all **2,048** ALU inputs, and explore the FPGA timing and profiling results, including our **106-to-34-cycle** matrix multiplier. [FPGA designs and measurements](https://github.com/aaltahms/fpga-design-and-profiling)
- **Real-time systems.** We ran a **200 ms** control loop on an STM32F429. Increasing the simulated plant gain made it peak sooner but take longer to settle. The original control functions, a portable replay, and the board results are available together. [STM32 control and scheduling](https://github.com/aaltahms/stm32-real-time-control)

I’ve also worked on the mechanical side. I’ve taken an assembly apart, measured the pieces, modelled them in SolidWorks, and put it back together to check that it still worked.

If you’re building embedded systems, audio tools, or software that helps people troubleshoot, I’d love to hear what you’re working on. [aaltahms@uoguelph.ca](mailto:aaltahms@uoguelph.ca) · [LinkedIn](https://www.linkedin.com/in/aymen-al-tahmschi-605750219/)
