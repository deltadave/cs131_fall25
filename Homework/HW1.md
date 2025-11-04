
# Chapter 1.1
## 7 
What is the negation of each of these propositions?
a) Steve has more than 100 GB free disk space on his
laptop.
**Answer:** 
Steve has less than 100GB of free space on his laptop
or
Steve does not have more than 100GB of free space on his laptop

b) Zach blocks e-mails and texts from Jennifer.
**Answer:**
Zach does not block emails from Jennifer or Zach does not block texts from Jennifer

c) 7 ⋅ 11 ⋅ 13 = 999.
**Answer:**
$7 \cdot 11 \cdot 13 \neq 999$

d) Diane rode her bicycle 100 miles on Sunday.
**Answer:**
Diane did not ride her bicycle 100 miles on Sunday.
## 15
Let p and q be the propositions
	p: You drive over 65 miles per hour.
	q: You get a speeding ticket.
Write these propositions using p and q and logical connectives (including negations).
a) You do not drive over 65 miles per hour.
**Answer:**
$\neg$p

b) You drive over 65 miles per hour, but you do not get a speeding ticket.
**Answer:**
p $\wedge$$\neg$q

c) You will get a speeding ticket if you drive over 65 miles per hour.
**Answer:**
p$\longrightarrow$q

d) If you do not drive over 65 miles per hour, then you will not get a speeding ticket.
**Answer:**
$\neg$p$\longrightarrow \neg$q

e) Driving over 65 miles per hour is sufficient for getting a speeding ticket.
**Answer:**
p$\longrightarrow$q

f ) You get a speeding ticket, but you do not drive over 65 miles per hour.
**Answer:**
q$\wedge \neg$p

g) Whenever you get a speeding ticket, you are driving over 65 miles per hour.
**Answer:**
q$\longrightarrow$p
## 19
Determine whether each of these conditional statements is true or false.
a) If 1 + 1 = 2, then 2 + 2 = 5.
**Answer:** F

b) If 1 + 1 = 3, then 2 + 2 = 4.
**Answer:** T

c) If 1 + 1 = 3, then 2 + 2 = 5.
**Answer:** T

d) If monkeys can fly, then 1 + 1 = 3.
**Answer:** T

## 23
For each of these sentences, state what the sentence means if the logical connective or is an inclusive or (that is, a disjunction) versus an exclusive or. Which of these meanings of or do you think is intended?
a) To take discrete mathematics, you must have taken calculus or a course in computer science.
**Answer:**
$\vee$  
| p   | q   | p$\vee$q |
| --- | --- | -------- |
| T   | T   | T        |
$\oplus$

| p   | q   | p$\oplus$q |
| --- | --- | ---------- |
| T   | T   | F          |
OR: It is allowed to take discrete mathematics if you have taken calculus or computer science, or both. 
XOR: It is allowable to take discrete mathematics if you have had calculus or computer science, but not if you have had both. Most likely the inclusive or is intended. 

b) When you buy a new car from Acme Motor Company, you get $2000 back in cash or a 2% car loan.
**Answer:**
$\vee$ 
| p   | q   | p$\vee$q |
|     |     |      |


$\oplus$
| p   | q   | p$\oplus$q |
| --- | --- | ---------- |
|     |     |            |

Inclusive or: You can take the rebate, or you can get a low-interest loan, or you can get both the rebate and a low-interest loan. 
Exclusive or: You can take the rebate, or you can get a low-interest loan, but you cannot get both the rebate and a low-interest loan. Most likely the exclusive or is
intended. 

c) Dinner for two includes two items from column A or three items from column B.
**Answer:**
$\vee$ 
| p   | q   | p$\vee$q |
| --- | --- | -------- |
|     |     |          |

$\oplus$
| p   | q   | p$\oplus$q |
| --- | --- | ---------- |
|     |     |            |

Inclusive or: You can order two items from column A and none from column B, or three items from column B and none from column A, or five items including two from column A and three from column B. 
Exclusive or: You can order two items from column A or three items from column B, but not both. Almost certainly the exclusive or is intended.

d) School is closed if more than two feet of snow falls or if the wind chill is below −100 ◦F.
**Answer:**
$\vee$ 
| p   | q   | p$\vee$q |
| --- | --- | -------- |
|     |     |          |

$\oplus$
| p   | q   | p$\oplus$q |
| --- | --- | ---------- |
|     |     |            |
Inclusive or: More than 2 feet of snow or windchill below −100 ◦F, or both, will close school. Exclusive or: More than 2 feet of snow or windchill below −100 ◦F, but not both, will close school. Certainly the inclusive or is intended.

## 33
Construct a truth table for each of these compound propositions.
a) p ∧ ¬p 
**Answer:**

b) p ∨ ¬p
**Answer:**

c) (p ∨ ¬q) → q 
**Answer:**

d) (p ∨ q) → (p ∧ q)
**Answer:**

e) (p → q) ↔ (¬q → ¬p)
**Answer:**

f ) (p → q) → (q → p)
**Answer:**
a) p ¬p p∧¬p
T F F
F T F

b) p ¬p p∨¬p
T F T
F T T
c)p q ¬q p∨¬q ( p∨¬q) → q
T T F T T
T F T T F
F T F F T
F F T T F

p q p ∨ q p ∧ q ( p ∨ q) → ( p ∧ q)
T T T T T
T F T F F
F T T F F
F F F F T
e) ( p → q) ↔
p q p → q ¬q ¬p ¬q → ¬p (¬q → ¬p)
T T T F F T T
T F F T F F T
F T T F T T T
F F T T T T T
f) ( p → q) →
p q p → q q → p (q → p)
T T T T T
T F F T T
F T T F F
F F T T T
## 37
Construct a truth table for each of these compound propositions.
a) p → ¬q 
**Answer:**

b) ¬p ↔ q
**Answer:**

c) (p → q) ∨ (¬p → q) 
**Answer:**

d) (p → q) ∧ (¬p → q)
**Answer:**

e) (p ↔ q) ∨ (¬p ↔ q)
**Answer:**

f ) (¬p ↔ ¬q) ↔ (p ↔ q)
**Answer:**


( p → q)∨ ( p → q)∧ ( p ↔ q)∨ (¬p ↔ ¬q) ↔
p q p → ¬q ¬p ↔ q (¬p → q) (¬p → q) (¬p ↔ q) ( p ↔ q)
T T F F T T T T
T F T T T F T T
F T T T T T T T
F F T F T F T T

## 41
Construct a truth table for (p ↔ q) ↔ (r ↔ s).
**Answer:**

(p ↔ q) ↔
p q r s p ↔ q r ↔ s (r ↔ s)
T T T T T T T
T T T F T F F
T T F T T F F
T T F F T T T
T F T T F T F
T F T F F F T
T F F T F F T
T F F F F T F
F T T T F T F
F T T F F F T
F T F T F F T
F T F F F T F
F F T T T T T
F F T F T F F
F F F T T F F
F F F F T T T

## 47
Find the bitwise OR, bitwise AND, and bitwise XOR of each of these pairs of bit strings.
a) 101 1110, 010 0001
**Answer:**
		101 1110
		010 0001
		`_______`
		
$\wedge$               

v

$\oplus$


b) 1111 0000, 1010 1010
**Answer:**
		1111 0000
		1010 1010
		`________`
$\wedge$

v

$\oplus$

c) 00 0111 0001, 10 0100 1000
**Answer:**
		00 0111 0001
		10 0100 1000
		`___________`
$\wedge$

v

$\oplus$

d) 11 1111 1111, 00 0000 0000
**Answer:**
		11 1111 1111
		00 0000 0000
		`___________`
$\wedge$

v

$\oplus$

a) 
Bitwise OR is 111 1111; 
bitwise AND is 000 0000;
bitwise XOR is 111 1111. 
b) 
Bitwise OR is 1111 1010; 
bitwise AND is 1010 0000; 
bitwise XOR is 0101 1010.
c) 
Bitwise OR is 10 0111 1001;
bitwise AND is 00 0100 0000;
bitwise XOR is 10 0011 1001. 
d)
Bitwise OR is 11 1111 1111;
bitwise AND is 00 0000 0000;
bitwise XOR is 11 1111 1111.