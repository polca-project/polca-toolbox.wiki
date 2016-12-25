Welcome to the polca-toolbox wiki!

Here you can know more about what POLCA is and find all scientific and technical information on POLCA programming model and tools

## POLCA Overview

POLCA stands for _Programming Large Scale Heterogeneous Infrastructures_

The [[POLCA project|About the EU FP7 project POLCA]] aimed at developping a new approach to jointly address the programmability concerns in embedded systems and high-performance computing. Leveraging mathematical background, POLCA defined annotations and developed a tool box to transform source code for efficient execution on various target architectures (CPUs, GPUs, FPGAs, DSPs).

With the POLCA programming model and tools, programmers can experiment a practical and facilitated way to adapt their application to fit various hardware targets and get better performance at lower power consumption.

POLCA supports source code transformation to target the following languages/platforms: 
* OpenCL
* OpenMP + [MPI](https://github.com/polca-project/polca-toolbox/wiki/POLCA2MessagePassing)
* MaxJ
* FlexaWare
* VHDL
* C

<img src="https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/POLCA_Lifecycle.png" alt="POLCA lifecycle" width=300px/>

[comment]: # (  ![POLCA lifecycle](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/POLCA_Lifecycle.png) )

### What POLCA provides

* Mathematical background enabling computationnaly efficient algorithmic transformations. more in-depth information on that could be found here:
  * [Document D2.1: POLCA Mathematical approach & methodologies](http://www.polca-project.eu/downloads/deliverables/35-d21-mathematical-approach-a-methodologies): this document was initially designed as internal report but was updated to a version that is tightly linked to the other documents below and indeed very useful to better understand them
  * [Document D2.2: POLCA mathematical foundation](http://www.polca-project.eu/downloads/deliverables/23-d22-mathematical-foundation)
  * [Document D2.3: POLCA final mathematical models and methods](http://www.polca-project.eu/downloads/deliverables/24-d23-final-mathematical-models-and-methods)
  * [Presentation: The math behind POLCA](http://www.polca-project.eu/downloads/presentations/33-math-behind-polca/file)
* A Programming model: an annotation based approach to express the mathematical nature of the computations expressed in imperative languages. Find more on that in the following documents and links
  * [Document D3.3: POLCA Programming Model – v2.0](http://www.polca-project.eu/downloads/deliverables/26-d33-programming-model-v20)
  * [ Document D3.4: POLCA Programming Manual ](http://www.polca-project.eu/downloads/deliverables/27-d34-programming-manual)
  * [POLCA Programming model wiki pages](#programming-model-insights)

* A rich set of tools, released as open source, which enables code generation, analysis, adaptation and transformation. Take a look to:
  * [Document D4.3: Final set of tools](http://www.polca-project.eu/downloads/deliverables/34-d43-final-set-of-tools) with brief overview on the delivered tools
  * [Document D4.4: Final POLCA tool box and documentation ](http://www.polca-project.eu/downloads/deliverables/29-d44-final-tool-chain-and-documentation) : a more in-depth description and documentation of the tools 

* Selected application examples an their evaluation results on different hardware targets/platforms. For more insights, refer to 
  * [Document D5.5: POLCA final evaluation results](http://www.polca-project.eu/downloads/deliverables/32-d55-final-evaluation-results)


### Programming model insights
* [POLCA syntax](http://www.polca-project.eu/polcawiki1/doku.php?id=polca_language_definition)    
* [POLCA user manual](http://www.polca-project.eu/polcawiki1/doku.php?id=polca_manual)    
* [Usage examples](http://www.polca-project.eu/polcawiki1/doku.php?id=code_examples)

### [[POLCA tool box|POLCA tool box overview]]


## POLCA by example

* [Programming, Compiling and Deploying nBody Code with the POLCA toolbox](https://github.com/polca-project/polca-toolbox/wiki/Demo-Run)

