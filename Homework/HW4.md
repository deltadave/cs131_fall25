# HW4

## Chapter 1.7  

### 5
Prove that if m + n and n + p are even integers, where m, n, and p are integers, then m + p is even. What kind of proof did you use?
**Answer:**
Direct proof: Suppose that m+n and n+p are even. Then m+n = 2s for some
integer s and n+p = 2t for some integer t. If we add these, we get m + p + 2n = 2s + 2t. Subtracting 2n from both sides and factoring, we have m + p = 2s + 2t − 2n = 2(s + t − n).
Because we have written m + p as 2 times an integer, we conclude that m + p is even.
## 7
Use a direct proof to show that every odd integer is the difference of two squares. \[Hint: Find the difference of the squares of k + 1 and k where k is a positive integer.]
**Answer:**
Because n is odd, we can write n = 2k + 1 for some integer k. Then $(k + 1)^2 − k^2 = k^2 + 2k + 1 − k^2 = 2k + 1 = n$.

## 11
Prove or disprove that the product of two irrational numbers is irrational.
**Answer:**
Because $\sqrt{2} \cdot \sqrt{2} = 2$ is rational and $\sqrt{2}$ is irrational, the product of two irrational numbers is not necessarily irrational.
## 15
Prove that if x is an irrational number and x > 0, then $\sqrt{x}$  is also irrational.
**Answer:**
Assume that $\sqrt{x}$ were rational. Then, because the product of two rational numbers is rational,
$(\sqrt{x})2 = x$ is also rational. This contradicts the hypothesis that x is irrational. 
## 17
Use a proof by contraposition to show that if x + y ≥ 2, where x and y are real numbers, then x ≥ 1 or y ≥ 1.
**Answer:**
Assume that it is not true that x ≥ 1 or y ≥ 1. Then x < 1 and y < 1. Adding these two inequalities, we obtain x + y < 2, which is the negation of x + y ≥ 2.

## 19
Show that if n is an integer and $n^3 + 5$ is odd, then n is even using
a) a proof by contraposition.
b) a proof by contradiction.
**Answer:**
a) Assume that n is odd, so n = 2k + 1 for some integer k. Then $n^3 +5 = 2(4k^3 +6k^2 +3k +3)$. Because $n^3 + 5$ is two times some integer, it is even. 
b) Suppose that $n^3 + 5$ is odd and n is odd. Because n is odd and the product of two odd numbers is odd, it follows that $n^2$ is odd and then that $n^3$ is odd. But then $5 = (n^3 + 5) − n^3$ would have to be even because it is the difference of two odd numbers. Therefore, the supposition that $n^3 + 5$ and n were both odd is wrong.
## 27
Use a proof by contradiction to show that there is no rational number r for which $r^3$ + r + 1 = 0. \[Hint: Assume that r = a∕b is a root, where a and b are integers and a∕b is in lowest terms. Obtain an equation involving integers by multiplying by b3. Then look at whether a and b are each odd or even.]
**Answer:**
Suppose byway of contradiction that a∕b is a rational root, where a and b are integers and this fraction is in lowest terms (that is, a and b have no common divisor greater than 1). Plug this proposed root into the equation to obtain $a^3∕b^3 + a∕b + 1 = 0$. Multiply through by $b^3$ to obtain $a^3 +ab^2 +b^3 = 0$. If a and b are both odd, then the left-hand side is the sum of three odd numbers and therefore must be odd. If a is odd and b is even, then the left-hand side is odd+even+even, which is again odd. Similarly, if a is even and b is odd, then the left-hand side is even+even+odd, which is again odd. Because the fraction a∕b is in simplest terms, it cannot happen that both a and b are even. Thus, in all cases, the left-hand side is odd, and therefore cannot equal 0.
This contradiction shows that no such root exists.
## 31
Prove or disprove that if m and n are integers such that mn = 1, then either m = 1 and n = 1, or else m = −1 and n = −1.
**Answer:**
This proposition is true. Suppose that m is neither 1 nor −1. Then mn has a factor m larger than 1. On the other hand, mn = 1, and 1 has no such factor. Hence, m = 1 or m = −1. In the first case n = 1, and in the second case n = −1, because n = 1∕m.



# Chapter 2.1 

## 5
For each of these pairs of sets, determine whether the first is a subset of the second, the second is a subset of the first, or neither is a subset of the other.
a) the set of airline flights from New York to New Delhi, the set of nonstop airline flights from New York to New Delhi
b) the set of people who speak English, the set of people who speak Chinese
c) the set of flying squirrels, the set of living creatures that can fly
**Answer:**
a) The second is a subset of the first, but the first is not a subset of the second. 
b) Neither is a subset of the other. 
c) The first is a subset of the second, but the second is not a subset of the first.
## 11
Determine whether each of these statements is true or false.
a) 0 ∈ ∅ 
b) ∅ ∈ {0}
c) {0} ⊂ ∅ 
d) ∅ ⊂ {0}
e) {0} ∈ {0} 
f ) {0} ⊂ {0}
g) {∅} ⊆ {∅}
**Answer:**
a) False 
b) False 
c) False 
d) True 
e) False 
f) False
g) True
## 17
Use a Venn diagram to illustrate the relationships A ⊂ B and B ⊂ C.
**Answer:**
The dots in certain regions indicate that those regions are not empty.
![[AcroRd32_hG3GtGUqr4.png]]
## 23
Find the power set of each of these sets, where a and b are distinct elements.
a) {a} 
b) {a, b} 
c) {∅, {∅}}
**Answer:**
a) {∅, {a}} 
b) {∅, {a}, {b}, {a, b}}
c) {∅, {∅}, {{∅}}, {∅, {∅}}}
## 25
How many elements does each of these sets have where a and b are distinct elements?
a) $P$({a, b, {a, b}})
b) $P$({∅, a, {a}, {{a}}})
c) $P$($P$(∅))
**Answer:**
a) 8 
b) 16 
c) 2
## 35
Find $A^2$ if
a) A = {0, 1, 3}. 
b) A = {1, 2, a, b}.
**Answer:**
a) {(0, 0), (0, 1), (0, 3), (1, 0), (1, 1), (1, 3), (3, 0), (3, 1), (3, 3)} 
b) {(1, 1), (1, 2), (1, a), (1, b), (2, 1), (2, 2), (2, a), (2, b), (a, 1), (a, 2), (a, a), (a, b), (b, 1), (b, 2), (b, a), (b, b)}
## 46
Translate each of these quantifications into English and determine its truth value.
a) ∃x∈R (x3 = −1) 
b) ∃x∈Z (x + 1 > x)
c) ∀x∈Z (x − 1 ∈ Z) 
d) ∀x∈Z (x2 ∈ Z)
**Answer:**
a) There is a real number whose cube is −1. This is true, since x = −1 is a solution.
b) There is an integer such that the number obtained by adding 1 to it is greater than the integer. This is true—in fact, every integer satisfies this statement.
c) For every integer, the number obtained by subtracting 1 is again an integer. This is true.
d) The square of every integer is an integer. This is true.



# Chapter 2.2

## 5
In Exercises 5–10 assume that A is a subset of some underlying
universal set U.
Prove the complementation law in Table 1 by showing that A = A.
**Answer:**
A = {x ∣ ¬(x ∈ A)} = {x ∣¬(¬x ∈ A)} ={x ∣ x ∈ A} =A
## 11
Let A and B be sets. Prove the commutative laws from Table 1 by showing that
a) A ∪ B = B ∪ A.
b) A ∩ B = B ∩ A.
**Answer:**
a) A ∪ B = {x ∣ x ∈ A ∨ x ∈ B} = {x ∣ x ∈ B ∨ x ∈ A} = B ∪ A
b) A ∩ B = {x ∣ x ∈ A ∧ x ∈ B}={x ∣ x ∈ B ∧ x ∈ A} = B ∩ A
## 15 
Prove the second De Morgan law in Table 1 by showing that if A and B are sets, then A ∪ B = A ∩ B
a) by showing each side is a subset of the other side.
b) using a membership table.
**Answer:**
a) $x ∈ \overline{A ∪ B} ≡ x ∉A ∪ B ≡ ¬(x ∈ A ∨ x ∈ B) ≡$
$¬(x ∈ A) ∧ ¬(x ∈ B) ≡ x ∉ A ∧ x ∉ B ≡$
$x ∈ \bar{A} ∧ x ∈ \bar{B} ≡ x ∈ \bar{A} ∩ \bar{B}$

$\iff$

b) 

| A | B | A ∪ B | $\overline{A ∪ B}$ | $\bar{A}$ | $\bar{B}$ | $\bar{A} ∩ \bar{B}$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1   | 1   | 1   | 0   | 0   | 0   | 0   |
| 1   | 0   | 1   | 0   | 0   | 1   | 0   |
| 0   | 1   | 1   | 0   | 1   | 0   | 0   |
| 0   | 0   | 0   | 1   | 1   | 1   | 1   |
## 21 
Show that if A and B are sets, then
a) A − B = A ∩ B.
b) (A ∩ B) ∪ (A ∩ B) = A.
**Answer:**
a) Both sides equal  ${x ∣ x ∈ A ∧ x ∉ B}$. 
b)$A = A ∩ U = A ∩ (B ∪ \bar{B}) = (A ∩ B) ∪ (A ∩ \bar{B})$
## 31
What can you say about the sets A and B if we know that
a) A ∪ B = A? 
b) A ∩ B = A?
c) A − B = A? 
d) A ∩ B = B ∩ A?
e) A − B = B − A?
**Answer:**
a) B ⊆ A 
b) A ⊆ B 
c) A ∩ B = ∅ 
d) Nothing, because this is always true 
e) A = B

## 42
Show that A ⊕ B = (A − B) ∪ (B − A).
**Answer:**
There are precisely two ways that an item can be in either A or B but not both. It can be in A but not B (which is equivalent to saying that it is in A−B), or it can be in B but not A (which is equivalent to saying that it is in B − A). Thus an element is in A ⊕ B if and only if it is in (A − B) ∪ (B − A) .
## 53
Let Ai = {1, 2, 3,…, i} for i = 1, 2, 3, .…
Find
a)$\huge \cup_{i=1}^{n}A_i$. 
b)$\huge \cup_{i=1}^{n}A_i$
**Answer:**
a) {1, 2, 3,…, n} 
b) {1}

## 67
Let A and B be the multisets {3 ⋅ a, 2 ⋅ b, 1 ⋅ c} and {2 ⋅ a, 3 ⋅ b, 4 ⋅ d}, respectively. Find
a) A ∪ B. 
b) A ∩ B. 
c) A − B.
d) B − A. 
e) A + B.
**Answer:**
a) {3 ⋅ a, 3 ⋅b, 1 ⋅ c, 4 ⋅ d} 
b) {2 ⋅ a, 2 ⋅ b} 
c) {1 ⋅ a, 1 ⋅ c} 
d) {1 ⋅ b, 4 ⋅ d}
e) {5 ⋅ a, 5 ⋅ b, 1 ⋅ c, 4 ⋅ d}