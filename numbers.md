# [[math]] knols: Numbers

What are numbers? Maybe: objects for which we have addition and multiplication...? (not necessarily a ring, see below...)

## The natural numbers

My preferred definition and constructions of the natural numbers **N** = { 0, 1, 2, ... }:

**Define:** 0 := { } (empty set), and *n*+1 := *n* U { *n* }, for any *n*.

Then:
* 1 := 0+1 = 0 U { 0 } = { 0 }
* 2 := 1+1 = 1 U { 1 } = { 0, 1 }
* 3 := 2+1 = 2 U { 2 } = { 0, 1, 2 }
etc.

This has the nice property that #n = n : the number n is a set with n elements.
<br>
Hence, also, *E^n* = { (x_k)_{k \in n} | \forall k \in n: x_k \in *E* }
<br>
i.e., *E^n* is by definition the set of tuples indexed by *n* = {0, ..., n-1}.
<br>
i.e., no definition "distinct" (and contradictory) to the general definition of *E^**I*** for any indexing set ***I***, is needed.
