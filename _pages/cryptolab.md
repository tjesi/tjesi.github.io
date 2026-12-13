---
title: "CRYPTO-LAB"
permalink: /cryptolab/
---

The CRYPTO-LAB was established in 2023 for theoretical and practical cryptographic research and education, funded with NOK 765,000 from the scientific equipment fund of the [IE Faculty](https://www.ntnu.edu/ie/research). The lab is located at [Electro A175](https://link.mazemap.com/B0eIPDBB), and is used by researchers in the [NTNU Applied Cryptology Lab](/nacl/), by my master's students, and by students in TTM4205.

## Cryptagile

From 2027, the lab will be central to the project "Cryptagile: Agile Post-Quantum Cryptography for Resilient Digital Ecosystems" (2027–2032), funded by the Research Council of Norway, where I lead the work package on secure post-quantum implementations. The goal is to develop high-assurance implementations of post-quantum primitives and protocols, including hybrid schemes and post-quantum anonymous credentials, that are efficient, formally verified, and secure against side-channel and fault attacks, resulting in open-source code for FPGA and RISC-V platforms. We will use the lab to evaluate the physical security of these implementations, and we will hire PhD candidates to work on these topics. Open positions will be announced at [iacr.org/jobs](https://iacr.org/jobs).

## Teaching

The lab is used in the course [TTM4205 Secure Cryptographic Implementations](http://ttm4205.iik.ntnu.no), where students carry out a side-channel lab assignment on real hardware. The hands-on training in the course was developed with support from an [Excited](https://www.ntnu.edu/excited) mini-project, described in [Cracking the Code](https://www.ntnu.edu/excited/insights-from-mini-projects).

## Master's Theses

My master's students use the lab as their office in the spring semester, and for experiments in their theses, for example:

- Nora Mosand Viken – "[Power-Based Side-Channel Evaluation of MAYO and Masking Countermeasures](/files/Nora.pdf)" (2026)
- Harald Haaland Paaske – "[Investigating the new post-quantum key encapsulation mechanism HQC](/files/Harald.pdf)" (2026)

## Equipment

- **ChipWhisperer-Husky:** capture board for side-channel and fault injection experiments, with a 12-bit ADC at 200 MS/s, clock and voltage glitching, and flexible triggering ([more info](https://chipwhisperer.readthedocs.io/en/latest/Capture/ChipWhisperer-Husky.html)).
- **ChipWhisperer Level 1 Starter Kit:** a ChipWhisperer-Lite capture board with a CW308 UFO base board and 8-bit XMEGA and 32-bit Arm STM32F0 and STM32F3 targets, for power analysis and fault injection ([more info](https://chipwhisperer.readthedocs.io/en/latest/Starter%20Kits/SCAPACK-L1.html)).
- **ChipWhisperer-Nano:** several low-cost boards with a built-in Arm Cortex-M4 (STM32F303) target, used for power analysis and voltage glitching in teaching ([more info](https://chipwhisperer.readthedocs.io/en/latest/Starter%20Kits/ChipWhisperer-Nano.html)).
- **Dell OptiPlex 7010 Plus Tower:** eight desktop computers with Intel Core i9-13900 processors (24 cores, 32 threads), 64 GB RAM, 1 TB storage, and AMD Radeon RX 6500 graphics ([more info](https://www.delltechnologies.com/asset/en-us/products/desktops-and-all-in-ones/technical-support/optiplex-tower-7010-plus-technical-guidebook.pdf)).
- **Dell Pro Max with NVIDIA GB10:** a compact AI workstation with the NVIDIA GB10 Grace Blackwell Superchip, 128 GB unified memory, and up to one petaflop of FP4 AI performance, running NVIDIA DGX OS. It will be used for AI-assisted cryptanalysis, benchmarking, and formal verification ([more info](https://www.dell.com/en-us/blog/dell-pro-max-with-gb10-purpose-built-for-ai-developers/)).

<div class="lab-photos">
  <figure>
    <img src="/images/cwhusky.jpg" alt="ChipWhisperer-Husky">
    <figcaption>ChipWhisperer-Husky</figcaption>
  </figure>
  <figure>
    <img src="/images/optiplex.jpg" alt="Dell OptiPlex 7010 Plus Tower">
    <figcaption>Dell OptiPlex 7010 Plus Tower (image: Dell)</figcaption>
  </figure>
  <figure>
    <img src="/images/i9.jpg" alt="Intel Core i9 processor">
    <figcaption>Intel Core i9 (image: Intel)</figcaption>
  </figure>
  <figure>
    <img src="/images/gb10-desk.jpg" alt="Dell Pro Max with NVIDIA GB10 on a desk">
    <figcaption>Dell Pro Max with NVIDIA GB10 (image: Dell)</figcaption>
  </figure>
  <figure>
    <img src="/images/gb10.jpg" alt="Exploded view of the Dell Pro Max with NVIDIA GB10">
    <figcaption>Inside the GB10 (image: Dell)</figcaption>
  </figure>
</div>
