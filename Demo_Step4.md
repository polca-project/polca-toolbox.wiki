# Code Adaptation With POLCA

Transformation rules that can be applied on the mathematics (and hence on the dataflow graph) can be applied to the accordingly annotated code, too. By performing the equivalent adaptation steps on the C level, the code can be adapted to remove different bottlenecks, change the overall data flow behavior etc., for example in order to meet the specific layout and capabilities of a given target platform. 

## CPUs and GPUs

The most common types of processors nowadays are definitely CPUs and GPUs: almost all PCs nowadays make use of both processor types and almost all large scale HPC clusters sport a heterogeneous setup of multiple nodes of both types. What is essential for programming either is the ability to parallelise the code over multiple cores and even processors (cf. network model above). POLCA’s [C-Source2Source](https://github.com/polca-project/polca-toolbox/tree/master/C_source2source) compiler can identify the best algorithmic structures for different CPU and GPU using either of the following destination languages:

### OpenMP

    $ cd C_source2source
    $ ./run_demo_omp.sh

### OpenCL

    $ cd C_source2source
    $ ./run_demo_opencl.sh

## FPGAs

With [CλaSH](https://github.com/clash-lang/clash-compiler), the POLCA toolbox provides a compiler that can convert POLCA annotated code into VHDL, as needed by most standard FPGAs. The following describes how [CλaSH](https://github.com/clash-lang/clash-compiler) together with the [H2H2C](https://github.com/jankuper/Polca_H2H2C) transformer can be used to generate VHDL from the nBody code above.

    <walkthrough through clash for the nbody application>

Notably, POLCA cannot only generate VHDL code for FPGAs, but also address generate code for the MAXELER Systems (MaxJ language) and for POROTO

### MAXELER Technologies Systems

MAXELER Technologies’ hardware is programmed using the MaxJ coding language. Using the [MaxCompiler](https://github.com/polca-project/polca-toolbox/tree/master/MaxCompiler), this code can be converted into a CPU control code and the necessary binary code for the FPGAs. POLCA’s source-to-source transformation tool (see above), 

    $ cd C_source2source
    $ ./run_demo_maxj.sh

### POROTO

Similar to MAXELER’s MaxJ, with [POROTO](https://github.com/cetic/poroto) POLCA has advanced a tool to generate ROCCC compliant code. POROTO and ROCCC are specifically used for offloading and interfacing C code to an FPGA accelerator. 

The target hardware for POROTO is typically a PCIe enabled workstation hosting a FPGA-based accelerator board.

From an input C code (original or initially transformed using Source2Source tool), and provided that some poroto specific annotations are included in the file(s) corresponding to the code that should be offloaded, the user follows the Poroto compilation process to realize (almost automatically) the following steps as illustrated in the video below:
* The source C code of the computation to be offloaded is parsed and adapted for being fed to the underlying ROCCC tool (compiler that generates VHDL from C). This step takes into account various configurations and constraints of ROCCC. In case the tool cannot infer some characteristics of the input code, low level pragmas are used to guide the code generation.
* Automation of ROCCC compilation process
* VHDL code for interfaces, memories and FPGA glue is generated: interfacing is leveraging either the generic RIFFA framework IP or the vendor-specific AlphaData logic.
* Generation of test set-ups for the FPGA design and also for the CPU design that will exploit the offloaded computation
* Generation of ready-to-compile or simulate  VHDL project for FPGA (Target dependent, in our case: Xilinx synthesis tools)
   * POROTO includes native support for the GHDL (VHDL simulator) which greatly facilitates the tests and accelerates the validation of the selected FPGA computation by targeting a virtual FPGA 
* Generation of the code for CPU that interfaces with the FPGA implementation (sending the bit stream to program the FPGA, transferring the data, triggering execution of offloaded design and retrieve back the result data).


[![Poroto in action image](http://www.polca-project.eu/vid/poroto-vid-img.png)](http://www.polca-project.eu/vid/poroto-in-action.mp4)