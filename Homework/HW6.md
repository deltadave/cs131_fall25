Oct 26
# HW 6

### Chapter 3.1  
#### 3
Devise an algorithm that finds the sum of all the integers in a list.
**Answer:**
sum := a
for i : = 2 to n
  sum := sum + $\huge a_i$
#### 7
Describe an algorithm that takes as input a list of n integers and finds the location of the last even integer in the list or returns 0 if there are no even integers in the list.
**Answer:**
k := 0
for i := 1 to n
  if a[i] is even then k := i
#### 9
A palindrome is a string that reads the same forward and backward. Describe an algorithm for determining whether a string of n characters is a palindrome.
**Answer:**
for i := 1 to ⌊n∕2⌋
  if a[i] ≠ a[n+1−i] then answer := false
#### 11
Describe an algorithm that interchanges the values of the variables x and y, using only assignments. What is the minimum number of assignment statements needed to do this?
**Answer:**
x := temp
temp := y
y := x
#### 23
Describe an algorithm that determines whether a function from a finite set of integers to another finite set of integers is onto.
**Answer:**
for i := 1 to m
hit(b[i]) := 0
count := 0
for j := 1 to n
  if hit( f (a[j])) = 0 then
	hit( f (a[j])) := 1
	count := count + 1
if count = m then return true else return false
#### 27
The ternary search algorithm locates an element in a list of increasing integers by successively splitting the list into three sublists of equal (or as close to equal as possible) size, and restricting the search to the appropriate piece. Specify the steps of this algorithm.
**Answer:**
i := 1
j := n
while i < j − 1
  l := ⌊(i + j)∕3⌋
  u := ⌊2(i + j)∕3⌋
  if x > au then i := u + 1
  else if x > al then
	i := l + 1
	j := u
 else j := l
if x = ai then location := i
else if x = aj then location := j
else location := 0
return location {0 if not found}
#### 39
Adapt the bubble sort algorithm so that it stops when no interchanges are required. Express this more efficient version of the algorithm in pseudocode.
**Answer:**
i : = 1; done : = false
while i < n and done = false
  done : = true
  for j : = 1 to n − i
	if aj > aj+1 then
	  interchange aj and aj+1
	  done : = false
i : = i + 1
#### 41
3, 1, 5, 7, 4, showing the lists obtained at each step.
Use the insertion sort to sort the list in Exercise 37, showing the lists obtained at each step
**Answer:**
1,3,5,7,4
1,3,5,7,4
1,3,5,7,4
1,3,5,7,4
1,3,4,5,7

#### 61
Use Algorithm 7 to schedule the largest number of talks in a lecture hall from a proposed set of talks, if the starting and ending times of the talks are
9:00 A.M. and 9:45 A.M.;
9:30 A.M. and 10:00 A.M.; 9:50 A.M. and 10:15 A.M.;
10:00 A.M. and 10:30 A.M.; 10:10 A.M. and 10:25 A.M.;
10:30 A.M. and 10:55 A.M.; 10:15 A.M. and 10:45 A.M.;
10:30 A.M. and 11:00 A.M.; 10:45 A.M. and 11:30 A.M.;
10:55 A.M. and 11:25 A.M.; 11:00 A.M. and 11:15 A.M.
**Answer:**
9:00–9:45
9:50–10:15
10:15–10:45
11:00–11:15

### Chapter 3.2  
#### 3
Use the definition of “f (x) is O(g(x))” to show that $\huge x^4 + 9x^3 + 4x + 7$ is $O(x^4)$.
**Answer:**
$\huge x^4 + 9x^3 + 4x + 7 ≤ 4x4$ for all $\huge x > 9$;
 $\huge C = 4, k = 9$
#### 5
Show that $\huge (x_2 + 1)∕(x + 1)$ is $O(x)$.
**Answer:**
$\huge \frac{x^2+1}{x+1} = \frac{x−1+2}{x+1} < x$ for all $\huge x > 1$
$\huge C = 1, k = 1$
#### 15
Explain what it means for a function to be O(1).
**Answer:**
Constant time for an operation.
#### 18
Let k be a positive integer. Show that $\huge 1^k + 2^k +⋯+ n^k$ is $\huge O(n^{k+1})$.
**Answer:**
$\huge |f(x)| ≤ C|x|$ for all $\huge x > k$ , where C and k are particular constants. Let
$\huge k′$ be the larger of k and 1. Then since $\huge |x| ≤ |x2|$ for all $\huge x > 1$, we have $\huge |f(x)| ≤ C|x2|$ for all $\huge x > k′$ ,
#### 20
Determine whether each of the functions $\huge log(n + 1)$ and $\huge log(n^2 + 1)$ is $O(log\ n)$.
**Answer:**
They both are. For the first we have $\huge log(n + 1) < log(2n) = log n + log 2 < 2 log n$ for $\huge n > 2$. For the second one we have $\huge log(n^2 + 1) < log(2n^2) = 2 log n + log 2 < 3 log n$ for $\huge n > 2$.
#### 21
Arrange the functions $\huge \sqrt{n}, 1000 log\ n, n\ log\ n, 2n!, 2^n, 3^n$, and $\huge n^2∕1,000,000$ in a list so that each function is big-O of the next function.
**Answer:**
$\huge 1000 log n$
$\huge n$
$\huge n\; log\; n$
$\huge n^2∕1,000,000$
$\huge 2^n$
$\huge 3^n$
$\huge 2n!$
#### 27
Give a big-O estimate for each of these functions. For the function g in your estimate that f (x) is O(g(x)), use a simple function g of the smallest order.
a) $\huge n\ log(n^2 + 1) + n^2 log\ n$
b) $\huge (n log\ n + 1)^2 + (log n + 1)(n^2 + 1)$
c) $\huge n^{2^n} + n^{n^2}$
**Answer:**
a) $\huge O(n^2\; log\; n)$ 
b) $\huge O(n^2(log\; n)^2)$ 
c) $\huge O(n^{2^n})$
#### 29
For each function in Exercise 2, determine whether that function is Ω(x2) and whether it is Θ(x2).
a) $\huge f (x) = 17x + 11$
b) $\huge f (x) = x^2 + 1000$
c) $\huge f(x) = x log\ x$ 
d) $\huge f (x) = \frac{x^4}{2}$
e) $\huge f(x) = 2^x$
f ) $\huge f(x) = ⌊x⌋ ⋅ ⌈x⌉$
**Answer:**
a) Neither Θ(x2) nor Ω(x2) 
b) Θ(x2) and Ω(x2) 
c) Neither Θ(x2) nor Ω(x2) 
d) Ω(x2), but not Θ(x2) 
e) Ω(x2), but not Θ(x2) 
f) Ω(x2) and Θ(x2)
#### 45
If $\huge f_1(x)$ and $\huge f_2(x)$ are functions from the set of positive integers to the set of positive real numbers and $\huge f_1(x)$ and $\huge f_2(x)$ are both $\huge Θ(g(x))$, is $\huge (f_1 − f_2)(x)$ also $\huge Θ(g(x))$? Either prove that it is or give a counterexample.
**Answer:**
This is false. Let $\huge f1 = x2+2x, f2(x) = x2+x$, and $\huge g(x) = x2$. Then $\huge f_1(x)$ and $\huge f_2(x)$ are both $\huge O(g(x))$, but $\huge ( f_1−f_2)(x)$ is not.
#### 54
Show that $\huge x^5y^3 + x^4y^4 + x^3y^5$ is $\huge Ω(x^3y^3)$.
**Answer:**
For all values of x and y greater than 1, each term is greater than $\huge x^3y^3$ , so the entire expression is greater than $x^3y^3$ .
###  Chapter 3.3  
#### 2
Give a big-O estimate for the number additions used in this segment of an algorithm.
```pcode
t := 0
for i := 1 to n
  for j := 1 to n
    t := t + i + j
```
**Answer:**
$\huge O(n^2)$

#### 7
Suppose that an element is known to be among the first four elements in a list of 32 elements. Would a linear search or a binary search locate this element more rapidly?
**Answer:**
Linear
#### 9
Give a big-O estimate for the number of comparisons used by the algorithm that determines the number of 1s in a bit string by examining each bit of the string to determine whether it is a 1 bit (see Exercise 25 of Section 3.1).
**Answer:**
$\huge O(n)$
#### 11
a) Suppose we have n subsets $\huge S_1, S_2,…, S_n$ of the set {1, 2,…, n}. Express a brute-force algorithm that determines whether there is a disjoint pair of these subsets.
\[Hint: The algorithm should loop through the subsets; for each subset $\huge S_i$, it should then loop through all other subsets; and for each of these other subsets $\huge S_j$, it should loop through all elements k in $\huge S_i$ to determine whether k also belongs to $\huge S_j$.]
b) Give a big-O estimate for the number of times the algorithm needs to determine whether an integer is in one of the subsets.
**Answer:**
a) 
``` pcode
procedure disjointpair(S1, S2,…, Sn :
       subsets of {1, 2,…, n})
answer := false
for i := 1 to n
    for j := i + 1 to n
        disjoint := true
    for k := 1 to n
      if k ∈ Si and k ∈ Sj then disjoint := false
    if disjoint then answer := true
return answer
```

b) $\huge O(n3)$
#### 15
What is the largest n for which one can solve within one second a problem using an algorithm that requires f (n) bit operations, where each bit operation is carried out in 10−9 seconds, with these functions f (n)?
a) $\huge log\ n$ 
b) $\huge n$ 
c) $\huge n log\ n$
d) $\huge n^2$ 
e) $\huge 2^n$ 
f ) $\huge n!$
**Answer:**
a) $\huge 2^{10^9} ≈10^{3 × 10^8}$
b) $\huge 10^9$ 
c) $\huge 3.96 × 10^7$
d) $\huge 3.16 × 10^4$ 
e) 29 
f) 12
#### 17
What is the largest n for which one can solve within a minute using an algorithm that requires f (n) bit operations, where each bit operation is carried out in 10−12 seconds, with these functions f (n)?
a) $\huge log\ log\ n$ 
b) $\huge log\ n$ 
c) $\huge (log\ n)^2$
d) $\huge 1,000,000n$ 
e) $\huge n^2$ 
f ) $\huge 2^n$
g) $\huge 2^{n^2}$
**Answer:**
a) $\huge 2^{2^{60⋅10^12}}$
b) $\huge 2^{60⋅10^{12}}$
c) $\huge ⌊2^{\sqrt{60⋅10^6}}⌋ ≈ 2 × 10^{2331768}$ 
d) 60,000,000 
e) 7,745,966
f) 45 
g) 6
#### 19
How much time does an algorithm using 250 operations need if each operation takes these amounts of time?
a) $\huge 10^{−6} s$ 
b) $\huge 10^{−9} s$
c) $\huge 10^{−12} s$
**Answer:**
a) 36 years 
b) 13 days 
c) 19 minutes
#### 31
Analyze the worst-case time complexity of the algorithm you devised in Exercise 35 of Section 3.1 for finding the first term of a sequence less than the immediately preceding term.
**Answer:**
$\huge O(n)$
#### 35
Determine a big-O estimate for the worst-case complexity in terms of number of comparisons used and the number of terms swapped by the binary insertion sort described in the preamble to Exercise 49 in Section 3.1.
**Answer:**
$\huge O(log\; n)$ comparisons; $\huge O(n^2)$ swaps
#### 43
Describe how the number of comparisons used in the worst case changes when these algorithms are used to search for an element of a list when the size of the list doubles from n to 2n, where n is a positive integer.
a) linear search 
b) binary search
**Answer:**
a) doubles 
b) increases by 1