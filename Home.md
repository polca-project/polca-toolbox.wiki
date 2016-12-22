Welcome to the polca-toolbox wiki!

# POLCA Overview

tbc

## Programming model insights

## POLCA tool box

The set of tools provided by POLCA consists of the following components.

### [C source to source transformation tool](https://github.com/polca-project/polca-toolbox/blob/master/C_source2source/README.md)

The C source to source transformation tool is a program transformation environment, implemented in Haskell, where architecture-agnostic scientific C code with semantic annotations is transformed into functionally equivalent code better suited for a given platform. 
 
###  [Haskell transformation tools](https://github.com/jankuper/Polca_H2H2C/blob/master/README.md)

The Haskell transformations tool consists of two parts:

* **H2H**: Haskell-to-Haskell transformations, which realize mathematical equivalences of algorithmic structures into actual transformations of Haskell code,

* **H2C**: Haskell-to-C transformations, to generate C-code from specifications in Haskell of algorithmic structures.

### [POGADE]:(https://github.com/polca-project/polca-toolbox/blob/master/POGADE/README.md)

POGADE (POlca Graph Analysis & Development Environment) is a tool that makes it possible to visualize the syntactic structure of POLCA-anotated C code.
 
### [PoRoTo]:(https://github.com/cetic/poroto/blob/master/README.md)

The PoRoTo tool automatises several tasks related to the compilation of C code
and aimed at its execution on FPGAs. 

### [Machine learning component]:(https://github.com/polca-project/polca-toolbox/blob/master/Machine_learning_component/README.md)

The machine learning component provides strategies to guide (automatically) the transformation process implemented by the source-to-source transformation engine.

### [SmartDriver]:(https://github.com/polca-project/polca-toolbox/blob/master/SmartDriver/README.md)

The SmartDriver comprises a set of tools and libraries that allow the static and
dynamic instrumentation, profiling and run-time control of applications. 

### [SDFpy]:(https://github.com/polca-project/polca-toolbox/blob/master/PySDF/README.md)

SDFpy (also called pySDF) DFpy is a library for the management and analysis of synchronous dataflow graphs, written in Python. Synchronous dataflow (SDF) graphs model stream processing systems. 

### [Maxeler DFE platform]:(https://www.maxeler.com/products/software/)

Maxeler provides a proprietary hardware and software solutions (MaxCompiler, SLiC, MaxelerOS and MaxIDE) for accelerating computing applications on dataflow engines (DFEs). 

## [Flexaware]:(http://www.flexaware.net/what/sde/)

FlexaWare is an embedded heterogeneous many-core processing platform, comprising
a many-core hardware architecture and a many-core coordination software
layer. ******FlexaWare has been developed by Recore Systems as proprietary tool******

![POLCA tools diagram](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/POLCA%20tools%20diagram.png "Anatomy of the POLCA tool set")

## supported plateforms

...

# POLCA by example

* "Programming, Compiling and Deploying nBody Code with the POLCA toolbox":https://github.com/polca-project/polca-toolbox/wiki/Demo-Run

