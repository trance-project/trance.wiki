This repository contains code for the shredded query pipeline. 

Code for the manual experiments can be found here: [this repository](https://github.com/jacmarjorie/shred-test).

Branches:
* master
* `finally`: the "finally tagless" implementation of weighted monad comprehension calculus, normalization, algebraic operators, and unnesting. Includes scala generation from weighted monad comprehension. (To be merged soon). ** contains example queries **
* queries: a preliminary branch with the just the example queries, but none of the `finally` version
* shredding: Milos' initial branch NRC source all the way to Linearization (should be deleted)
* shredding_1.1: Current shredding version, soon to be integrated into master with `finally` branch
* shredding_2.0: Another version of shredding, which may be obsolete
* spark: deprecated branch that does spark execution, only keeping this around until the spark code generator is implemented.  