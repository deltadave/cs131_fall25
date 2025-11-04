---
created: 2025-09-22
aliases: 
tags:
  - ch03
  - pierce
  - CS131
  - discrete
  - fall2025
---

# ❗❓ Information
Course:: CS131 Discrete Mathematics
Professor:: Yuen

# ❗ Topic
---
# Chapter 3: Algorithms - Study Guide

- [[#3.1 Algorithms|3.1 Algorithms]]
	- [[#3.1 Algorithms#Introduction to Algorithms|Introduction to Algorithms]]
	- [[#3.1 Algorithms#Properties of Algorithms|Properties of Algorithms]]
	- [[#3.1 Algorithms#Finding Maximum Element|Finding Maximum Element]]
	- [[#3.1 Algorithms#Searching Algorithms|Searching Algorithms]]
		- [[#Searching Algorithms#Linear Search|Linear Search]]
		- [[#Searching Algorithms#Binary Search|Binary Search]]
	- [[#3.1 Algorithms#Sorting Algorithms|Sorting Algorithms]]
		- [[#Sorting Algorithms#Bubble Sort|Bubble Sort]]
		- [[#Sorting Algorithms#Insertion Sort|Insertion Sort]]
	- [[#3.1 Algorithms#String Matching|String Matching]]
	- [[#3.1 Algorithms#Greedy Algorithms|Greedy Algorithms]]
		- [[#Greedy Algorithms#Cashier's Algorithm|Cashier's Algorithm]]
		- [[#Greedy Algorithms#Talk Scheduling|Talk Scheduling]]
	- [[#3.1 Algorithms#The Halting Problem|The Halting Problem]]
- [[#3.2 The Growth of Functions|3.2 The Growth of Functions]]
	- [[#3.2 The Growth of Functions#Big-O Notation|Big-O Notation]]
	- [[#3.2 The Growth of Functions#Important Results|Important Results]]
	- [[#3.2 The Growth of Functions#Working with Big-O|Working with Big-O]]
	- [[#3.2 The Growth of Functions#Important Big-O Estimates|Important Big-O Estimates]]
	- [[#3.2 The Growth of Functions#Big-Omega Notation|Big-Omega Notation]]
	- [[#3.2 The Growth of Functions#Big-Theta Notation|Big-Theta Notation]]
- [[#3.3 Complexity of Algorithms|3.3 Complexity of Algorithms]]
	- [[#3.3 Complexity of Algorithms#Time Complexity|Time Complexity]]
	- [[#3.3 Complexity of Algorithms#Types of Complexity Analysis|Types of Complexity Analysis]]
	- [[#3.3 Complexity of Algorithms#Algorithm Complexity Examples|Algorithm Complexity Examples]]
		- [[#Algorithm Complexity Examples#Maximum Element|Maximum Element]]
		- [[#Algorithm Complexity Examples#Linear Search|Linear Search]]
		- [[#Algorithm Complexity Examples#Binary Search|Binary Search]]
		- [[#Algorithm Complexity Examples#Bubble Sort|Bubble Sort]]
		- [[#Algorithm Complexity Examples#Insertion Sort|Insertion Sort]]
	- [[#3.3 Complexity of Algorithms#Matrix Multiplication|Matrix Multiplication]]
		- [[#Matrix Multiplication#Boolean Matrix Product|Boolean Matrix Product]]
	- [[#3.3 Complexity of Algorithms#Algorithmic Paradigms|Algorithmic Paradigms]]
		- [[#Algorithmic Paradigms#Brute Force|Brute Force]]
	- [[#3.3 Complexity of Algorithms#Complexity Terminology|Complexity Terminology]]
	- [[#3.3 Complexity of Algorithms#Tractability|Tractability]]
	- [[#3.3 Complexity of Algorithms#P versus NP|P versus NP]]
	- [[#3.3 Complexity of Algorithms#Practical Considerations|Practical Considerations]]


## 3.1 Algorithms

### Introduction to Algorithms

**Algorithm**: A finite sequence of precise instructions for performing a computation or solving a problem.

The term "algorithm" originates from the name **al-Khowarizmi**, a 9th-century mathematician whose work on Hindu numerals formed the basis of modern decimal notation.

### Properties of Algorithms

All algorithms should possess these essential properties:

|Property|Description|
|---|---|
|**Input**|Has input values from a specified set|
|**Output**|Produces output values from a specified set (the solution)|
|**Definiteness**|Steps must be defined precisely|
|**Correctness**|Should produce correct output for each set of input values|
|**Finiteness**|Should produce desired output after finite number of steps|
|**Effectiveness**|Each step must be performable exactly in finite time|
|**Generality**|Should be applicable for all problems of the desired form|

### Finding Maximum Element

**Algorithm 1** finds the maximum element in a finite sequence:

```pseudocode
procedure max(a₁, a₂, ..., aₙ: integers)
    max := a₁
    for i := 2 to n
        if max < aᵢ then max := aᵢ
    return max
```

This algorithm examines each element once and uses ${2n-1}$ comparisons total.

### Searching Algorithms

#### Linear Search

The **linear search** (or sequential search) examines elements one by one until finding the target or reaching the end.

```pseudocode
procedure linear_search(x: integer, a₁, a₂, ..., aₙ: distinct integers)
    i := 1
    while (i ≤ n and x ≠ aᵢ)
        i := i + 1
    if i ≤ n then location := i
    else location := 0
    return location
```

**Complexity**:

- Worst case: ${2n + 2}$ comparisons (when element not in list)
- Average case: ${n + 2}$ comparisons (when element is in list)

#### Binary Search

The **binary search** works on sorted lists by repeatedly dividing the search interval in half.

```pseudocode
procedure binary_search(x: integer, a₁, a₂, ..., aₙ: increasing integers)
    i := 1  {left endpoint}
    j := n  {right endpoint}
    while i < j
        m := ⌊(i + j)/2⌋
        if x > aₘ then i := m + 1
        else j := m
    if x = aᵢ then location := i
    else location := 0
    return location
```

**Complexity**: At most $\Huge {2\log n + 2}$ comparisons for a list of $\Huge {2^k}$ elements.

### Sorting Algorithms

#### Bubble Sort

**Bubble sort** repeatedly compares adjacent elements and swaps them if they're in wrong order. Smaller elements "bubble" to the top.

```pseudocode
procedure bubblesort(a₁, ..., aₙ: real numbers with n ≥ 2)
    for i := 1 to n - 1
        for j := 1 to n - i
            if aⱼ > aⱼ₊₁ then interchange aⱼ and aⱼ₊₁
```

**Complexity**: Uses $\Huge {\frac{(n-1)n}{2}}$ comparisons, so it is $\Huge {O(n^2)}$.

#### Insertion Sort

**Insertion sort** builds the sorted list one element at a time by inserting each element into its correct position.

```pseudocode
procedure insertion_sort(a₁, a₂, ..., aₙ: real numbers with n ≥ 2)
    for j := 2 to n
        i := 1
        while aⱼ > aᵢ
            i := i + 1
        m := aⱼ
        for k := 0 to j - i - 1
            aⱼ₋ₖ := aⱼ₋ₖ₋₁
        aᵢ := m
```

**Complexity**: Uses $\Huge {\frac{n(n+1)}{2} - 1}$ comparisons in worst case, so it is $\Huge {O(n^2)}$.

### String Matching

**String matching** finds where a pattern ${P}$ occurs within a text ${T}$.

The **naive string matcher** checks all possible shifts of the pattern:

```pseudocode
procedure string_match(n, m: positive integers, m ≤ n, t₁, ..., tₙ, p₁, ..., pₘ: characters)
    for s := 0 to n - m
        j := 1
        while (j ≤ m and tₛ₊ⱼ = pⱼ)
            j := j + 1
        if j > m then print "s is a valid shift"
```

### Greedy Algorithms

A **greedy algorithm** makes the locally optimal choice at each step, hoping to find a global optimum.

#### Cashier's Algorithm

Makes change by repeatedly selecting the largest denomination that doesn't exceed the remaining amount:

```pseudocode
procedure change(c₁, c₂, ..., cᵣ: coin values where c₁ > c₂ > ... > cᵣ; n: positive integer)
    for i := 1 to r
        dᵢ := 0
        while n ≥ cᵢ
            dᵢ := dᵢ + 1
            n := n - cᵢ
```

**Theorem**: For US coins (quarters, dimes, nickels, pennies), the cashier's algorithm always produces change using the fewest coins possible.

#### Talk Scheduling

**Problem**: Schedule maximum number of talks in a lecture hall given start and end times.

**Greedy solution**: Sort talks by earliest ending time, then repeatedly select the next talk that doesn't overlap with already scheduled talks.

```pseudocode
procedure schedule(s₁ ≤ s₂ ≤ ... ≤ sₙ: start times, e₁ ≤ e₂ ≤ ... ≤ eₙ: ending times)
    sort talks by finish time and reorder so that e₁ ≤ e₂ ≤ ... ≤ eₙ
    S := ∅
    for j := 1 to n
        if talk j is compatible with S then
            S := S ∪ {talk j}
    return S
```

### The Halting Problem

**The Halting Problem**: Can we create a procedure that determines whether any program with any input will eventually halt?

**Turing's Result**: The halting problem is **unsolvable** - no such procedure exists.

**Proof idea**: Assume procedure ${H(P, I)}$ exists that determines if program ${P}$ halts on input ${I}$. Construct procedure ${K(P)}$ that does the opposite of what ${H(P, P)}$ says. Then ${K(K)}$ leads to a contradiction.

---

## 3.2 The Growth of Functions

### Big-O Notation

**Definition**: ${f(x)}$ is ${O(g(x))}$ if there exist constants ${C}$ and ${k}$ such that:

$$\Huge |f(x)| \leq C|g(x)|$$

whenever ${x > k}$.

**Witnesses**: The constants ${C}$ and ${k}$ are called witnesses to the relationship.

**Example**: $\Huge {x^2 + 2x + 1}$ is ${O(x^2)}$ because $\Huge {x^2 + 2x + 1 \leq 4x^2}$ when $\Huge {x > 1}$ (using $\Huge {C = 4}$, $\Huge {k = 1}$).

### Important Results

|Statement|Meaning|
|---|---|
|${f(x)}$ is ${O(g(x))}$|${f}$ grows no faster than ${g}$ (upper bound)|
|${f(x)}$ is ${O(1)}$|${f}$ is bounded by a constant|
|Polynomial ${a_nx^n + ... + a_0}$|is ${O(x^n)}$|

### Working with Big-O

**Theorem 1**: If $\Huge {f(x) = a_nx^n + a_{n-1}x^{n-1} + ... + a_1x + a_0}$ where $\Huge {a_n \neq 0}$, then $\Huge {f(x)}$ is $\Huge {O(x^n)}$.

**Theorem 2**: If $\Huge {f_1(x)}$ is $\Huge {O(g_1(x))}$ and ${f_2(x)}$ is $\Huge {O(g_2(x))}$, then $\Huge {(f_1 + f_2)(x)}$ is $\Huge {O(g(x))}$ where $\huge  {g(x) = \max(|g_1(x)|, |g_2(x)|)}$.

**Corollary**: If $\huge  {f_1(x)}$ and ${f_2(x)}$ are both $\huge  {O(g(x))}$, then $\huge  {(f_1 + f_2)(x)}$ is $\huge {O(g(x))}$.

**Theorem 3**: If $\huge {f_1(x)}$ is $\huge {O(g_1(x))}$ and $\huge {f_2(x)}$ is $\huge {O(g_2(x))}$, then $\huge {(f_1 \cdot f_2)(x)}$ is $\huge {O(g_1(x) \cdot g_2(x))}$.

### Important Big-O Estimates

For reference functions commonly used in algorithm analysis:

$\displaystyle \huge  1, \log n, n, n\log n, n^2, 2^n, n!$

Each function is ${O}$ of the next function in the list.

**Key relationships** (where $\huge {b > 1}$, $\huge {c}$ and $\huge {d}$ are positive):

|Relationship|Interpretation|
|---|---|
|${(\log_b n)^c}$ is ${O(n^d)}$|Logarithmic grows slower than any polynomial|
|${n^d}$ is NOT ${O((\log_b n)^c)}$|Polynomials grow faster than logarithms|
|${n^d}$ is ${O(b^n)}$|Polynomials grow slower than exponentials|
|${b^n}$ is NOT ${O(n^d)}$|Exponentials grow faster than polynomials|
|${b^n}$ is ${O(c^n)}$ if ${b < c}$|Exponentials with smaller base grow slower|
|${c^n}$ is ${O(n!)}$|Exponentials grow slower than factorials|

### Big-Omega Notation

**Definition**: ${f(x)}$ is ${\Omega(g(x))}$ if there exist constants ${C}$ and ${k}$ with ${C}$ positive such that:

$$\displaystyle \huge \vert f(x)\vert \geq C\vert g(x)\vert$$

whenever ${x > k}$.

**Interpretation**: ${f(x)}$ is ${\Omega(g(x))}$ provides a **lower bound** on ${f}$.

**Connection to Big-O**: ${f(x)}$ is ${\Omega(g(x))}$ if and only if ${g(x)}$ is ${O(f(x))}$.

### Big-Theta Notation

**Definition**: ${f(x)}$ is ${\Theta(g(x))}$ if ${f(x)}$ is both ${O(g(x))}$ and ${\Omega(g(x))}$.

**Interpretation**: ${f}$ and ${g}$ have the **same order of growth**.

**Alternative definition**: ${f(x)}$ is ${\Theta(g(x))}$ if there exist positive constants ${C_1}$, ${C_2}$, and ${k}$ such that:

$$\displaystyle C_1|g(x)| \leq |f(x)| \leq C_2|g(x)|$$

whenever ${x > k}$.

**Theorem 4**: If ${f(x) = a_nx^n + a_{n-1}x^{n-1} + ... + a_1x + a_0}$ where ${a_n \neq 0}$, then ${f(x)}$ is ${\Theta(x^n)}$.

**Example**: ${3x^2 + 8x\log x}$ is ${\Theta(x^2)}$ because:

- ${3x^2 + 8x\log x \leq 11x^2}$ for ${x > 1}$ (so it's ${O(x^2)}$)
- ${x^2 \leq 3x^2 + 8x\log x}$ (so it's ${\Omega(x^2)}$)

---

## 3.3 Complexity of Algorithms

### Time Complexity

**Time complexity** measures the number of operations an algorithm uses as a function of input size.

**Why count operations instead of time?**

- Different computers have different speeds
- Focuses on algorithmic efficiency, not hardware
- More portable and general analysis

### Types of Complexity Analysis

|Type|Description|
|---|---|
|**Worst-case**|Maximum operations for any input of size ${n}$|
|**Average-case**|Average operations over all possible inputs of size ${n}$|
|**Best-case**|Minimum operations for any input of size ${n}$|

### Algorithm Complexity Examples

#### Maximum Element

**Worst-case**: ${\Theta(n)}$ - always uses ${2n - 1}$ comparisons regardless of input.

#### Linear Search

- **Worst-case**: ${\Theta(n)}$ - uses ${2n + 2}$ comparisons when element not in list
- **Average-case**: ${\Theta(n)}$ - uses ${n + 2}$ comparisons when element is in list and equally likely to be anywhere

#### Binary Search

**Worst-case**: ${\Theta(\log n)}$ - uses at most ${2\log n + 2}$ comparisons for list of ${2^k}$ elements.

Much more efficient than linear search for large lists!

#### Bubble Sort

**Worst-case**: ${\Theta(n^2)}$ - uses ${\frac{(n-1)n}{2}}$ comparisons.

Always uses this many comparisons even if list becomes sorted early.

#### Insertion Sort

**Worst-case**: ${\Theta(n^2)}$ - uses ${\frac{n(n+1)}{2} - 1}$ comparisons.

May use fewer comparisons if list is partially sorted.

### Matrix Multiplication

**Standard algorithm** for multiplying two ${n \times n}$ matrices:

```pseudocode
procedure matrix_multiplication(A, B: matrices)
    for i := 1 to m
        for j := 1 to n
            cᵢⱼ := 0
            for q := 1 to k
                cᵢⱼ := cᵢⱼ + aᵢᵩbᵩⱼ
    return C
```

**Complexity**:

- ${n^3}$ multiplications
- ${n^2(n-1)}$ additions
- Overall ${O(n^3)}$

**Note**: More efficient algorithms exist (e.g., Strassen's algorithm with ${O(n^{2.81})}$).

#### Boolean Matrix Product

For ${n \times n}$ zero-one matrices using OR and AND operations:

**Complexity**: ${2n^3}$ bit operations (${n}$ ORs and ${n}$ ANDs for each of ${n^2}$ entries).

### Algorithmic Paradigms

An **algorithmic paradigm** is a general approach for constructing algorithms based on a particular concept.

#### Brute Force

**Brute-force algorithms** solve problems in the most straightforward manner without clever optimizations.

**Characteristics**:

- Based directly on problem statement
- Examines all possibilities
- Often inefficient but easy to understand
- Useful for small inputs or as baseline

**Examples**:

- Linear search
- Finding maximum by checking each element
- Bubble sort, insertion sort, selection sort
- Matrix multiplication by definition

**Closest Pair of Points** (brute force):

```pseudocode
procedure closest_pair((x₁,y₁), ..., (xₙ,yₙ): pairs of real numbers)
    min := ∞
    for i := 2 to n
        for j := 1 to i - 1
            if (xⱼ - xᵢ)² + (yⱼ - yᵢ)² < min then
                min := (xⱼ - xᵢ)² + (yⱼ - yᵢ)²
                closest_pair := ((xᵢ,yᵢ), (xⱼ,yⱼ))
    return closest_pair
```

**Complexity**: ${\Theta(n^2)}$ because checks all ${\frac{n(n-1)}{2}}$ pairs.

Better algorithms exist with ${O(n\log n)}$ complexity!

### Complexity Terminology

|Complexity|Terminology|Example|
|---|---|---|
|${\Theta(1)}$|Constant|Finding first element|
|${\Theta(\log n)}$|Logarithmic|Binary search|
|${\Theta(n)}$|Linear|Linear search|
|${\Theta(n\log n)}$|Linearithmic|Merge sort|
|${\Theta(n^b)}$, ${b \geq 1}$|Polynomial|Bubble sort (${b=2}$)|
|${\Theta(b^n)}$, ${b > 1}$|Exponential|Checking all subsets|
|${\Theta(n!)}$|Factorial|Checking all permutations|

### Tractability

**Tractable problem**: Solvable using polynomial (or better) worst-case time complexity algorithm.

**Intractable problem**: No polynomial worst-case time complexity algorithm exists.

**Note**: A tractable problem may still be impractical if the polynomial has very high degree or large coefficients!

### P versus NP

**Class P**: Problems solvable in polynomial time.

**Class NP**: Problems where solutions can be **verified** in polynomial time (NP = "Nondeterministic Polynomial time").

**NP-complete problems**:

- In NP
- If any NP-complete problem has polynomial-time solution, then ALL NP problems do
- Examples: Satisfiability problem, traveling salesman problem, knapsack problem

**P versus NP question**: Does P = NP?

- Most computer scientists believe P ≠ NP
- One of the Millennium Prize Problems ($1,000,000 reward)
- No polynomial-time algorithm found for any NP-complete problem despite extensive research

**Cook-Levin Theorem**: The satisfiability problem is NP-complete (proved independently by Stephen Cook and Leonid Levin in early 1970s).

### Practical Considerations

The table below shows time required for various algorithm complexities (assuming ${10^{-11}}$ seconds per operation):

|Size ${n}$|${\log n}$|${n}$|${n\log n}$|${n^2}$|${2^n}$|${n!}$|
|---|---|---|---|---|---|---|
|10|3×10⁻¹¹s|10⁻¹⁰s|3×10⁻¹⁰s|10⁻⁹s|10⁻⁸s|3×10⁻⁷s|
|10²|7×10⁻¹¹s|10⁻⁹s|7×10⁻⁹s|10⁻⁷s|4×10¹¹yr|*|
|10³|1.0×10⁻¹⁰s|10⁻⁸s|1×10⁻⁷s|10⁻⁵s|*|*|
|10⁶|2×10⁻¹⁰s|10⁻⁵s|2×10⁻⁴s|0.17min|*|*|

(*) = more than ${10^{100}}$ years

**Key insight**: Exponential and factorial algorithms become impractical very quickly, while polynomial algorithms remain manageable even for large inputs.

---

# Flashcard Deck

## Algorithm

A finite sequence of precise instructions for performing a computation or solving a problem. Must have input, output, definiteness, correctness, finiteness, effectiveness, and generality. discrete math algorithms computation

## al-Khowarizmi

9th-century mathematician whose name became the basis for the word "algorithm". His book on Hindu numerals formed the foundation of modern decimal notation. discrete math history algorithms mathematics

## Linear Search

Sequential search algorithm that examines each element one by one until finding target or reaching end. Worst-case complexity ${\Theta(n)}$. discrete math algorithms searching complexity

## Binary Search

Search algorithm for sorted lists that repeatedly divides search interval in half. Worst-case complexity ${\Theta(\log n)}$. discrete math algorithms searching complexity efficiency

## Bubble Sort

Sorting algorithm that repeatedly compares adjacent elements and swaps if in wrong order. Has ${O(n^2)}$ complexity using ${\frac{(n-1)n}{2}}$ comparisons. discrete math algorithms sorting complexity quadratic

## Insertion Sort

Sorting algorithm that builds sorted list one element at a time by inserting each into correct position. Has ${O(n^2)}$ worst-case complexity. discrete math algorithms sorting complexity

## Greedy Algorithm

Algorithm that makes locally optimal choice at each step hoping to find global optimum. Examples: cashier's algorithm, talk scheduling. discrete math algorithms optimization strategy

## Cashier's Algorithm

Greedy algorithm for making change by repeatedly selecting largest coin denomination that doesn't exceed remaining amount. Optimal for US coins. discrete math algorithms greedy optimization

## Halting Problem

The unsolvable problem of determining whether an arbitrary program with arbitrary input will eventually halt. Proved unsolvable by Alan Turing. discrete math algorithms computability unsolvable Turing

## Big-O Notation

${f(x)}$ is ${O(g(x))}$ if there exist constants ${C}$ and ${k}$ such that ${|f(x)| \leq C|g(x)|}$ whenever ${x > k}$. Provides upper bound on growth rate. discrete math complexity asymptotic notation growth

## Witnesses

The constants ${C}$ and ${k}$ in the definition of ${f(x)}$ is ${O(g(x))}$. Multiple pairs of witnesses can exist for the same relationship. discrete math complexity big-O notation

## Big-Omega Notation

${f(x)}$ is ${\Omega(g(x))}$ if there exist constants ${C}$ and ${k}$ such that ${|f(x)| \geq C|g(x)|}$ whenever ${x > k}$. Provides lower bound on growth rate. discrete math complexity asymptotic notation growth

## Big-Theta Notation

${f(x)}$ is ${\Theta(g(x))}$ if ${f(x)}$ is both ${O(g(x))}$ and ${\Omega(g(x))}$. Functions have same order of growth. Provides tight bound. discrete math complexity asymptotic notation growth

## Same Order

Two functions ${f}$ and ${g}$ are of the same order if ${f(x)}$ is ${\Theta(g(x))}$. They grow at essentially the same rate asymptotically. discrete math complexity growth functions

## Polynomial Complexity

Algorithm has complexity ${\Theta(n^b)}$ where ${b}$ is positive integer. Examples: ${O(n)}$, ${O(n^2)}$, ${O(n^3)}$. discrete math complexity algorithms polynomial efficiency

## Exponential Complexity

Algorithm has complexity ${\Theta(b^n)}$ where ${b > 1}$. Example: ${O(2^n)}$. Grows much faster than polynomial. discrete math complexity algorithms exponential efficiency

## Time Complexity

Measure of number of operations algorithm uses as function of input size. Can be worst-case, average-case, or best-case. discrete math algorithms complexity analysis efficiency

## Worst-Case Complexity

Maximum number of operations algorithm requires for any input of specified size. Most commonly used complexity measure. discrete math algorithms complexity analysis

## Average-Case Complexity

Average number of operations algorithm uses over all possible inputs of given size. Often harder to analyze than worst-case. discrete math algorithms complexity analysis

## Space Complexity

Measure of computer memory required to implement algorithm for input of specified size. discrete math algorithms complexity memory

## Tractable Problem

Problem solvable using algorithm with polynomial (or better) worst-case complexity. Expected to be solvable for reasonable input sizes. discrete math algorithms complexity computability

## Intractable Problem

Problem with no polynomial worst-case time complexity algorithm. Usually requires extremely long time even for small inputs. discrete math algorithms complexity computability

## Solvable Problem

Problem that can be solved using an algorithm. Contrast with unsolvable problems like the halting problem. discrete math algorithms computability

## Unsolvable Problem

Problem for which no algorithm exists to solve it. The halting problem is the classic example proved by Turing. discrete math algorithms computability Turing

## P (Complexity Class)

Class of problems solvable in polynomial time. These are considered tractable problems. discrete math complexity computability classes polynomial

## NP (Complexity Class)

Class of problems where solutions can be verified in polynomial time. Stands for "Nondeterministic Polynomial time." discrete math complexity computability classes

## NP-Complete

Class of hardest problems in NP. If any NP-complete problem has polynomial-time solution, then all NP problems do. Examples: satisfiability, TSP. discrete math complexity computability NP-complete

## P versus NP Problem

Famous unsolved problem asking whether P equals NP. Most believe P ≠ NP. One of Millennium Prize Problems worth $1,000,000. discrete math complexity computability open-problem

## Cook-Levin Theorem

Theorem proving that the satisfiability problem is NP-complete. Proved independently by Stephen Cook and Leonid Levin in early 1970s. discrete math complexity NP-complete theorem

## Satisfiability Problem

NP-complete problem of determining whether compound proposition can be made true by assignment of truth values. First proved NP-complete. discrete math logic complexity NP-complete SAT

## Algorithmic Paradigm

General approach for constructing algorithms based on particular concept. Examples: brute force, greedy, divide-and-conquer, dynamic programming. discrete math algorithms design strategy

## Brute Force Algorithm

Algorithm that solves problem in most straightforward manner without clever optimizations. Examines all possibilities. Often inefficient but simple. discrete math algorithms paradigm strategy

## String Matching

Problem of finding where pattern string occurs within longer text string. Applications in text editing, search engines, bioinformatics. discrete math algorithms strings searching pattern

## Naive String Matcher

Brute-force string matching algorithm that checks all possible shifts of pattern in text. discrete math algorithms strings brute-force

## Matrix Multiplication Complexity

Standard algorithm for multiplying two ${n \times n}$ matrices uses ${O(n^3)}$ operations. More efficient algorithms exist (e.g., Strassen's). discrete math algorithms matrices complexity linear-algebra

## Logarithmic Complexity

Algorithm has complexity ${\Theta(\log n)}$. Example: binary search. Very efficient, grows very slowly. discrete math complexity algorithms efficiency

## Linear Complexity

Algorithm has complexity ${\Theta(n)}$. Example: linear search, finding maximum. Directly proportional to input size. discrete math complexity algorithms efficiency

## Linearithmic Complexity

Algorithm has complexity ${\Theta(n \log n)}$. Example: merge sort. Efficient for many important problems. discrete math complexity algorithms sorting

## Quadratic Complexity

Algorithm has complexity ${\Theta(n^2)}$. Examples: bubble sort, insertion sort. Acceptable for moderate input sizes. discrete math complexity algorithms polynomial

## Factorial Complexity

Algorithm has complexity ${\Theta(n!)}$. Example: checking all permutations. Extremely inefficient even for small ${n}$. discrete math complexity algorithms factorial efficiency

## Constant Complexity

Algorithm has complexity ${\Theta(1)}$. Takes same time regardless of input size. Most efficient possible. discrete math complexity algorithms efficiency

## Talk Scheduling Problem

Optimization problem of scheduling maximum number of talks in lecture hall given start and end times. Solved optimally by greedy algorithm. discrete math algorithms greedy optimization scheduling

## Comparison-Based Algorithm

Algorithm where operations are counted by number of comparisons made. Common measure for searching and sorting algorithms. discrete math algorithms complexity analysis

## Closest Pair Problem

Problem of finding two closest points in set of ${n}$ points. Brute force takes ${\Theta(n^2)}$, better algorithms exist with ${O(n \log n)}$. discrete math algorithms geometry computational-geometry