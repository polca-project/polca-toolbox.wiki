# Measuring and Improving Performance

POLCA closes the development loop by providing the necessary means to assess the performance of the resulting code, thus validating whether the right transformation steps have been taken and simplifying measurement of performance. With the [SmartDriver](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver) tools, developers can easily instrumentate and profile or measure the performance and energy usage of the code at different stages of the transformation process. 

## Generic performance assessment
The [polca-event-driver](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver/polca-event-driver) provides the means to instrumentate the code so that later it can be profiled with the Extrae tool (a tested version of Extrae is found in the repository, although newer ones might work too).  It provides predefined events but can be extended by the developer to measure specific parameters of his interest. 

### Generic x86 systems
To asses the execution time of the whole application or portions of it on x86 systems the library [libTSC](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver/libTSC) can be used to instrumentate the code.

### Generic ARM systems
[libACC](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver/libAcc) provides the same functionality but on ARM systems.

## Specialized performance and energy assessment
Energy measurements are very dependent on the particular implementation of the hardware and the interfaces provided by the manufacturers are often different.  It is not possible to provide a common generic interface.  Different applications have been develop for assessing the performance and energy usage on two of the platforms used during POLCA development.

### Cray XC40 clusters
[libEMOHH](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver/libEMOHH) is used to instrumentate portions of code running on Cray XC40 clusters.  The [EMOHH](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver/EMOhh) application uses this library to provide information about the full running time of an application.

### Odroid XU3
[libEMOXU3](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver/libEMOXU3) is used to instrumentate portions of code running on the Odroid XU3 board.  The [EMOXU3](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver/EMOXU3) application uses this library to provide information about the full running time of an application.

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

### Learning Principles 

In machine learning and statistics, classification is the problem of identifying
the category to which a new observation belongs among a set of
pre-defined categories.  Classification is performed on the basis of a
training set of data containing observations for which it is known to
which category they belong. Different approaches can be used to
classify.  We have decided to start evaluating the adequacy of
classification trees for our problem since it performs feature
selection without complex data preparation.

A classification tree is a simple representation for classifying examples
according to a set of input features. The input features should have
finite discrete domains and there is a single target variable called
the classification feature.  Each element of the domain of
the target variable is called a class.  In a classification tree each
internal (non-leaf) node is labeled with an input feature and each
leaf node is labeled with a class or a probability distribution over
the classes. Thus, a tree can be learned by splitting the source data
set into subsets based on the values of the input features. This process is
recursively repeated on each derived subset. The recursion is
completed when the subset of data in a 
node has the same value for the target variable, or when splitting no
longer improves the predictions. The source data typically comes in
records of the form: 

(x,Y) = ([x_1, x_2, x_3, ..., x_k], Y)

The dependent variable Y, is the target variable that the
classification tree generalizes in order to be able to classify new
observations. The vector x is composed of the input
features x_i used for the classification. The domain of the target variable can take values from the set of 
the four different ultimate platforms we currently support: FPGA, GPU,
Shared-Memory CPU (SM-CPU) and Distributed-Memory CPU (DM-CPU). 

The classes obtained for the target variable make it possible to define the final
states of the transformation stage of the POLCA source-to-source engine, which
are also used to define the final states for the reinforcement learning algorithm.
The result of the learning process is a
state-action table 
which eventually contains values for each combination _(s, a)_ of
states and actions.   These values are scores for the expected profit
to be obtained from applying action _a_ to state _s_.  This table is
initially filled in with default values and is iteratively updated. 

![](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/state-action-table.png)

The process is based on a set of predetermined transformation
sequences which are assumed to be models to learn from.  Each sequence
_S_ is composed of a set of states _S_ = s_0, s_1, ..., s_{t-1},
s_t, s_{t+1}, ..., s_l and the actions which transform one state
into the next one. 

The final state of each transformation sequence has a different reward
value related, in our case, to the performance of the final code fragment
corresponding to state _s_l_ in the sequence (better performance gives
higher rewards).  The training phase consists of an iterative,
stochastic process in which states (i.e. code abstractions) from the
training set are randomly selected. For each  state _s_ a
learning episode is started by selecting the action _a_ with
the highest value in _Q_ for that _s_ and moving to a new state _s'_
according to transition _(s,a,s')_. From state _s'_ the same
transition process is repeated to advance in the learning episode
until a final state is reached or a given number of episode steps is
performed. When the episode terminates, the values in _Q_
corresponding to the states and actions of the visited sequence are
updated. 

In order to use learning of state-action in our setting, we need to
define some mappings. The abstraction of a concrete piece of code is provided by
function A. Abstractions and transformation rules must
be mapped to states and actions, respectively, in order to index the state-action
table. This mapping is done through functions SM and AM-
Based on the mapping of abstractions and rules defined, the reinforcement learning
state-action table can also be modeled as a function Q.

SM : Abstraction --> State

AM : Rule --> Action

Q : State x Action --> R

RS : Code --> Rule

RS(c) = arg max Q(SM(A(c)), AM(ru)) ; ru element of Rule