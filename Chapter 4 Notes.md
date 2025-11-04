---
created:
  - 2025-09-06 18:00
aliases:
tags:
  - ch04
  - pierce
  - CS131
  - discrete
  - fall2025
---

# Information
Course:: CS131 Discrete Mathematics
Professor:  Yuen
Tags:: 

# Notes
---
# CS131 Discrete Mathematics - Chapter 4 Study Guide

# Number Theory and Cryptography

- [[#Overview|Overview]]
- [[#4.1 Divisibility and Modular Arithmetic|4.1 Divisibility and Modular Arithmetic]]
	- [[#4.1 Divisibility and Modular Arithmetic#4.1.1 Introduction|4.1.1 Introduction]]
	- [[#4.1 Divisibility and Modular Arithmetic#4.1.2 Division|4.1.2 Division]]
	- [[#4.1 Divisibility and Modular Arithmetic#4.1.3 The Division Algorithm|4.1.3 The Division Algorithm]]
	- [[#4.1 Divisibility and Modular Arithmetic#4.1.4 Modular Arithmetic|4.1.4 Modular Arithmetic]]
- [[#4.2 Integer Representations and Algorithms|4.2 Integer Representations and Algorithms]]
	- [[#4.2 Integer Representations and Algorithms#4.2.1 Introduction|4.2.1 Introduction]]
	- [[#4.2 Integer Representations and Algorithms#4.2.2 Base b Representations|4.2.2 Base b Representations]]
	- [[#4.2 Integer Representations and Algorithms#Base Conversion Algorithm|Base Conversion Algorithm]]
	- [[#4.2 Integer Representations and Algorithms#Quick Conversions|Quick Conversions]]
- [[#4.3 Primes and Greatest Common Divisors|4.3 Primes and Greatest Common Divisors]]
	- [[#4.3 Primes and Greatest Common Divisors#4.3.1 Introduction|4.3.1 Introduction]]
	- [[#4.3 Primes and Greatest Common Divisors#4.3.2 Primes|4.3.2 Primes]]
	- [[#4.3 Primes and Greatest Common Divisors#4.3.3 Trial Division|4.3.3 Trial Division]]
	- [[#4.3 Primes and Greatest Common Divisors#4.3.4 The Sieve of Eratosthenes|4.3.4 The Sieve of Eratosthenes]]
	- [[#4.3 Primes and Greatest Common Divisors#4.3.6 Greatest Common Divisors|4.3.6 Greatest Common Divisors]]
	- [[#4.3 Primes and Greatest Common Divisors#4.3.7 The Euclidean Algorithm|4.3.7 The Euclidean Algorithm]]
	- [[#4.3 Primes and Greatest Common Divisors#4.3.8 GCDs as Linear Combinations|4.3.8 GCDs as Linear Combinations]]
- [[#4.4 Solving Congruences|4.4 Solving Congruences]]
	- [[#4.4 Solving Congruences#4.4.1 Introduction|4.4.1 Introduction]]
	- [[#4.4 Solving Congruences#4.4.2 Linear Congruences|4.4.2 Linear Congruences]]
	- [[#4.4 Solving Congruences#4.4.3 The Chinese Remainder Theorem|4.4.3 The Chinese Remainder Theorem]]
	- [[#4.4 Solving Congruences#4.4.4 Computer Arithmetic with Large Integers|4.4.4 Computer Arithmetic with Large Integers]]
	- [[#4.4 Solving Congruences#4.4.5 Fermat's Little Theorem|4.4.5 Fermat's Little Theorem]]
	- [[#4.4 Solving Congruences#4.4.6 Pseudoprimes|4.4.6 Pseudoprimes]]
- [[#4.5 Applications of Congruences|4.5 Applications of Congruences]]
	- [[#4.5 Applications of Congruences#4.5.1 Hashing Functions|4.5.1 Hashing Functions]]
	- [[#4.5 Applications of Congruences#4.5.2 Pseudorandom Numbers|4.5.2 Pseudorandom Numbers]]
	- [[#4.5 Applications of Congruences#4.5.3 Check Digits|4.5.3 Check Digits]]
- [[#4.6 Cryptography|4.6 Cryptography]]
	- [[#4.6 Cryptography#4.6.1 Introduction|4.6.1 Introduction]]
	- [[#4.6 Cryptography#4.6.2 Classical Ciphers|4.6.2 Classical Ciphers]]
	- [[#4.6 Cryptography#4.6.3 Public Key Cryptography|4.6.3 Public Key Cryptography]]
	- [[#4.6 Cryptography#4.6.4 RSA Cryptosystem|4.6.4 RSA Cryptosystem]]
	- [[#4.6 Cryptography#4.6.5 RSA Encryption|4.6.5 RSA Encryption]]
	- [[#4.6 Cryptography#4.6.6 RSA Decryption|4.6.6 RSA Decryption]]
## Overview

Number theory studies the set of integers and their properties. This chapter covers divisibility, modular arithmetic, integer representations, primes, solving congruences, applications, and cryptography - topics essential for computer science and modern security systems.

## 4.1 Divisibility and Modular Arithmetic

### 4.1.1 Introduction

Modular arithmetic (also called "clock arithmetic") operates with remainders of integers when divided by a fixed positive integer called the **modulus**. This forms the foundation for many applications in computer science and cryptography.

### 4.1.2 Division

**Definition: Divisibility** If $\huge {a}$ and $\huge {b}$ are integers with $\huge {a \neq 0}$, we say that $\huge {a}$ **divides** $\huge {b}$ (written $\huge {a \mid b}$) if there exists an integer $\huge {c}$ such that $\huge {b = ac}$. When $\huge {a}$ divides $\huge {b}$:

- $\huge {a}$ is a **factor** or **divisor** of $\huge {b}$
- $\huge {b}$ is a **multiple** of $\huge {a}$

**Key Properties of Divisibility (Theorem 1)** Let $\huge {a}$, $\huge {b}$, and $\huge {c}$ be integers where $\huge {a \neq 0}$:

|Property|Statement|
|---|---|
|(i)|If $\huge {a \mid b}$ and $\huge {a \mid c}$, then $\huge {a \mid (b + c)}$|
|(ii)|If $\huge {a \mid b}$, then $\huge {a \mid bc}$ for all integers $\huge {c}$|
|(iii)|If $\huge {a \mid b}$ and $\huge {b \mid c}$, then $\huge {a \mid c}$ (transitivity)|

**Corollary**: If $\huge {a \mid b}$ and $\huge {a \mid c}$, then $\huge {a \mid (mb + nc)}$ for any integers $\huge {m}$ and $\huge {n}$.

### 4.1.3 The Division Algorithm

**Theorem 2: The Division Algorithm** Let $\huge {a}$ be an integer and $\huge {d}$ a positive integer. Then there are unique integers $\huge {q}$ (quotient) and $\huge {r}$ (remainder), with $\huge {0 \leq r < d}$, such that:

$$\huge \displaystyle a = dq + r$$

**Notation:**

- $\huge {q = a \text{ div } d}$ (quotient)
- $\huge {r = a \text{ mod } d}$ (remainder)

**Example:** $\huge {101 = 11 \cdot 9 + 2}$, so $\huge {101 \text{ div } 11 = 9}$ and $\huge {101 \text{ mod } 11 = 2}$

### 4.1.4 Modular Arithmetic

**Definition 3: Congruence Modulo m** If $\huge {a}$ and $\huge {b}$ are integers and $\huge {m}$ is a positive integer, then $\huge {a}$ is **congruent to** $\huge {b}$ **modulo** $\huge {m}$ if $\huge {m \mid (a - b)}$.

Notation: $\huge {a \equiv b \pmod{m}}$

**Theorem 3:** $\huge {a \equiv b \pmod{m}}$ if and only if $\huge {a \text{ mod } m = b \text{ mod } m}$

**Theorem 4:** $\huge {a \equiv b \pmod{m}}$ if and only if there exists an integer $\huge {k}$ such that $\huge {a = b + km}$

**Important Properties**

**Theorem 5: Operations Preserve Congruences** If $\huge {a \equiv b \pmod{m}}$ and $\huge {c \equiv d \pmod{m}}$, then:

- $\huge {a + c \equiv b + d \pmod{m}}$ (addition)
- $\huge {ac \equiv bd \pmod{m}}$ (multiplication)

**Corollary 2:**

- $\huge {(a + b) \text{ mod } m = ((a \text{ mod } m) + (b \text{ mod } m)) \text{ mod } m}$
- $\huge {ab \text{ mod } m = ((a \text{ mod } m)(b \text{ mod } m)) \text{ mod } m}$

**Warning:** Division is NOT always valid in modular arithmetic. If $\huge {ac \equiv bc \pmod{m}}$, we cannot always conclude that $\huge {a \equiv b \pmod{m}}$.

---

## 4.2 Integer Representations and Algorithms

### 4.2.1 Introduction

Integers can be expressed using any integer greater than 1 as a base. Computer science commonly uses:

- **Binary** (base 2): digits 0, 1
- **Octal** (base 8): digits 0-7
- **Hexadecimal** (base 16): digits 0-9, A-F

### 4.2.2 Base b Representations

**Theorem 1: Base b Expansion** Let $\huge {b > 1}$ be an integer. Any positive integer $\huge {n}$ can be expressed uniquely as:

$$\displaystyle n = a_k b^k + a_{k-1} b^{k-1} + \cdots + a_1 b + a_0$$

where $\huge {0 \leq a_i < b}$ for all $\huge {i}$ and $\huge {a_k \neq 0}$.

Notation: $\huge {(a_k a_{k-1} \cdots a_1 a_0)_b}$

**Common Bases**

|Base Name|Base Value|Digits Used|
|---|---|---|
|Binary|2|0, 1|
|Octal|8|0-7|
|Decimal|10|0-9|
|Hexadecimal|16|0-9, A-F (where A=10, ..., F=15)|

**Conversion Examples:**

- $\huge {(1010111)_2 = 1 \cdot 2^6 + 0 \cdot 2^5 + 1 \cdot 2^4 + 0 \cdot 2^3 + 1 \cdot 2^2 + 1 \cdot 2^1 + 1 \cdot 2^0 = 87_{10}}$
- $\huge {(2AE)_{16} = 2 \cdot 16^2 + 10 \cdot 16 + 14 = 686_{10}}$

### Base Conversion Algorithm

**Algorithm 1: Constructing Base b Expansions** To convert decimal $\huge {n}$ to base $\huge {b}$:

1. Set $\huge {q = n}$, $\huge {k = 0}$
2. While $\huge {q \neq 0}$:
    - $\huge {a_k = q \text{ mod } b}$ (get rightmost digit)
    - $\huge {q = q \text{ div } b}$ (remove rightmost digit)
    - $\huge {k = k + 1}$
3. Return $\huge {(a_{k-1} \cdots a_1 a_0)_b}$

### Quick Conversions

**Binary ↔ Octal:**

- Group binary digits in blocks of **3** (from right to left)
- Each octal digit = 3 binary digits

**Binary ↔ Hexadecimal:**

- Group binary digits in blocks of **4** (from right to left)
- Each hex digit = 4 binary digits

**Example:** $\huge {(11111010111100)_2 = (37274)_8 = (3EBC)_{16}}$

---

## 4.3 Primes and Greatest Common Divisors

### 4.3.1 Introduction

Prime numbers are the building blocks of all positive integers. Understanding primes is essential for modern cryptography.

### 4.3.2 Primes

**Definition 1: Prime Number** An integer $\huge {p > 1}$ is **prime** if its only positive divisors are 1 and $\huge {p}$ itself. An integer $\huge {> 1}$ that is not prime is called **composite**.

**Note:** 1 is neither prime nor composite.

**Theorem 1: Fundamental Theorem of Arithmetic** Every integer $\huge {n > 1}$ can be written **uniquely** as a product of primes in nondecreasing order:

$\huge \displaystyle n = p_1^{a_1} p_2^{a_2} \cdots p_k^{a_k}$

where $\huge {p_1 < p_2 < \cdots < p_k}$ are primes and $\huge {a_i \geq 1}$.

### 4.3.3 Trial Division

**Theorem 2:** If $\huge {n}$ is composite, then $\huge {n}$ has a prime divisor $\huge {p \leq \sqrt{n}}$.

**Trial Division Algorithm:** To test if $\huge {n}$ is prime:

1. Find all primes $\huge {p \leq \sqrt{n}}$
2. Check if any of these primes divide $\huge {n}$
3. If none divide $\huge {n}$, then $\huge {n}$ is prime

**Example:** To test if 101 is prime, check divisibility by primes $\huge {\leq \sqrt{101} \approx 10.05}$: that is, 2, 3, 5, 7. Since none divide 101, it is prime.

### 4.3.4 The Sieve of Eratosthenes

An ancient algorithm to find all primes up to a specified number:

1. List all integers from 2 to $\huge {n}$
2. Start with 2 (first prime), cross out all its multiples (except 2 itself)
3. Move to next uncrossed number, repeat step 2
4. Continue until all numbers are either crossed out or identified as prime

**Theorem 3: Infinitely Many Primes** There are infinitely many primes.

**Proof sketch:** Assume finitely many primes $\huge {p_1, p_2, \ldots, p_n}$. Consider $\huge {Q = p_1 p_2 \cdots p_n + 1}$. Then $\huge {Q}$ is either prime or has a prime factor not in the list — contradiction.

### 4.3.6 Greatest Common Divisors

**Definition 2: Greatest Common Divisor (GCD)** The **greatest common divisor** of integers $\huge {a}$ and $\huge {b}$ (not both zero) is the largest integer $\huge {d}$ such that $\huge {d \mid a}$ and $\huge {d \mid b}$.

Notation: $\huge {\gcd(a, b)}$

**Finding GCD from Prime Factorizations:** If $\huge {a = p_1^{a_1} p_2^{a_2} \cdots p_n^{a_n}}$ and $\huge {b = p_1^{b_1} p_2^{b_2} \cdots p_n^{b_n}}$, then:

$$\displaystyle \gcd(a, b) = p_1^{\min(a_1, b_1)} p_2^{\min(a_2, b_2)} \cdots p_n^{\min(a_n, b_n)}$$

**Definition: Relatively Prime** Integers $\huge {a}$ and $\huge {b}$ are **relatively prime** if $\huge {\gcd(a, b) = 1}$.

**Definition 5: Least Common Multiple (LCM)** The **least common multiple** of positive integers $\huge {a}$ and $\huge {b}$ is the smallest positive integer divisible by both.

Notation: $\huge {\text{lcm}(a, b)}$

**Formula:**

$$\displaystyle \text{lcm}(a, b) = p_1^{\max(a_1, b_1)} p_2^{\max(a_2, b_2)} \cdots p_n^{\max(a_n, b_n)}$$

**Theorem 5:** $\huge {ab = \gcd(a, b) \cdot \text{lcm}(a, b)}$

### 4.3.7 The Euclidean Algorithm

A highly efficient algorithm for computing GCD, much faster than using prime factorizations.

**Algorithm:** Given $\huge {a}$ and $\huge {b}$ with $\huge {a \geq b > 0}$:

1. Let $\huge {r_0 = a}$, $\huge {r_1 = b}$
2. Apply division algorithm: $\huge {r_0 = r_1 q_1 + r_2}$ where $\huge {0 \leq r_2 < r_1}$
3. Continue: $\huge {r_1 = r_2 q_2 + r_3}$, $\huge {r_2 = r_3 q_3 + r_4}$, ...
4. Stop when remainder = 0
5. The last nonzero remainder is $\huge {\gcd(a, b)}$

**Complexity:** $\huge {O(\log b)}$ divisions

### 4.3.8 GCDs as Linear Combinations

**Theorem 6: Bézout's Theorem** If $\huge {a}$ and $\huge {b}$ are positive integers, then there exist integers $\huge {s}$ and $\huge {t}$ such that:

$$\huge \displaystyle \gcd(a, b) = sa + tb$$

The integers $\huge {s}$ and $\huge {t}$ are called **Bézout coefficients**.

**Finding Bézout Coefficients:** Work backwards through the Euclidean algorithm steps, expressing each remainder as a linear combination of $\huge {a}$ and $\huge {b}$.

---

## 4.4 Solving Congruences

### 4.4.1 Introduction

Solving congruences is essential for cryptography and many number theory applications. A **linear congruence** has the form $\huge {ax \equiv b \pmod{m}}$.

### 4.4.2 Linear Congruences

**Definition: Inverse Modulo m** An integer $\huge {\bar{a}}$ is an **inverse of** $\huge {a}$ **modulo** $\huge {m}$ if:

$$\huge \displaystyle a\bar{a} \equiv 1 \pmod{m}$$

**Theorem 1:** If $\huge {\gcd(a, m) = 1}$ and $\huge {m > 1}$, then $\huge {a}$ has a unique inverse modulo $\huge {m}$.

**Finding Inverses:** Use the extended Euclidean algorithm to find Bézout coefficients. If $\huge {sa + tm = 1}$, then $\huge {s}$ is an inverse of $\huge {a}$ modulo $\huge {m}$.

**Solving** $\huge {ax \equiv b \pmod{m}}$ **when** $\huge {\gcd(a, m) = 1}$:

1. Find inverse $\huge {\bar{a}}$ of $\huge {a}$ modulo $\huge {m}$
2. Multiply both sides by $\huge {\bar{a}}$: $\huge {x \equiv \bar{a}b \pmod{m}}$

### 4.4.3 The Chinese Remainder Theorem

**Theorem 2: Chinese Remainder Theorem (CRT)** Let $\huge {m_1, m_2, \ldots, m_n}$ be pairwise relatively prime positive integers greater than 1, and let $\huge {a_1, a_2, \ldots, a_n}$ be arbitrary integers. Then the system:

$$\huge \displaystyle \begin{cases} x \equiv a_1 \pmod{m_1} \ x \equiv a_2 \pmod{m_2} \ \vdots \ x \equiv a_n \pmod{m_n} \end{cases}$$

has a **unique solution modulo** $\huge {m = m_1 m_2 \cdots m_n}$.

**Construction:**

1. Let $\huge {M_k = m/m_k}$ for each $\huge {k}$
2. Find $\huge {y_k}$ such that $\huge {M_k y_k \equiv 1 \pmod{m_k}}$ (inverse)
3. Solution: $\huge {x \equiv a_1 M_1 y_1 + a_2 M_2 y_2 + \cdots + a_n M_n y_n \pmod{m}}$

### 4.4.4 Computer Arithmetic with Large Integers

CRT allows us to represent large integers using smaller modular values, enabling efficient arithmetic with numbers that exceed computer word size.

### 4.4.5 Fermat's Little Theorem

**Theorem 3: Fermat's Little Theorem** If $\huge {p}$ is prime and $\huge {a}$ is an integer not divisible by $\huge {p}$, then:

$$\huge \displaystyle a^{p-1} \equiv 1 \pmod{p}$$

Furthermore, for every integer $\huge {a}$: $\huge {a^p \equiv a \pmod{p}}$

**Applications:**

- Fast modular exponentiation: To compute $\huge {a^n \bmod p}$, write $\huge {n = q(p-1) + r}$, then $\huge {a^n \equiv a^r \pmod{p}}$
- Finding inverses: $\huge {a^{-1} \equiv a^{p-2} \pmod{p}}$

### 4.4.6 Pseudoprimes

**Definition:** A composite integer $\huge {n}$ is a **pseudoprime to base** $\huge {a}$ if:

$$\huge \displaystyle a^{n-1} \equiv 1 \pmod{n}$$

**Example:** 341 is a pseudoprime to base 2 because $\huge {341 = 11 \times 31}$ (composite) but $\huge {2^{340} \equiv 1 \pmod{341}}$.

**Carmichael Numbers:** Composite integers that are pseudoprimes to all bases relatively prime to them.

---

## 4.5 Applications of Congruences

### 4.5.1 Hashing Functions

**Purpose:** Map large identification numbers to smaller memory locations.

**Example:** $\huge {h(k) = k \bmod m}$ where $\huge {m}$ is table size

### 4.5.2 Pseudorandom Numbers

**Linear Congruential Generator:**

$$\huge \displaystyle x_{n+1} = (ax_n + c) \bmod m$$

Parameters:

- $\huge {m}$: modulus
- $\huge {a}$: multiplier
- $\huge {c}$: increment
- $\huge {x_0}$: seed

**Pure Multiplicative Generator:** Special case where $\huge {c = 0}$

### 4.5.3 Check Digits

Used to detect errors in identification numbers.

**Parity Check Bit:**

$$\huge \displaystyle x_{n+1} = (x_1 + x_2 + \cdots + x_n) \bmod 2$$

**ISBN-10 Check Digit:** For ISBN $\huge {x_1 x_2 \cdots x_{10}}$:

$$\Huge \displaystyle \sum_{i=1}^{10} i \cdot x_i \equiv 0 \pmod{11}$$

Can detect:

- All single errors
- All transposition errors of adjacent digits

**ISBN-13 Check Digit:**

$$\huge \displaystyle (x_1 + x_3 + \cdots + x_{13}) + 3(x_2 + x_4 + \cdots + x_{12}) \equiv 0 \pmod{10}$$

---

## 4.6 Cryptography

### 4.6.1 Introduction

**Cryptography:** The science of transforming information to make it unreadable without special knowledge.

**Two Main Types:**

1. **Private Key (Symmetric):** Same key for encryption and decryption
2. **Public Key (Asymmetric):** Different keys for encryption and decryption

### 4.6.2 Classical Ciphers

**Shift Cipher (Caesar Cipher):**

- Encryption: $\huge {C = (P + k) \bmod 26}$
- Decryption: $\huge {P = (C - k) \bmod 26}$
- Key: shift amount $\huge {k}$

**Example:** With $\huge {k = 3}$, "HELLO" → "KHOOR"

**Affine Cipher:**

- Encryption: $\huge {C = (aP + b) \bmod 26}$
- Decryption: $\huge {P = \bar{a}(C - b) \bmod 26}$
- Requires: $\huge {\gcd(a, 26) = 1}$

### 4.6.3 Public Key Cryptography

**Key Concept:** Encryption key is public, decryption key is private. Knowing the encryption key doesn't reveal the decryption key.

### 4.6.4 RSA Cryptosystem

The most widely used public key system, based on the difficulty of factoring large numbers.

**Key Generation:**

1. Choose two large primes $\huge {p}$ and $\huge {q}$
2. Compute $\huge {n = pq}$
3. Compute $\huge {\phi(n) = (p-1)(q-1)}$ (Euler's totient)
4. Choose $\huge {e}$ with $\huge {\gcd(e, \phi(n)) = 1}$ (encryption exponent)
5. Find $\huge {d}$ such that $\huge {de \equiv 1 \pmod{\phi(n)}}$ (decryption exponent)

**Public Key:** $\huge {(n, e)}$ **Private Key:** $\huge {(n, d)}$ or $\huge {d}$ alone

### 4.6.5 RSA Encryption

To encrypt plaintext message $\huge {M}$ (as integer with $\huge {0 \leq M < n}$):

$$\huge \displaystyle C = M^e \bmod n$$

**Example:** To encrypt "STOP" with $\huge {n = 2537}$, $\huge {e = 13}$:

1. Convert to numbers: S=18, T=19, O=14, P=15
2. Group into blocks: 1819, 1415
3. Encrypt each: $\huge {1819^{13} \bmod 2537 = 2081}$, $\huge {1415^{13} \bmod 2537 = 2182}$

### 4.6.6 RSA Decryption

To decrypt ciphertext $\huge {C}$:

$$\huge \displaystyle M = C^d \bmod n$$

**Why it works:** By Fermat's Little Theorem and properties of Euler's totient:

$$\huge \displaystyle C^d = (M^e)^d = M^{ed} = M^{1 + k(p-1)(q-1)} \equiv M \pmod{n}$$

**Security:** Breaking RSA requires factoring $\huge {n = pq}$, which is computationally infeasible for large primes (300+ digits).

---

# Flashcard Deck
```
Divisibility	If integer [$$]\huge {a \neq 0}[/$$] divides integer [$$]\huge {b}$, then there exists an integer [$$]\huge {c}[/$$] such that [$$]\displaystyle b = ac[/$$]. We write [$$]\huge {a \mid b}[/$$] and say that [$$]\huge {a}[/$$] is a divisor or factor of [$$]\huge {b}$, and [$$]\huge {b}[/$$] is a multiple of [$$]\huge {a}$.	 discrete-math number-theory divisibility

Division Algorithm	For any integer [$$]\huge {a}[/$$] and positive integer [$$]\huge {d}$, there exist unique integers [$$]\huge {q}[/$$] (quotient) and [$$]\huge {r}[/$$] (remainder) such that [$$]\displaystyle a = dq + r[/$$] where [$$]\displaystyle 0 \leq r < d[/$$]. We write [$$]\huge {q = a \text{ div } d}[/$$] and [$$]\huge {r = a \text{ mod } d}$.	discrete-math number-theory division algorithm

Congruence Modulo m	Integers [$$]\huge {a}[/$$] and [$$]\huge {b}[/$$] are congruent modulo [$$]\huge {m}[/$$] (written [$$]\huge {a \equiv b \pmod{m}}$) if [$$]\huge {m}[/$$] divides [$$]\huge {a - b}$, or equivalently, if [$$]\huge {a}[/$$] and [$$]\huge {b}[/$$] have the same remainder when divided by [$$]\huge {m}$.	discrete-math number-theory modular-arithmetic congruence

Modular Arithmetic Properties	If [$$]\displaystyle a \equiv b \pmod{m}[/$$] and [$$]\displaystyle c \equiv d \pmod{m}[/$$], then: [$$]\displaystyle a + c \equiv b + d \pmod{m}[/$$] and [$$]\displaystyle ac \equiv bd \pmod{m}[/$$]. Addition and multiplication preserve congruences.	discrete-math number-theory modular-arithmetic

Base b Expansion	Every positive integer [$$]\huge {n}[/$$] can be uniquely expressed as [$$]\displaystyle n = a_k b^k + a_{k-1} b^{k-1} + \cdots + a_1 b + a_0[/$$] where [$$]\huge {b > 1}$, [$$]\huge {0 \leq a_i < b}[/$$] for all [$$]\huge {i}$, and [$$]\huge {a_k \neq 0}$. Written as [$$]\huge {(a_k a_{k-1} \cdots a_1 a_0)_b}$.	discrete-math number-theory base-conversion representation

Binary Representation	Binary (base 2) representation uses only digits 0 and 1. Each position represents a power of 2. Example: [$$]\displaystyle (1011)_2 = 1 \cdot 2^3 + 0 \cdot 2^2 + 1 \cdot 2^1 + 1 \cdot 2^0 = 11_{10}[/$$]	discrete-math number-theory binary base-conversion

Hexadecimal Representation	Hexadecimal (base 16) uses digits 0-9 and A-F (where A=10, B=11, ..., F=15). Each hex digit represents 4 binary bits. Used for compact representation of binary data.	discrete-math number-theory hexadecimal base-conversion

Prime Number	An integer [$$]\huge {p > 1}[/$$] is prime if its only positive divisors are 1 and [$$]\huge {p}[/$$] itself. A positive integer greater than 1 that is not prime is called composite. Note: 1 is neither prime nor composite.	discrete-math number-theory primes

Fundamental Theorem of Arithmetic	Every integer greater than 1 can be written uniquely as a product of primes in nondecreasing order: [$$]\displaystyle n = p_1^{a_1} p_2^{a_2} \cdots p_k^{a_k}[/$$] where [$$]\huge {p_1 < p_2 < \cdots < p_k}[/$$] are primes and [$$]\huge {a_i \geq 1}$.	discrete-math number-theory primes factorization theorem

Trial Division	To test if [$$]\huge {n}[/$$] is prime, check if any prime [$$]\huge {p \leq \sqrt{n}}[/$$] divides [$$]\huge {n}$. If no such prime divides [$$]\huge {n}$, then [$$]\huge {n}[/$$] is prime. Based on: if [$$]\huge {n}[/$$] is composite, it has a prime divisor [$$]\huge {\leq \sqrt{n}}$.	discrete-math number-theory primes algorithm primality-testing

Sieve of Eratosthenes	Ancient algorithm to find all primes up to [$$]\huge {n}$: List integers 2 to [$$]\huge {n}$, then iteratively mark multiples of each prime as composite, starting with 2. Numbers that remain unmarked are prime.	discrete-math number-theory primes algorithm

Infinitely Many Primes	There are infinitely many prime numbers. Proof by contradiction: if finitely many primes [$$]\huge {p_1, \ldots, p_n}[/$$] existed, then [$$]\huge {Q = p_1 p_2 \cdots p_n + 1}[/$$] would be prime or have a prime factor not in the list—contradiction.	discrete-math number-theory primes theorem

Greatest Common Divisor (GCD)	The greatest common divisor of integers [$$]\huge {a}[/$$] and [$$]\huge {b}[/$$] (not both zero), denoted [$$]\huge {\gcd(a,b)}$, is the largest positive integer that divides both [$$]\huge {a}[/$$] and [$$]\huge {b}$.	discrete-math number-theory gcd divisibility

Relatively Prime	Integers [$$]\huge {a}[/$$] and [$$]\huge {b}[/$$] are relatively prime (or coprime) if [$$]\displaystyle \gcd(a, b) = 1[/$$]. This means they share no common prime factors.	discrete-math number-theory gcd relatively-prime

Least Common Multiple (LCM)	The least common multiple of positive integers [$$]\huge {a}[/$$] and [$$]\huge {b}$, denoted [$$]\huge {\text{lcm}(a,b)}$, is the smallest positive integer divisible by both [$$]\huge {a}[/$$] and [$$]\huge {b}$. Relationship: [$$]\displaystyle ab = \gcd(a,b) \cdot \text{lcm}(a,b)[/$$]	discrete-math number-theory lcm

Euclidean Algorithm	Efficient algorithm for computing [$$]\displaystyle \gcd(a,b)[/$$]: Repeatedly apply division algorithm [$$]\displaystyle r_i = r_{i+1} q_{i+1} + r_{i+2}[/$$] until remainder is 0. The last nonzero remainder is the GCD. Time complexity: [$$]\huge {O(\log b)}[/$$] divisions.	discrete-math number-theory gcd algorithm euclidean-algorithm

Bézout's Theorem	If [$$]\huge {a}[/$$] and [$$]\huge {b}[/$$] are positive integers, there exist integers [$$]\huge {s}[/$$] and [$$]\huge {t}[/$$] (called Bézout coefficients) such that [$$]\displaystyle \gcd(a,b) = sa + tb[/$$]. Can be found by working backwards through Euclidean algorithm.	discrete-math number-theory gcd bezout theorem linear-combination

Linear Congruence	A linear congruence has the form [$$]\displaystyle ax \equiv b \pmod{m}[/$$] where [$$]\huge {m}[/$$] is a positive integer, [$$]\huge {a}[/$$] and [$$]\huge {b}[/$$] are integers, and [$$]\huge {x}[/$$] is the unknown variable to solve for.	discrete-math number-theory congruences equations

Inverse Modulo m	An integer [$$]\huge {\bar{a}}[/$$] is an inverse of [$$]\huge {a}[/$$] modulo [$$]\huge {m}[/$$] if [$$]\displaystyle a\bar{a} \equiv 1 \pmod{m}[/$$]. An inverse exists if and only if [$$]\displaystyle \gcd(a,m) = 1[/$$], and is unique modulo [$$]\huge {m}$. Found using extended Euclidean algorithm.	discrete-math number-theory modular-arithmetic inverse

Chinese Remainder Theorem (CRT)	For pairwise relatively prime moduli [$$]\huge {m_1, \ldots, m_n}$, the system [$$]\displaystyle x \equiv a_i \pmod{m_i}[/$$] for [$$]\huge {i = 1,\ldots,n}[/$$] has a unique solution modulo [$$]\displaystyle m = m_1 \cdots m_n[/$$]. Enables solving simultaneous congruences and efficient large integer arithmetic.	discrete-math number-theory congruences theorem crt

Fermat's Little Theorem	If [$$]\huge {p}[/$$] is prime and [$$]\huge {a}[/$$] is not divisible by [$$]\huge {p}$, then [$$]\displaystyle a^{p-1} \equiv 1 \pmod{p}[/$$]. More generally, for any integer [$$]\huge {a}$: [$$]\displaystyle a^p \equiv a \pmod{p}[/$$]. Used for modular exponentiation and primality testing.	discrete-math number-theory primes theorem fermat modular-arithmetic

Pseudoprime	A composite integer [$$]\huge {n}[/$$] is a pseudoprime to base [$$]\huge {a}[/$$] if [$$]\displaystyle a^{n-1} \equiv 1 \pmod{n}[/$$]. These are composite numbers that "masquerade" as primes under Fermat's test. Example: 341 is pseudoprime to base 2.	discrete-math number-theory primes pseudoprime primality-testing

Carmichael Number	A composite integer that is a pseudoprime to all bases [$$]\huge {a}[/$$] relatively prime to it. These numbers pass Fermat's primality test for all valid bases despite being composite.	discrete-math number-theory primes carmichael pseudoprime

Hashing Function	A function that maps large identification numbers to smaller values (memory locations). Example: [$$]\displaystyle h(k) = k \bmod m[/$$] where [$$]\huge {m}[/$$] is the hash table size. Used for efficient data retrieval.	discrete-math number-theory applications hashing modular-arithmetic

Linear Congruential Generator	Pseudorandom number generator using recurrence [$$]\displaystyle x_{n+1} = (ax_n + c) \bmod m[/$$] where [$$]\huge {m}[/$$] is modulus, [$$]\huge {a}[/$$] is multiplier, [$$]\huge {c}[/$$] is increment, and [$$]\huge {x_0}[/$$] is seed. Fast but not cryptographically secure.	discrete-math number-theory applications pseudorandom-numbers

Check Digit	An extra digit added to identification numbers for error detection. Example: ISBN-10 uses [$$]\displaystyle \sum_{i=1}^{10} i \cdot x_i \equiv 0 \pmod{11}[/$$] to detect single errors and transposition errors.	discrete-math number-theory applications error-detection check-digit

Parity Check Bit	Error detection bit defined by [$$]\displaystyle x_{n+1} = (x_1 + x_2 + \cdots + x_n) \bmod 2[/$$]. Equals 0 for even number of 1-bits, equals 1 for odd number. Can detect odd number of errors but not even.	discrete-math number-theory applications error-detection parity

Cryptography	The science of transforming information to make it unreadable without special knowledge. Includes encryption (making unreadable), decryption (recovering original), and cryptanalysis (breaking without key).	discrete-math number-theory cryptography security

Private Key Cryptography	Cryptographic system where the same key is used for both encryption and decryption (symmetric). Both parties must share and protect the secret key. Examples: shift cipher, affine cipher, DES, AES.	discrete-math cryptography private-key symmetric-encryption

Public Key Cryptography	Cryptographic system where encryption key is public but decryption key is private (asymmetric). Knowing encryption key doesn't reveal decryption key. Invented 1970s. Example: RSA.	discrete-math cryptography public-key asymmetric-encryption

Shift Cipher (Caesar Cipher)	Classical cipher that shifts each letter by fixed amount. Encryption: [$$]\displaystyle C = (P + k) \bmod 26[/$$], Decryption: [$$]\displaystyle P = (C - k) \bmod 26[/$$] where [$$]\huge {k}[/$$] is the shift key. Easy to break by frequency analysis.	discrete-math cryptography classical-cipher caesar-cipher

Affine Cipher	Classical cipher using linear transformation: Encryption [$$]\displaystyle C = (aP + b) \bmod 26[/$$], Decryption [$$]\displaystyle P = \bar{a}(C - b) \bmod 26[/$$]. Requires [$$]\displaystyle \gcd(a, 26) = 1[/$$] for inverse to exist.	discrete math cryptography classical-cipher affine-cipher

RSA Cryptosystem	Most widely used public key system. Security based on difficulty of factoring large numbers. Uses modular exponentiation with modulus [$$]\huge {n = pq}[/$$] (product of large primes). Encryption: [$$]\displaystyle C = M^e \bmod n[/$$], Decryption: [$$]\displaystyle M = C^d \bmod n[/$$]	discrete-math cryptography public-key rsa asymmetric-encryption

RSA Key Generation	1. Choose large primes [$$]\huge {p}$, [$$]\huge {q}$; compute [$$]\huge {n = pq}$. 2. Compute [$$]\displaystyle \phi(n) = (p-1)(q-1)[/$$] (Euler's totient). 3. Choose [$$]\huge {e}[/$$] with [$$]\displaystyle \gcd(e, \phi(n)) = 1[/$$]. 4. Find [$$]\huge {d}[/$$] with [$$]\displaystyle de \equiv 1 \pmod{\phi(n)}[/$$]. Public key: [$$]\huge {(n,e)}$, Private key: [$$]\huge {d}$.	discrete-math cryptography rsa key-generation

Euler's Totient Function	[$$]\displaystyle \phi(n)[/$$] counts integers from 1 to [$$]\huge {n}[/$$] that are relatively prime to [$$]\huge {n}$. For prime [$$]\huge {p}$: [$$]\displaystyle \phi(p) = p-1[/$$]. For [$$]\huge {n = pq}[/$$] (distinct primes): [$$]\displaystyle \phi(n) = (p-1)(q-1)[/$$]. Essential for RSA cryptography.	discrete-math number-theory euler-totient rsa

Modular Exponentiation	Computing [$$]\displaystyle a^n \bmod m[/$$] efficiently using repeated squaring. For RSA with prime modulus [$$]\huge {p}$, use Fermat's Little Theorem: if [$$]\huge {n = q(p-1) + r}$, then [$$]\displaystyle a^n \equiv a^r \pmod{p}[/$$]. Critical for encryption/decryption speed.	discrete math number-theory modular-arithmetic exponentiation algorithm
```