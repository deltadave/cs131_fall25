---
created: 2025-09-15 21:07
aliases: 
tags:
  - ch02
  - pierce
  - CS131
  - discrete
  - fall2025
---

# ❗❓ Information
Course:: CS131 Discrete Mathematics
Professor:: Yuen
# ❗ Chapter 2
---
# Discrete Mathematics Chapter 2: Basic Structures Study Guide

- [[#Chapter Overview|Chapter Overview]]
- [[#2.1 Sets|2.1 Sets]]
	- [[#2.1 Sets#Key Definitions|Key Definitions]]
	- [[#2.1 Sets#Important Number Sets|Important Number Sets]]
	- [[#2.1 Sets#Set Relationships|Set Relationships]]
	- [[#2.1 Sets#Power Sets and Cartesian Products|Power Sets and Cartesian Products]]
- [[#2.2 Set Operations|2.2 Set Operations]]
	- [[#2.2 Set Operations#Basic Operations|Basic Operations]]
	- [[#2.2 Set Operations#Set Identities|Set Identities]]
	- [[#2.2 Set Operations#Cardinality Formula|Cardinality Formula]]
	- [[#2.2 Set Operations#Multisets|Multisets]]
- [[#2.3 Functions|2.3 Functions]]
	- [[#2.3 Functions#Function Definitions|Function Definitions]]
	- [[#2.3 Functions#Types of Functions|Types of Functions]]
	- [[#2.3 Functions#Special Functions|Special Functions]]
	- [[#2.3 Functions#Floor and Ceiling Properties|Floor and Ceiling Properties]]
	- [[#2.3 Functions#Function Operations|Function Operations]]
- [[#2.4 Sequences and Summations|2.4 Sequences and Summations]]
	- [[#2.4 Sequences and Summations#Sequence Types|Sequence Types]]
	- [[#2.4 Sequences and Summations#Recurrence Relations|Recurrence Relations]]
	- [[#2.4 Sequences and Summations#Summation Formulas|Summation Formulas]]
	- [[#2.4 Sequences and Summations#Summation Properties|Summation Properties]]
	- [[#2.4 Sequences and Summations#Product Notation|Product Notation]]
- [[#2.5 Cardinality of Sets|2.5 Cardinality of Sets]]
	- [[#2.5 Cardinality of Sets#Cardinality Concepts|Cardinality Concepts]]
	- [[#2.5 Cardinality of Sets#Cardinality Comparison|Cardinality Comparison]]
	- [[#2.5 Cardinality of Sets#Key Results|Key Results]]
	- [[#2.5 Cardinality of Sets#Important Theorems|Important Theorems]]
- [[#2.6 Matrices|2.6 Matrices]]
	- [[#2.6 Matrices#Matrix Operations|Matrix Operations]]
	- [[#2.6 Matrices#Special Matrices|Special Matrices]]
	- [[#2.6 Matrices#Matrix Powers|Matrix Powers]]
	- [[#2.6 Matrices#Boolean Matrix Operations|Boolean Matrix Operations]]
	- [[#2.6 Matrices#Boolean Operations Truth Table|Boolean Operations Truth Table]]
- [[#Key Proof Techniques|Key Proof Techniques]]
	- [[#Key Proof Techniques#Methods for Set Identities|Methods for Set Identities]]
	- [[#Key Proof Techniques#Function Proofs|Function Proofs]]
	- [[#Key Proof Techniques#Cardinality Proofs|Cardinality Proofs]]
- [[#Study Tips|Study Tips]]
	- [[#Study Tips#Problem-Solving Strategies|Problem-Solving Strategies]]
	- [[#Study Tips#Common Mistakes to Avoid|Common Mistakes to Avoid]]


## Chapter Overview
This chapter introduces fundamental discrete structures including sets, functions, sequences, summations, cardinality, and matrices. These concepts form the foundation for all of discrete mathematics.

---

## 2.1 Sets

### Key Definitions

| Term                     | Definition                                                                     |
| ------------------------ | ------------------------------------------------------------------------------ |
| **Set**                  | An unordered collection of distinct objects called elements or members         |
| **Element**              | An object in a set (notation: a ∈ A)                                           |
| **Roster Method**        | Listing all members of a set between braces: {a, b, c, d}                      |
| **Set Builder Notation** | ${x \vert x \text{ has property } P}$ - describes elements by their properties |
| **Empty Set**            | The set with no elements, denoted ∅ or { }                                     |
| **Universal Set**        | The set containing all objects under consideration                             |

### Important Number Sets

| Symbol | Set | Description |
|--------|-----|-------------|
| **ℕ** | {0, 1, 2, 3, ...} | Natural numbers |
| **ℤ** | {..., -2, -1, 0, 1, 2, ...} | Integers |
| **ℤ⁺** | {1, 2, 3, ...} | Positive integers |
| **ℚ** | $$\{p/q \mid p \in \mathbb{Z}, q \in \mathbb{Z}, q \neq 0\}$$ | Rational numbers |
| **ℝ** | | Real numbers |

### Set Relationships

| Relationship      | Notation | Definition                             |
| ----------------- | -------- | -------------------------------------- |
| **Subset**        | A ⊆ B    | Every element of A is also in B        |
| **Proper Subset** | A ⊂ B    | A ⊆ B and A ≠ B                        |
| **Set Equality**  | A = B    | A and B have exactly the same elements |
| **Cardinality**   | $\vert A \vert$    | Number of elements in finite set A     |

### Power Sets and Cartesian Products

- **Power Set**: $\mathcal{P}(S) = \{X \mid X \subseteq S\}$ - set of all subsets of $S$
- **Cartesian Product**: $A \times B = \{(a,b) \mid a \in A \land b \in B\}$

---

## 2.2 Set Operations

### Basic Operations

| Operation                | Notation         | Definition                              | Venn Diagram Description          |
| ------------------------ | ---------------- | --------------------------------------- | --------------------------------- |
| **Union**                | A ∪ B            | $$\{x \mid x \in A \lor x \in B\}$$     | Elements in either A or B         |
| **Intersection**         | A ∩ B            | $$\{x \mid x \in A \land x \in B\}$$    | Elements in both A and B          |
| **Difference**           | A - B            | $$\{x \mid x \in A \land x \notin B\}$$ | Elements in A but not B           |
| **Complement**           | $$\overline{A}$$ | $$\{x \in U \mid x \notin A\}$$         | Elements not in A                 |
| **Symmetric Difference** | A ⊕ B            | $$(A \cup B) - (A \cap B)$$             | Elements in exactly one of A or B |

### Set Identities

| Law                     | Identity                                                                                                             |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Identity Laws**       | $$A \cap U = A, \quad A \cup \emptyset = A$$                                                                         |
| **Domination Laws**     | $$A \cup U = U, \quad A \cap \emptyset = \emptyset$$                                                                 |
| **Idempotent Laws**     | $$A \cup A = A, \quad A \cap A = A$$                                                                                 |
| **Complementation Law** | $$\overline{(\overline{A})} = A$$                                                                                    |
| **Commutative Laws**    | $$A \cup B = B \cup A, \quad A \cap B = B \cap A$$                                                                   |
| **Associative Laws**    | $$A \cup (B \cup C) = (A \cup B) \cup C$$                                                                            |
| **Distributive Laws**   | $$A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$$                                                                   |
| **De Morgan's Laws**    | $$\overline{A \cap B} = \overline{A} \cup \overline{B}, \quad \overline{A \cup B} = \overline{A} \cap \overline{B}$$ |

### Cardinality Formula
For finite sets A and B: $\vert A \cup B \vert = \vert A \vert + \vert B \vert - \vert A \cap B \vert$

### Multisets
- Allow elements to appear multiple times
- Operations use max (union), min (intersection), subtraction (difference), addition (sum)

---

## 2.3 Functions

### Function Definitions

| Term         | Definition                                                       |
| ------------ | ---------------------------------------------------------------- |
| **Function** | $f$: A → B assigns exactly one element of B to each element of A |
| **Domain**   | Set A where function is defined                                  |
| **Codomain** | Set B where function maps to                                     |
| **Range**    | Set of all actual outputs $\{f(a) \mid a \in A\}$                |
| **Image**    | $f(a) = b$ means b is the image of a                             |
| **Preimage** | If $f(a) = b$, then a is a preimage of b                         |

### Types of Functions

| Type | Definition | Condition |
|------|------------|-----------|
| **One-to-one (Injection)** | Different inputs → different outputs | $$f(a) = f(b) \rightarrow a = b$$ |
| **Onto (Surjection)** | Every element in codomain has preimage | $$\forall b \in B, \exists a \in A: f(a) = b$$ |
| **Bijection** | Both one-to-one and onto | One-to-one correspondence |

### Special Functions

| Function               | Notation              | Definition                             |
| ---------------------- | --------------------- | -------------------------------------- |
| **Floor Function**     | $$\lfloor x \rfloor$$ | Largest integer ≤ x                    |
| **Ceiling Function**   | $$\lceil x \rceil$$   | Smallest integer ≥ x                   |
| **Identity Function**  | $$\iota_A(x) = x$$    | Maps each element to itself            |
| **Factorial Function** | n!                    | Product $$1 \cdot 2 \cdot 3 \cdots n$$ |

### Floor and Ceiling Properties

| Property | Formula |
|----------|---------|
| Basic Definition | $$\lfloor x \rfloor = n \iff n \leq x < n+1$$ |
| | $$\lceil x \rceil = n \iff n-1 < x \leq n$$ |
| Bounds | $$x - 1 < \lfloor x \rfloor \leq x \leq \lceil x \rceil < x + 1$$ |
| Negation | $$\lfloor -x \rfloor = -\lceil x \rceil, \quad \lceil -x \rceil = -\lfloor x \rfloor$$ |
| Translation | $$\lfloor x + n \rfloor = \lfloor x \rfloor + n, \quad \lceil x + n \rceil = \lceil x \rceil + n$$ |

### Function Operations
- **Composition**: $(f \circ g)(x) = f(g(x))$
- **Inverse**: $f^{-1}$ exists only if f is a bijection

---

## 2.4 Sequences and Summations

### Sequence Types

| Type | Form | General Term | Example |
|------|------|-------------|---------|
| **Arithmetic Progression** | a, a+d, a+2d, ... | $$a_n = a + nd$$ | 2, 5, 8, 11, ... |
| **Geometric Progression** | a, ar, ar², ... | $$a_n = ar^n$$ | 3, 6, 12, 24, ... |
| **Fibonacci Sequence** | $$f_0=0, f_1=1, f_n=f_{n-1}+f_{n-2}$$ | No simple formula | 0, 1, 1, 2, 3, 5, 8, ... |

### Recurrence Relations
- Express terms using previous terms
- Example: $a_n = a_{n-1} + 3$ with $a_0 = 2$
- Solution by iteration: $a_n = 2 + 3n$

### Summation Formulas

| Sum                         | Formula                                 |
| --------------------------- | --------------------------------------- |
| $$\sum_{i=1}^{n} i$$        | $$\frac{n(n+1)}{2}$$                    |
| $$\sum_{i=1}^{n} i^2$$      | $$\frac{n(n+1)(2n+1)}{6}$$              |
| $$\sum_{i=1}^{n} i^3$$      | $$\frac{n^2(n+1)^2}{4}$$                |
| $$\sum_{i=0}^{n} ar^i$$     | $$\frac{a(r^{n+1}-1)}{r-1}$$ if r≠1     |
| $$\sum_{i=0}^{\infty} x^i$$ | $$\frac{1}{1-x}$$ if $\vert x \vert <1$ |

### Summation Properties
- $\sum_{j=1}^{n} (ax_j + by_j) = a\sum_{j=1}^{n} x_j + b\sum_{j=1}^{n} y_j$
- Shifting indices: $\sum_{j=1}^{5} j^2 = \sum_{k=0}^{4} (k+1)^2$

### Product Notation
$\displaystyle \prod\limits_{i=1}^\infty$
***Finish notes for this section***


---

## 2.5 Cardinality of Sets

### Cardinality Concepts

| Term                        | Definition                                                          |
| --------------------------- | ------------------------------------------------------------------- |
| **Same Cardinality**        | $\vert A\vert  = \vert B \vert$ if bijection exists between A and B |
| **Countable Set**           | Finite or same cardinality as $\mathbb{Z}^+$                        |
| **Uncountable Set**         | Not countable                                                       |
| **$\aleph_0$ (Aleph null)** | Cardinality of countable infinite sets                              |

### Cardinality Comparison

$\vert A \vert \leq \vert B \vert$ if there exists an injection from A to B
$\vert A \vert < \vert$ if $\vert A \vert \leq \vert B \vert$ and $\vert A \vert \neq  \vert B \vert$


### Key Results

| Set                               | Cardinality | Notes                                                               |
| --------------------------------- | ----------- | ------------------------------------------------------------------- |
| **Finite sets**                   | Countable   | $\vert S \vert = n$ for some $n \in \mathbb{N}$                     |
| **$$\mathbb{Z}$$**                | Countable   | $$\vert \mathbb{Z} \vert = \aleph_0$$                               |
| **$$\mathbb{Q}$$**                | Countable   | $$\vert \mathbb{Q} \vert = \aleph_0$$                               |
| **$$\mathbb{R}$$**                | Uncountable | $$\vert \mathbb{R} \vert = \mathfrak{c}$$                           |
| **$$\mathcal{P}(\mathbb{Z}^+)$$** | Uncountable | $$\vert \mathcal{P}(\mathbb{Z}^{+) \vert =\vert \mathbb{R}}\vert $$ |

### Important Theorems
- **Cantor's Diagonalization**: Proves $\mathbb{R}$ is uncountable
- **Schröder-Bernstein Theorem**: If $\vert A \vert \leq \vert B \vert$ and $\vert B \vert \leq \vert A \vert$, then $\vert A \vert = \vert B \vert$
- **Cantor's Theorem**: $\vert S \vert < \vert\mathcal{P}(S)\vert$ for any set $S$

---

## 2.6 Matrices

### Matrix Operations

| Operation | Definition | Requirements |
|-----------|------------|--------------|
| **Addition** | $$[a_{ij}] + [b_{ij}] = [a_{ij} + b_{ij}]$$ | Same dimensions |
| **Multiplication** | $$(AB)_{ij} = \sum_{k=1}^{r} a_{ik}b_{kj}$$ | Columns of A = Rows of B |
| **Transpose** | $$(A^t)_{ij} = a_{ji}$$ | Always defined |

### Special Matrices

| Type                 | Definition                                                                                                              | Properties                    |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| **Identity Matrix**  | $$I_n = [\delta_{ij}]$$ where $$\delta_{ij} = \begin{cases} 1 & \text{if } i=j \\ 0 & \text{if } i \neq j \end{cases}$$ | $$AI_n = I_mA = A$$           |
| **Symmetric Matrix** | $$A = A^t$$                                                                                                             | $a_{ij} = a_{ji}$ for all i,j |
| **Zero-One Matrix**  | All entries are 0 or 1                                                                                                  | Used for Boolean operations   |

### Matrix Powers
For square matrix A:
- $A^0 = I_n$
- $A^r = \underbrace{AA \cdots A}_{r \text{ times}}$

### Boolean Matrix Operations

| Operation | Definition |
|-----------|------------|
| **Join** | $$(A \vee B)_{ij} = a_{ij} \vee b_{ij}$$ |
| **Meet** | $$(A \wedge B)_{ij} = a_{ij} \wedge b_{ij}$$ |
| **Boolean Product** | $$(A \odot B)_{ij} = \bigvee_{k=1}^{r} (a_{ik} \wedge b_{kj})$$ |

### Boolean Operations Truth Table

| $$b_1$$ | $$b_2$$ | $$b_1 \vee b_2$$ | $$b_1 \wedge b_2$$ |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 |

---

## Key Proof Techniques

### Methods for Set Identities
1. **Subset Method**: Show $\displaystyle A \subseteq B$ and $B \subseteq A$
2. **Element Method**: Show $x \in A \leftrightarrow x \in B$
3. **Membership Tables**: Truth table approach

### Function Proofs
- **Injection**: Assume $f(a) = f(b)$, prove $a = b$
- **Surjection**: For arbitrary $b \in B$, find $a \in A$ with $f(a) = b$
- **Bijection**: Prove both injection and surjection

### Cardinality Proofs
- **Countable**: Construct explicit bijection with $\mathbb{Z}^+$
- **Uncountable**: Use Cantor diagonalization or similar technique

---

## Study Tips

### Problem-Solving Strategies
1. **Sets**: Use Venn diagrams for visualization
2. **Functions**: Check domain/codomain carefully
3. **Sequences**: Look for patterns in differences or ratios
4. **Cardinality**: Use bijections to show equal cardinality
5. **Matrices**: Remember multiplication requires matching dimensions

### Common Mistakes to Avoid
- Confusing ∈ vs ⊆
- Forgetting empty set is subset of every set
- Matrix multiplication is not commutative
- Functions must assign exactly one output per input
- Confusing floor and ceiling functions

---

# Flashcard Deck

```
#cs131 Discrete mathematics Chapter 2

Set	An unordered collection of distinct objects called elements or members. Written using roster method {a, b, c} or set builder notation [$$]{x \mid P(x)}[/$$].	discrete-math #sets #fundamentals

Element	An object that belongs to a set. If a is an element of set A, we write [$$]a \in A[/$$].	#discrete-math #sets

Subset	Set A is a subset of set B ([$$]A \subseteq B[/$$]) if every element of A is also an element of B. [$$]\displaystyle A \subseteq B \iff \forall x(x \in A \rightarrow x \in B)[/$$]	#discrete-math #sets #relations

Power Set	The power set of S, denoted [$$]\mathcal{P}(S)[/$$], is the set of all subsets of S. If [$$]|S| = n[/$$], then [$$]|\mathcal{P}(S)| = 2^n[/$$].	discrete-math sets cardinality

Union	The union of sets A and B, denoted [$$]A \cup B[/$$], contains all elements that are in A or B (or both). [$$]\displaystyle A \cup B = {x \mid x \in A \lor x \in B}[/$$]	discrete-math sets operations

Intersection	The intersection of sets A and B, denoted [$$]A \cap B[/$$], contains all elements that are in both A and B. [$$]\displaystyle A \cap B = {x \mid x \in A \land x \in B}[/$$]	discrete-math sets operations

Complement	The complement of set A, denoted [$$]\overline{A}[/$$], contains all elements in the universal set U that are not in A. [$$]\displaystyle \overline{A} = {x \in U \mid x \notin A}[/$$]	discrete-math sets operations

Cartesian Product	The Cartesian product [$$]A \times B[/$$] is the set of all ordered pairs (a,b) where [$$]a \in A[/$$] and [$$]b \in B[/$$]. [$$]\displaystyle A \times B = {(a,b) \mid a \in A \land b \in B}[/$$]	 discrete-math sets relations

De Morgan's Laws	For sets: [$$]\overline{A \cap B} = \overline{A} \cup \overline{B}[/$$] and [$$]\overline{A \cup B} = \overline{A} \cap \overline{B}[/$$]. The complement of intersection equals union of complements, and vice versa.	discrete-math sets laws boolean-logic

Function	A function [$$]f: A \rightarrow B[/$$] assigns exactly one element of B to each element of A. A is the domain, B is the codomain.	discrete-math functions mappings

Injection	A function f is one-to-one (injective) if different inputs produce different outputs. [$$]\displaystyle f(a) = f(b) \rightarrow a = b[/$$]	discrete-math functions one-to-one

Surjection	A function [$$]f: A \rightarrow B[/$$] is onto (surjective) if every element in B is the image of some element in A. [$$]\displaystyle \forall b \in B, \exists a \in A: f(a) = b[/$$]	discrete-math functions onto

Bijection	A function that is both one-to-one and onto. Creates a one-to-one correspondence between domain and codomain.	discrete-math functions correspondence

Floor Function	The floor function [$$]\lfloor x \rfloor[/$$] gives the greatest integer less than or equal to x. [$$]\displaystyle \lfloor x \rfloor = n \iff n \leq x < n+1[/$$]	 discrete-math functions special-functions

Ceiling Function	The ceiling function [$$]\lceil x \rceil[/$$] gives the smallest integer greater than or equal to x. [$$]\displaystyle \lceil x \rceil = n \iff n-1 < x \leq n[/$$]	discrete-math functions special-functions

Sequence	A function from a subset of integers (usually [$$]\mathbb{N}[/$$] or [$$]\mathbb{Z}^+[/$$]) to a set S. Terms are denoted as [$$]a_1, a_2, a_3, \ldots[/$$]	discrete-math sequences functions

Arithmetic Progression	A sequence where each term after the first is obtained by adding a constant d to the previous term: a, a+d, a+2d, ... [$$]\displaystyle a_n = a + nd[/$$]	discrete-math sequences progressions

Geometric Progression	A sequence where each term after the first is obtained by multiplying the previous term by a constant r: a, ar, ar², ... [$$]\displaystyle a_n = ar^n[/$$]	discrete-math sequences progressions

Fibonacci Sequence	The sequence defined by [$$]f_0 = 0, f_1 = 1[/$$], and [$$]f_n = f_{n-1} + f_{n-2}[/$$] for [$$]n \geq 2[/$$]. Gives: 0, 1, 1, 2, 3, 5, 8, 13, ...	discrete-math sequences recurrence

Recurrence Relation	An equation expressing [$$]a_n[/$$] in terms of previous terms [$$]a_0, a_1, \ldots, a_{n-1}[/$$] for all [$$]n \geq n_0[/$$].	discrete-math sequences recursion

Summation Notation	[$$]\displaystyle \sum_{j=m}^{n} a_j = a_m + a_{m+1} + \cdots + a_n[/$$] Used to express the sum of terms in a sequence.	 discrete-math summation notation

Summation of First n Integers	[$$]\displaystyle \sum_{i=1}^{n} i = \frac{n(n+1)}{2}[/$$] The sum of the first n positive integers.	discrete-math summation formulas

Summation of Squares	[$$]\displaystyle \sum_{i=1}^{n} i^2 = \frac{n(n+1)(2n+1)}{6}[/$$] The sum of squares of the first n positive integers.	discrete-math summation formulas

Geometric Series	[$$]\displaystyle \sum_{i=0}^{n} ar^i = a\frac{r^{n+1}-1}{r-1}[/$$] if [$$]r \neq 1[/$$] For infinite series: [$$]\sum_{i=0}^{\infty} ar^i = \frac{a}{1-r}[/$$] if [$$]|r| < 1[/$$]	discrete-math summation series

Cardinality	[$$]\vert A \vert[/$$]  Number of elements in finite set A<br>Two sets A and B have the same cardinality if there exists a bijection between them. Written [$$]|A| = |B|[/$$].	discrete-math cardinality sets

Countable Set	A set that is either finite or has the same cardinality as the positive integers [$$]\mathbb{Z}^+[/$$]. Denoted [$$]|S| = \aleph_0[/$$] for infinite countable sets.	discrete-math cardinality infinite-sets

Uncountable Set	An infinite set that is not countable. The set of real numbers [$$]\mathbb{R}[/$$] is the classic example with cardinality [$$]\mathfrak{c}[/$$].	discrete-math cardinality infinite-sets

Cantor Diagonalization	A proof technique showing that [$$]\mathbb{R}[/$$] is uncountable by constructing a real number that differs from every number in any proposed list.	discrete-math proof-techniques cardinality

Schröder-Bernstein Theorem	If [$$]|A| \leq |B|[/$$] and [$$]|B| \leq |A|[/$$], then [$$]|A| = |B|[/$$]. Used to prove sets have equal cardinality without explicit bijection.	discrete-math cardinality theorems

Matrix	A rectangular array of numbers with m rows and n columns (m × n matrix). Elements denoted as [$$]a_{ij}[/$$].	discrete-math matrices linear-algebra

Matrix Addition	For matrices A = [$$][a_{ij}][/$$] and B = [$$][b_{ij}][/$$] of the same size: [$$]A + B = [a_{ij} + b_{ij}][/$$]	discrete-math matrices operations

Matrix Multiplication	For A (m×k) and B (k×n): [$$](https://claude.ai/chat/AB)_{ij} = \sum_{k=1}^{r} a_{ik}b_{kj}[/$$]. Number of columns in A must equal number of rows in B.	discrete-math matrices operations

Transpose	The transpose of matrix A, denoted [$$]A^t[/$$], is obtained by interchanging rows and columns: [$$](https://claude.ai/chat/A%5Et)_{ij} = a_{ji}[/$$]	discrete-math matrices operations

Identity Matrix	An n×n matrix [$$]I_n[/$$] with 1s on the main diagonal and 0s elsewhere. Satisfies [$$]AI_n = I_mA = A[/$$] for appropriate dimensions.	discrete-math matrices special-matrices

Symmetric Matrix	A square matrix A where [$$]A = A^t[/$$], meaning [$$]a_{ij} = a_{ji}[/$$] for all i and j.	discrete-math matrices special-matrices

Boolean Matrix Operations	For zero-one matrices: Join [$$]A \vee B[/$$] uses OR, Meet [$$]A \wedge B[/$$] uses AND, Boolean product [$$]A \odot B[/$$] uses [$$]\wedge[/$$] and [$$]\vee[/$$] instead of × and +. #discrete-math #matrices #boolean-operations

Boolean OR Truth Table	<table><thead><tr><th>[$$]p[/$$]</th><th>[$$]q[/$$]</th><th>[$$]p \vee q[/$$]</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>1</td><td>1</td></tr><tr><td>1</td><td>0</td><td>1</td></tr><tr><td>1</td><td>1</td><td>1</td></tr></tbody></table>	#discrete-math #boolean-logic #truth-tables

Boolean AND Truth Table	<table><thead><tr><th>[$$]p[/$$]</th><th>[$$]q[/$$]</th><th>[$$]p \wedge q[/$$]</th></tr></thead><tbody><tr><td>0</td><td>0</td><td>0</td></tr><tr><td>0</td><td>1</td><td>0</td></tr><tr><td>1</td><td>0</td><td>0</td></tr><tr><td>1</td><td>1</td><td>1</td></tr></tbody></table>	discrete-math boolean-logic truth-tables

Empty Set	The set with no elements, denoted [$$]\emptyset[/$$] or {}. It is a subset of every set and has cardinality 0. Key property: [$$]\emptyset \subseteq A[/$$] for any set A.	discrete-math sets fundamentals

Universal Set	The set U containing all objects under consideration in a particular context. Used to define complements of sets: [$$]\overline{A} = {x \in U \mid x \notin A}[/$$].	discrete-math sets fundamentals

Inclusion-Exclusion Principle	For two finite sets: [$$]|A \cup B| = |A| + |B| - |A \cap B|[/$$] For three sets: [$$]|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|[/$$]	discrete-math counting sets

Composition of Functions	For functions [$$]f: B \rightarrow C[/$$] and [$$]g: A \rightarrow B[/$$], the composition is [$$](f \circ g)(x) = f(g(x))[/$$] with domain A and codomain C.	discrete-math functions operations

Inverse Function	For bijection [$$]f: A \rightarrow B[/$$], the inverse [$$]f^{-1}: B \rightarrow A[/$$] satisfies [$$]f^{-1}(f(a)) = a[/$$] and [$$]f(f^{-1}(b)) = b[/$$].	discrete-math functions inverse

Proper Subset	 A ⊂ B<br>A ⊆ B and A ≠ B	discrete-math

Difference	A - B<br> [$$]\{x \mid x \in A \land x \notin B\}[/$$]<br> Elements in A but not B	discrete-math set

Symmetric Difference	A ⊕ B<br>[$$](A \cup B) - (A \cap B)[/$$]<br>Elements in exactly one of A or B	discrete-math set

Identity Laws	[$$]A \cap U = A, \quad A \cup \emptyset = A[/$$]	discrete-math set

Domination Laws	[$$]A \cup U = U, \quad A \cap \emptyset = \emptyset[/$$]	discrete-math set

Idempotent Laws	[$$]A \cup A = A, \quad A \cap A = A[/$$]	discrete-math set
Complementation Law	[$$]\overline{(\overline{A})} = A[/$$]	discrete-math set

Commutative Laws	[$$]A \cup B = B \cup A, \quad A \cap B = B \cap A[/$$]	discrete-math set

Associative Laws	[$$]A \cup (B \cup C) = (A \cup B) \cup C[/$$]	discrete-math set

Distributive Laws	[$$]A \cup (B \cap C) = (A \cup B) \cap (A \cup C)[/$$]	discrete-math set

De Morgan's Laws	[$$]\overline{A \cap B} = \overline{A} \cup \overline{B}, \quad \overline{A \cup B} = \overline{A} \cap \overline{B}[/$$]	discrete-math set

Domain	Set A where function is defined	discrete-math function

Codomain	Set B where function maps to	discrete-math function

Range	Set of all actual outputs [$$]\{f(a) \mid a \in A\}[/$$]	discrete-math function

Image	[$$]f(a) = b[/$$] means b is the image of a	discrete-nath function

Preimage	If [$$]f(a) = b[/$$], then a is a preimage of b	discrete-math function

Identity Function	[$$]\iota_A(x) = x[/$$]<br>Maps each element to itself	discrete-math function
Factorial Function	n!<br>Product [$$]1 \cdot 2 \cdot 3 \cdots n[/$$]	discrete-math function
```