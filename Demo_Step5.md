# Measuring and Improving Performance

POLCA closes the development loop by providing the necessary means to assess the performance of the resulting code, thus validating whether the right transformation steps have been taken and simplifying measurement of performance. With the [SmartDriver](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver) tools, developers can easily instrumentate and profile or measure the performance and energy usage of the code at different stages of the transformation process. 

## Generic performance assessment
The **polca-event-driver** provides the means to instrumentate the code so that later it can be profiled with the Extrae tool (a tested version of Extrae is found in the repository, although newer ones might work too).  It provides predefined events but can be extended by the developer to measure specific parameters of his interest. 

### Generic x86 systems
To asses the execution time of the whole application or portions of it on x86 systems the library **libTSC** can be used to instrumentate the code.

### Generic ARM systems
**libACC** provides the same functionality but on ARM systems.

## Specialized performance and energy assessment
Energy measurements are very dependent on the particular implementation of the hardware and the interfaces provided by the manufacturers are often different.  It is not possible to provide a common generic interface.  Different applications have been develop for assessing the performance and energy usage on two of the platforms used during POLCA development.

### Cray XC40 clusters
**libEMOHH** is used to instrumentate portions of code running on Cray XC40 clusters.  The **EMOHH** application uses this library to provide information about the full running time of an application.

### Odroid XU3
**libEMOXU3** is used to instrumentate portions of code running on the Odroid XU3 board.  The **EMOXU3** application uses this library to provide information about the full running time of an application.

    GIVE SOME TITLE TO THE NEW SECTIONS

As has been noted earlier, the results from [SmartDriver](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver) can be directly used to improve the results of [pySDF](https://github.com/polca-project/polca-toolbox/tree/master/PySDF) and thus allow for better selection of next transformation steps

    <can we already say how to use smartdriver figures for pySDF?>

## Machine Learning

The POLCA toolbox offers even more: using the [machine learning component](https://github.com/polca-project/polca-toolbox/tree/master/Machine_learning_component), the [C-Source2Source](https://github.com/polca-project/polca-toolbox/tree/master/C_source2source) compiler can be trained to perform different transformation steps basing on the evaluation results, thus improving the adaptation process for new transformations and destination platforms.

The Machine Learning Module is responsible for guiding the source-to-source
(S2S) transformation engine. As described in greater detail below, the Machine
Learning Module implements three submodules in order to predict about what rule
to select next depending on the current state of the code. The three submodules are:
the code abstraction module (CA), the reinforcement learning module (RL) and the
classification module (CL). Based on these submodules, the transformation engine
interacts with the Machine Learning Module in order to select which rule to apply
at every step during the transformation process.

![](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/ML_Diagram.png)
