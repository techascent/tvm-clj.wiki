[thesis](http://people.csail.mit.edu/jrk/jrkthesis.pdf)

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