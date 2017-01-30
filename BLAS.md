Whenever you do any mathematical operations on the NN use ~~[blast](https://blogs.constantcontact.com/wp-content/uploads/2013/06/blast-712x378.png)~~ [BLAS](https://crates.io/crates/blas), not any homebrew system.
# Using [blas](https://crates.io/crates/blas)
The BLAS crate is an import (or wrapper or something like that) of a crate that draws its stuff from a c-/fortran-library. To use it, you will need to

* install `gfortran` and `build-essential` (thankfully available with `apt-get`)
* add `blas = "0.15"` to the Cargo.toml-dependancies
* import the extern crate `blas`

Then you can have a look into the [intel documentation page of BLAS](https://software.intel.com/en-us/node/520730) and search for whatever you need. Level 1 is for vector-vector operations, level 2 for vector-matrix, and level 3 for matrix-matrix operations.

The data types (`s`, `d`, ...) are explained [here](https://software.intel.com/en-us/node/520726). Pretty much all the functions you can use exist once for each possible data type. (For example, the level 1 function [`cblas_?dot`](https://software.intel.com/en-us/node/520734#961A869B-14D9-4E4E-98FD-9CA13802C671), which calculates the dot product of 2 vectors, is available as `cblas_sdot` for single precision and `cblas_ddot` for double precision floats, with `s` and `d` being the respecitve data types.)

Once you know the name of the function you need find it's corresponding function in [the BLAS "doku"](https://docs.rs/blas/0.15.3/blas/). This will be the function you actually need to `use` in your rust code.

You can find an example of a working blas project [here](https://github.com/toschneider/blas).