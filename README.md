<div align="center">

<!-- ضع صورة الشعار داخل مجلد assets بنفس الاسم أو عدّل المسار -->
<img src="assets/rt-core-logo.png" alt="RT-Core Logo" width="220" />

# RT-Core

*Deterministic real-time scheduling. Native C++ & Rust engine. Built for universities and systems engineering.*

![C++](https://img.shields.io/badge/Engine-C%2B%2B-00599C?style=flat-square)
![Rust](https://img.shields.io/badge/Core-Rust-DEA584?style=flat-square)
![MATLAB](https://img.shields.io/badge/Legacy-MATLAB%20Toolbox-0076A8?style=flat-square)
![Academic](https://img.shields.io/badge/Domain-University%20%26%20RTS-1f6feb?style=flat-square)
![Version](https://img.shields.io/badge/Release-V2.0-2ea043?style=flat-square)

</div>

---

> **Academic & Engineering Focus:** Designed for university courses, lab sessions, and research in **Real-Time Systems (RTS)**, **Operating Systems**, and **Embedded / Control Engineering** — allowing students, professors, and researchers to simulate and compare scheduling algorithms natively without requiring a MATLAB license.

---

## Overview & Key Features

**RT-Core** originally began as a MATLAB real-time scheduling toolbox and has evolved into a **standalone native simulator (V2.0)** powered by **C++** and **Rust**. It provides both a fast native runtime and full compatibility with the original MATLAB workflows.

* **University & Teaching Ready:** Built to support practical coursework and academic verification of real-time scheduling algorithms such as **Round Robin**, **Rate Monotonic (RM)**, and other classic scheduling strategies.
* **Standalone Native Port (C++ & Rust):** Runs as an independent compiled executable with zero external runtime or MATLAB dependencies.
* **Dual Environment Support:** Choose between the standalone C++/Rust binary or the MATLAB toolbox (installed or portable mode).

---

## Academic Use Cases

* **Real-Time Systems & Control Courses:** Demonstrate periodic and aperiodic task scheduling, deadlines, and CPU utilization in university labs.
* **Operating Systems Labs:** Compare preemptive and non-preemptive scheduling behaviors across different task sets.
* **Student Projects & Research:** Rapidly benchmark scheduling parameters without proprietary software barriers.

---

## Getting Started

### 1. Standalone Execution (C++ & Rust Port — Recommended)

Run **RT-Core** directly as an independent native application without MATLAB:

1. **Obtain or Build the Standalone Binary:**
   * Download the prebuilt standalone release binary for your operating system, or compile the C++ / Rust source files using your build setup.

2. **Launch the Simulator:**
   ```bash
   ./rt_core