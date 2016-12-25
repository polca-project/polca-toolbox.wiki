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

## HeatFlow

The [HeatFlow](http://www.polca-project.eu/polcawiki1/doku.php?id=code_examples) from the code examples can be parallelized as the _stencil1D_ is parallel by definition when the output and input arrays are different. In shared memory address space it is enough to treat the loop as a parallel one. 

But when parallelizing for non-shared memory address space is not direct. It is not only necessary to partition the data arrays and distribute the data, but the edges of each partitioning need the right or left neighbor that is on another node.  It is also necessary to allocate enough memory to store this data once it is received. The main iteration loop is a _itn_, which is not parallelizable, so we should look into its body. There we find another loop annotated with the _stencil1D_ directive:

```C++
#pragma polca stencil1D G 1 heatmap heatmap_tmp
  for(i=1; i<n_elem-1; i++)
    {
#pragma polca def G
#pragma polca input heatmap[i-1] heatmap[i] heatmap[i+1]
#pragma polca output heatmap_tmp[i]
      heatmap_tmp[i] = heatmap[i] + K * (heatmap[i-1] +  heatmap[i+1] - 2 * heatmap[i]);
    }
```
To parallelize it basically the data has to be partitioned as shown in the next picture:

![first partitioning](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/partition01.png)

The communication and extra storage has to be allocated. But the question is how to know how much information has to be exchanged. In this case POLCA semantics contain this information in one of the parameters of the _Stencil1D_ annotation, the window at each size.  The window is the amount of elements that has to be exchanged to and from the  neighbor nodes, and the amount of extra elements that have to be stored in the array size, that is the _halo_:

![introducing communication](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/partition03.png)

Once this information is available it is almost direct the introduction of SEND and RECEIVE MPI calls.

## N-Body
Another interesting example is the adaptation to MPI of the [N-Body](http://www.polca-project.eu/polcawiki1/doku.php?id=code_examples#n-body) from the code examples.

In this case the main iteration loop it is also a non-parallelizable _itn_, so we should look into its body:

```C++
#pragma polca itn MAINLOOP zip(pStruct, vStruct) nIters zip(pStruct, vStruct)
  for (int iter = 0; iter < nIters; iter++)
#pragma polca def MAINLOOP
#pragma polca inout zip(pStruct, vStruct)
    {
      bodyForce(pStruct, fStruct, nBodies); // compute interbody forces
      velocities(fStruct, vStruct, dt, nBodies); // update velocities
      integrate(pStruct, vStruct, dt, nBodies);  // integrate for dt
    }
```

The three functions that are called within the MAINLOOP body are annotated with _map_ (bodyForce) and _zipWith_ (velocities and integrate), and they size of their input and output arrays contain the same number of elements.  This information is obtained from the memory behavior annotations:

```C++
#pragma polca memAlloc (sizeof(Triple)) nBodies pStruct
  Triple *pStruct = (Triple*)malloc(nBodies*sizeof(Triple));
#pragma polca memAlloc (sizeof(Triple)) nBodies vStruct
  Triple *vStruct = (Triple*)malloc(nBodies*sizeof(Triple));
#pragma polca memAlloc (sizeof(Triple)) nBodies fStruct
  Triple *fStruct = (Triple*)malloc(nBodies*sizeof(Triple));
```

Next, we have a look at _velocities_.  From the annotations it can be observed that the operator used in the _zipWith_, fully parallel structure, is only accessing at individual elements of the array that are in the same position (index is _i_ for all the arrays).  The information from the HOF structure together with the operator behavior we can conclude that for parallelizing this function would be enough to partition and distribute the arrays without any offset (index for all arrays is the same) and without the need of communication.

```C++
#pragma polca ZipWith UPDV frc vel vel
void velocities(Triple *frc, Triple *vel, float dt, int n)
{
  for (int i = 0; i < n; i++)
#pragma polca def UPDV
#pragma polca input vel[i] frc[i]
#pragma polca output vel[i]
    {
      vel[i].x += dt*frc[i].x;
      vel[i].y += dt*frc[i].y;
      vel[i].z += dt*frc[i].z;
    }
}
```

As with _velocities_, integrate has the same behavior from the point of view of the structure used and the properties of the operator, so the conclusions are the same.  This function can be parallelized just by partitioning and distributing the arrays without the need of introducing array offsets or communication.
```C++
#pragma polca zipWith UPDP pos vel pos
void integrate(Triple *pos, Triple *vel, float dt, int n)
{
  for (int i = 0 ; i < n; i++)
#pragma polca def UPDP
#pragma polca input pos[i] vel[i]
#pragma polca output pos[i]
    {
      pos[i].x += vel[i].x*dt;
      pos[i].y += vel[i].y*dt;
      pos[i].z += vel[i].z*dt;
    }
}
```

The third and last function that composes the body of the main iteration loop is _bodyForce_. This function is a more complex as it is a double nested loop.  The outer loop, is a _map_  that uses as an operator a HOF, which is a _foldl_.  This operator needs the data of all the elements of the array _pos_ (position of the bodies) to calculate the force under which a particular body is.  In summary this implies that the _frc_ (forces) array can be partitioned and distributed among different processes, but the whole array of positions have to be available.

```C++
#pragma polca map CALCFORCE pos frc
void bodyForce(Triple *pos, Triple *frc, int n)
{
  for (int i = 0; i < n; i++)
#pragma polca def CALCFORCE
#pragma polca input pos
#pragma polca output frc[i]
    {
      frc[i].x = 0.0f;
      frc[i].y = 0.0f;
      frc[i].z = 0.0f;
 
#pragma polca foldl ADDFORCE zip(frc[i], pos[i]) pos zip(frc[i], pos[i])
      for (int j = 0; j < n; j++)
#pragma polca def ADDFORCE
#pragma polca input pos[j]
#pragma polca inout zip(frc[i], pos[i])
	{
	  float dx = pos[j].x - pos[i].x;
	  float dy = pos[j].y - pos[i].y;
	  float dz = pos[j].z - pos[i].z;
	  float distSqr = dx*dx + dy*dy + dz*dz + SOFTENING;
	  float invDist = 1.0f / sqrtf(distSqr);
	  float invDist3 = invDist * invDist * invDist;
 
	  frc[i].x += dx * invDist3;
	  frc[i].y += dy * invDist3;
	  frc[i].z += dz * invDist3;
        }
    }
}
```

After the analysis of the three functions that compose the main loop, thanks to the information carried by the POLCA annotations, it can be concluded that the arrays _vStruct_ and _fStruct_ can be partitioned and distributed about the system. On the contrary a whole and updated copy of _pStruct_ has to be kept in each cluster, for reading, while a portion of each is updated in each cluster. That implies that after the update of _pStruct_ by all clusters, each cluster has to send its updated segment of the array to all the clusters and receive all the other segments from the corresponding clusters. In MPI this is easily implemented by the function _MPI_Allgather()_.


The code transformations to MPI will modify the code by changing the size of the data structures and introducing the MPI communication as shown in the following code:

```C++
#pragma polca memAlloc (sizeof(Triple)) total_nBodies pStruct
  Triple *pStruct = (Triple*)malloc(total_nBodies*sizeof(Triple));
#pragma polca memAlloc (sizeof(Triple)) local_nBodies pStruct
  Triple *vStruct = (Triple*)malloc(local_nBodies*sizeof(Triple));
#pragma polca memAlloc (sizeof(Triple)) local_nBodies pStruct
  Triple *fStruct = (Triple*)malloc(local_nBodies*sizeof(Triple));

  ...

  for (int iter = 0; iter < nIters; iter++)
    {      
      bodyForce(pStruct, fStruct, total_nBodies, pos, local_nBodies );
      velocities(fStruct, vStruct, dt, local_nBodies);
      integrate(pStruct, vStruct, dt, local_nBodies, pos);

      MPI_Allgather(MPI_IN_PLACE, 0, MPI_DATATYPE_NULL, pStruct, local_nBodies, MPI_TRIPLE, MPI_COMM_WORLD);
    }
```

