# Ejovo_Matrix
```C
Matrix *m1 = Matrix_new(10, 10) // Allocate a 10 x 10 matrix with all elements set to 0
Matrix *m2 = Matrix_rand(5, 13) // Create a 5 x 13 matrix with random integers between 0 and 100

Matrix_print(m2)
```


### Introduction
This library is a collection of Matrix routines that I prepared in C because I wanted to learn the nitty gritty details of implementing a matrix library. For example, how does column-major or row-major accessing affect loop orientation and overhead in function call? What's the best way to add to a matrix? Should we mutate it in place? Perform an expensive copy operation?

#### Quick Facts 
- The `Matrix` structure is a wrapper around a simple C array with additional information about the number of rows and columns
- The `Matrix` structure stores the actual data in row-major order to align with C conventions.
- Elements are accessed using 0-based indexing, with the first index (`i`) corresponding to the row and the second index (`j`) corresponding to the desired column
- A `Vector` is just a `Matrix` structure that is either a `1 x m` row vector or a `n x 1` column vector
 
### Basic Syntax

All of the public functions in this library follow an OOP-based API where `Matrix_` or `Vector_` are the prefixes. For example, if we wanted to create a new `15 x 5` Matrix whose every element is `4.5`, we would call the function `Matrix_value`:
```C
Matrix *m = Matrix_value(15, 5, 4.5);
Matrix_set(m, 0, 0, 100); // set the the first element of m to 100
Matrix_print(m);
```




