Nov 2
# HW 7
## Chapter 4.1

### 5
Show that if $\huge a ∣ b$ and $\huge b ∣ a$, where $\huge a$ and $\huge b$ are integers, then $\huge a = b$ or $\huge a = −b$.
**answer:**
If $a ∣ b$ and $b ∣ a$, there are integers $c$ and $d$ such that $b = ac$ and $a = bd$. Hence, $a = acd$. Because $a ≠ 0$ it follows that $cd = 1$. Thus, either $c = d = 1$ or $c = d = −1$. Hence, either $a = b$ or $a = −b$.
### 9
Prove that if a and b are integers and a divides b, then a is odd or b is even.
**answer:**
It is given that b = m ⋅ a for some integer m. If a is not odd, then a = 2k for some integer k, whence b = 2km. This means by definition that b is even.
### 21
Let $\huge m$ be a positive integer. Show that $\huge a ≡ b (mod\; m)$ if $\huge a\; mod\; m = b\; mod\; m$.
**answer:**
If $\huge a\; mod\; m = b\; mod\; m$, then $a$ and $b$ have the same remainder when divided by $m$. Hence, $\huge a = q_1m + r$ and $\huge b = q_2m + r$, where $\huge0 ≤ r < m$. It follows that $\huge a − b = (q_1 − q_2)m$, so $\huge m ∣ (a − b)$. It follows that $\huge a ≡ b(mod\; m)$.
### 27
Evaluate these quantities.
a) 13 mod 3 
b) −97 mod 11
c) 155 mod 19 
d) −221 mod 23
**answer:**
a) 1 
b) 2 
c) 3 
d) 9
### 29
Find a div m and a mod m when
a) a = 228, m = 119.
b) a = 9009, m = 223.
c) a = −10101, m = 333.
d) a = −765432, m = 38271.
**answer:**
a) 1, 109 
b) 40, 89 
c) −31, 222 
d) −21, 38259
### 37
Find each of these values.
a) (−133 mod 23 + 261 mod 23) mod 23
b) (457 mod 23 ⋅ 182 mod 23) mod 23
**answer:**
a) 13 b) 6
### 39
Find each of these values.
a) (992 mod 32)3 mod 15
b) (34 mod 17)2 mod 11
c) (193 mod 23)2 mod 31
d) (893 mod 79)4 mod 26
**answer:**
a) 9 
b) 4 
c) 25 
d) 0
## Chapter 4.2  
### 5
Convert the octal expansion of each of these integers to
a binary expansion.
a) $\huge (572)_8$ 
b) $\huge (1604)_8$
c) $\huge (423)_8$ 
d) $\huge (2417)_8$
**answer:**
a) 1 0111 1010 
b) 11 1000 0100 
c) 1 0001 0011
d) 101 0000 1111
### 7
Convert the hexadecimal expansion of each of these integers to a binary expansion.
a) $\huge (80E)_{16}$ 
b) $\huge (135AB)_{16}$
c) $\huge (ABBA)_{16}$
d) $\huge (DEFACED)_{16}$
**answer:**
a) 1000 0000 1110 
b) 1 0011 0101 1010 1011 
c) 10101011 1011 1010 
d) 1101 1110 1111 1010 11001110 1101
### 9
Convert $\huge (ABCDEF)_{16}$ from its hexadecimal expansion to its binary expansion.
**answer:**
1010 1011 1100 1101 1110 1111
### 12
Convert $\huge (1 1000 0110 0011)_2$ from its binary expansion to its hexadecimal expansion.
**answer:**
$\huge (1863)_{16}$
### 14
Show that the binary expansion of a positive integer can be obtained from its hexadecimal expansion by translating each hexadecimal digit into a block of four binary digits.
**answer:**
each hexadecimal digit can represent 16 values, and a binary number of 4 digits can also represent 16 values.
### 25
Use Algorithm 5 to find $\huge 7^{644}\; mod\; 645$
**answer:**
436
### 27
Use Algorithm 5 to find $\huge 3^{2003}\; mod\; 99$.
**answer:**
27

## Chapter 4.3  
### 3
Find the prime factorization of each of these integers.
a) 88 
b) 126 
c) 729
d) 1001 
e) 1111 
f ) 909,090
**answer:**
a) $\huge 2^{3}\cdot 11$
b) $\huge 2 \cdot 3^{2}\cdot 7$
c) $\huge 3^6$
d) $\huge 7 \cdot 11 \cdot 13$
e) $\huge 11\cdot 101$
f) $\huge 2 \cdot 3 \cdot 5 \cdot 7 \cdot 13 \cdot 37$
### 7
Express in pseudocode the trial division algorithm for determining whether an integer is prime.
**answer:**
FUNCTION IsPrime(n):
**IF** $n \le 1$ **THEN**
$\quad$ **RETURN** **False**
**IF** $n = 2$ **THEN**
$\quad$ **RETURN** **True**
**IF** $n \pmod 2 = 0$ **THEN**
$\quad$ **RETURN** **False**
**FOR** $d$ **FROM** 3 **TO** $\lfloor \sqrt{n} \rfloor$ **STEP** 2 **DO**
$\quad$ **IF** $n \pmod d = 0$ **THEN**
$\quad\quad$ **RETURN** **False**
$\quad$ **END IF**
**END FOR**
**RETURN** **True**
**END FUNCTION**

### 13
Prove or disprove that there are three consecutive odd positive integers that are primes, that is, odd primes of the form $\huge p$, $\huge p + 2$, and $\huge p + 4$.
**answer:**
use the concept of divisibility by 3.
Let $p$ be any prime number greater than 3. We can express any integer $p$ in one of three ways based on its remainder when divided by 3:

1. $p \equiv 0 \pmod 3$
    
2. $p \equiv 1 \pmod 3$
    
3. $p \equiv 2 \pmod 3$
    
Since $p$ is a prime number greater than 3, it cannot be divisible by 3. Therefore, $p$ **cannot** be in the form $3k$ (i.e., $p \not\equiv 0 \pmod 3$).
This leaves only two possible cases for $p > 3$:
** Case 1: $\mathbf{p}$ is of the form $3k + 1$ (i.e., $\mathbf{p \equiv 1 \pmod 3}$) **
If $p$ has a remainder of 1 when divided by 3, consider the third number in the sequence, $p+4$:
$p + 4 = (3k + 1) + 4 = 3k + 5 = 3k + 3 + 2 = 3(k + 1) + 2$
This tells us that $p+4 \equiv 2 \pmod 3$.
Now consider the second number in the sequence, $p+2$:
$p + 2 = (3k + 1) + 2 = 3k + 3 = 3(k + 1)$
Since $p+2$ can be factored as $3 \times (\text{integer})$, it is divisible by 3.
$\mathbf{p + 2 \equiv 0 \pmod 3}$
Since $p+2$ is divisible by 3 and is greater than 3 (because $p > 3$), $\mathbf{p+2}$ **must be a composite number**.
**Case 2: $\mathbf{p}$ is of the form $3k + 2$ (i.e., $\mathbf{p \equiv 2 \pmod 3}$) **
If $p$ has a remainder of 2 when divided by 3, consider the third number in the sequence, $p+4$:
$p + 4 = (3k + 2) + 4 = 3k + 6 = 3(k + 2)$
Since $p+4$ can be factored as $3 \times (\text{integer})$, it is divisible by 3.
$\mathbf{p + 4 \equiv 0 \pmod 3}$
Since $p+4$ is divisible by 3 and is greater than 3, $\mathbf{p+4}$ **must be a composite number**.
For any prime $p > 3$, either $p+2$ or $p+4$ must be divisible by 3, and thus composite.
Therefore, the only possibility for a set of three consecutive odd primes is when $p$ is less than or equal to 3.
- If $p=3$, the set is:
   $p = 3$
   $p+2 = 5$
   $p+4 = 7$
Since $3, 5$, and $7$ are all prime, this is the **unique solution**
### 25
What are the greatest common divisors of these pairs of
integers?
a) $\huge 3^7 ⋅ 5^3 ⋅ 7^3$, $\huge 2^{11} ⋅ 3^5 ⋅ 5^9$
b) $\huge 11 ⋅ 13 ⋅ 17$, $\huge 2^9 ⋅ 3^7 ⋅ 5^5 ⋅ 7^3$
c) $\huge 23^{31}$, $\huge 23^{17}$
d) $\huge 41 ⋅ 43 ⋅ 53$, $\huge 41 ⋅ 43 ⋅ 53$
e) $\huge 3^{13} ⋅ 5^{17}$, $\huge 2^{12} ⋅ 7^{21}$
f ) 1111, 0
**answer:**
a) $\huge \gcd = 3^5 \cdot 5^3$
b) $\huge \gcd = 1$
c) $\huge \gcd = 23^{17}$
d) $\huge \gcd = 41 \cdot 43 \cdot 53$
e) $\huge \gcd = 1$
f) $\huge \gcd = 1111$
### 26
What is the least common multiple of each pair in Exercise 24?
a) $\huge 2^2 ⋅ 3^3 ⋅ 5^5$, $\huge 2^5 ⋅ 3^3 ⋅ 5^2$
b) $\huge 2 ⋅ 3 ⋅ 5 ⋅ 7 ⋅ 11 ⋅ 13$, $\huge 2^{11} ⋅ 3^9 ⋅ 11 ⋅ 17^{14}$
c) $\huge 17$, $\huge 17^{17}$ 
d) $2^2 ⋅ 7$, $\huge 5^3 ⋅ 13$
e) $\huge 0$, $\huge 5$ 
f ) $\huge 2 ⋅ 3 ⋅ 5 ⋅ 7$, $\huge 2 ⋅ 3 ⋅ 5 ⋅ 7$
**answer:**
a) 25 · 33 · 55 
b) 211 · 39 · 5 · 7 · 11 · 13 · 1714 
c) 1717 
d) 22 · 53 · 7 · 13
e) undefined (0 is not a positive integer) 
f) 2 · 3 · 5 · 7
### 28
Find gcd(1000, 625) and lcm(1000, 625) and verify that gcd(1000, 625) ⋅ lcm(1000, 625) = 1000 ⋅ 625.
**answer:**
$\huge \operatorname{lcm}(1000, 625) = 5000$
$\huge \gcd(1000, 625) \cdot \operatorname{lcm}(1000, 625) = 625,000$
### 33
Use the Euclidean algorithm to find
a) gcd(12, 18). 
b) gcd(111, 201).
c) gcd(1001, 1331). 
d) gcd(12345, 54321).
e) gcd(1000, 5040). 
f ) gcd(9888, 6060).
**answer:**
a) 6
b) 3
c) 11
d) 3
e) 40
f) 12
### 48
Can you find a formula or rule for the nth term of a sequence related to the prime numbers or prime factorizations so that the initial terms of the sequence have these values?
a) 2, 2, 3, 5, 5, 7, 7, 11, 11, 11, 11, 13, 13,…
b) 0, 1, 2, 2, 3, 3, 4, 4, 4, 4, 5, 5, 6, 6,…
c) 1, 0, 0, 1, 0, 1, 0, 1, 1, 1, 0, 1, 0, 1,…
d) 1,−1,−1, 0,−1, 1,−1, 0, 0, 1,−1, 0,−1, 1, 1,…
e) 1, 1, 1, 1, 1, 0, 1, 1, 1, 0, 1, 0, 1, 0, 0,…
f ) 4, 9, 25, 49, 121, 169, 289, 361, 529, 841, 961, 1369,…
**answer:**
a) all are prime. nth term is the smallest prime greater than or equal to n
b) the nth term is the number of prime numbers not exceeding n.
c) the nth term of the sequence is 0 if n is a prime number and 1 otherwise
d) nth term is −1 if n is prime, 0 if n has a repeated prime factor, and 1 otherwise
e) nth term is 0 if n has two or more distinct prime factors, and is 1 if n is a power of a prime number.
f) nth term is the square of the nth prime.
## Chapter 4.4  
### 3
By inspection (as discussed prior to Example 1), find an inverse of 4 modulo 9.
**answer:**

| **x** | **4x** | **4x(mod9)**                             | **Check if 4x≡1(mod9)** |
| ----- | ------ | ---------------------------------------- | ----------------------- |
| 1     | 4      | 4                                        | No ($4 \not\equiv 1$)   |
| 2     | 8      | 8                                        | No ($8 \not\equiv 1$)   |
| **3** | **12** | $12 = 1 \cdot 9 + 3 \implies 3$          | No ($3 \not\equiv 1$)   |
| **4** | **16** | $16 = 1 \cdot 9 + 7 \implies 7$          | No ($7 \not\equiv 1$)   |
| **5** | **20** | $20 = 2 \cdot 9 + 2 \implies 2$          | No ($2 \not\equiv 1$)   |
| **7** | **28** | $28 = 3 \cdot 9 + 1 \implies \mathbf{1}$ | **Yes!**                |

7
### 5
Find an inverse of a modulo m for each of these pairs of relatively prime integers using the method followed in Example 2.
a) a = 4, m = 9
b) a = 19, m = 141
c) a = 55, m = 89
d) a = 89, m = 232
**answer:**

| **Step** | **Division Algorithm**       | **gcd Linear Combination** |
| -------- | ---------------------------- | -------------------------- |
| 1        | $9 = 2 \cdot 4 + \mathbf{1}$ | $1 = 9 - 2 \cdot 4$        |

a) 7

|**Step**|**Division Algorithm**|**gcd Linear Combination**|
|---|---|---|
|1|$141 = 7 \cdot 19 + \mathbf{8}$|$8 = 141 - 7 \cdot 19$|
|2|$19 = 2 \cdot 8 + \mathbf{3}$|$3 = 19 - 2 \cdot 8$|
|3|$8 = 2 \cdot 3 + \mathbf{2}$|$2 = 8 - 2 \cdot 3$|
|4|$3 = 1 \cdot 2 + \mathbf{1}$|$1 = 3 - 1 \cdot 2$|
b) 52 
c) 34
d) 73
### 9
Solve the congruence 4x ≡ 5 (mod 9) using the inverse of 4 modulo 9 found in part (a) of Exercise 5.
**answer:**
Inverse of $4$ Modulo $9$ = 7
$28x \equiv 35 \pmod 9$
$35 \equiv 8 \pmod 9$
$x \equiv 8 \pmod 9$
$x = 9k + 8$
8
### 11
Solve each of these congruences using the modular inverses found in parts (b), (c), and (d) of Exercise 5.
a) 19x ≡ 4 (mod 141)
b) 55x ≡ 34 (mod 89)
c) 89x ≡ 2 (mod 232)
**answer:**
a) 67
b) 88 
c) 146
### 21
Use the construction in the proof of the Chinese remainder theorem to find all solutions to the system of congruences x ≡ 1 (mod 2), x ≡ 2 (mod 3), x ≡ 3 (mod 5), and x ≡ 4 (mod 11).
**answer:**
$\mathbf{x = 330k + 323, \quad \text{where } k \text{ is any integer.}}$
### 27
Find all solutions, if any, to the system of congruences x ≡ 7 (mod 9), x ≡ 4 (mod 12), and x ≡ 16 (mod 21).
**answer:**
$\huge x = 252k + 16, \quad \text{for any integer } k$

### 33
Use Fermat’s little theorem to find 7121 mod 13.
**answer:**
7
## Chapter 4.5  
### 4
Use the double hashing procedure we have described
with p = 4969 to assign memory locations to files for employees
with social security numbers $k_1$ = 132489971,
$k_2$ = 509496993, $k_3$ = 546332190, $k_4$ = 034367980,
$k_5$ = 047900151, $k_6$ = 329938157, $k_7$ = 212228844,
$k_8$ = 325510778, $k_9$ = 353354519, $k_{10}$ = 053708912.
**answer:**
We compute as follows: $h(k_1)$ = 1524; $h(k_2)$ = 578; $h(k_3)$ = 578, which collides, $h(k_3, 1)$ = 2505; $h(k_4)$ = 2376; $h(k_5)$ = 3960; $h(k_6)$ = 1526; $h(k_7)$ = 2854; $h(k_8)$ = 1526, which collides, $h(k_8, 1)$ = 4927; h(k9) = 3960, which collides, $h(k_9, 1)$ = 1131; $h(k_10)$ = 3960, which collides, $h(k_10, 1)$ = 4702.
### 10
The middle-square method for generating pseudorandom numbers begins with an n-digit integer. This number is squared, initial zeros are appended to ensure that the result has 2n digits, and its middle n digits are used to form the next number in the sequence. This process is repeated to generate additional terms.
Explain why both 3792 and 2916 would be bad choices for the initial term of a sequence of four-digit pseudorandom numbers generated by the middle square method.
**answer:**
37922 = 14379264, the middle four digits are 3792, which is the number we started with. So this sequence is not random at all—it’s constant! Similarly, 29162 = 08503056, 50302 = 25300900, 30092 = 09054081, and 05402 = 00291600, this sequence is a repeating sequence with period 4.
### 15
The power generator is a method for generating pseudorandom numbers. To use the power generator, parameters $p$ and $d$ are specified, where $p$ is a prime, $d$ is a positive integer such that $p̸ \| d$, and a seed $x_0$ is specified. The pseudorandom numbers $x1, x2,…$ are generated using the recursive definition $\huge x_{n+1} = x^d_{n}\; mod\; p$.
**answer:**

### 17
Determine whether the check digit of the ISBN-10 for this textbook (the eighth edition of Discrete Mathematics and Its Applications) was computed correctly by the publisher.
**answer:**
### 19
The United States Postal Service (USPS) sells money orders identified by an 11-digit number $x_1x_2…x_{11}$. The first ten digits identify the money order; $x_11$ is a check digit that satisfies $\huge x_{11} = x_1 + x_2 +⋯+ x_{10}\; mod\; 9$.
Determine whether each of these numbers is a valid USPS money order identification number.
a) 74051489623 
b) 88382013445
c) 56152240784 
d) 66606631178
**answer:**
a) Not valid 
b) Valid
c) Valid 
d) Not valid
### 25
Determine whether each of the strings of 12 digits is a valid UPC code.
a) 036000291452 
b) 012345678903
c) 782421843014 
d) 726412175425
**answer:**
a) Yes
b) No 
c) Yes 
d) Yes
### 29
Some airline tickets have a 15-digit identification number $a_1a_2…a_{15}$, where $a_{15}$ is a check digit that equals $a_1a_2…a_{14}\; mod\; 7$.

**answer:**
a) Valid
b) Not valid 
c) Valid 
d) Valid

## Chapter 4.6  
### 3
Encrypt the message WATCH YOUR STEP by translating the letters into numbers, applying the given encryption function, and then translating the numbers back into letters.
a) $f (p) = (p + 14)\; mod\; 26$
b) $f (p) = (14_p + 21)\; mod\; 26$
c) $f (p) = (−7_p + 1)\; mod\; 26$
**answer:**
a) $\mathbf{KOHQVMCI FGHSD}$
b) $\mathbf{RVBXPTJP ZN B Z X}$
c) $\mathbf{DBYNEPHR M F Y Z A}$
### 4
Decrypt these messages that were encrypted using the Caesar cipher.
a) EOXH MHDQV
b) WHVW WRGDB
c) HDW GLP VXP
**answer:**
a) $\mathbf{MEET \ MONDAY}$
b) $\mathbf{TEST \ TODAY}$
c) $\mathbf{EAT \ DIM \ SUM}$
### 5
Decrypt these messages encrypted using the shift cipher $f (p) = (p + 10)\; mod\; 26$.
a) CEBBOXNOB XYG
b) LO WI PBSOXN
c) DSWO PYB PEX
**answer:**
a) $\mathbf{SURRENDER \ NOW}$
b) $\mathbf{BE \ MY \ FRIEND}$
c) $\mathbf{TIME \ FOR \ FUN}$
### 7
Suppose that when a string of English text is encrypted using a shift cipher $f (p) = (p + k)\; mod\; 26$, the resulting ciphertext is DY CVOOZ ZOBMRKXMO DY NBOKW.
What was the original plaintext string?
**answer:**
$\mathbf{TO \ SLEEP \ PERCHANCE \ TO \ DREAM}$
### 8
Suppose that the ciphertext DVE CFMV KF NFEUVI, REU KYRK ZJ KYV JVVU FW JTZVETV was produced by encrypting a plaintext message using a shift cipher.
What is the original plaintext?
**answer:**
$\mathbf{MEN \ LOVE \ TO \ WONDER, \ AND \ THAT \ IS \ THE \ SEED \ OF \ SCIENCE}$
