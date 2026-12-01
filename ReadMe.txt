================================================================================
RT-Core: Standalone Real-Time Scheduling Simulator V2.0
================================================================================

Welcome to RT-Core, a standalone simulation and analysis engine for real-time
task scheduling algorithms. Originally developed as a MATLAB-based scheduling
toolbox, the project has evolved with a standalone execution port powered by
C++ and Rust components so you can run simulations natively without requiring
MATLAB.

--------------------------------------------------------------------------------
KEY ARCHITECTURE HIGHLIGHTS
--------------------------------------------------------------------------------
- Standalone Execution: Runs as an independent native application without a
  MATLAB license or environment.
- Hybrid Systems Stack: Combines C++ and Rust modules for high performance,
  memory safety, and responsive real-time scheduling simulation.
- Classic & Real-Time Algorithms: Supports scheduling techniques such as
  Round Robin, Rate Monotonic (RM), and additional real-time scheduling modes.

--------------------------------------------------------------------------------
GETTING STARTED
--------------------------------------------------------------------------------
You can run RT-Core as a Standalone Native Application (C++ & Rust port) or
use the MATLAB workflows depending on your setup.

1. STANDALONE EXECUTION (C++ & Rust Port - Recommended)
   Use this mode to run the simulator directly as an independent program
   without MATLAB.

   Step 1 - Obtain or Build the Standalone Binary:
   - Download the prebuilt standalone release package for your operating system,
     or build the C++ / Rust project files according to your build setup.

   Step 2 - Launch the Application:
   - Run the compiled standalone executable directly from your terminal or file
     explorer:
       ./rt_core
     (On Windows, run rt_core.exe)

   Step 3 - Configure Scheduling Parameters:
   - Choose your target scheduling algorithm (e.g., Round Robin, Rate Monotonic).
   - Specify the Number of Tasks and enter task attributes (such as execution
     times, periods, and deadlines) following the on-screen prompts.

--------------------------------------------------------------------------------

2. MATLAB INSTALLATION METHOD
   Use this mode if you are running the MATLAB integration package inside your
   MATLAB workspace.

   Step 1 - Installation:
   - Open MATLAB.
   - Navigate to the directory containing the package file (such as
     .mlappinstall or compressed archive).
   - Install it via double-click or the MATLAB Command Window using standard
     MATLAB installation procedures.

   Step 2 - Launching the Tool:
   - Type the launch command in the Command Window from any working directory:
       rt_core

   Step 3 - Initial Setup (GUI):
   - Select the desired scheduling Technique (Ordonnanceur) such as Round Robin
     or Rate Monotonic (RM).
   - Enter the Number of Tasks to simulate.

   Step 4 - Configuration (Command Line):
   - Complete task parameter entry (execution times, periods, deadlines) in the
     MATLAB Command Window by following the displayed prompts.

--------------------------------------------------------------------------------

3. MATLAB PORTABLE EXECUTION METHOD
   Use this mode to run the MATLAB version directly from its folder without
   permanent installation.

   Step 1 - Accessing the Folder:
   - Open MATLAB and set the current folder to the project directory:
       /path/to/rt_core/

   Step 2 - Launching the Tool:
   - Run the main interface file from the MATLAB Command Window:
       rt_core.fig

   Step 3 - Initial Setup & Configuration:
   - Choose the scheduling Technique (Ordonnanceur) and Number of Tasks in the
     GUI, then enter the remaining task parameters in the MATLAB Command Window
     as prompted.

--------------------------------------------------------------------------------
CONTACT AND SUPPORT
--------------------------------------------------------------------------------
For bug reports, feature ideas, or questions about the standalone C++/Rust port
or scheduling engine, reach out via:

- Developer : Mahdjoub Charaf Eddine
- Email     : mahdjoubcharafeddine01@gmail.com
- Facebook  : esref_meliodas
- GitHub    : https://github.com/Mahdjoub1Charafeddine/Matlab_RealTime_Scheduling.git
================================================================================