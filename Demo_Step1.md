# Annotating the Code

[POGADE](https://github.com/polca-project/polca-toolbox/tree/master/POGADE) allows developers to easily annotate code to become POLCA compliant.


![POGADE newproyect](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/pogade01.png)


    TODO

The [POGADE](https://github.com/polca-project/polca-toolbox/tree/master/POGADE) tool makes use of the [C-Source2Source](https://github.com/polca-project/polca-toolbox/tree/master/C_source2source) transformer to suggest applicable transformations and thus to allow the developer to steer the transformation process. As will be demonstrated later, the [C-Source2Source](https://github.com/polca-project/polca-toolbox/tree/master/C_source2source) transformer can thereby exploit machine learning to make platform-specific suggestions.

    describe here how to select transformations

With the tool, the developer can easily examine the behavior of the code in terms of dependencies (data flow) and assess its performance with respect to the expected number of (assembly) operations using the [SmartDriver](https://github.com/polca-project/polca-toolbox/tree/master/SmartDriver) AsmC (see below) – whilst this only gives a rough estimation of complexity, it allows the developer to get a rough feeling for bottlenecks, whether a chosen set of transformations is sensible for the intended parallelization, respectively destination platform. We will discuss how to interpret the graph for performance analysis later.

    describe here how to generate and view the graph