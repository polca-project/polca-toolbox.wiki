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

Similar to MAXELER’s MaxJ, with [POROTO](https://github.com/cetic/poroto) POLCA has advanced a tool to generate ROCCC compliant code. POROTO and ROCCC are specifically used for <describe a typical use case>. 

From an input C code (original or initially transformed using Source2Source tool), the user should do the following steps as illustrated in the following video:

[![Poroto in action image](http://www.polca-project.eu/vid/poroto-vid-img.png)](http://www.polca-project.eu/vid/poroto-in-action.mp4)