[thesis](http://people.csail.mit.edu/jrk/jrkthesis.pdf)

## Introduction, Justification

* > the organization of computations and data for a given algorithm is constrained by a fundamental tension between parallelism, locality, and redundant computation of shared values 
  - This is addressed by a systematic model of schedules.

* [Stencil computation](https://en.wikipedia.org/wiki/Stencil_code) - repeated application of kernel across a dataset. 

* [loop fusion](https://en.wikipedia.org/wiki/Loop_fission_and_fusion)
* [loop fusion + tiling slides](https://www.cs.indiana.edu/~achauhan/Teaching/B629/2010-Fall/StudentPresns/LoopFusionTiling.pdf)


* > this is also why libraries of optimized code cannot deliver efficient performance when building real image processing pipelines: individually optimized subroutines do not compose into an optimized whole, since they cannot reorganize computation for locality or parallel execution across function boundaries.

* > I believe the right way to program image processing pipelines is to separate the intrinsic algorithm—what is computed—from the concerns of efficiently organizing it for machine execution—decisions about storage and the ordering of computation.

* > In particular, recursion is only allowed within a single function, using update definitions, and the recursion is bounded to a fixed depth before it begins by an explicit reduction domain. As a result, Halide’s language of algorithms is not Turing-complete, but is amenable to extensive analysis and transformation.

* > Today, relative to the energy cost of doing some arithmetic operation on a piece of data, loading or storing that data in a small local SRAM like a cache can be several times more expensive; moving the result 10 millimeters across the chip is an order of magnitude more expensive; and moving it to or from on-chip RAM is three to four orders of magnitude more expensive than computing the value in the first place.  This disparity is only growing over time.
  - CN - This matches my understanding precisely of the energy costs of NVIDIA hardware.  NVIDIA studied this extensively because the one thing common between cellphones and supercomputers is that they are both power limited.  It also opens up other fields of optimization (power optimization).


## Language

Note that the language consists of two subsections, algorithm and schedule definitions.

### Algorithm Definition

* *Func* - a pure function, defining image values over some domain.
* *Var* - a free variable in the domain of a function.
* *IterDom* - a multi-dimension iteration domain, effectively an
ordered list of bounded variables.[In the current implementation,
what I here call an IterDom is instead named RDom.]
* *Expr* - an expression defining the value of a function in terms
of the free variables which make up its domain, as well as
constants, iteration domains, parameters, and the application
of other functions.
* *Image* - an immutable reference to an external memory buer,
visible to the algorithm as a function which may be applied
only over the finite domain given by the image’s dimensions.
* *Param* - a runtime variable parameter, providing a scalar argument
to the algorithm.
* *update-definitions* - Beyond their initial pure definition, functions may have one or more recursive update definitions, which redefine the value at points given by an output coordinate expression in terms of prior values of the function.
* *guard-bands* - since functions are defined over an infinite domain, boundary conditions can be handled safely and efficiently by computing arbitrary guard bands of extra values as needed. Guard bands are a common pattern in image processing code, both for performance concerns like alignment, and for safety.