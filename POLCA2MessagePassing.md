Parallelizing code on shared memory address space machines is relatively forward once the structure of the algorithm is available trough the POLCA annotations.  Although it will have an impact on performance the code will correctly execute as all the data is available to all processing units without the need to cater for communication and synchronization. But on larger systems (such as HPC) based on a network of non-shared address space the communication and synchronization has to be explicitly introduced, by using, for example MPI calls.

In this page we are going to argue how POLCA semantics convey the necessary information to make it possible for tools to introduce communication to successfully adapt POLCA annotated applications to run on MPI enabled HPC systems.

# Structures and Parallelism

The Higher-Order Functions that are used to generate the execution structure of the application can be divided into three kinds with respect to the parallelism that they imply.

## Explicitly Parallel
They operate on individual elements without side effects such as _map_, _zipWith_ or the _stencilxD_ (this later as long as the input and output data structures are different).

![map and zipWith](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/map_zipwith.png)

The adaptation to message passing of these structures is straight forward. It is only necessary to distribute the data and perform the computation.

## Transformable Sequential Execution

Their execution is in principle sequential but can be transformed to operate with certain degree of parallelism, like the _foldl_ when certain operator properties are met.  The next pictures shows the graphical representation of a _foldl_ used to add all the elements of an array:

![foldl original](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/foldl01.png)

A naive attempt for parallelization would be to distribute the data array into different nodes, but the execution would still be sequential, as the next node would not be able to make the computation till the accumulated result is revived from the previous node. But we can observe how the data is distributed and where the messages has to be send/received:

![foldl partitioning](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/foldl02.png)

Another variation of a transformation to parallelize a _foldl_ is as follows:

![foldl partitioning and parallel](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/foldl03.png)

In this variant all values within a partitioning are added independently and in parallel, then all the partial results have to be sent to the root (or any other) node that will add the partial results into the final result.


## Purely Sequential
It is not possible to parallelize them, usually because the output data is the input for the next computational step, such as _itn_.



# Examples

## HeatMap

![first partitioning](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/partition01.png)

![multiple partitioning](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/partition02.png)

![introducing communication](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/partition03.png)

## N-Body