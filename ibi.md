# [[math]] knols: Imaginary Binary
(parent: [[math]])

Today (4-Sep-2022) I found videos <https://www.youtube.com/channel/UCx6TAlxppdXJgt5kbHZV2LA> from "imaginarybinary"

Idea: use base 2i to represent any complex numbers without minus sign and without separate imaginary part.

digits: here :  0, 1, i, ɨ (this is a barred "i", defined as ɨ := 1+i)

This is actually roughly the same as the [Quater-imaginary base (cf. WikiPedia)](https://en.wikipedia.org/wiki/Quater-imaginary_base) or **[[QIB]]** ([[N.B.]]: Quater as in quaternary, not quarter with "r"!) invented by Don E. Knuth in 1955.

Difference: Knuth's **[[QIB]]** uses digits 0, 1, 2, 3. I guess I'll prefer that, seems to be simpler, esp. to typeset!

## NN : negative notation

In addition to standard notation (SN), they use negative notation (NN) where digits can be negative; **more precisely**, additional digits (-1) and (-i) are used -- no negative digit ɨ !

This is used "to make life easier" -- if I understand well, for simpler conversion:

e.g., to convert 5 to IBI: decompose in powers of 2 : 5 = 4 + 1 = (-1) * (2i)^2 + 1 * (2i)^0 = (-1)01

Then convert back negative digits to positive ones, using:

* -1 =  i1 (= i * (2i) + 1 : ✔️)
* -i = i1i

So, 5 (in base 10) = i101 (in base 2i).

What is 5 in Knuth's QIB? According to Wikipedia, real numbers have the same digits in QIB as they have in base (-4). [But actually, padded with 0's for the "odd" positions.]

What is -1 in base (-4) ? -1 = 1 * (-4)^1 + 3 * (-4)^0 = 13 (in base -4). To find this more systematically, 

Use integer division: -1 : (-4) = 1, remainder 3.  1 : (-4) = 0, remainder 1. => 5 = 13 (in base -4). Indeed, 1 * (-4) + 3 = -1.

So, **-1 = 103** (in base 2i), using Knuth's QIB with digits 0-3.

Similarly, we find **-2 = -4 + 2 = 102** (in QIB), -3 = -4 + 1 = 13 (in base -4) = 103 (in QIB).

To convert imaginary numbers, multiply it by 2i, find the digits of that real number, and shift une digit to the right.

Example: i = ? Consider i * 2i = -2 = -4 + 2 = 102 (in base 2i), thus i = 10.2 (in base 2i) in Knuth's QIB.

## Addition & subtraction

Carry when a digit is larger than 1 "in any direction" (in IBI) resp. 3 (in QIB).

In IBI, one has to use i + i = 10 and 1 + 1 = -i0. The negative digit (-i) can remain (NN) and/or cancel with some other i, later on.

In QIB, a result x >= 4 becomes (-1)0(x-4). 

Similarly for subtraction: One may simply use negative digits and replace them later by something equivalent.

E.g. if a result yields (-i)1(-i), replace the final -i by i1i (i.e., replace with 0 and add i1i shifted to that place), then the first (-i) will cancel with the first i of i1i.

## Multiplication

Same. Video 5 on IBI suggests to replace i1i => -i to have fewer digits.
