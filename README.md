<a href="https://aaltahms.github.io/">
  <picture>
    <source media="(max-width: 720px)" srcset="./assets/aymen-mobile.png">
    <img src="./assets/aymen.png" width="100%" alt="Hi, I’m Aymen Al-Tahmschi. Embedded systems and software. Open my portfolio.">
  </picture>
</a>

I study **Engineering Systems & Computing** at the University of Guelph. I like working on both ends of a wire. I’ll build the sensor, then write a tool to figure out why its readings look wrong.

[Portfolio](https://aaltahms.github.io/) · [LinkedIn](https://www.linkedin.com/in/aymen-al-tahmschi-605750219/) · [Email](mailto:aaltahms@uoguelph.ca) · [Résumés](https://aaltahms.github.io/#resumes)

## Start with the [wireless leak detector](https://github.com/aaltahms/wireless-sensor-network-labs/tree/main/leak-detector)

Two Arduino nodes sat beside my laptop. My dashboard showed bursts of packet loss. The clue was in the sequence numbers. Both radios were reporting under the same node ID, so the receiver was reading two counters as one.

I gave each node its own ID and checked the streams separately. I integrated the XBee radios and built the Web Serial dashboard. Our four-person team located **48 of 48 leaks** correctly, including all eight tests with both probes wet.

[Watch the 15-second intro](https://aaltahms.github.io/#water-leak-intro) · [Full bench demo · 2:52](https://www.youtube.com/watch?v=pDxrRaRuCJU) · [Jump to both alarms · 2:06](https://www.youtube.com/watch?v=pDxrRaRuCJU&t=126s) · [Inspect the receiver log](https://github.com/aaltahms/wireless-sensor-network-labs/blob/main/leak-detector/receiver-log.csv)

## Three experiments you can try

- **[Compare four FPGA schedules](https://aaltahms.github.io/#fpga).** Our fastest matrix multiplier used one DSP. Pipelining cut latency from 79 to 31 cycles, but the LUT estimate more than doubled. [Design notes and timing](https://github.com/aaltahms/fpga-design-and-profiling/blob/main/matrix.md)
- **[Replay an STM32 control loop](https://github.com/aaltahms/stm32-real-time-control).** We increased the gain of a simulated hot-air system by 25% and kept the PID tuning fixed. It peaked sooner and took longer to settle. [Compare the traces](https://aaltahms.github.io/#stm32)
- **[Listen to VoicePrep](https://aaltahms.github.io/#voiceprep).** Switch between two versions of the same sentence halfway through a word. I matched the average levels so the louder edit wouldn’t win by default. [C++ engine and Mac app](https://github.com/aaltahms/voiceprep)

I also built [SignalForge](https://aaltahms.github.io/signal-forge/) to inspect gaps in sensor logs, [ReverseLab](https://aaltahms.github.io/reverse-lab/) to compare C and Python decoders, and [ResolveAI](https://github.com/aaltahms/resolveai) to check proposed diagnoses against the evidence in a support ticket.

## Away from the bench

During an eight-month IT co-op at the **City of Guelph**, I built a troubleshooting agent that ran locally on the user’s computer. As a **Machine Learning Engineer at Outlier**, I’ve developed and evaluated speech recognition and conversational AI models across 20+ projects in Python, C++ and Java.

I’m looking for my next co-op in [hardware and verification](https://aaltahms.github.io/hardware-resume.pdf), [software](https://aaltahms.github.io/software-resume.pdf) or [IT and systems](https://aaltahms.github.io/it-systems-resume.pdf).
