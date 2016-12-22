Welcome to the polca-toolbox wiki!

# POLCA Overview

## h2. Programming model insights

## tools

The set of tools provided by POLCA consists of the following components.

![POLCA tools diagram](./__misc__/img/POLCA tools diagram.png "Anatomy of the POLCA tool set")

### C source to source transformation tool

###  Haskell transformations

The Haskell transformations tool consists of two parts:

* **H2H**: Haskell-to-Haskell transformations, which realize mathematical equivalences of algorithmic structures into actual transformations of Haskell code,

* **H2C**: Haskell-to-C transformations, to generate C-code from specifications in Haskell of algorithmic structures.

### POGADE

### PoRoTo

The PoRoTo tool automatises several tasks related to the compilation of C code
aimed at its execution on FPGAs. 

The tool expects a set of C source files containing
the code to be executed on a CPU and a separate file containing a C function
that will be translated to VHDL, compiled, synthesised and sent to the target FPGA
accelerator board. The code on the CPU side will be adapted by PoRoTo to substitute
the call for the original function by calls to the FPGA board driver API.

PoRoTo also adapts the C code for being fed to the ROCCC tool, generates
VHDL code for interfaces, FPGA glue and the CPU code that interfaces with the
FPGA implementation (sending the bit stream to program the FPGA, transferring
the data, execute the remote code and retrieve back the result data). 

Special comments in the C code help PoRoTo decide on which are the original data structures
to be treated as input and output streams.

Poroto has been developed at CETIC, in the department of Embedded and
Communicating Systems.

### Machine learning component

### SmartDriver

The SmartDriver has comprises a set of tools and libraries that allow the static and
dynamic instrumentation, profiling and run-time control of applications. The different
components of SmartDriver are designed to gather the necessary information
to assist and asses the impact of the POLCA transformations on the applications.

* **TSC library** The TSC library (libTSC) uses the hardware resources of modern
x86_64 CPUs to determine the CPU cycle count from the latest reset.

* **ACC library** The ARM Cycle Counter library (libACC) uses the hardware resources
of ARM-v7 and newer ARM-based CPUs to obtain the cycle counters
of each core since it was reset.

* **libEMOXU-3** The Energy Monitoring for Odroid XU-3 board library (libEMOXU-3)
uses the four voltage and current sensors that power the SoC to report the energy
usage of the ARM Cortex A-15 cluster, the ARM Cortex A-7 cluster,
the GPU and the system memory to create reports of the memory usage on
the system.

* **libEMOHH** The Energy Monitoring for Hazel Hen HPC system (libEMOHH)
uses energy reporting hardware of each node to create reports of the memory
usage on the system.

* **ASMCount** ASMCounts an application that analyzes statically the binary code
generated for the compiler and predicts the computational cost of the different
POLCA scopes in the code.
The output is a JSON file that can be used by other tools to determine the
code transformations to perform or visualization tools such as SDFpy and
POGADE.

* **POLCA Event Driver** The POLCA event driver is a tool based on the Extrae
package that generates race-files for post-mortem analysis. This tool uses
different interposition mechanisms to inject probes into the target application
so as to gather information regarding the application performance. It supports
different platforms (Generic x86 and ARM linux-based clusters, Cray
Systems and GPUs among others) and many programming models such as
OpenMP, OpenCL and MPI.

### SDFpy

### Maxeler DFE platform

Maxeler provides hardware and software solutions for accelerating computing applications
on dataflow engines (DFEs). 

MaxCompiler, SLiC, MaxelerOS and MaxIDE have been developed by Maxeler
Technologies. ***All extensions developed within the context of POLCA are not
open source and will not be made available on this repository.***

## Flexaware

FlexaWare is an embedded heterogeneous many-core processing platform, comprising
a many-core hardware architecture and a many-core coordination software
layer. 

***FlexaWare has been developed by Recore Systems as proprietary tool and hence is not open sourced within the context of POLCA.***



## supported plateforms

...

# POLCA by example

* "Programming, Compiling and Deploying nBody Code with the POLCA toolbox":https://github.com/polca-project/polca-toolbox/wiki/Demo-Run

