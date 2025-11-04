---
created: 2025-10-20 20:52
aliases: 
tags:
  - ch06
  - pierce
  - CS131
  - discrete
  - fall2025
---

# ❗❓ Information
Course:: CS131 Discrete Mathematics
Professor:: Yuen
Tags::

# ❗ Topic
---


# CS131 Discrete Mathematics - Chapter 6: Counting

- [[#6.1 The Basics of Counting|6.1 The Basics of Counting]]
	- [[#6.1 The Basics of Counting#Introduction|Introduction]]
	- [[#6.1 The Basics of Counting#Product Rule|Product Rule]]
	- [[#6.1 The Basics of Counting#Sum Rule|Sum Rule]]
	- [[#6.1 The Basics of Counting#Subtraction Rule (Inclusion-Exclusion)|Subtraction Rule (Inclusion-Exclusion)]]
	- [[#6.1 The Basics of Counting#Division Rule|Division Rule]]
	- [[#6.1 The Basics of Counting#Tree Diagrams|Tree Diagrams]]
- [[#6.2 The Pigeonhole Principle|6.2 The Pigeonhole Principle]]
	- [[#6.2 The Pigeonhole Principle#Basic Pigeonhole Principle|Basic Pigeonhole Principle]]
	- [[#6.2 The Pigeonhole Principle#Generalized Pigeonhole Principle|Generalized Pigeonhole Principle]]
	- [[#6.2 The Pigeonhole Principle#Important Result on Subsequences|Important Result on Subsequences]]
- [[#6.3 Permutations and Combinations|6.3 Permutations and Combinations]]
	- [[#6.3 Permutations and Combinations#Permutations|Permutations]]
	- [[#6.3 Permutations and Combinations#Combinations|Combinations]]
	- [[#6.3 Permutations and Combinations#Important Properties|Important Properties]]
- [[#6.4 Binomial Coefficients and Identities|6.4 Binomial Coefficients and Identities]]
	- [[#6.4 Binomial Coefficients and Identities#The Binomial Theorem|The Binomial Theorem]]
	- [[#6.4 Binomial Coefficients and Identities#Pascal's Identity|Pascal's Identity]]
	- [[#6.4 Binomial Coefficients and Identities#Pascal's Triangle|Pascal's Triangle]]
	- [[#6.4 Binomial Coefficients and Identities#Important Identities|Important Identities]]
- [[#6.5 Generalized Permutations and Combinations|6.5 Generalized Permutations and Combinations]]
	- [[#6.5 Generalized Permutations and Combinations#Permutations with Repetition|Permutations with Repetition]]
	- [[#6.5 Generalized Permutations and Combinations#Combinations with Repetition|Combinations with Repetition]]
	- [[#6.5 Generalized Permutations and Combinations#Permutations with Indistinguishable Objects|Permutations with Indistinguishable Objects]]
	- [[#6.5 Generalized Permutations and Combinations#Distributing Objects into Boxes|Distributing Objects into Boxes]]
	- [[#6.5 Generalized Permutations and Combinations#Multinomial Coefficients|Multinomial Coefficients]]
- [[#6.6 Generating Permutations and Combinations|6.6 Generating Permutations and Combinations]]
	- [[#6.6 Generating Permutations and Combinations#Purpose|Purpose]]
	- [[#6.6 Generating Permutations and Combinations#Generating Permutations|Generating Permutations]]
	- [[#6.6 Generating Permutations and Combinations#Generating Combinations|Generating Combinations]]
- [[#Key Summary Tables|Key Summary Tables]]
	- [[#Key Summary Tables#Counting Formulas Reference|Counting Formulas Reference]]
	- [[#Key Summary Tables#Problem-Solving Strategy|Problem-Solving Strategy]]
- [[#Practice Problem Types|Practice Problem Types]]
	- [[#Practice Problem Types#Type 1: Direct Application|Type 1: Direct Application]]
	- [[#Practice Problem Types#Type 2: Overcounting|Type 2: Overcounting]]
	- [[#Practice Problem Types#Type 3: Complementary Counting|Type 3: Complementary Counting]]
	- [[#Practice Problem Types#Type 4: Pigeonhole Applications|Type 4: Pigeonhole Applications]]
	- [[#Practice Problem Types#Type 5: Binomial Identities|Type 5: Binomial Identities]]
- [[#Important Theorems Summary|Important Theorems Summary]]

## 6.1 The Basics of Counting

### Introduction
Counting is fundamental to discrete mathematics and computer science. This chapter covers techniques for counting arrangements and selections of objects, which are essential for analyzing algorithm complexity, computing probabilities, and solving many practical problems.

### Product Rule
**Definition:** If a procedure can be broken down into a sequence of two tasks, where there are $\huge {n_1}$ ways to do the first task and $\huge {n_2}$ ways to do the second task (for each way of doing the first), then there are $\huge {n_1 \cdot n_2}$ ways to do the entire procedure.

**Extended Product Rule:** For $\huge {m}$ tasks $\huge {T_1, T_2, \ldots, T_m}$ where task $\huge {T_i}$ can be done in $\huge {n_i}$ ways regardless of previous tasks, the total number of ways is $\huge {n_1 \cdot n_2 \cdot \ldots \cdot n_m}$.

**Key Applications:**
- Counting bit strings of length $\huge {n}$: $\huge {2^n}$ possible strings
- Counting functions from set $\huge {A}$ to set $\huge {B}$: $\huge {|B|^{|A|}}$ functions
- Password combinations with various character types
- License plate variations

### Sum Rule
**Definition:** If a task can be done in $\huge {n_1}$ ways or in $\huge {n_2}$ ways, where these ways cannot be done simultaneously (mutually exclusive), then there are $\huge {n_1 + n_2}$ ways to do the task.

**For Sets:** If $\huge {A_1, A_2, \ldots, A_m}$ are pairwise disjoint finite sets, then:
$\huge {|A_1 \cup A_2 \cup \ldots \cup A_m| = |A_1| + |A_2| + \ldots + |A_m|}$

### Subtraction Rule (Inclusion-Exclusion)
**Definition:** If a task can be done in $\huge {n_1}$ ways or $\huge {n_2}$ ways, then the number of ways to do the task is $\huge {n_1 + n_2}$ minus the number of ways common to both.

**For Two Sets:**
$\huge {|A_1 \cup A_2| = |A_1| + |A_2| - |A_1 \cap A_2|}$

This prevents overcounting elements that belong to both sets.

### Division Rule
**Definition:** There are $\huge {n/d}$ ways to do a task if it can be done in $\huge {n}$ ways, and for every way $\huge {w}$, exactly $\huge {d}$ of the $\huge {n}$ ways correspond to way $\huge {w}$.

**Application Example:** Circular arrangements where rotations are considered identical.

### Tree Diagrams
Tree diagrams provide visual representations of counting problems. Each branch represents a choice, and leaves represent final outcomes. Useful when the number of choices varies at different stages.

---

## 6.2 The Pigeonhole Principle

### Basic Pigeonhole Principle
**Theorem:** If more than $\huge {k}$ objects are placed into $\huge {k}$ boxes, then at least one box contains more than one object.

**Proof Method:** Proof by contraposition - if no box contained more than one object, the total would be at most $\huge {k}$, contradicting having more than $\huge {k}$ objects.

### Generalized Pigeonhole Principle
**Theorem:** If $\huge {N}$ objects are placed into $\huge {k}$ boxes, then at least one box contains at least $\huge {\lceil N/k \rceil}$ objects.

**Finding Minimum Objects:** To guarantee at least $\huge {r}$ objects in one box when distributing into $\huge {k}$ boxes, we need:
$\huge {N = k(r-1) + 1}$ objects

**Key Applications:**
- Birthday problem: Among 367 people, at least two share a birthday
- In any group of 27 English words, at least two begin with the same letter
- Ramsey theory applications
- Proving existence of increasing/decreasing subsequences

### Important Result on Subsequences
**Theorem:** Every sequence of $\huge {n^2 + 1}$ distinct real numbers contains a subsequence of length $\huge {n + 1}$ that is either strictly increasing or strictly decreasing.

---

## 6.3 Permutations and Combinations

### Permutations
**Definition:** A permutation of a set of distinct objects is an ordered arrangement of these objects. An r-permutation is an ordered arrangement of $\huge {r}$ elements from the set.

**Formula for r-Permutations:**
$\huge {P(n, r) = \frac{n!}{(n-r)!} = n(n-1)(n-2) \cdots (n-r+1)}$

This counts ordered selections of $\huge {r}$ objects from $\huge {n}$ distinct objects without repetition.

### Combinations
**Definition:** An r-combination is an unordered selection of $\huge {r}$ elements from a set. It is simply a subset with $\huge {r}$ elements.

**Formula for r-Combinations:**
$\huge {C(n, r) = \binom{n}{r} = \frac{n!}{r!(n-r)!}}$

**Relationship Between Permutations and Combinations:**
$\huge {P(n, r) = C(n, r) \cdot r!}$

This relationship arises because each r-combination can be ordered in $\huge {r!}$ ways to produce r-permutations.

### Important Properties
- $\huge {C(n, r) = C(n, n-r)}$ (symmetry)
- $\huge {C(n, 0) = C(n, n) = 1}$
- Binomial coefficients are always integers

---

## 6.4 Binomial Coefficients and Identities

### The Binomial Theorem
**Theorem:** For any real numbers $\huge {x}$ and $\huge {y}$ and nonnegative integer $\huge {n}$:
$\huge {(x + y)^n = \sum\limits_{k=0}^{n} \binom{n}{k} x^{n-k} y^k}$

**Applications:**
- Finding specific coefficients in expansions
- Proving combinatorial identities
- Calculating powers efficiently

### Pascal's Identity
**Theorem:** For positive integers $\huge {n}$ and $\huge {k}$ with $\huge {n \geq k}$:
$\huge {\binom{n+1}{k} = \binom{n}{k-1} + \binom{n}{k}}$

**Combinatorial Proof:** Count subsets of size $\huge {k}$ from $\huge {n+1}$ elements by considering whether a specific element is included or not.

### Pascal's Triangle
A triangular array where:
- Row $\huge {n}$ contains binomial coefficients $\huge {\binom{n}{k}}$ for $\huge {k = 0, 1, \ldots, n}$
- Each entry is the sum of the two entries above it (by Pascal's identity)
- Edges are all 1's

```
    1
   1 1
  1 2 1
 1 3 3 1
1 4 6 4 1
1 5 10 10 5 1
```

### Important Identities

**Sum of Row:**
$\huge {\sum\limits_{k=0}^{n} \binom{n}{k} = 2^n}$

**Alternating Sum:**
$\huge {\sum\limits_{k=0}^{n} (-1)^k \binom{n}{k} = 0}$

**Vandermonde's Identity:**
$\huge {\binom{m+n}{r} = \sum\limits_{k=0}^{r} \binom{m}{r-k} \binom{n}{k}}$

**Hockey Stick Identity:**
$\huge {\sum\limits_{k=0}^{r} \binom{n+k}{k} = \binom{n+r+1}{r}}$

---

## 6.5 Generalized Permutations and Combinations

### Permutations with Repetition
**Theorem:** The number of r-permutations of a set with $\huge {n}$ elements when repetition is allowed is $\huge {n^r}$.

**Example:** Strings of length $\huge {r}$ from an alphabet of $\huge {n}$ characters: $\huge {n^r}$ strings.

### Combinations with Repetition
**Theorem:** The number of r-combinations from a set with $\huge {n}$ elements when repetition is allowed is:
$\huge {C(n + r - 1, r) = \binom{n+r-1}{r} = \frac{(n+r-1)!}{r!(n-1)!}}$

**Alternative Formula:** $\huge {C(n + r - 1, n - 1)}$

**Stars and Bars Method:** This corresponds to distributing $\huge {r}$ indistinguishable objects into $\huge {n}$ distinguishable boxes.

### Permutations with Indistinguishable Objects
**Theorem:** The number of permutations of $\huge {n}$ objects where there are $\huge {n_i}$ indistinguishable objects of type $\huge {i}$ for $\huge {i = 1, 2, \ldots, k}$ is:
$\huge {\frac{n!}{n_1! \cdot n_2! \cdot \ldots \cdot n_k!}}$

**Example:** Rearrangements of "SUCCESS" with 3 S's, 2 C's, 1 U, 1 E:
$\huge {\frac{7!}{3! \cdot 2! \cdot 1! \cdot 1!} = 420}$

### Distributing Objects into Boxes

| Objects | Boxes | Formula |
|---------|-------|---------|
| Distinguishable | Distinguishable | $\huge {\frac{n!}{n_1! n_2! \cdots n_k!}}$ (if $\huge {n_i}$ in box $\huge {i}$) |
| Indistinguishable | Distinguishable | $\huge {C(n+r-1, r)}$ (r objects, n boxes) |
| Distinguishable | Indistinguishable | No closed formula (use partitions) |
| Indistinguishable | Indistinguishable | Partition function $\huge {p_k(n)}$ |

### Multinomial Coefficients
**Definition:** $\huge {C(n; n_1, n_2, \ldots, n_m) = \frac{n!}{n_1! n_2! \cdots n_m!}}$ where $\huge {n_1 + n_2 + \cdots + n_m = n}$

**Multinomial Theorem:**
$\huge {(x_1 + x_2 + \cdots + x_m)^n = \sum C(n; n_1, n_2, \ldots, n_m) x_1^{n_1} x_2^{n_2} \cdots x_m^{n_m}}$

---

## 6.6 Generating Permutations and Combinations

### Purpose
Sometimes we need to generate all permutations or combinations, not just count them. Applications include:
- Optimization problems (e.g., traveling salesperson)
- Exhaustive search algorithms
- Simulation and testing

### Generating Permutations
**Lexicographic Order:** Generate permutations in dictionary order.

**Algorithm Steps:**
1. Find the largest index $\huge {i}$ such that $\huge {a_i < a_{i+1}}$
2. Find the largest index $\huge {j > i}$ such that $\huge {a_i < a_j}$
3. Swap $\huge {a_i}$ and $\huge {a_j}$
4. Reverse the sequence from $\huge {a_{i+1}}$ to the end

### Generating Combinations
**Algorithm:** Generate r-combinations in lexicographic order by:
1. Starting with $\huge {\{1, 2, \ldots, r\}}$
2. Finding the rightmost element that can be increased
3. Increasing it and resetting elements to its right

---

## Key Summary Tables

### Counting Formulas Reference

| Type         | Repetition? | Order? | Formula                                      |
| ------------ | ----------- | ------ | -------------------------------------------- |
| Permutations | No          | Yes    | $\huge {\frac{n!}{(n-r)!}}$                  |
| Combinations | No          | No     | $\huge {\binom{n}{r} = \frac{n!}{r!(n-r)!}}$ |
| Permutations | Yes         | Yes    | $\huge {n^r}$                                |
| Combinations | Yes         | No     | $\huge {\binom{n+r-1}{r}}$                   |

### Problem-Solving Strategy
1. **Identify** if order matters (permutation vs combination)
2. **Determine** if repetition is allowed
3. **Check** if objects are distinguishable
4. **Apply** appropriate formula or principle
5. **Verify** using alternative counting method if possible

---

## Practice Problem Types

### Type 1: Direct Application
- Count passwords, license plates, bit strings
- Use product rule, sum rule directly

### Type 2: Overcounting
- Use division rule for circular arrangements
- Account for symmetries

### Type 3: Complementary Counting
- Count total then subtract unwanted cases
- Often easier than direct counting

### Type 4: Pigeonhole Applications
- Prove existence results
- Find minimum guarantees

### Type 5: Binomial Identities
- Algebraic proofs using formulas
- Combinatorial proofs by counting same thing two ways

---

## Important Theorems Summary

**Product Rule:** Sequential tasks multiply
**Sum Rule:** Mutually exclusive choices add
**Pigeonhole Principle:** More objects than boxes guarantees sharing
**Generalized Pigeonhole:** $\huge {N}$ objects in $\huge {k}$ boxes guarantees $\huge {\lceil N/k \rceil}$ in one box
**Pascal's Identity:** Recursive relation for binomial coefficients
**Binomial Theorem:** Expansion formula for $\huge {(x+y)^n}$

---

# Flashcard Deck

```
Product Rule	The number of ways to do a procedure consisting of two tasks is the product of the number of ways to do the first task and the number of ways to do the second task. If task 1 has [$$]\displaystyle n_1[/$$] ways and task 2 has [$$]\displaystyle n_2[/$$] ways, total is [$$]\displaystyle n_1 \cdot n_2[/$$] ways.	discrete-math counting

Sum Rule	The number of ways to do a task in one of two mutually exclusive ways is the sum of the number of ways to do each. If [$$]\displaystyle A_1[/$$] and [$$]\displaystyle A_2[/$$] are disjoint, then [$$]\displaystyle |A_1 \cup A_2| = |A_1| + |A_2|[/$$].	discrete-math counting

Subtraction Rule	Also called inclusion-exclusion. The number of ways to do a task that can be done in [$$]\displaystyle n_1[/$$] or [$$]\displaystyle n_2[/$$] ways is [$$]\displaystyle n_1 + n_2[/$$] minus the number of ways common to both. For sets: [$$]\displaystyle |A_1 \cup A_2| = |A_1| + |A_2| - |A_1 \cap A_2|[/$$].	discrete-math counting

Division Rule	There are [$$]\displaystyle n/d[/$$] ways to do a task if it can be done in [$$]\displaystyle n[/$$] ways, and for every way [$$]\displaystyle w[/$$], exactly [$$]\displaystyle d[/$$] of the [$$]\displaystyle n[/$$] ways correspond to way [$$]\displaystyle w[/$$].	discrete-math counting

Pigeonhole Principle	When more than [$$]\displaystyle k[/$$] objects are placed in [$$]\displaystyle k[/$$] boxes, there must be at least one box containing more than one object.	discrete-math pigeonhole

Generalized Pigeonhole Principle	When [$$]\displaystyle N[/$$] objects are placed into [$$]\displaystyle k[/$$] boxes, there must be at least one box containing at least [$$]\displaystyle \lceil N/k \rceil[/$$] objects.	discrete-math pigeonhole

Permutation	An ordered arrangement of distinct objects. An r-permutation is an ordered arrangement of [$$]\displaystyle r[/$$] elements from a set.	discrete-math permutations

r-Permutation Formula	The number of r-permutations of a set with [$$]\displaystyle n[/$$] elements is [$$]\displaystyle P(n,r) = \frac{n!}{(n-r)!} = n(n-1)(n-2)\cdots(n-r+1)[/$$].	discrete-math permutations

Combination	An unordered selection of [$$]\displaystyle r[/$$] elements from a set. It is simply a subset with [$$]\displaystyle r[/$$] elements, also called an r-combination.	discrete-math combinations

r-Combination Formula	The number of r-combinations of a set with [$$]\displaystyle n[/$$] elements is [$$]\displaystyle C(n,r) = \binom{n}{r} = \frac{n!}{r!(n-r)!}[/$$].	discrete-math combinations

Binomial Coefficient	Another name for [$$]\displaystyle C(n,r)[/$$] or [$$]\displaystyle \binom{n}{r}[/$$], representing the number of ways to choose [$$]\displaystyle r[/$$] objects from [$$]\displaystyle n[/$$] objects.	discrete-math combinations

Binomial Theorem	For any real numbers [$$]\displaystyle x[/$$] and [$$]\displaystyle y[/$$] and nonnegative integer [$$]\displaystyle n[/$$]: [$$]\displaystyle (x+y)^n = \sum_{k=0}^{n} \binom{n}{k} x^{n-k} y^k[/$$].	discrete-math binomial

Pascal's Identity	For positive integers [$$]\displaystyle n[/$$] and [$$]\displaystyle k[/$$] with [$$]\displaystyle n \geq k[/$$]: [$$]\displaystyle \binom{n+1}{k} = \binom{n}{k-1} + \binom{n}{k}[/$$]. This identity is the basis for Pascal's triangle.	discrete-math binomial

Pascal's Triangle	A triangular array where row [$$]\displaystyle n[/$$] contains binomial coefficients [$$]\displaystyle \binom{n}{k}[/$$] for [$$]\displaystyle k=0,1,\ldots,n[/$$]. Each entry equals the sum of the two entries directly above it.	discrete-math binomial

Permutations with Repetition	The number of r-permutations of a set with [$$]\displaystyle n[/$$] elements when repetition is allowed is [$$]\displaystyle n^r[/$$].	discrete-math permutations repetition

Combinations with Repetition	The number of r-combinations from a set with [$$]\displaystyle n[/$$] elements when repetition is allowed is [$$]\displaystyle C(n+r-1, r) = \binom{n+r-1}{r} = \frac{(n+r-1)!}{r!(n-1)!}[/$$].	discrete-math combinations repetition

Permutations with Indistinguishable Objects	The number of permutations of [$$]\displaystyle n[/$$] objects where there are [$$]\displaystyle n_i[/$$] indistinguishable objects of type [$$]\displaystyle i[/$$] for [$$]\displaystyle i=1,2,\ldots,k[/$$] is [$$]\displaystyle \frac{n!}{n_1! \cdot n_2! \cdot \ldots \cdot n_k!}[/$$].	discrete-math permutations

Multinomial Coefficient	Denoted [$$]\displaystyle C(n; n_1, n_2, \ldots, n_m) = \frac{n!}{n_1! n_2! \cdots n_m!}[/$$] where [$$]\displaystyle n_1 + n_2 + \cdots + n_m = n[/$$]. Counts ways to partition [$$]\displaystyle n[/$$] objects into groups of specified sizes.	discrete-math multinomial

Vandermonde's Identity	For nonnegative integers [$$]\displaystyle m, n, r[/$$] with [$$]\displaystyle r[/$$] not exceeding either [$$]\displaystyle m[/$$] or [$$]\displaystyle n[/$$]: [$$]\displaystyle \binom{m+n}{r} = \sum_{k=0}^{r} \binom{m}{r-k}\binom{n}{k}[/$$].	discrete-math binomial identity

Hockey Stick Identity	For positive integers [$$]\displaystyle n[/$$] and [$$]\displaystyle r[/$$]: [$$]\displaystyle \sum_{k=0}^{r} \binom{n+k}{k} = \binom{n+r+1}{r}[/$$].	discrete-math binomial identity

Sum of Binomial Coefficients	For nonnegative integer [$$]\displaystyle n[/$$]: [$$]\displaystyle \sum_{k=0}^{n} \binom{n}{k} = 2^n[/$$]. This counts all subsets of an n-element set.	discrete-math binomial identity

Alternating Sum of Binomial Coefficients	For positive integer [$$]\displaystyle n[/$$]: [$$]\displaystyle \sum_{k=0}^{n} (-1)^k \binom{n}{k} = 0[/$$].	discrete-math binomial identity

Distributing Distinguishable Objects into Distinguishable Boxes	The number of ways to distribute [$$]\displaystyle n[/$$] distinguishable objects into [$$]\displaystyle k[/$$] distinguishable boxes so that [$$]\displaystyle n_i[/$$] objects are placed in box [$$]\displaystyle i[/$$] equals [$$]\displaystyle \frac{n!}{n_1! n_2! \cdots n_k!}[/$$].	discrete-math distribution

Distributing Indistinguishable Objects into Distinguishable Boxes	The number of ways to place [$$]\displaystyle r[/$$] indistinguishable objects into [$$]\displaystyle n[/$$] distinguishable boxes equals [$$]\displaystyle C(n+r-1, r)[/$$].	discrete-math distribution

Combinatorial Proof	A proof technique that establishes an identity by showing that both sides count the same objects in different ways, rather than using algebraic manipulation.	discrete-math proof-technique

Stars and Bars Method	A technique for counting combinations with repetition by representing objects as stars and separators between categories as bars. Used to find [$$]\displaystyle C(n+r-1, r)[/$$].	discrete-math technique

Ramsey Theory	The study of conditions under which order must appear in mathematical structures. Example: in any group of 6 people, there are either 3 mutual friends or 3 mutual enemies.	discrete-math theory

Strictly Increasing Subsequence	A subsequence where each term is larger than the one that precedes it.	discrete-math sequences

Strictly Decreasing Subsequence	A subsequence where each term is smaller than the one that precedes it.	discrete-math sequences

Subsequence Length Theorem	Every sequence of [$$]\displaystyle n^2 + 1[/$$] distinct real numbers contains a subsequence of length [$$]\displaystyle n+1[/$$] that is either strictly increasing or strictly decreasing.	discrete-math pigeonhole sequences

Dirichlet Drawer Principle	Another name for the pigeonhole principle, named after mathematician G. Lejeune Dirichlet.	discrete-math pigeonhole

Lexicographic Order	Dictionary order for sequences or arrangements. Used in algorithms for generating permutations and combinations systematically.	discrete-math algorithms

Symmetry Property of Binomial Coefficients	For nonnegative integers [$$]\displaystyle n[/$$] and [$$]\displaystyle r[/$$] with [$$]\displaystyle 0 \leq r \leq n[/$$]: [$$]\displaystyle \binom{n}{r} = \binom{n}{n-r}[/$$].	discrete-math binomial

Corollary from Pigeonhole Principle	A function from a set with [$$]\displaystyle k+1[/$$] or more elements to a set with [$$]\displaystyle k[/$$] elements is not one-to-one.	discrete-math pigeonhole functions
```