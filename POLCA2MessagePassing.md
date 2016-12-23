Parallelizing code on shared memory address space machines is relatively forward once the structure of the algorithm is available trough the POLCA annotations.  Although it will have an impact on performance the code will correctly execute as all the data is available to all processing units without the need to cater for communication and synchronization. But on larger systems (such as HPC) based on a network of non-shared address space the communication and synchronization has to be explicitly introduced, by using, for example MPI calls.

In this page we are going to argue how POLCA semantics convey the necessary information to make it possible for tools to introduce communication to successfully adapt POLCA annotated applications to run on MPI enabled HPC systems.

# Structures and Parallelism

The Higher-Order Functions that are used to generate the execution structure of the application can be divided into three kinds with respect to the parallelism that they imply:

* **Explicitly Parallel**: they operate on individual elements without side effects such as _map_, _zipWith_ or the _stencilxD_ (this later as long as the input and output data structures are different).
* **Transformable Sequential Execution**: their execution is in principle sequential but can be transformed to operate with certain degree of parallelism, like the _foldl_ when certain operator properties are met.
* **Purely Sequential**: it is not possible to parallelize them, usually because the output data is the input for the next computational step, such as _itn_.

## Parallel Structures
![map and zipWith](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/map_zipwith.png)

## Parallelization of Sequential Structures
![foldl original](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/foldl01.png)

![foldl partitioning](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/foldl02.png)

![foldl partitioning and parallel](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/foldl03.png)

# Examples

## HeatMap

## N-Body