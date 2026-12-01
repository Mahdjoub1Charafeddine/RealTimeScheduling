<div align="center">

<!-- تأكد من مطابقة اسم الصورة وحالة الأحرف داخل مجلد assets -->
<img src="assets/rt-core-logo.jpg" alt="RT-Core Logo" width="220" />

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

## Repository Contents (What's Included)

This repository includes both the **standalone C++ & Rust installer** and the **original MATLAB toolbox files**:

* `Ordonnanceur_SetupVfinall.exe` — Standalone Windows installer for the **RT-Core** application (built with **C++** and **Rust** components) to run without MATLAB.
* `esrord toolbox/` — Files for installing and integrating the scheduling toolbox into **MATLAB**.
* `esrord Portable/` — Portable **MATLAB** version that can be run directly from its folder without formal installation.
* `assets/` — Visual assets and branding resources (such as the project logo).
* `README.md`, `ReadMe.txt`, `LISEZMOI.txt` — Project documentation and notes.

---

## Academic Use Cases

* **Real-Time Systems & Control Courses:** Demonstrate periodic and aperiodic task scheduling, deadlines, and CPU utilization in university labs.
* **Operating Systems Labs:** Compare scheduling algorithms (such as **Round Robin** and **Rate Monotonic (RM)**) across different task sets.
* **Student Projects & Research:** Experiment with scheduling parameters without needing a MATLAB environment when using the standalone installer.

---

## Installation & Getting Started

### 1. Standalone Windows Setup (`Ordonnanceur_SetupVfinall.exe` — Recommended)

Use this installer to set up **RT-Core** as a standalone program without MATLAB:

1. **Run the Installer:** Download or locate `Ordonnanceur_SetupVfinall.exe` in the repository and double-click it to start the installation wizard.
2. **Follow Setup Prompts:** Choose your installation directory and complete the setup steps on screen.
3. **Launch & Configure:** Open the installed **RT-Core** application from your Start Menu or installation folder, select the scheduling algorithm (e.g., **Round Robin**, **Rate Monotonic (RM)**), enter the **Number of Tasks**, and provide task parameters (execution times, periods, deadlines) as prompted.

---

### 2. MATLAB Toolbox Installation (`esrord toolbox/`)

Use this method if you want to install the toolbox inside **MATLAB**:

1. **Open MATLAB:** Launch **MATLAB** and navigate to the `esrord toolbox` folder.
2. **Install the Toolbox:** Open or install the toolbox package file following standard MATLAB toolbox installation steps.
3. **Launch & Configure:** Run the toolbox command in the **MATLAB Command Window**, choose the scheduling **Technique (Ordonnanceur)** and **Number of Tasks** in the GUI, then enter the remaining task parameters in the **MATLAB Command Window**.

---

### 3. MATLAB Portable Execution (`esrord Portable/`)

Use this method to run the portable **MATLAB** version directly without permanent installation:

1. **Set Current Folder in MATLAB:** Open **MATLAB** and set the current working directory to the `esrord Portable` folder.
2. **Launch the Interface:** Run the main `.fig` interface file from the **MATLAB Command Window**.
3. **Configure Parameters:** Select the scheduling **Technique (Ordonnanceur)** and **Number of Tasks** in the GUI, then enter task parameters (execution times, periods, deadlines) in the **MATLAB Command Window** as prompted.

---

## Contact & Support

For academic collaboration, bug reports, feature suggestions, or questions regarding **RT-Core**:

* **Developer:** Mahdjoub Charaf Eddine
* **Email:** `mahdjoubcharafeddine01@gmail.com`
* **Facebook:** `esref_meliodas`
* **GitHub:** `https://github.com/Mahdjoub1Charafeddine/Matlab_RealTime_Scheduling.git`