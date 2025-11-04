# Chapter 1.2

## 5
You are eligible to be President of the U.S.A. only if you are at least 35 years old, were born in the U.S.A., or at the time of your birth both of your parents were citizens, and you have lived at least 14 years in the country. 
Express your answer in terms of 
e: “You are eligible to be President of the U.S.A.,” 
a: “You are at least 35 years old,”
b: “You were born in the U.S.A.,” 
p: “At the time of your birth, both of your parents were citizens,” 
r: “You have lived at least 14 years in the U.S.A.”
**Answer**
e → (a∧(b∨p)∧r)

## 7
Express these system specifications using the propositions p: “The message is scanned for viruses” and q: “The message was sent from an unknown system” together with logical connectives (including negations).
a) “The message is scanned for viruses whenever the message was sent from an unknown system.”
b) “The message was sent from an unknown system but  it was not scanned for viruses.”
c) “It is necessary to scan the message for viruses whenever it was sent from an unknown system.”
d) “When a message is not sent from an unknown system it is not scanned for viruses.”
**Answer**
a) q→p 
b) q ∧ ¬p 
c) q→p 
d) ¬q→¬p


## 13
What Boolean search would you use to look for Web pages about beaches in New Jersey? What if you wanted to find Web pages about beaches on the isle of Jersey (in the English Channel)?
**Answer**
NEW AND JERSEY AND BEACHES, (JERSEY AND BEACHES) NOT NEW


## 17
Suppose that in Example 7, the inscriptions on Trunks 1, 2, and 3 are “The treasure is in Trunk 3,” “The treasure is in Trunk 1,” and “This trunk is empty.” For each of these statements, determine whether the Queen who never lies could state this, and if so, which trunk the treasure is in.
a) “All the inscriptions are false.”
b) “Exactly one of the inscriptions is true.”
c) “Exactly two of the inscriptions are true.”
d) “All three inscriptions are true.”
**Answer**
a) Queen cannot say this.
b) Queen can say this, but one cannot determine location of treasure. 
c) Queen can say this; treasure is in Trunk 1.
d) Queen cannot say this.


## 21
When three professors are seated in a restaurant, the hostess asks them: “Does everyone want coffee?” The first professor says “I do not know.” The second professor then says “I do not know.” Finally, the third professor says “No, not everyone wants coffee.” The hostess comes back and gives coffee to the professors who want it. How did she figure out who wanted coffee?
**Answer**
If the first professor did not want coffee, then he would know that the answer to the hostess’s question was “no.” Therefore the hostess and the remaining professors know that the first professor did want coffee. Similarly, the second professor must want coffee. When the third professor said “no,” the hostess knows that the third professor does not want coffee


## 38
Five friends have access to a chat room. Is it possible to determine who is chatting if the following information is known? Either Kevin or Heather, or both, are chatting. Either Randy or Vijay, but not both, are chatting. If Abby is chatting, so is Randy. Vijay and Kevin are either both chatting or neither is. If Heather is chatting, then so are Abby and Kevin. Explain your reasoning.
**Answer**
Using first initials:
¬K → H, R → ¬V , ¬R → V , A → R, V → K, K → V , H → A, H → K.
When H is true. It follows that A and K are true, and it follows that R and V are true. But R implies that V is false, resulting in a contradiction.  H must be false, and it follows that K and V are true, and R is false, as is A. This leads to a true value for each conditional. And the conclusion that Kevin and Vijay are chatting but Heather, Randy, and Abby are not.


## 44 
Find the output of each of these combinatorial circuits.
![[AcroRd32_99xEcmzTVr.png]]
**Answer**
a) p and q are negated and fed to the OR gate. Therefore the output is (¬p) ∨ (¬q) .
b) ¬(p ∨ ((¬p) ∧ q)))

## 47
Construct a combinatorial circuit using inverters, OR gates, and AND gates that produces the output ((¬p ∨ ¬r) ∧ ¬q) ∨ (¬p ∧ (q ∨ r)) from input bits p, q, and r.
**Answer**
![[AcroRd32_3IlRXZbWmr.png]]



# Chapter 1.3

## 5
Use a truth table to verify the distributive law 
p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r).
**Answer**

| p   | q   | r   | q ∨ r | p ∧ (q ∨ r) | p ∧ q | p ∧ r | (p ∧ q)∨(p ∧ r) |
| :---: | :---: | :---: | :-----: | :-----------: | :-----: | :-----: | :---------------: |
| T   | T   | T   | T     | T           | T     | T     | T               |
| T   | T   | F   | T     | T           | T     | F     | T               |
| T   | F   | T   | T     | T           | F     | T     | T               |
| T   | F   | F   | F     | F           | F     | F     | F               |
| F   | T   | T   | T     | F           | F     | F     | F               |
| F   | T   | F   | T     | F           | F     | F     | F               |
| F   | F   | T   | T     | F           | F     | F     | F               |
| F   | F   | F   | F     | F           | F     | F     | F               |


## 11
Show that each of these conditional statements is a tautology
by using truth tables.
a) (p ∧ q) → p 
b) p → (p ∨ q)
c) ¬p → (p → q) 
d) (p ∧ q) → (p → q)
e) ¬(p → q) → p 
f ) ¬(p → q) → ¬q
**Answer**
a)

| p   | q   | p ∧ q | (p ∧ q) → p |
| --- | --- | ----- | ----------- |
| T   | T   | T     | T           |
| T   | F   | F     | T           |
| F   | T   | F     | T           |
| F   | F   | F     | T           |

b)

| p   | q   | p ∨ q | p → (p ∨ q) |
| --- | --- | ----- | ----------- |
| T   | T   | T     | T           |
| T   | F   | T     | T           |
| F   | T   | T     | T           |
| F   | F   | F     | T           |

c)

| p   | q   | ¬p  | p → q | ¬p → (p → q) |
| :---: | :---: | :---: | :-----: | :---: |
| T   | T   | F   | T     | T            |
| T   | F   | F   | F     | T            |
| F   | T   | T   | T     | T            |
| F   | F   | T   | T     | T            |

d)

| p   | q   | p ∧ q | p → q | (p ∧ q) → (p → q) |
| :---: | :---: | :---: | :---: | :---: |
| T   | T   | T     | T     | T |
| T   | F   | F     | F     | T |
| F   | T   | F     | T     | T |
| F   | F   | F     | T     | T |

e)

| p   | q   | p → q | ¬(p → q) | ¬(p → q) → p |
| :---: | :---: | :---: | :---: | :---: |
| T   | T   | T     | F        | T            |
| T   | F   | F     | T        | T            |
| F   | T   | T     | F        | T            |
| F   | F   | T     | F        | T            |

f) 

| p   | q   | p → q | ¬(p → q) | ¬q  | ¬(p → q) → ¬q |
| --- | --- | ----- | -------- | --- | ------------- |
| T   | T   | T     | F        | F   | T             |
| T   | F   | F     | T        | T   | T             |
| F   | T   | T     | F        | F   | T             |
| F   | F   | T     | F        | T   | T             |

## 15
Show that each conditional statement in Exercise 11 is a tautology by applying a chain of logical identities as in Example 8. (Do not use truth tables.)
**Answer**
a) (p ∧ q) → p ≡ ¬(p ∧ q) ∨ p ≡ ¬p ∨ ¬q ∨ p ≡ (p ∨ ¬p) ∨ ¬q ≡ T ∨ ¬q ≡ T
b) p → (p ∨ q) ≡ ¬p ∨ (p ∨ q) ≡ (¬p ∨ p) ∨ q ≡ T ∨ q ≡ T
c) ¬p → (p → q) ≡ p∨ (p → q) ≡ p∨(¬p∨q) ≡ (p∨¬p)∨q ≡ T ∨ q ≡ T 
d) (p ∧ q) → (p → q) ≡ ¬(p ∧ q) ∨ (¬p ∨ q) ≡ ¬p∨¬q∨¬p∨q ≡ (¬p∨¬p)∨(¬q∨q) ≡ ¬p∨T ≡T 
e) ¬(p→q) → p ≡ (p → q)∨p ≡ ¬p∨q∨p ≡ (¬p∨p)∨q ≡ T∨q ≡ T
f) ¬(p → q) → ¬q ≡ (p → q)∨¬q ≡ ¬p∨q∨¬q ≡ ¬p∨T ≡ T


## 19
Determine whether (¬q ∧ (p → q)) → ¬p is a tautology.
**Answer**
It is a tautology.


## 23
Show that ¬p ↔ q and p ↔ ¬q are logically equivalent
**Answer**
The proposition ¬p ↔ q is true when ¬p and q have the same truth values, which means that p and q have different truth values.
Similarly, p ↔ ¬q is true in exactly the same cases.
Therefore, these two expressions are logically equivalent.


## 27
Show that (p → r) ∧ (q → r) and (p ∨ q) → r are logically equivalent.
**Answer**
For (p → r) ∧ (q → r) to be false, one of the two conditional statements must be false, which
happens exactly when r is false and at least one of p and q is true. But these are precisely the cases in which p∨q is true and r is false, which is precisely when (p∨q) → r is false. Because the two propositions are false in exactly the same situations, they are logically equivalent.


## 35
Show that (p → q) → r and p → (q → r) are not logically equivalent.
**Answer**
These are not logically equivalent because when p, q, and r are all false, (p → q) → r is false, but p → (q → r) is true.


## 65
Determine whether each of these compound propositions is satisfiable.
a) (p ∨ ¬q) ∧ (¬p ∨ q) ∧ (¬p ∨ ¬q)
b) (p → q) ∧ (p → ¬q) ∧ (¬p → q) ∧ (¬p → ¬q)
c) (p ↔ q) ∧ (¬p ↔ q)
**Answer**
a) Satisfiable 
b) Not satisfiable 
c) Not satisfiable



