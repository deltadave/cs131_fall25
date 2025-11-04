Oct 19
# HW5

### Chapter 2.3  
#### 5
Find the domain and range of these functions. Note that in each case, to find the domain, determine the set of elements assigned values by the function.
a) the function that assigns to each bit string the number of ones in the string minus the number of zeros in the string
b) the function that assigns to each bit string twice the number of zeros in that string
c) the function that assigns the number of bits left over when a bit string is split into bytes (which are blocks of 8 bits)
d) the function that assigns to each positive integer the largest perfect square not exceeding this **integer**
**Answer**
a) Domain the set of bit strings; range the set of integers 
b) Domain the set of bit strings; range the set of even nonnegative integers 
c) Domain the set of bit strings; range the set of nonnegative integers not exceeding 7 
d) Domain the set of positive integers; range the set of squares of positive integers = {1, 4, 9, 16, …}
#### 7
Find the domain and range of these functions.
a) the function that assigns to each pair of positive integers the maximum of these two integers
b) the function that assigns to each positive integer the number of the digits 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 that do not appear as decimal digits of the integer
c) the function that assigns to a bit string the number of times the block 11 appears
d) the function that assigns to a bit string the numerical position of the first 1 in the string and that assigns the value 0 to a bit string consisting of all 0s
**Answer**
a) Domain Z+×Z+; range Z+ 
b) Domain Z+; range {0, 1, 2, 3, 4, 5, 6, 7, 8, 9} 
c) Domain the set of bit strings; range N 
d) Domain the set of bit strings; range N
#### 13
Which functions are onto?
a) $\huge f(n) = n − 1$
b) $\huge f(n) = n^2 + 1$
c) $\huge f(n) = n^3$ 
d) $\huge f(n) = ⌈\frac{n}{2}⌉$
**Answer**
Only the functions in parts (a) and (d)

#### 21
Give an explicit formula for a function from the set of integers to the set of positive integers that is
a) one-to-one, but not onto.
b) onto, but not one-to-one.
c) one-to-one and onto.
d) neither one-to-one nor onto.
**Answer**
a) The function f (x) with f (x) = 3x + 1 when x ≥ 0 and f (x) = −3x + 2 when x < 0
b) f (x) = |x| + 1 
c) The function f (x) with f (x) = 2x + 1 when x ≥ 0 and f (x) = −2x when x < 0 
d) f (x) = x2 + 1
#### 22
Determine whether each of these functions is a bijection from R to R.
a) f (x) = −3x + 4
b) f (x) = −$3x^2$ + 7
c) f (x) = (x + 1)∕(x + 2)
d) f (x) = $x^5$ + 1
**Answer**
If we can find an inverse, the function is a bijection. Otherwise we must explain why the function is not on-to-one or not onto.
a) This is a bijection since the inverse function is $\huge f^{−1}(x) = \frac{4 − x}{3}$.
b) not one-to-one. not onto, since the range is $(−∞, 7]$ . 
c) bijection, not from R to R. 
d)  bijection
#### 33
Suppose that g is a function from A to B and f is a function from B to C.
a) Show that if both f and g are one-to-one functions, then f ◦g is also one-to-one.
b) Show that if both f and g are onto functions, then f ◦g is also onto.
**Answer**

#### 35
Find an example of functions f and g such that f ◦g is a bijection, but g is not onto and f is not one-to-one.
**Answer**
a)  x and y are elements of A. Because g is one-to-one, g(x) and g(y) are distinct elements of B. Because f is one-to-one, f (g(x)) = (f ◦g)(x) and f (g(y)) = (f ◦g)(y) are elements of C. f ◦g is one-to-one. 
b) Let y ∈ C. Because f is onto, y = f (b) for some b ∈ B. Now because g is onto, b = g(x) for some x ∈ A. y = f (b) = f (g(x)) = (f ◦g)(x). It follows that f ◦g is onto.
#### 51
Show that if x is a real number, then x − 1 < ⌊x⌋ ≤ x ≤ ⌈x⌉ < x + 1.
**Answer**
Write the real number x as ⌊x⌋ + 𝜖, where 𝜖 is a real number with 0 ≤ 𝜖 < 1. Because 𝜖 = x − ⌊x⌋, it follows that 0 ≤ −⌊x⌋ < 1. The first two inequalities, x − 1 < ⌊x⌋ and ⌊x⌋ ≤ x, follow directly. For the other two inequalities, write x = ⌈x⌉ − 𝜖′, where 0 ≤ 𝜖′ < 1. Then 0 ≤ ⌈x⌉ − x < 1, and the desired inequality follows.
#### 69
Draw graphs of each of these functions.
a) f (x) = ⌊x + 1/2⌋ 
b) f (x) = ⌊2x + 1⌋
c) f (x) = ⌈x∕3⌉ 
d) f (x) = ⌈1∕x⌉
e) f (x) = ⌈x − 2⌉ + ⌊x + 2⌋
f ) f (x) = ⌊2x⌋⌈x∕2⌉ 
g) f (x) = ⌈⌊x − 1/2⌋ + 1/2⌉
**Answer**
![[AcroRd32_ttHyPiuqZj.png]]
#### 75
Prove or disprove each of these statements about the floor and ceiling functions.
a) ⌈⌊x⌋⌉ = ⌊x⌋ for all real numbers x.
b) ⌊2x⌋ = 2⌊x⌋ whenever x is a real number.
c) ⌈x⌉ + ⌈y⌉ − ⌈x + y⌉ = 0 or 1 whenever x and y are real numbers.
d) ⌈xy⌉ = ⌈x⌉ ⌈y⌉ for all real numbers x and y.
e)⌈$\huge \frac{x}{2}$⌉=⌊$\huge \frac{x + 1}{2}$⌋ for all real numbers x.
**Answer**
a) True; because ⌊x⌋ is already an integer, ⌈⌊x⌋⌉ = ⌊x⌋.
b) False; $x = \frac{1}{2}$ is a counterexample. 
c) True; if x or y is an integer, then by property 4b in Table 1, the difference is 0. If neither x nor y is an integer, then x = n + 𝜖 and y = m + 𝛿, where n and m are integers and 𝜖 and 𝛿 are positive real numbers less than 1. Then m + n < x + y < m + n + 2, so ⌈x + y⌉ is either m + n + 1 or m + n + 2. Therefore, the given expression is either (n + 1) + (m + 1) − (m + n + 1) = 1 or (n + 1) + (m + 1) − (m + n + 2) = 0, as desired. 
d) False; $\huge x = \frac{1}{4}$ and y = 3 is a counterexample. 
e) False; $\huge x = \frac{1}{2}$ is a counterexample.

### Chapter 2.4  
#### 3
What are the terms a0, a1, a2, and a3 of the sequence $\huge {a_n}$, where an equals
a) $\huge 2n + 1$? 
b) $\huge (n + 1)^{n+1}$?
c) $\huge ⌊\frac{n}{2}⌋$? 
d) ⌊$\huge \frac{n}{2}$⌋ + ⌈$\huge \frac{n}{2}$⌉?
**Answer**
a) $\huge a_0 = 2, a_1 = 3, a_2 = 5, a_3 = 9$ 
b) $\huge a_0 = 1, a_1 = 4, a_2 = 27, a_3 = 256$
c) $\huge a_0 = 0, a_1 = 0, a_2 = 1, a_3 = 1$ 
d) $\huge a_0 = 0, a_1 = 1, a_2 = 2, a_3 = 3$
#### 5
List the first 10 terms of each of these sequences.
a) the sequence that begins with 2 and in which each successive term is 3 more than the preceding term
b) the sequence that lists each positive integer three times, in increasing order
c) the sequence that lists the odd positive integers in increasing order, listing each odd integer twice
d) the sequence whose nth term is n! − 2n
e) the sequence that begins with 3, where each succeeding term is twice the preceding term
f ) the sequence whose first term is 2, second term is 4, and each succeeding term is the sum of the two preceding terms
g) the sequence whose nth term is the number of bits in the binary expansion of the number n (defined in Section 4.2)
h) the sequence where the nth term is the number of letters in the English word for the index n
**Answer**
a) 2, 5, 8, 11, 14, 17, 20, 23, 26, 29
b) 1, 1, 1, 2, 2, 2, 3, 3, 3, 4 
c) 1, 1, 3, 3, 5, 5, 7, 7, 9, 9
d) −1, −2, −2, 8, 88, 656, 4912, 40064, 362368, 3627776 
e) 3, 6, 12, 24, 48, 96, 192, 384, 768, 1536
f) 2, 4, 6, 10, 16, 26, 42, 68, 110, 178 
g) 1, 2, 2, 3, 3, 3, 3, 4, 4, 4 
h) 3, 3, 5, 4, 4, 3, 5, 5, 4, 3
#### 12
Show that the sequence $\huge {an}$ is a solution of the recurrence relation $\huge a_n = −3a_{n−1} + 4a_{n−2}$ if
a) $\huge a_n = 0$. 
b) $\huge a_n = 1$.
c) $\huge a_n = (−4)^n$. 
d) $\huge a_n = 2(−4)^n + 3$.
**Answer**
a) $\huge −3a_{n−1} + 4a_{n−2} = −3 · 0 + 4 · 0 = 0 = a_n$
b) $\huge −3a_{n−1} + 4a_{n−2} = −3 · 1 + 4 · 1 = 1 = a_n$
c) $\huge −3a_{n−1}+4a_{n−2} = −3 ·(−4)^{n−1}+4 ·(−4)^{n−2}$
$\huge = (−4)^{n−2}\left((−3)(−4)+4\right)= (−4)^{n−2} ·16$
$\huge = (−4)^{n−2}(−4)^2 = (−4)^n = a_n$
d) $\huge −3a_{n−1} + 4a_{n−2} = −3 · \left( 2(−4)^{n−1} + 3 \right) + 4 · \left( 2(−4)^{n−2} + 3\right)$
$\huge = (−4)^{n−2} \left( (−6)(−4) + 4 · 2\right) − 9 + 12 = (−4)^{n−2} · 32 + 3$ 
$\huge = (−4)^{n−2}(−4)^2 · 2 + 3 = 2 · (−4)^n + 3 = a_n$
#### 13
Is the sequence $\huge {a_n}$ a solution of the recurrence relation $\huge a_n = 8a_{n−1} − 16a_{n−2}$ if
a) $\huge a_n = 0$? 
b) $\huge a_n = 1$?
c) $\huge a_n = 2^n$? 
d) $\huge a_n = 4^n$?
e)$\huge a_n = n4^n$? 
f ) $\huge a_n = 2 ⋅ 4^n + 3n4^n$?
g) $\huge a_n = (−4)^n$? 
h) $\huge a_n = n^24^n$?
**Answer**
a) Yes 
b) No 
c) No 
d) Yes 
e) Yes 
f) Yes 
g) No
h) No
#### 15
Show that the sequence {an} is a solution of the recurrence relation an = an−1 + 2an−2 + 2n − 9 if
a) $\huge a_n = −n + 2$.
b) $\huge a_n = 5(−1)^n − n + 2$.
c) $\huge a_n = 3(−1)^n + 2^n − n + 2$.
d) $\huge a_n = 7 ⋅ 2^n − n + 2$.
**Answer**
a) $\huge a_{n−1} + 2a^{n−2} + 2n − 9 = −(n − 1) + 2 +2[−(n − 2) + 2] + 2n − 9$
$\huge = −n +2 = a_n$
b)$\huge a^{n−1} + 2a^{n−2} + 2n − 9 = 5(−1)^{n−1} − (n − 1) + 2 + 2[5(−1)^{n−2} −$
$\huge (n − 2) + 2] + 2n − 9 = 5(−1)n − 2(−1 + 2) − n + 2 = a_n$
c) $\huge a_{n−1} + 2a^{n−2} + 2n − 9 = 3(−1)^{n−1}+2^{n−1}$
$\huge − (n − 1) + 2 + 2[3(−1)^{n−2 }+ 2^{n−2} − (n − 2) + 2] + 2n − 9$
$\huge = 3(−1)^{n−2} (−1 + 2) + 2^{n−2} (2 + 2) − n + 2 = a_n$
d) $\huge a^{n−1} + 2a_{n−2} + 2n − 9 = 7 ⋅ 2^{n−1} − (n − 1) + 2$
$\huge + 2[7 ⋅ 2^{n−2} − (n − 2) + 2] + 2n − 9 = 2^{n−2}(7 ⋅ 2 + 2 ⋅ 7) − n + 2 = a_n$
#### 22
An employee joined a company in 2017 with a starting salary of $50,000. Every year this employee receives a raise of $1000 plus 5% of the salary of the previous year.
a) Set up a recurrence relation for the salary of this employee n years after 2017.
b) What will the salary of this employee be in 2025?
c) Find an explicit formula for the salary of this employee n years after 2017.
**Answer**
a) $\huge a_n = 1 + 1.05a_{n−1}$ , with $\huge a_0 = 50$
b) n = 8.  $\huge a_8 = 83.4$,  $83,400.
c) $\huge 50+\sum\limits_{i=1}^{n}(1+1.05(i-1))$
#### 29
What are the values of these sums?
a)$\huge \sum\limits_{k=1}^{5} (k+1)$
b)$\huge \sum\limits_{j=0}^{4} (-2)^j$
c)$\huge \sum\limits_{i=1}^{10} 3$
 d)$\huge \sum\limits_{j=0}^{8}(2^{j+1} − 2^j)$
**Answer**
a) 20 
b) 11 
c) 30 
d) 511
#### 39
Find $\huge \sum\limits_{k =100}^{200}k$ (Use Table 2.)
**Answer**
15150
#### 40
Find $\huge \sum\limits_{k =99}^{200} k^3$ (Use Table 2.)
**Answer**
2368151
#### 41
Find$\huge \sum\limits_{k=10}^{20} k^2(k − 3)$ (Use Table 2.)
**Answer**
34320

### Chapter 2.5  
#### 3
Determine whether each of these sets is countable or uncountable.
For those that are countably infinite, exhibit a one-to-one correspondence between the set of positive integers and that set.
a) all bit strings not containing the bit 0
b) all positive rational numbers that cannot be written with denominators less than 4
c) the real numbers not containing 0 in their decimal representation
d) the real numbers containing only a finite number of 1s in their decimal representation
**Answer**
a) Countable: match n with the string of n 1s. 
b) Countable. To find a correspondence, follow the path in Example 4, but omit fractions in the top three rows (as well as continuing to omit fractions not in lowest terms). 
c) Uncountable 
d) Uncountable
#### 6
Suppose that Hilbert’s Grand Hotel is fully occupied, but the hotel closes all the even numbered rooms for maintenance.
Show that all guests can remain in the hotel.
**Answer**
$\huge f(n) = 2n − 1$
the guest in Room 1 stays, the guest in Room 2 moves to Room 3, the guest in Room 3 moves to Room 5, etc
#### 8
Show that a countably infinite number of guests arriving at Hilbert’s fully occupied Grand Hotel can be given rooms without evicting any current guest.
**Answer**
$\huge f(n) = 2n$
#### 20
Show that if |A| = |B| and |B| = |C|, then |A| = |C|.
**Answer**
$\huge f : A → B$ and $\huge g : B → C$. Then $\huge g ◦ f$ is a one-to-one from $\huge A$ to $\huge C$, so $\huge \vert A\vert = \vert C\vert$
#### 22
Suppose that A is a countable set. Show that the set B is also countable if there is an onto function $\huge f$ from $\huge A$ to $\huge B$.
**Answer**
If A = ∅, then B = ∅. 
A is nonempty. Let f be the given onto function from A to B, and let g : Z+ → A be an onto function that establishes the countability of A. (If A is finite rather than countably infinite, say of cardinality k , then the function g will be defined so that g(1), g(2), . . . , g(k) will list the elements of A, and g(n) = g(1) for n > k .) We need to find an onto function from Z+ to B. The function f ◦ g does the trick, because the composition of two onto functions is onto (Exercise 33b in Section 2.3).
#### 25
Prove that if it is possible to label each element of an infinite set S with a finite string of keyboard characters, from a finite list characters, where no two elements of S have the same label, then S is a countably infinite set.
**Answer**
The set of finite strings of characters over a finite alphabet is countably infinite, because we can list these strings in alphabetical order by length. Therefore, the infinite set S can be identified with an infinite subset of this countable set.
#### 27
Show that the union of a countable number of countable sets is countable.
**Answer**
Suppose that $\huge A_1, A_2, A_3$,… are countable sets. Because $A_i$ is countable, we can list its elements in a sequence as $\huge a_{i1}, a_{i2}, a_{i3},….$ The elements of the set $\huge ⋃^{n}_{i=1}$ $\huge A_i$ can be listed by listing all terms $\huge a_{ij}$ with $\huge i + j = 2$, then all terms $\huge a_{ij}$ with $\huge i + j = 3$, then all terms $\huge a_{ij}$ with $\huge i + j = 4$, and so on.

### Chapter 2.6  
#### 3
Find AB if
a) A = $\huge\begin{bmatrix}  2 & 1\\3 & 2\end{bmatrix}$, B = $\huge \begin{bmatrix}  0 & 4\\1 & 3 \end{bmatrix}$

b) A =$\begin{bmatrix} 1 & −1\\0 & 1\\2 & 3\end{bmatrix}$, B =$\huge \begin{bmatrix} 3 & −2 & −1\\1 & 0 & 2\end{bmatrix}$

c) A =$\huge \begin{bmatrix}4 & −3\\3 & −1\\0 & −2\\−1 & 5\end{bmatrix}$, B =$\huge \begin{bmatrix}−1 & 3 & 2 & −2\\0 & −1 & 4 & −3\end{bmatrix}$

**Answer**
a)$\huge \begin{bmatrix}1 & 11\\2 & 18\end{bmatrix}$

b)$\huge \begin{bmatrix}2 & −2 & −3\\1 & 0 & 2\\9 & −4 & 4\end{bmatrix}$

c) $\huge \begin{bmatrix}−4 & 15 & −4 & 1\\−3 & 10 & 2 & −3\\0 & 2 & −8 & 6\\1 & −8 & 18 & −13\end{bmatrix}$
#### 5
Find a matrix A such that $\huge \begin{bmatrix}2 & 3\\1 & 4\end{bmatrix}$ A = $\huge \begin{bmatrix}3 & 0\\1 & 2\end{bmatrix}$
Hint: Finding A requires that you solve systems of linear equations.
**Answer**
$\begin{bmatrix}9∕5 & −6∕5\\−1∕5 & 4∕5\end{bmatrix}$

#### 13
In this exercise we show that matrix multiplication is associative. Suppose that A is an m × p matrix, B is a p × k matrix, and C is a k × n matrix. Show that A(BC) = (AB)C.
**Answer**
$\huge A(BC) = \begin{bmatrix}\sum_q a_{iq} \left(\sum_r b_{qr} c_{rl}\right)\end{bmatrix}$
$\huge = \begin{bmatrix}\sum_q\sum_ra_{iq}b{qr}c{rl}= \sum_r\sum_qa_{iq} b_{qr} c_{rl}\end{bmatrix}$
$\huge =\begin{bmatrix}\sum_r\left(\sum_qa_{iq}b_qr\right)c_{rl}\end{bmatrix} = (AB)C$


#### 18
Show that $\huge \begin{bmatrix}2 & 3 & −1\\1 & 2 & 1\\−1 & −1 & 3\end{bmatrix}$ is the inverse of $\huge \begin{bmatrix}7 & −8 & 5\\−4 & 5 & −3\\1 & −1 & 1\end{bmatrix}$
**Answer**
multiply these two matrices together in both directions and check that both products are $\huge I_3$
#### 27
Let A = $\huge \begin{bmatrix}1 & 0 & 1\\1 & 1 & 0\\0 & 0 & 1\end{bmatrix}$ and B = $\huge \begin{bmatrix} 0 & 1 & 1\\1 & 0 & 1\\1 & 0 & 1\end{bmatrix}$.
Find
a) A ∨ B. 
b) A ∧ B. 
c) A⊙B.
**Answer**
a)$\huge \begin{bmatrix}1 & 1 & 1\\1 & 1 & 1\\1 & 0 & 1\end{bmatrix}$

b)$\huge \begin{bmatrix}0 & 0 & 1\\1 & 0 & 0\\0 & 0 & 1\end{bmatrix}$

c)$\huge \begin{bmatrix}1 & 1 & 1\\1 & 1 & 1\\1 & 0 & 1\end{bmatrix}$
#### 29
Let A = $\huge \begin{bmatrix}1 & 0 & 0\\1 & 0 & 1\\0 & 1 & 0\end{bmatrix}$.
Find
a) $\huge A^{[2]}$
b) $\huge A^{[3]}$
c) $\huge A ∨ A^{[2]} ∨ A^{[3]}$
**Answer**
a)$\huge \begin{bmatrix}1 & 0 & 0\\1 & 1 & 0\\1 & 0 & 1\end{bmatrix}$

b)$\huge \begin{bmatrix}1 & 0 & 0\\1 & 0 & 1\\1 & 1 & 0\end{bmatrix}$

c)$\huge \begin{bmatrix}1 & 0 & 0\\1 & 1 & 1\\1 & 1 & 1\end{bmatrix}$

