# RationalMaps

The goal of this is to compute some things about rational maps between projective varieties.

We have the following functions (and some helper functions not mentioned here).

* isBirationalMap (check if a map is birational)
* baseLocus (find the locus where the map is not defined)
* isRegularMap (if a map is defined everywhere)
* inverseOfMap (finds an inverse of a birational map)
* isEmbedding (checks if a map is an closed embedding)

We are currently making some fixes to inverseOfMap (which also impacts isEmbedding).
We are also working on documentation and tests as well.  We will also try to add some of this functionality for non-irreducible (but still reduced) schemes. 