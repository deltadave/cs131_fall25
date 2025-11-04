
# Chapter 1.4  
## 5
Let P(x) be the statement “x spends more than five hours every weekday in class,” where the domain for x consists of all students. Express each of these quantifications in English.
a) ∃xP(x) 
b) ∀xP(x)
c) ∃x ¬P(x) 
d) ∀x ¬P(x)

**Answer:**
a) There is a student who spends more than 5 hours every weekday in class. 
b) Every student spends more than 5 hours every weekday in class. 
c) There is a student who does not spend more than 5 hours every weekday in class. 
d) No student spends more than 5 hours every weekday in class.
## 6
Let N(x) be the statement “x has visited North Dakota,” where the domain consists of the students in your school.
Express each of these quantifications in English.
a) ∃xN(x) 
b) ∀xN(x) 
c) ¬∃xN(x)
d) ∃x¬N(x) 
e) ¬∀xN(x) 
f ) ∀x¬N(x)
**Answer:**
a) Some student in the school has visited North Dakota.
b) all students in the school have visited North Dakota.
c) No student in the school has visited North Dakota.
d) Some student in the school has not visited North Dakota.
e) Not all students in the school have visited North Dakota.
f) No student has visited North Dakota.
## 14
Determine the truth value of each of these statements if the domain consists of all real numbers.
a) ∃x(x3 = −1) 
b) ∃x(x4 < x2)
c) ∀x((−x)2 = x2) 
d) ∀x(2x > x)
**Answer:**
a) Since (−1)$^3$ = −1, this is true.
b) Since ( 1/2)$^4$ < (1/2)$^2$ this is true
c) Since (−x)$^2$ = ((−1)x)$^2$ = (−1)$^2$x$^2$ = x$^2$ , we know that ∀x((−x)$^2$ = x$^2$) is true.
d) Twice a positive number is larger than the number, but this inequality is not true for negative numbers or 0. Therefore ∀x(2x > x) is false.
## 19
Suppose that the domain of the propositional function
P(x) consists of the integers 1, 2, 3, 4, and 5. Express
these statements without using quantifiers, instead using
only negations, disjunctions, and conjunctions.
a) ∃xP(x) 
b) ∀xP(x)
c) ¬∃xP(x) 
d) ¬∀xP(x)
e) ∀x((x ≠ 3) → P(x)) ∨ ∃x¬P(x)
**Answer:**
a) P(1) ∨ P(2) ∨ P(3) ∨ P(4) ∨ P(5)
b) P(1) ∧ P(2) ∧ P(3) ∧ P(4) ∧ P(5) 
c) ¬(P(1) ∨ P(2) ∨ P(3) ∨P(4) ∨P(5)) 
d) ¬(P(1) ∧ P(2) ∧ P(3) ∧ P(4) ∧ P(5))
e) (P(1)∧P(2) ∧ P(4) ∧ P(5)) ∨ (¬P(1) ∨ ¬P(2) ∨ ¬P(3) ∨ ¬P(4) ∨ ¬P(5))
## 23
Translate in two ways each of these statements into logical expressions using predicates,  quantifiers, and logical connectives. First, let the domain consist of the students in your class and second, let it consist of all people.
a) Someone in your class can speak Hindi.
b) Everyone in your class is friendly.
c) There is a person in your class who was not born in California.
d) A student in your class has been in a movie.
e) No student in your class has taken a course in logic programming.
**Answer:**
Let C(x) be the propositional function “x is in your class.” 
a) ∃xH(x) and ∃x(C(x) ∧ H(x)), where H(x) is “x can speak Hindi” 
b) ∀xF(x) and ∀x(C(x) → F(x)), where F(x) is “x is friendly” 
c) ∃x¬B(x) and ∃x(C(x)∧¬B(x)), where B(x) is “x was born in California”
d) ∃xM(x) and ∃x(C(x) ∧M(x)), where M(x) is “x has been in a movie” 
e) ∀x¬L(x) and ∀x(C(x) → ¬L(x)), where L(x) is “x has taken a course in logic programming”

## 25
Translate each of these statements into logical expressions using predicates, quantifiers, and logical connectives.
a) No one is perfect.
b) Not everyone is perfect.
c) All your friends are perfect.
d) At least one of your friends is perfect.
e) Everyone is your friend and is perfect.
f ) Not everybody is your friend or someone is not perfect.
**Answer:**
Let P(x) be “x is perfect”; let F(x) be “x is your friend”; and let the domain be all people. 
a) ∀x ¬P(x) 
b) ¬∀x P(x) 
c) ∀x(F(x) → P(x))
d) ∃x(F(x)∧P(x)) 
e) ∀x(F(x)∧P(x)) or (∀xF(x))∧(∀xP(x))
f) (¬∀xF(x))∨(∃x ¬P(x))
## 41
Translate these specifications into English, where 
F(p) is “Printer p is out of service,” 
B(p) is “Printer p is busy,”
L(j) is “Print job j is lost,” and 
Q(j) is “Print job j is queued.”
a) ∃p(F(p) ∧ B(p)) → ∃jL(j)
b) ∀pB(p) → ∃jQ(j)
c) ∃j(Q(j) ∧ L(j)) → ∃pF(p)
d) (∀pB(p) ∧ ∀jQ(j)) → ∃jL(j)
**Answer:**
a) If there is a printer that is both out of service and busy, then some job has been lost.
b) If every printer is busy, then there is a job in the queue.
c) If there is a job that is both queued and lost, then some printer is out of service. 
d) If every printer is busy and every job is queued, then some job is lost.

## 53
Show that ∃xP(x) ∧ ∃xQ(x) and ∃x(P(x) ∧ Q(x)) are not logically equivalent.
**Answer:**
To show these are not logically equivalent, let P(x) be the statement “x is positive,” and let Q(x) be the statement “x is negative” with domain the set of integers. Then ∃x P(x) ∧ ∃x Q(x) is true, but
∃x(P(x) ∧ Q(x)) is false.


 
# Chapter 1.5

## 5
Let W(x, y) mean that student x has visited website y, where the domain for x consists of all students in your school and the domain for y consists of all websites. Express each of these statements by a simple English sentence.
a) W(Sarah Smith, www.att.com)
b) ∃xW(x, www.imdb.org)
c) ∃yW(Jos´e Orez, y)
d) ∃y(W(Ashok Puri, y) ∧W(Cindy Yoon, y))
e) ∃y∀z(y ≠ (David Belcher) ∧ (W(David Belcher, z)→ W(y,z)))
f ) ∃x∃y∀z((x ≠ y) ∧ (W(x, z) ↔ W(y, z)))
**Answer:**
a) Sarah Smith has visited www.att.com. 
b) At least one person has visited www.imdb.org. 
c) Jose Orez has visited at least one website.
d) There is a website that both Ashok Puri and Cindy Yoon have visited. 
e) There is a person besides David Belcher who has visited all the websites that David Belcher has visited.
f) There are two different people who have visited exactly the same websites.

## 7
Let T(x, y) mean that student x likes cuisine y, where the domain for x consists of all students at your school and the domain for y consists of all cuisines. Express each of these statements by a simple English sentence.
a) ¬T(Abdallah Hussein, Japanese)
b) ∃xT(x, Korean) ∧ ∀xT(x, Mexican)
c) ∃y(T(Monique Arsenault, y) ∨ T(Jay Johnson, y))
d) ∀x∀z∃y((x ≠ z) → ¬(T(x, y) ∧ T(z, y)))
e) ∃x∃z∀y(T(x, y) ↔ T(z, y))
f ) ∀x∀z∃y(T(x, y) ↔ T(z, y))
**Answer:**
a) Abdallah Hussein does not like Japanese cuisine. 
b) Some student at your school likes Korean cuisine, and everyone at your school likes Mexican cuisine.
c) There is some cuisine that either Monique Arsenault or Jay Johnson likes. 
d) For every pair of distinct students at your school, there is some cuisine that at least one them does not like. 
e) There are two students at your school who like exactly the same set of cuisines. 
f) For every pair of students at your school, there is some cuisine about which they have the same opinion (either they both like it or they both do not like it).
## 9
Let L(x, y) be the statement “x loves y,” where the domain for both x and y consists of all people in the world. Use quantifiers to express each of these statements.
a) Everybody loves Jerry.
b) Everybody loves somebody.
c) There is somebody whom everybody loves.
d) Nobody loves everybody.
e) There is somebody whom Lydia does not love.
f ) There is somebody whom no one loves.
g) There is exactly one person whom everybody loves.
h) There are exactly two people whom Lynn loves.
i) Everyone loves himself or herself.
j) There is someone who loves no one besides himself or herself.
**Answer:**
a) ∀xL(x, Jerry) 
b) ∀x∃yL(x, y) 
c) ∃y∀xL(x, y)
d) ∀x∃y¬L(x, y) 
e) ∃x¬L(Lydia, x) 
f) ∃x∀y¬L(y, x)
g) ∃x(∀yL(y, x) ∧ ∀z((∀wL(w, z)) → z = x)) 
h) ∃x∃y(x ≠ y∧L(Lynn, x) ∧ L(Lynn, y)∧∀z(L(Lynn, z) → (z = x ∨ z=y)))
i) ∀xL(x, x) 
j) ∃x ∀ y (L(x, y) ↔ x = y)

## 15
Use quantifiers and predicates with more than one variable to express these statements.
a) Every computer science student needs a course in discrete mathematics.
b) There is a student in this class who owns a personal computer.
c) Every student in this class has taken at least one computer science course.
d) There is a student in this class who has taken at least one course in computer science.
e) Every student in this class has been in every building on campus.
f ) There is a student in this class who has been in every room of at least one building on campus.
g) Every student in this class has been in at least one room of every building on campus.
**Answer:**
a) ∀xP(x), where P(x) is “x needs a course in discrete mathematics” and the domain consists of all computer science students 
b) ∃xP(x), where P(x) is “x owns a personal computer” and the domain consists of all students in this class 
c) ∀x∃yP(x, y), where P(x, y) is “x has taken y,” the domain for x consists of all students in this class, and the domain for y consists of all computer science classes 
d) ∃x∃yP(x, y), where P(x, y) and domains are the same as in part (c) 
e) ∀x∀yP(x, y), where P(x, y) is “x has been in y,” the domain for x consists of all students in this class, and the domain for y consists of all buildings on campus 
f) ∃x∃y∀z(P(z, y) → Q(x, z)), where P(z, y) is “z is in y” and Q(x, z) is “x has been in z”; the domain for x consists of all students in the class, the domain for y consists of all buildings on campus, and the domain of z consists of all rooms. 
g) ∀x∀y∃z(P(z, y) ∧ Q(x, z)), with same environment as in part (f)

## 25
Translate each of these nested quantifications into an English statement that expresses a mathematical fact. The domain in each case consists of all real numbers.
a) ∃x∀y(xy = y)
b) ∀x∀y(((x < 0) ∧ (y < 0)) → (xy > 0))
c) ∃x∃y((x2 > y) ∧ (x < y))
d) ∀x∀y∃z(x + y = z)
**Answer:**
a) There is a multiplicative identity for the real numbers. 
b) The product of two negative real numbers is always a positive real number. 
c) There exist real numbers x and y such that x2 exceeds y but x is less than y. 
d) The real numbers are closed under the operation of addition.

## 27
Determine the truth value of each of these statements if the domain for all variables consists of all integers.
a) ∀n∃m(n2 < m) 
b) ∃n∀m(n < m2)
c) ∀n∃m(n + m = 0) 
d) ∃n∀m(nm = m)
e) ∃n∃m(n2 + m2 = 5) 
f ) ∃n∃m(n2 + m2 = 6)
g) ∃n∃m(n + m = 4 ∧ n − m = 1)
h) ∃n∃m(n + m = 4 ∧ n − m = 2)
i) ∀n∀m∃p(p = (m + n)∕2)
**Answer:**
a) True 
b) True 
c) True 
d) True 
e) True 
f) False 
g) False 
h) True 
i) False

## 31
Express the negations of each of these statements so that
all negation symbols immediately precede predicates.
a) ∀x∃y∀zT(x, y, z)
b) ∀x∃yP(x, y) ∨ ∀x∃yQ(x, y)
c) ∀x∃y(P(x, y) ∧ ∃zR(x, y, z))
d) ∀x∃y(P(x, y) → Q(x, y))
**Answer:**
a) ∃x∀y∃z ¬T(x, y, z) 
b) ∃x∀y¬P(x, y) ∧ ∃x∀y ¬ Q(x, y) 
c) ∃x∀y(¬P(x, y) ∨ ∀z ¬R(x, y, z)) 
d) ∃x∀y(P(x, y) ∧ ¬Q(x, y))

## 33
Rewrite each of these statements so that negations appear only within predicates (that is, so that no negation is outside a quantifier or an expression involving logical connectives).
a) ¬∀x∀yP(x, y) 
b) ¬∀y∃xP(x, y)
c) ¬∀y∀x(P(x, y) ∨ Q(x, y))
d) ¬(∃x∃y¬P(x, y) ∧ ∀x∀yQ(x, y))
e) ¬∀x(∃y∀zP(x, y, z) ∧ ∃z∀yP(x, y, z))
**Answer:**
a) ∃x∃y¬P(x, y) 
b) ∃y∀x¬P(x, y) 
c) ∃y∃x(¬P(x, y) ∧ ¬Q(x, y)) 
d) (∀x∀yP(x, y)) ∨ (∃x∃y¬Q(x, y))
e) ∃x(∀y∃z¬P(x, y, z) ∨ ∀z∃y¬P(x, y, z))


# Chapter 1.6

## 3
What rule of inference is used in each of these arguments?
a) Alice is a mathematics major. Therefore, Alice is either a mathematics major or a computer science major.
b) Jerry is a mathematics major and a computer science major. Therefore, Jerry is a mathematics major.
c) If it is rainy, then the pool will be closed. It is rainy. Therefore, the pool is closed.
d) If it snows today, the university will close. The university is not closed today. Therefore, it did not snow today.
e) If I go swimming, then I will stay in the sun too long. If I stay in the sun too long, then I will sunburn. Therefore, if I go swimming, then I will sunburn.
**Answer:**
a) Addition 
b) Simplification
c) Modus ponens 
d) Modus tollens 
e) Hypothetical syllogism
## 7
What rules of inference are used in this famous argument?
“All men are mortal. Socrates is a man. Therefore, Socrates is mortal.”
**Answer:**
Universal instantiation is used to conclude that “If Socrates is a man, then Socrates is mortal.” Modus ponens is then used to conclude that Socrates is mortal.
## 9
For each of these collections of premises, what relevant conclusion or conclusions can be drawn? Explain the rules of inference used to obtain each conclusion from the premises.
a) “If I take the day off, it either rains or snows.” “I took Tuesday off or I took Thursday off.” “It was sunny on Tuesday.” “It did not snow on Thursday.”
b) “If I eat spicy foods, then I have strange dreams.” “I have strange dreams if there is thunder while I sleep.” “I did not have strange dreams.”
c) “I am either clever or lucky.” “I am not lucky.” “If I am lucky, then I will win the lottery.”
d) “Every computer science major has a personal computer.” “Ralph does not have a personal computer.” “Ann has a personal computer.”
e) “What is good for corporations is good for the United States.” “What is good for the United States is good for you.” “What is good for corporations is for you to buy lots of stuff.”
f ) “All rodents gnaw their food.” “Mice are rodents.” “Rabbits do not gnaw their food.” “Bats are not rodents.”
**Answer:**
a) Valid conclusions are “I did not take Tuesday off,” “I took Thursday off,” and “It rained on Thursday.” 
b) “I did not eat spicy foods and it did not thunder” is a valid conclusion. 
c) “I am clever” is a valid conclusion. 
d) “Ralph is not a CS major” is a valid conclusion.
e) “That you buy lots of stuff is good for the U.S. and is good for you” is a valid conclusion. 
f) “Mice gnaw their food” and “Rabbits are not rodents” are valid conclusions.
## 14
For each of these arguments, explain which rules of inference are used for each step.
a) “Linda, a student in this class, owns a red convertible. Everyone who owns a red convertible has gotten at least one speeding ticket. Therefore, someone in this class has gotten a speeding ticket.”
b) “Each of five roommates, Melissa, Aaron, Ralph, Veneesha, and Keeshawn, has taken a course in discrete mathematics. Every student who has taken a course in discrete mathematics can take a course in algorithms. Therefore, all five roommates can take a course in algorithms next year.”
c) “All movies produced by John Sayles are wonderful. John Sayles produced a movie about coal miners. Therefore, there is a wonderful movie about coal miners.”
d) “There is someone in this class who has been to France. Everyone who goes to France visits the
Louvre. Therefore, someone in this class has visited the Louvre.”
**Answer:**
a) Let c(x) be “x is in this class,” let r(x) be “x owns a red convertible,” and let t(x) be “x has gotten
a speeding ticket.” We are given premises c(Linda), r(Linda), ∀x(r(x) → t(x)) , and we want to conclude ∃x(c(x) ∧ t(x)) .
Step                                                             Reason
1. ∀x(r(x) → t(x))                                       Hypothesis
2. r(Linda) → t(Linda)                                Universal instantiation using (1)
3. r(Linda)                                                  Hypothesis
4. t(Linda)                                                  Modus ponens using (2) and (3)
5. c(Linda)                                                  Hypothesis
6. c(Linda) ∧ t(Linda)                                 Conjunction using (4) and (5)
7. ∃x(c(x) ∧ t(x))                                         Existential generalization using (6)

b) Let r(x) be “r is one of the five roommates listed,” let d(x) be “x has taken a course in discrete
mathematics,” and let a(x) be “x can take a course in algorithms.” We are given premises ∀x(r(x) → d(x)) and ∀x(d(x) → a(x)) , and we want to conclude ∀x(r(x) → a(x)) . In what follows y represents an arbitrary person.
Step                                                               Reason
8. ∀x(r(x) → d(x))                                        Hypothesis
9. r(y) → d(y)                                               Universal instantiation using (1)
10. ∀x(d(x) → a(x))                                      Hypothesis
11. d(y) → a(y)                                             Universal instantiation using (3)
12. r(y) → a(y)                                              Hypothetical syllogism using (2) and (4)
13. ∀x(r(x) → a(x))                                       Universal generalization using (5)

c) Let s(x) be “x is a movie produced by Sayles,” let c(x) be “x is a movie about coal miners,” and let
w(x) be “movie x is wonderful.” We are given premises ∀x(s(x) → w(x)) and ∃x(s(x) ∧ c(x)) , and we want to conclude ∃x(c(x) ∧ w(x)) . In our proof, y represents an unspecified particular movie.
Step                                                                 Reason
14. ∃x(s(x) ∧ c(x))                                          Hypothesis
15. s(y) ∧ c(y)                                                Existential instantiation using (1)
16. s(y)                                                           Simplification using (2)
17. ∀x(s(x) → w(x))                                         Hypothesis
18. s(y) → w(y)                                                Universal instantiation using (4)
19. w(y)                                                           Modus ponens using (3) and (5)
20. c(y)                                                            Simplification using (2)
21. w(y) ∧ c(y)                                                 Conjunction using (6) and (7)
22. ∃x(c(x) ∧ w(x))                                           Existential generalization using (8)

d) Let c(x) be “x is in this class,” let f(x) be “x has been to France,” and let l(x) be “x has visited the
Louvre.” We are given premises ∃x(c(x) ∧ f(x)) , ∀x(f(x) → l(x)) , and we want to conclude ∃x(c(x) ∧ l(x)) .
In our proof, y represents an unspecified particular person.
Step                                                                      Reason
23. ∃x(c(x) ∧ f(x))                                               Hypothesis
24. c(y) ∧ f(y)                                                     Existential instantiation using (1)
25. f(y)                                                               Simplification using (2)
26. c(y)                                                              Simplification using (2)
27. ∀x(f(x) → l(x))                                              Hypothesis
28. f(y) → l(y)                                                     Universal instantiation using (5)
29. l(y)                                                                Modus ponens using (3) and (6)
30. c(y) ∧ l(y)                                                      Conjunction using (4) and (7)
31. ∃x(c(x) ∧ l(x))                                                Existential generalization using (8)
## 21
Which rules of inference are used to establish the conclusion of Lewis Carroll’s argument described in Example 26 of Section 1.4?
EXAMPLE 26
Lewis Carroll (really C. L. Dodgson writing under a pseudonym), the author of Alice in Wonderland,
is also the author of several works on symbolic logic. His books contain many examples of reasoning using quantifiers. Examples 26 and 27 come from his book Symbolic Logic; other examples from that book are given in the exercises at the end of this section. These examples illustrate how quantifiers are used to express various types of statements.
 Consider these statements. The first two are called premises and the third is called the conclusion.
The entire set is called an argument.
“All lions are fierce.”
“Some lions do not drink coffee.”
“Some fierce creatures do not drink coffee.”
(In Section 1.6 we will discuss the issue of determining whether the conclusion is a valid consequence of the premises. In this example, it is.) Let P(x), Q(x), and R(x) be the statements “x is
a lion,” “x is fierce,” and “x drinks coffee,” respectively. Assuming that the domain consists of
all creatures, express the statements in the argument using quantifiers and P(x), Q(x), and R(x).
Solution: We can express these statements as
∀x(P(x) → Q(x)).
∃x(P(x) ∧ ¬R(x)).
∃x(Q(x) ∧ ¬R(x)).
Notice that the second statement cannot be written as ∃x(P(x) → ¬R(x)). The reason is that P(x) → ¬R(x) is true whenever x is not a lion, so that ∃x(P(x) → ¬R(x)) is true as long as there is at least one creature that is not a lion, even if every lion drinks coffee. Similarly, the third statement cannot be written as ∃x(Q(x) → ¬R(x)).
**Answer:**
By the second premise, there is some lion that does not drink coffee. Let Leo be such a creature. By simplification we know that Leo is a lion. By modus ponens we know from the first premise that Leo is fierce. Hence, Leo is fierce and does not drink coffee. By the definition of the existential quantifier, there exist fierce creatures that do not drink coffee, that is, some fierce creatures do not drink coffee.
## 23
Identify the error or errors in this argument that supposedly shows that if ∃xP(x) ∧ ∃xQ(x) is true then ∃x(P(x) ∧ Q(x)) is true.
1. ∃xP(x) ∨ ∃xQ(x) Premise
2. ∃xP(x) Simplification from (1)
3. P(c) Existential instantiation from (2)
4. ∃xQ(x) Simplification from (1)
5. Q(c) Existential instantiation from (4)
6. P(c) ∧ Q(c) Conjunction from (3) and (5)
7. ∃x(P(x) ∧ Q(x)) Existential generalization
**Answer:**
The error occurs in step (5), because we cannot assume, as is being done here, that the c that makes P true is the same as the c that makes Q true.
## 27
Use rules of inference to show that if ∀x(P(x) → (Q(x) ∧ S(x))) and ∀x(P(x) ∧ R(x)) are true, then ∀x(R(x) ∧ S(x)) is true.
**Answer:**
Step                                                       Reason
1. ∀x(P(x) ∧ R(x))                                Premise
2. P(a) ∧ R(a)                                      Universal instantiation from (1)
3. P(a)                                                 Simplification from (2)
4. ∀x(P(x) →  (Q(x) ∧ S(x)))                 Premise
5. Q(a) ∧ S(a)                                      Universal modus ponens from(3) and (4)
6. S(a)                                                  Simplification from (5)
7. R(a)                                                  Simplification from (2)
8. R(a) ∧ S(a)                                       Conjunction from (7) and (6)
9. ∀x(R(x) ∧ S(x))                                Universal generalization from (5)
## 29
Use rules of inference to show that if ∀x(P(x) ∨ Q(x)), ∀x(¬Q(x) ∨ S(x)), ∀x(R(x) → ¬S(x)), and ∃x¬P(x) are true, then ∃x¬R(x) is true.
**Answer:**
Step                                                        Reason
1. ∃x¬P(x)                                             Premise
2. ¬P(c)                                                 Existential instantiation from (1)
3. ∀x(P(x) ∨ Q(x))                                 Premise
4. P(c) ∨ Q(c)                                        Universal instantiation from (3)
5. Q(c)                                                   Disjunctive syllogism from (4)and (2)
6. ∀x(¬Q(x) ∨ S(x))                               Premise
7. ¬Q(c) ∨ S(c)                                      Universal instantiation from (6)
8. S(c)                                                    Disjunctive syllogism from (5) and (7)
9. ∀x(R(x) → ¬S(x))                               Premise
10. R(c) → ¬S(c)                                    Universal instantiation from (9)
11. ¬R(c)                                               Modus tollens from (8) and (10)
12. ∃x¬R(x)                                           Existential generalization from (11)
