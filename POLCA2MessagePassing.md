Parallelizing code on shared memory address space machines is relatively forward once the structure of the algorithm is available trough the POLCA annotations.  Although it will have an impact on performance the code will correctly execute as all the data is available to all processing units without the need to cater for communication and synchronization. But on larger systems (such as HPC) based on a network of non-shared address space the communication and synchronization has to be explicitly introduced, by using, for example MPI calls.

In this page we are going to argue how POLCA semantics convey the necessary information to make it possible for tools to introduce communication to successfully adapt POLCA annotated applications to run on MPI enabled HPC systems.

# Structures and Parallelism

## Parallel Structures
![map and zipWith](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/map_zipwith.png)

## Parallelization of Sequential Structures
![foldl original](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/foldl01.png)

![foldl partitioning](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/foldl02.png)

![foldl partitioning and parallel](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/foldl03.png)

# Examples

## HeatMap

## N-Body