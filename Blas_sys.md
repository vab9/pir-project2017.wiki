Whenever you do any mathematical operations on the NN use ~~[blast](https://blogs.constantcontact.com/wp-content/uploads/2013/06/blast-712x378.png)~~ [blas](https://crates.io/crates/blas-sys), not any homebrew system.
# Using [blas-sys](https://crates.io/crates/blas-sys)
Blas-sys is an import (or wrapper or something like that) from a c-/fortran-library. To use it, you will need to

* install `gfortran` and `build-essential` (`apt-get`)
* include `blas-sys = "0.6.6"` and `libc = "0.2.20"` into the Cargo.toml-dependancies
* import the extern crates `blas_sys` and `libc`

Then you can have a look into the [intel documentation page of blas](https://software.intel.com/en-us/node/520730) and search for whatever you need. Level 1 is for vector-vector operations, level 2 for vector-matrix, and level 3 for matrix-matrix operations.

The data types (`s`, `d`, ...) are explained [here](https://software.intel.com/en-us/node/520726). Pretty much all the functions you can use exist once for each possible data type. (For example, the level 1 function [`cblas_?dot`](https://software.intel.com/en-us/node/520734#961A869B-14D9-4E4E-98FD-9CA13802C671), which calculates the dot product of 2 vectors, is available as `cblas_sdot` for single precision and `cblas_ddot` for double precision floats, with `s` and `d` being the respecitve data types.)

Once you know the name of the function you need find it's corresponding function in [the blas-sys "doku"](https://docs.rs/blas-sys/0.6.6/blas_sys/c/index.html). This will be the function you actually need to `use` in your rust code. The parameters and return value are also noted for each function, so you just `use` these types as well.

Since it's a c-port, the actual function call apparently needs to be placed in an `unsafe` block. Whenever you implement a list-pointer or similar pointers __make sure they actually point to the first value you need__ and that the __size parameter is set correctly__. Better never to just use a constant value for size but to use `vector.len()` instead.

You can find an example of a working blas project [here](https://github.com/toschneider/blas).