# Measuring and Improving Performance

POLCA closes the development loop by providing the necessary means to assess the performance of the resulting code, thus validating whether the right transformation steps have been taken and simplifying measurement of performance. With the [SmartDriver](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver) tools, developers can easily instrumentate and profile or measure the performance and energy usage of the code at different stages of the transformation process. 

## Generic performance assessment
The **polca-event-driver** provides the means to instrumentate the code so that later it can be profiled with the Extrae tool (a tested version of Extrae is found in the repository, although newer ones might work too).  It provides predefined events but can be extended by the developer to measure specific parameters of his interest.

### Generic x86 systems
### Generic ARM systems
## Specialized performance assessment
### Cray XC40 clusters
### Odroid XU3


    GIVE SOME TITLE TO THE NEW SECTIONS

As has been noted earlier, the results from [SmartDriver](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver) can be directly used to improve the results of [pySDF](https://github.com/polca-project/polca-toolbox/tree/master/PySDF) and thus allow for better selection of next transformation steps

    <can we already say how to use smartdriver figures for pySDF?>


The POLCA toolbox offers even more: using the [machine learning component](https://github.com/polca-project/polca-toolbox/tree/master/Machine_learning_component), the [C-Source2Source](https://github.com/polca-project/polca-toolbox/tree/master/C_source2source) compiler can be trained to perform different transformation steps basing on the evaluation results, thus improving the adaptation process for new transformations and destination platforms.

    <provide an example of how to adapt the transformation using machine learning>
