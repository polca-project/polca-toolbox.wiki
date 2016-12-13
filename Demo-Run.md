# Programming, Compiling and Deploying nBody Code with the POLCA toolbox

The POLCA tool box offers the full support to compile (annotated) C code to different target platforms, ranging from CPUs to FPGAs. With its annotation model, legacy code can be easily extended and readied for POLCA so that existing code becomes more portable and easier to maintain.

Since POLCA generates enriched source code, standard compilers can be used for the final conversion step. At the time of writing this, POCLA can generate OpenMP, OpenCL, MaxJ, FlexaWare and VHDL code.
In the following we will demonstrate how POLCA supports development and compilation of a simple b-Body code:

[[Step 0: Preparing the Demo|Demo_Step0]]

[[Step 1: Annotating the Code|Demo_Step1]]

[[Step 2: Assessing Performance, Analysing the Graph|Demo_Step2]]

[[Step 3: Transformation Rules|Demo_Step3]]

[[Step 4: Code Adaptation According to the Transformation Rules|Demo_Step4]]

[[Step 5: Measuring Performance and Improving the Results|Demo_Step5]]

## Step 4: Code Adaptation According to the Transformation Rules

### CPUs and GPUs

#### OpenMP