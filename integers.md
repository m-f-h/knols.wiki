# [[math]] knols: (signed) Integers

We assume given the natural [[numbers]] **N** = { 0, 1, 2, ... } with operations + and * defined (recursively).

From there we construct the (signed) integers through a process called [[symmetrization]]:

**Def.:** **Z** := ( **N** x **N** ) / ~  , where (m,n) ~ (p,q)  :<=>  m+q = p+n

Remark: The equivalence class  [m,n] := [ (m,n) ] := class (m,n) (mod ~) corresponds to the (signed) integer m - n. (see below)

**[[Prop]].:** ~ is compatible with component-wise addition in  **N** x **N** .

Therefore, operation "+" on **N**  "transfers" to the quotient set **Z**.

Canonical injection: **N** -> **Z** , n -> [ (n,0) ]. Also compatible with (morphism for) + .

**D.:** **Opposite:** -[(m,n)] := [(n,m)].

**[[Prop]].:**
independent of the representative, 
and s.th. x + (-x) = (-x) + x = 0 (= [(0,0)]).

Then indeed, [(x,y)] = x - y := x + (-y) with the natural injection of x, y into **Z**.

**Def.:**
**Multiplication**: defined as [(a,b)] * [c,d] := a c + b d - a d - b c , is also compatible with the one in **N** (and distributive over +). 

## Fractions

Similarly, **Q** := **Z** x  **Z** * / ~ , where (x,y) ~ (z,t)  :<=>  x t = z y. 

[Note to myself: TO DO: think about "best" definition for noncommutative case]

Although this is nearly the same as the [[symmetrization]] of **N** -> **Z** (except for 0 excluded as denominator), the general principle of this construction is rather called [[localization]].
