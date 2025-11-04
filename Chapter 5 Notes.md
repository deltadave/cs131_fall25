---
created: 2025-10-20 19:47
aliases: 
tags:
  - ch05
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
# **Chapter 5: Induction and Recursion - Study Guide**

- [[#**Overview**|Overview]]
- [[#**5.1 Mathematical Induction**|5.1 Mathematical Induction]]
	- [[#**5.1 Mathematical Induction**#**Key Concepts**|Key Concepts]]
	- [[#**5.1 Mathematical Induction**#**Principle of Mathematical Induction**|Principle of Mathematical Induction]]
	- [[#**5.1 Mathematical Induction**#**Template for Mathematical Induction Proofs**|Template for Mathematical Induction Proofs]]
	- [[#**5.1 Mathematical Induction**#**Common Applications**|Common Applications]]
- [[#**5.2 Strong Induction and Well-Ordering**|5.2 Strong Induction and Well-Ordering]]
	- [[#**5.2 Strong Induction and Well-Ordering**#**Strong Induction**|Strong Induction]]
	- [[#**5.2 Strong Induction and Well-Ordering**#**Well-Ordering Property**|Well-Ordering Property]]
	- [[#**5.2 Strong Induction and Well-Ordering**#**Applications of Strong Induction**|Applications of Strong Induction]]
- [[#**5.3 Recursive Definitions and Structural Induction**|5.3 Recursive Definitions and Structural Induction]]
	- [[#**5.3 Recursive Definitions and Structural Induction**#**Recursive Definition Components**|Recursive Definition Components]]
	- [[#**5.3 Recursive Definitions and Structural Induction**#**Important Recursive Sequences**|Important Recursive Sequences]]
	- [[#**5.3 Recursive Definitions and Structural Induction**#**Recursively Defined Sets**|Recursively Defined Sets]]
	- [[#**5.3 Recursive Definitions and Structural Induction**#**Structural Induction**|Structural Induction]]
- [[#**5.4 Recursive Algorithms**|5.4 Recursive Algorithms]]
	- [[#**5.4 Recursive Algorithms**#**Key Recursive Algorithms**|Key Recursive Algorithms]]
	- [[#**5.4 Recursive Algorithms**#**Proving Recursive Algorithms Correct**|Proving Recursive Algorithms Correct]]
	- [[#**5.4 Recursive Algorithms**#**Lamé's Theorem**|Lamé's Theorem]]
- [[#**5.5 Program Correctness**|5.5 Program Correctness]]
	- [[#**5.5 Program Correctness**#**Verification Components**|Verification Components]]
	- [[#**5.5 Program Correctness**#**Rules of Inference for Program Verification**|Rules of Inference for Program Verification]]
	- [[#**5.5 Program Correctness**#**Verification Process**|Verification Process]]
- [[#**Important Theorems and Results**|Important Theorems and Results]]

## **Overview**
Chapter 5 covers mathematical induction, strong induction, recursive definitions, recursive algorithms, and program correctness. These fundamental techniques are essential for proving statements about positive integers and developing algorithms in discrete mathematics.


## **5.1 Mathematical Induction**

### **Key Concepts**

| Concept | Definition | Example |
|---------|------------|---------|
| **Mathematical Induction** | A proof technique for statements $\huge P(n)$ true for all positive integers $\huge n$ | Proving $\huge 1 + 2 + ... + n = \frac{n(n+1)}{2}$ |
| **Basis Step** | Verify that $\huge P(1)$ is true | Show the statement holds for $\huge n = 1$ |
| **Inductive Step** | Show that $\huge P(k) \rightarrow P(k+1)$ for all positive integers $\huge k$ | Assume $\huge P(k)$ true, prove $\huge P(k+1)$ |
| **Inductive Hypothesis** | The assumption that $\huge P(k)$ is true for arbitrary positive integer $\huge k$ | Used to prove $\huge P(k+1)$ |

### **Principle of Mathematical Induction**
To prove $\huge P(n)$ is true for all positive integers $\huge n$:
1. **Basis Step**: Verify $\huge P(1)$ is true
2. **Inductive Step**: Show $\huge P(k) \rightarrow P(k+1)$ is true for all positive integers $\huge k$

### **Template for Mathematical Induction Proofs**
1. Express the statement as "for all $\huge n \geq b$, $\huge P(n)$"
2. Write "Basis Step" and show $\huge P(b)$ is true
3. Write "Inductive Step" and state the inductive hypothesis
4. State what needs to be proved: $\huge P(k+1)$
5. Prove $\huge P(k+1)$ using the assumption $\huge P(k)$
6. Conclude the inductive step
7. State the final conclusion

### **Common Applications**
- **Summation formulas**: $\huge \sum\limits_{i=1}^{n} i = \frac{n(n+1)}{2}$
- **Geometric progressions**: $\huge \sum\limits_{j=0}^{n} ar^j = \frac{ar^{n+1} - a}{r - 1}$ when $\huge r \neq 1$
- **Inequalities**: $\huge n < 2^n$ for all positive integers $\huge n$
- **Divisibility**: $\huge n^3 - n$ is divisible by 3
- **Set properties**: A set with $\huge n$ elements has $\huge 2^n$ subsets

## **5.2 Strong Induction and Well-Ordering**

### **Strong Induction**

| Aspect | Strong Induction | Mathematical Induction |
|--------|-----------------|------------------------|
| **Basis Step** | Same: Verify $\huge P(1)$ | Verify $\huge P(1)$ |
| **Inductive Hypothesis** | Assume $\huge P(j)$ true for all $\huge j$ with $\huge 1 \leq j \leq k$ | Assume only $\huge P(k)$ true |
| **What to Prove** | $\huge P(k+1)$ | $\huge P(k+1)$ |

### **Well-Ordering Property**
Every nonempty set of nonnegative integers has a least element.

### **Applications of Strong Induction**
- Proving every integer $\huge n > 1$ can be written as a product of primes
- Showing postage amounts can be formed using specific stamp denominations
- Triangulation of simple polygons

## **5.3 Recursive Definitions and Structural Induction**

### **Recursive Definition Components**

| Component | Purpose | Example |
|-----------|---------|---------|
| **Basis Step** | Specifies initial values | $\huge f_0 = 0, f_1 = 1$ for Fibonacci |
| **Recursive Step** | Rule for finding new values from known values | $\huge f_n = f_{n-1} + f_{n-2}$ |
| **Exclusion Rule** | Nothing else belongs to the set (usually implicit) | Only elements from basis and recursive steps |

### **Important Recursive Sequences**

**Fibonacci Numbers**:
- Basis: $\huge f_0 = 0$, $\huge f_1 = 1$
- Recursive: $\huge f_n = f_{n-1} + f_{n-2}$ for $\huge n \geq 2$
- Property: $\huge f_n > \alpha^{n-2}$ where $\huge \alpha = \frac{1 + \sqrt{5}}{2}$ for $\huge n \geq 3$

**Factorial Function**:
- Basis: $\huge 0! = 1$
- Recursive: $\huge n! = n \cdot (n-1)!$ for $\huge n \geq 1$

### **Recursively Defined Sets**

**Strings over alphabet $\huge \Sigma$**:
- Basis: $\huge \lambda \in \Sigma^*$ (empty string)
- Recursive: If $\huge w \in \Sigma^*$ and $\huge x \in \Sigma$, then $\huge wx \in \Sigma^*$

### **Structural Induction**
Used to prove properties of recursively defined sets by:
1. Proving property holds for basis elements
2. Showing if property holds for elements used to construct new element, it holds for the new element

## **5.4 Recursive Algorithms**

### **Key Recursive Algorithms**

| Algorithm | Description | Complexity |
|-----------|-------------|------------|
| **Factorial** | Compute $\huge n!$ recursively | $\huge O(n)$ |
| **Fibonacci** | Compute $\huge f_n$ recursively | $\huge O(2^n)$ naive, $\huge O(n)$ with memoization |
| **Binary Search** | Search sorted array by halving | $\huge O(\log n)$ |
| **Merge Sort** | Sort by dividing, sorting, merging | $\huge O(n \log n)$ |
| **Euclidean Algorithm** | Find $\huge \gcd(a,b)$ | $\huge O(\log b)$ |

### **Proving Recursive Algorithms Correct**
Use mathematical or strong induction:
1. **Basis**: Show algorithm works for base cases
2. **Inductive Step**: Assume works for smaller inputs, prove works for current input

### **Lamé's Theorem**
The Euclidean algorithm uses at most $\huge 5 \cdot \log_{10} b$ divisions to find $\huge \gcd(a, b)$ where $\huge a \geq b$.

## **5.5 Program Correctness**

### **Verification Components**

| Component | Definition | Notation |
|-----------|------------|----------|
| **Initial Assertion** | Properties input must have | $\huge p$ |
| **Final Assertion** | Properties output should have | $\huge q$ |
| **Partial Correctness** | If $\huge p$ true and program terminates, then $\huge q$ true | $\huge p\{S\}q$ |
| **Hoare Triple** | Notation for partial correctness | $\huge p\{S\}q$ |

### **Rules of Inference for Program Verification**

**Composition Rule**:
If $\huge p\{S_1\}q$ and $\huge q\{S_2\}r$, then $\huge p\{S_1; S_2\}r$

**Conditional Statements**:
- If-then: $\huge \frac{(p \wedge \text{condition})\{S\}q \quad (p \wedge \neg\text{condition}) \rightarrow q}{p\{\text{if condition then } S\}q}$

**Loop Invariants**:
A property $\huge p$ that remains true each time loop body executes:
- If $\huge (p \wedge \text{condition})\{S\}p$, then $\huge p\{\text{while condition } S\}(\neg\text{condition} \wedge p)$

### **Verification Process**
1. Identify initial and final assertions
2. For loops, find appropriate loop invariant
3. Prove partial correctness using rules of inference
4. Prove termination separately

## **Important Theorems and Results**

| Theorem | Statement |
|---------|-----------|
| **Sum of First n Integers** | $\huge 1 + 2 + ... + n = \frac{n(n+1)}{2}$ |
| **Sum of First n Odd Integers** | $\huge 1 + 3 + 5 + ... + (2n-1) = n^2$ |
| **Geometric Series** | $\huge \sum_{j=0}^{n} ar^j = \frac{ar^{n+1} - a}{r - 1}$ for $\huge r \neq 1$ |
| **Number of Subsets** | A set with $\huge n$ elements has $\huge 2^n$ subsets |
| **Triangulation** | A simple polygon with $\huge n$ sides can be triangulated into $\huge n-2$ triangles |

---

# **Flashcards**

```
Mathematical Induction	A proof technique for proving statements [$$]\displaystyle P(n)[/$$] are true for all positive integers [$$]\displaystyle n[/$$] using a basis step and inductive step	discrete-math

Basis Step	The first part of mathematical induction where we verify [$$]\displaystyle P(1)[/$$] or [$$]\displaystyle P(b)[/$$] is true	discrete-math

Inductive Step	The second part of mathematical induction where we show [$$]\displaystyle P(k) \rightarrow P(k+1)[/$$] for all positive integers [$$]\displaystyle k[/$$]	discrete-math

Inductive Hypothesis	The assumption that [$$]\displaystyle P(k)[/$$] is true for an arbitrary positive integer [$$]\displaystyle k[/$$] used to prove [$$]\displaystyle P(k+1)[/$$]	discrete-math

Strong Induction	A variant of induction where we assume [$$]\displaystyle P(j)[/$$] is true for all [$$]\displaystyle j[/$$] with [$$]\displaystyle 1 \leq j \leq k[/$$] to prove [$$]\displaystyle P(k+1)[/$$]	discrete-math

Well-Ordering Property	Every nonempty set of nonnegative integers has a least element	discrete-math

Recursive Definition	A definition specifying initial values and a rule for obtaining new values from previously defined values	discrete-math

Fibonacci Numbers	Sequence defined by [$$]\displaystyle f_0 = 0, f_1 = 1[/$$] and [$$]\displaystyle f_n = f_{n-1} + f_{n-2}[/$$] for [$$]\displaystyle n \geq 2[/$$]	discrete-math

Structural Induction	A technique for proving results about recursively defined sets using basis and recursive steps	discrete-math

Recursive Algorithm	An algorithm that solves a problem by reducing it to the same problem with smaller input	discrete-math

Merge Sort	A recursive sorting algorithm with complexity [$$]\displaystyle O(n \log n)[/$$] that divides, sorts, and merges	discrete-math

Loop Invariant	A property that remains true during every traversal of a loop, used in program verification	discrete-math

Partial Correctness	A program is partially correct if whenever the initial assertion is true and the program terminates, the final assertion is true	discrete-math

Hoare Triple	Notation [$$]\displaystyle p\{S\}q[/$$] indicating program segment [$$]\displaystyle S[/$$] is partially correct with initial assertion [$$]\displaystyle p[/$$] and final assertion [$$]\displaystyle q[/$$]	discrete-math

Euclidean Algorithm	Recursive algorithm for finding [$$]\displaystyle \gcd(a,b)[/$$] with complexity [$$]\displaystyle O(\log b)[/$$]	discrete-math

Lamé's Theorem	The Euclidean algorithm uses at most [$$]\displaystyle 5 \cdot \log_{10} b[/$$] divisions to find [$$]\displaystyle \gcd(a,b)[/$$] where [$$]\displaystyle a \geq b[/$$]	discrete-math

Factorial Function	Recursively defined as [$$]\displaystyle 0! = 1[/$$] and [$$]\displaystyle n! = n \cdot (n-1)![/$$] for [$$]\displaystyle n \geq 1[/$$]	discrete-math

Golden Ratio	The value [$$]\displaystyle \alpha = \frac{1 + \sqrt{5}}{2}[/$$] related to Fibonacci numbers	discrete-math

Initial Assertion	Statement specifying the properties that input values of a program must have	discrete-math

Final Assertion	Statement specifying the properties that output values should have if the program worked correctly	discrete-math

Principle of Mathematical Induction	If [$$]\displaystyle P(1)[/$$] is true and [$$]\displaystyle \forall k(P(k) \rightarrow P(k+1))[/$$] is true, then [$$]\displaystyle \forall n P(n)[/$$] is true	discrete-math

Sum of First n Integers	Formula: [$$]\displaystyle 1 + 2 + ... + n = \frac{n(n+1)}{2}[/$$]	discrete-math

Sum of First n Odd Integers	Formula: [$$]\displaystyle 1 + 3 + 5 + ... + (2n-1) = n^2[/$$]	discrete-math

Geometric Series Formula	[$$]\displaystyle \sum_{j=0}^{n} ar^j = \frac{ar^{n+1} - a}{r - 1}[/$$] when [$$]\displaystyle r \neq 1[/$$]	discrete-math

Number of Subsets Theorem	A set with [$$]\displaystyle n[/$$] elements has exactly [$$]\displaystyle 2^n[/$$] subsets	discrete-math

Program Verification	The process of proving that a program is correct using logical rules of inference and proof techniques	discrete-math

Composition Rule	If [$$]\displaystyle p\{S_1\}q[/$$] and [$$]\displaystyle q\{S_2\}r[/$$], then [$$]\displaystyle p\{S_1; S_2\}r[/$$]	discrete-math

Binary Search Algorithm	Recursive algorithm that searches sorted array by repeatedly halving search space with complexity [$$]\displaystyle O(\log n)[/$$]	discrete-math

Triangulation Theorem	A simple polygon with [$$]\displaystyle n[/$$] sides can be triangulated into exactly [$$]\displaystyle n-2[/$$] triangles	discrete-math

Divisibility by Induction	Using induction to prove divisibility properties like [$$]\displaystyle n^3 - n[/$$] is divisible by 3	discrete-math
```