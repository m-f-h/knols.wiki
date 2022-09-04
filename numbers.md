# [[math]] knols: Numbers

What are numbers? Maybe: objects for which we have addition and multiplication...? (not necessarily a ring, see below...)

## The natural numbers

My preferred definition and constructions of the natural numbers **N** = { 0, 1, 2, ... }:

**Define:** 0 := { } (empty set), and *n*+1 := *n* U { *n* }, for any *n*.

(Remark: +1 is the successor operation, not addition of 1: neither the object 1 nor the operation + are defined yet! But once we've defined 1 and addition +, we can show that the successor operation yields the same result as addition of 1.)
 
Then:
* 1 := 0+1 = 0 U { 0 } = { 0 }
* 2 := 1+1 = 1 U { 1 } = { 0, 1 }
* 3 := 2+1 = 2 U { 2 } = { 0, 1, 2 }
etc.

This has the nice property that #*n* = *n* : the number *n* is a set with *n* elements.
<br>
Hence, also, *E^n* = { (x_k)_{k \in n} | \forall k \in n: x_k \in *E* }
<br>
i.e., *E^n* is by definition the set of tuples indexed by *n* = {0, ..., n-1}.
<br>
i.e., no definition "distinct" (and contradictory) to the general definition of *E^**I*** for any indexing set ***I***, is needed.

### Addition and multiplication in **N**

...is defined recursively:

* n + 0 := n
* n + (m+1) := (n+1) + m, for any m+1 \in **N** +1 = **N** \ { 0 } 

Exercice: Show that this implies that n + 1 = n+1 (successor of n) for any n in **N**!

**[[Prop]].:** m + n = n + m for all m, n \in **N**.

**Def.:** **Multiplication** is also defined recursively: m * 0 := 0; m * (n+1) := m + ( m * n ).

**[[Prop]].:** It's commutative and distributive over +.

## [[Integers|integers]], and so on

[[Integers|integers]] **Z** and [[Fractions|fractions]] **Q** are defined, starting out from **N**, through a process of [[symmetrization]] (or [[localization]]): see [[integers]] and [[fractions]] for details.
