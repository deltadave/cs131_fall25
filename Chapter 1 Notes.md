---
created: 2025-08-27 22:19
tags:
  - ch01
  - pierce
  - CS131
  - discrete
  - fall2025
---

# ❗❓ Information
Course:: CS 131 Discrete Mathematics
Professor:: Yuen
Tags:: logic proofs

# ❗ Topic
---

- [[#1.1 Propositional Logic|1.1 Propositional Logic]]
	- [[#1.1 Propositional Logic#Key Concepts|Key Concepts]]
	- [[#1.1 Propositional Logic#Logical Operators|Logical Operators]]
	- [[#1.1 Propositional Logic#Truth Tables|Truth Tables]]
	- [[#1.1 Propositional Logic#Conditional Statements|Conditional Statements]]
	- [[#1.1 Propositional Logic#Operator Precedence|Operator Precedence]]
	- [[#1.1 Propositional Logic#Bit Operations|Bit Operations]]
- [[#1.2 Applications of Propositional Logic|1.2 Applications of Propositional Logic]]
	- [[#1.2 Applications of Propositional Logic#System Specifications|System Specifications]]
	- [[#1.2 Applications of Propositional Logic#Boolean Searches|Boolean Searches]]
	- [[#1.2 Applications of Propositional Logic#Logic Puzzles|Logic Puzzles]]
	- [[#1.2 Applications of Propositional Logic#Logic Circuits|Logic Circuits]]
- [[#1.3 Propositional Equivalences|1.3 Propositional Equivalences]]
	- [[#1.3 Propositional Equivalences#Key Definitions|Key Definitions]]
	- [[#1.3 Propositional Equivalences#Important Logical Equivalences|Important Logical Equivalences]]
	- [[#1.3 Propositional Equivalences#Conditional Equivalences|Conditional Equivalences]]
	- [[#1.3 Propositional Equivalences#Biconditional Equivalences|Biconditional Equivalences]]
	- [[#1.3 Propositional Equivalences#Satisfiability|Satisfiability]]
- [[#1.4 Predicates and Quantifiers|1.4 Predicates and Quantifiers]]
	- [[#1.4 Predicates and Quantifiers#Predicates|Predicates]]
	- [[#1.4 Predicates and Quantifiers#Quantifiers|Quantifiers]]
	- [[#1.4 Predicates and Quantifiers#Quantifier Negations|Quantifier Negations]]
- [[#Chapter 1.5: Nested Quantifiers|Chapter 1.5: Nested Quantifiers]]
	- [[#Chapter 1.5: Nested Quantifiers#Key Concepts|Key Concepts]]
	- [[#Chapter 1.5: Nested Quantifiers#Order of Quantifiers|Order of Quantifiers]]
	- [[#Chapter 1.5: Nested Quantifiers#Negation of Nested Quantifiers|Negation of Nested Quantifiers]]
	- [[#Chapter 1.5: Nested Quantifiers#Translation Examples|Translation Examples]]
- [[#Chapter 1.6: Rules of Inference|Chapter 1.6: Rules of Inference]]
	- [[#Chapter 1.6: Rules of Inference#Basic Rules of Inference|Basic Rules of Inference]]
	- [[#Chapter 1.6: Rules of Inference#Quantifier Rules|Quantifier Rules]]
	- [[#Chapter 1.6: Rules of Inference#Proof Strategies|Proof Strategies]]
- [[#Chapter 1.7: Introduction to Proofs|Chapter 1.7: Introduction to Proofs]]
	- [[#Chapter 1.7: Introduction to Proofs#Types of Theorems|Types of Theorems]]
	- [[#Chapter 1.7: Introduction to Proofs#Proof Methods|Proof Methods]]
		- [[#Proof Methods#1. Direct Proof|1. Direct Proof]]
		- [[#Proof Methods#2. Proof by Contrapositive|2. Proof by Contrapositive]]
		- [[#Proof Methods#3. Proof by Contradiction|3. Proof by Contradiction]]
		- [[#Proof Methods#4. Proof by Cases|4. Proof by Cases]]
	- [[#Chapter 1.7: Introduction to Proofs#Common Proof Techniques|Common Proof Techniques]]
- [[#Chapter 1.8: Proof Methods and Strategy|Chapter 1.8: Proof Methods and Strategy]]
	- [[#Chapter 1.8: Proof Methods and Strategy#Mathematical Induction|Mathematical Induction]]
		- [[#Mathematical Induction#Principle of Mathematical Induction|Principle of Mathematical Induction]]
		- [[#Mathematical Induction#Strong Induction|Strong Induction]]
	- [[#Chapter 1.8: Proof Methods and Strategy#Well-Ordering Principle|Well-Ordering Principle]]
	- [[#Chapter 1.8: Proof Methods and Strategy#Proof Strategy Guidelines|Proof Strategy Guidelines]]
	- [[#Chapter 1.8: Proof Methods and Strategy#Common Mistakes to Avoid|Common Mistakes to Avoid]]
	- [[#Chapter 1.8: Proof Methods and Strategy#Proof Writing Tips|Proof Writing Tips]]
- [[#Summary Tables|Summary Tables]]
	- [[#Summary Tables#Logical Equivalences|Logical Equivalences]]
	- [[#Summary Tables#Quantifier Equivalences|Quantifier Equivalences]]
- [[#Key Formulas and Theorems|Key Formulas and Theorems]]
	- [[#Key Formulas and Theorems#Important Mathematical Facts|Important Mathematical Facts]]
	- [[#Key Formulas and Theorems#Divisibility Properties|Divisibility Properties]]
- [[#Study Tips|Study Tips]]

## 1.1 Propositional Logic

### Key Concepts

**Propositions**

- A **proposition** is a declarative sentence that is either true or false, but not both
- Examples of propositions:
    - "Washington, D.C., is the capital of the United States" (True)
    - "2 + 2 = 3" (False)
- Non-propositions include questions, commands, and statements with variables

**Propositional Variables**

- Letters (p, q, r, s, ...) used to represent propositions
- Truth values: T (true) or F (false)

### Logical Operators

| Operator              | Symbol | Name           | Truth Condition                          | Latex                                     |
| --------------------- | ------ | -------------- | ---------------------------------------- | ----------------------------------------- |
| Negation              | ¬p     | NOT            | Opposite of p                            | \neg $\neg$                               |
| Conjunction           | p ∧ q  | AND            | True when both p and q are true          | \wedge $\wedge$                           |
| Disjunction           | p ∨ q  | OR (inclusive) | False only when both p and q are false   | \vee $\vee$                               |
| Exclusive Or          | p ⊕ q  | XOR            | True when exactly one of p or q is true  | \oplus $\oplus$                           |
| Conditional / Implies | p → q  | IF-THEN        | False only when p is true and q is false | \longrightarrow $\longrightarrow$         |
| Biconditional         | p ↔ q  | IF AND ONLY IF | True when p and q have same truth values | \longleftrightarrow $\longleftrightarrow$ |

### Truth Tables

**Basic Operations:**

|p|q|¬p|p ∧ q|p ∨ q|p ⊕ q|p → q|p ↔ q|
|---|---|---|---|---|---|---|---|
|T|T|F|T|T|F|T|T|
|T|F|F|F|T|T|F|F|
|F|T|T|F|T|T|T|F|
|F|F|T|F|F|F|T|T|

### Conditional Statements

- **Hypothesis/Antecedent**: p in p → q
- **Conclusion/Consequent**: q in p → q
- **Contrapositive**: ¬q → ¬p (equivalent to original)
- **Converse**: q → p (not equivalent)
- **Inverse**: ¬p → ¬q (not equivalent)

### Operator Precedence

1. ¬ (highest precedence)
2. ∧
3. ∨
4. →
5. ↔ (lowest precedence)

### Bit Operations

- Computers use bits (0 and 1) to represent truth values
- 0 represents F, 1 represents T
- Bitwise operations: OR, AND, XOR on bit strings

## 1.2 Applications of Propositional Logic

### System Specifications

- Translate natural language requirements into logical expressions
- Check for consistency (no contradictions)
- Example: "The automated reply cannot be sent when the file system is full" → q → ¬p

### Boolean Searches

- **AND**: Match records containing both terms
- **OR**: Match records containing either term
- **NOT/AND NOT**: Exclude particular terms

### Logic Puzzles

Common types:

- **Knights and Knaves**: Knights always tell truth, knaves always lie
- **Muddy Children**: Reasoning with shared knowledge
- **Treasure Puzzles**: Using logical deduction

### Logic Circuits

Basic gates:

- **NOT gate** (Inverter): Output = ¬p
- **AND gate**: Output = p ∧ q
- **OR gate**: Output = p ∨ q

## 1.3 Propositional Equivalences

### Key Definitions

- **Tautology**: Always true (e.g., p ∨ ¬p)
- **Contradiction**: Always false (e.g., p ∧ ¬p)
- **Contingency**: Neither tautology nor contradiction
- **Logical Equivalence**: p ≡ q means p ↔ q is a tautology

### Important Logical Equivalences

|Name|Laws|
|---|---|
|**Identity Laws**|p ∧ T ≡ p, p ∨ F ≡ p|
|**Domination Laws**|p ∨ T ≡ T, p ∧ F ≡ F|
|**Idempotent Laws**|p ∨ p ≡ p, p ∧ p ≡ p|
|**Double Negation**|¬(¬p) ≡ p|
|**Commutative Laws**|p ∨ q ≡ q ∨ p, p ∧ q ≡ q ∧ p|
|**Associative Laws**|(p ∨ q) ∨ r ≡ p ∨ (q ∨ r), (p ∧ q) ∧ r ≡ p ∧ (q ∧ r)|
|**Distributive Laws**|p ∨ (q ∧ r) ≡ (p ∨ q) ∧ (p ∨ r), p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r)|
|**De Morgan's Laws**|¬(p ∧ q) ≡ ¬p ∨ ¬q, ¬(p ∨ q) ≡ ¬p ∧ ¬q|
|**Absorption Laws**|p ∨ (p ∧ q) ≡ p, p ∧ (p ∨ q) ≡ p|
|**Negation Laws**|p ∨ ¬p ≡ T, p ∧ ¬p ≡ F|

### Conditional Equivalences

- p → q ≡ ¬p ∨ q (Conditional-Disjunction Equivalence)
- p → q ≡ ¬q → ¬p (Contrapositive)
- ¬(p → q) ≡ p ∧ ¬q

### Biconditional Equivalences

- p ↔ q ≡ (p → q) ∧ (q → p)
- p ↔ q ≡ (p ∧ q) ∨ (¬p ∧ ¬q)

### Satisfiability

- **Satisfiable**: At least one assignment makes it true
- **Unsatisfiable**: No assignment makes it true
- Applications: n-Queens problem, Sudoku puzzles

## 1.4 Predicates and Quantifiers

### Predicates

- Statements with variables: P(x), Q(x,y)
- Domain of discourse: Set of values for variables
- Propositional functions become propositions when variables assigned values

### Quantifiers

- **Universal Quantifier (∀)**: "for all"
    - ∀x P(x): P(x) is true for all x in domain
- **Existential Quantifier (∃)**: "there exists"
    - ∃x P(x): P(x) is true for at least one x in domain

### Quantifier Negations

- ¬∀x P(x) ≡ ∃x ¬P(x)
- ¬∃x P(x) ≡ ∀x ¬P(x)

## Chapter 1.5: Nested Quantifiers

### Key Concepts

**Nested Quantifiers** are quantifiers that occur within the scope of other quantifiers. They are essential for expressing complex mathematical statements involving multiple variables.

### Order of Quantifiers

The order of quantifiers matters significantly:

- ∀x∀y P(x,y) means "for all x, for all y, P(x,y) is true"
- ∀x∃y P(x,y) means "for all x, there exists a y such that P(x,y) is true"
- ∃x∀y P(x,y) means "there exists an x such that for all y, P(x,y) is true"
- ∃x∃y P(x,y) means "there exists an x and there exists a y such that P(x,y) is true"

### Negation of Nested Quantifiers

|Original Statement|Negation|
|---|---|
|∀x∀y P(x,y)|∃x∃y ¬P(x,y)|
|∀x∃y P(x,y)|∃x∀y ¬P(x,y)|
|∃x∀y P(x,y)|∀x∃y ¬P(x,y)|
|∃x∃y P(x,y)|∀x∀y ¬P(x,y)|

### Translation Examples

**English to Logic:**

- "Every student has taken some mathematics course" → ∀s∃c (Student(s) → TakenCourse(s,c) ∧ Mathematics(c))
- "Some student has taken every mathematics course" → ∃s∀c (Student(s) ∧ Mathematics(c) → TakenCourse(s,c))

---

## Chapter 1.6: Rules of Inference

### Basic Rules of Inference

|Rule Name|Form|Description|
|---|---|---|
|Modus Ponens|p, p→q ∴ q|If p is true and p implies q, then q is true|
|Modus Tollens|¬q, p→q ∴ ¬p|If q is false and p implies q, then p is false|
|Hypothetical Syllogism|p→q, q→r ∴ p→r|Chain of implications|
|Disjunctive Syllogism|p∨q, ¬p ∴ q|If p or q, and not p, then q|
|Addition|p ∴ p∨q|If p, then p or q|
|Simplification|p∧q ∴ p|If p and q, then p|
|Conjunction|p, q ∴ p∧q|If p and q separately, then p and q together|

### Quantifier Rules

|Rule Name|Form|Conditions|
|---|---|---|
|Universal Instantiation|∀xP(x) ∴ P(c)|For any element c in domain|
|Universal Generalization|P(c) ∴ ∀xP(x)|For arbitrary c in domain|
|Existential Instantiation|∃xP(x) ∴ P(c)|For some particular c|
|Existential Generalization|P(c) ∴ ∃xP(x)|For any element c in domain|

### Proof Strategies

**Direct Proof:** Assume p is true, show q is true to prove p→q **Proof by Contradiction:** Assume ¬q and p, derive a contradiction to prove p→q **Proof by Cases:** Divide into exhaustive cases and prove each case

---

## Chapter 1.7: Introduction to Proofs

### Types of Theorems

**Direct Theorems:** "If p, then q" (p→q) **Converse:** "If q, then p" (q→p) **Contrapositive:** "If not q, then not p" (¬q→¬p) **Inverse:** "If not p, then not q" (¬p→¬q)

_Note: A theorem and its contrapositive are logically equivalent_

### Proof Methods

#### 1. Direct Proof

- Assume the hypothesis is true
- Use definitions, axioms, and previously proven theorems
- Derive the conclusion step by step

#### 2. Proof by Contrapositive

- To prove p→q, prove ¬q→¬p instead
- Often easier when the conclusion involves negation

#### 3. Proof by Contradiction

- Assume the negation of what you want to prove
- Derive a logical contradiction
- Conclude the original statement must be true

#### 4. Proof by Cases

- Break the problem into exhaustive cases
- Prove the statement for each case
- Union of cases proves the general statement

### Common Proof Techniques

|Technique|When to Use|Example|
|---|---|---|
|Direct|Straightforward implications|Prove: If n is even, then n² is even|
|Contrapositive|Easier to work with negations|Prove: If n² is odd, then n is odd|
|Contradiction|Existence or uniqueness proofs|Prove: √2 is irrational|
|Cases|Natural divisions in the domain|Prove statements about integers (even/odd cases)|

---

## Chapter 1.8: Proof Methods and Strategy

### Mathematical Induction

#### Principle of Mathematical Induction

To prove ∀n≥n₀ P(n):

1. **Base Case:** Prove P(n₀) is true
2. **Inductive Step:** Prove ∀k≥n₀ (P(k) → P(k+1))

#### Strong Induction

To prove ∀n≥n₀ P(n):

1. **Base Case:** Prove P(n₀) is true
2. **Inductive Step:** Prove ∀k≥n₀ ((P(n₀) ∧ P(n₀+1) ∧ ... ∧ P(k)) → P(k+1))

### Well-Ordering Principle

Every non-empty set of non-negative integers has a least element.

### Proof Strategy Guidelines

|Problem Type|Suggested Method|
|---|---|
|Divisibility|Direct proof or contrapositive|
|Inequalities|Direct proof or induction|
|Set equality|Show both subset relationships|
|Existence|Constructive proof or contradiction|
|Uniqueness|Assume two exist, show they're equal|
|Irrationality|Proof by contradiction|
|Recursive formulas|Mathematical induction|

### Common Mistakes to Avoid

1. **Assuming what you're trying to prove**
2. **Confusing necessary and sufficient conditions**
3. **Incorrect use of quantifiers**
4. **Incomplete case analysis**
5. **Circular reasoning**

### Proof Writing Tips

- State what you're proving clearly
- Define all variables and notation
- Justify each step with a reason
- End with a clear conclusion
- Use complete sentences
- Be precise with language

---

## Summary Tables

### Logical Equivalences

|Law|Equivalence|
|---|---|
|Identity|p ∧ T ≡ p, p ∨ F ≡ p|
|Domination|p ∨ T ≡ T, p ∧ F ≡ F|
|Idempotent|p ∨ p ≡ p, p ∧ p ≡ p|
|Double Negation|¬(¬p) ≡ p|
|Commutative|p ∨ q ≡ q ∨ p, p ∧ q ≡ q ∧ p|
|Associative|(p ∨ q) ∨ r ≡ p ∨ (q ∨ r)|
|Distributive|p ∨ (q ∧ r) ≡ (p ∨ q) ∧ (p ∨ r)|
|De Morgan's|¬(p ∧ q) ≡ ¬p ∨ ¬q|

### Quantifier Equivalences

|Equivalence|Description|
|---|---|
|¬∀xP(x) ≡ ∃x¬P(x)|Negation of universal|
|¬∃xP(x) ≡ ∀x¬P(x)|Negation of existential|
|∀x(P(x) ∧ Q(x)) ≡ ∀xP(x) ∧ ∀xQ(x)|Universal over conjunction|
|∃x(P(x) ∨ Q(x)) ≡ ∃xP(x) ∨ ∃xQ(x)|Existential over disjunction|

---

## Key Formulas and Theorems

### Important Mathematical Facts

- For any integer n: n is even ⟺ n = 2k for some integer k
- For any integer n: n is odd ⟺ n = 2k+1 for some integer k
- If n² is even, then n is even
- If n² is odd, then n is odd
- √2 is irrational
- There are infinitely many prime numbers

### Divisibility Properties

- If a|b and b|c, then a|c (transitivity)
- If a|b and a|c, then a|(b+c) and a|(b-c)
- If a|b, then a|bc for any integer c

---

## Study Tips

1. **Practice proof writing regularly**
2. **Master the basic inference rules**
3. **Understand when to use each proof method**
4. **Work through examples step-by-step**
5. **Check your logic at each step**
6. **Review common proof patterns**
7. **Practice translating between English and logical notation**

---

# Flashcard Deck: Discrete Mathematics - Logic and Proofs

```
# CS131

Proposition	A declarative sentence that is either true or false, but not both <br><b>Examples</b>: "2 + 2 = 4" (true), "The sky is green" (false) 	discrete math logic

Truth Table	A table showing truth values of compound propositions for all possible combinations of truth values of component propositions<br><b>Purpose</b>: Systematically determine truth values and logical equivalences 	discrete math propositional logic

Logical Operators	Symbols used to combine propositions into compound propositions <br><b>Main Types</b>: ¬ (NOT), ∧ (AND), ∨ (OR), ⊕ (XOR), → (conditional), ↔ (biconditional) 	discrete math() propositional logic

De Morgan's Laws	Fundamental logical equivalences for negating conjunctions and disjunctions <br><b>Laws</b>: ¬(p ∧ q) ≡ ¬p ∨ ¬q and ¬(p ∨ q) ≡ ¬p ∧ ¬q <br><b>Application</b>: Used to find negations of compound statements 	discrete math Augustus De Morgan

Conditional Statement	A proposition of the form p → q ("if p, then q") <br><b>Truth Condition</b>: False only when hypothesis p is true and conclusion q is false <br><b>Related Forms</b>: Contrapositive (¬q → ¬p), Converse (q → p), Inverse (¬p → ¬q) 	discrete math propositional logic

Tautology	A compound proposition that is always true regardless of truth values of variables <br><b>Example</b>: p ∨ ¬p (always true) <br><b>Use</b>: Important in proving logical equivalences and validating arguments 	discrete math propositional logic tautology(

Contradiction	A compound proposition that is always false regardless of truth values of variables <br><b>Example</b>: p ∧ ¬p (always false) <br><b>Use</b>: Used to prove statements by contradiction 	discrete math(

##Logical Equivalence	Two propositions are logically equivalent if they have the same truth values for all possible truth value assignments<br><b>Notation</b>: p ≡ q means p and q are logically equivalent <br><b>Test</b>: p ≡ q if and only if p ↔ q is a tautology 	discrete math

Satisfiability	A compound proposition is satisfiable if there exists at least one assignment of truth values that makes it true <br><b>Types</b>: Satisfiable (at least one solution), Unsatisfiable (no solutions) <br><b>Applications</b>: n-Queens problem, Sudoku puzzles, circuit design 	discrete math

Boolean Algebra	<b>Definition</b>: Mathematical structure dealing with binary values and logical operations <br><b>Operations</b>: AND (∧), OR (∨), NOT (¬) corresponding to multiplication, addition, complement <br><b>Applications</b>: Digital circuits, computer hardware design, bit manipulation 	discrete math

Predicate	A statement containing variables that becomes a proposition when variables are assigned specific values <br><b>Notation</b>: P(x), Q(x,y) where x,y are variables <br><b>Domain</b>: Set of all possible values for the variables 	discrete math

Universal Quantifier	∀x P(x) means "for all x in the domain, P(x) is true" <br><b>Symbol</b>: ∀ (inverted A for "All") <br><b>Negation</b>: ¬∀x P(x) ≡ ∃x ¬P(x) 	discrete math

Existential Quantifier	∃x P(x) means "there exists an x in the domain such that P(x) is true" <br><b>Symbol</b>: ∃ (backwards E for "Exists") <br><b>Negation</b>: ¬∃x P(x) ≡ ∀x ¬P(x) 	discrete math

Negation	¬p NOT<br>Opposite of p<br><br>eg [$$]<br>eg[/$$]	discrete math

Conjunction	p ∧ q AND<br>True when both p and q are true<br>\wedge [$$]\wedge[/$$]	discrete math

Disjunction	p ∨ q OR (inclusive)<br>False only when both p and q are false<br>\vee [$$]\vee[/$$]	discrete math

Exclusive Or	p ⊕ q XOR<br>True when exactly one of p or q is true<br>\oplus [$$]\oplus[/$$]	discrete math

Conditional / Implies	p → q IF-THEN<br>False only when p is true and q is false<br>\longrightarrow [$$]\longrightarrow[/$$]	discrete math

Biconditional	p ↔ q IF AND ONLY IF<br>True when p and q have same truth values<br>\longleftrightarrow [$$]\longleftrightarrow[/$$]	discrete math

Not Truth Table	<table><thead><tr><th>p</th><th>q</th><th>¬p</th></tr></thead><tbody><tr><td>T</td><td>T</td><td>F</td></tr><tr><td>T</td><td>F</td><td>F</td></tr><tr><td>F</td><td>T</td><td>T</td></tr><tr><td>F</td><td>F</td><td>T</td></tr></tbody></table>	discrete math

AND Truth Table	<table><thead><tr><th>p</th><th>q</th><th>p ∧ q</th></tr></thead><tbody><tr><td>T</td><td>T</td><td>T</td></tr><tr><td>T</td><td>F</td><td>F</td></tr><tr><td>F</td><td>T</td><td>F</td></tr><tr><td>F</td><td>F</td><td>F</td></tr></tbody></table>	discrete math

OR Truth Table	<table><thead><tr><th>p</th><th>q</th><th>p ∨ q</th></tr></thead><tbody><tr><td>T</td><td>T</td><td>T</td></tr><tr><td>T</td><td>F</td><td>T</td></tr><tr><td>F</td><td>T</td><td>T</td></tr><tr><td>F</td><td>F</td><td>F</td></tr></tbody></table>	discrete math

XOR truth table	<table><thead><tr><th>p</th><th>q</th><th>p ⊕ q</th></tr></thead><tbody><tr><td>T</td><td>T</td><td>F</td></tr><tr><td>T</td><td>F</td><td>T</td></tr><tr><td>F</td><td>T</td><td>T</td></tr><tr><td>F</td><td>F</td><td>F</td></tr></tbody></table>	discrete math

Conditional / Implies Truth Table	<table><thead><tr><th>p</th><th>q</th><th>p → q</th></tr></thead><tbody><tr><td>T</td><td>T</td><td>T</td></tr><tr><td>T</td><td>F</td><td>F</td></tr><tr><td>F</td><td>T</td><td>T</td></tr><tr><td>F</td><td>F</td><td>T</td></tr></tbody></table>	discrete math

Biconditional Truth Table	<table><thead><tr><th>p</th><th>q</th><th>p ↔ q</th></tr></thead><tbody><tr><td>T</td><td>T</td><td>T</td></tr><tr><td>T</td><td>F</td><td>F</td></tr><tr><td>F</td><td>T</td><td>F</td></tr><tr><td>F</td><td>F</td><td>T</td></tr></tbody></table>	discrete math

Hypothesis/Antecedent	p in p → q	discrete math

Conclusion/Consequent	q in p → q	discrete math

Contrapositive	¬q → ¬p (equivalent to original)	discrete math

Converse	q → p (not equivalent)	discrete math

Inverse	¬p → ¬q (not equivalent)	discrete math

Operator Precedence	1. ¬ (highest precedence)<br>2. ∧<br>3. ∨<br>4. →<br>5. ↔ (lowest precedence)	discrete math

Tautology	Always true (e.g., p ∨ ¬p)	discrete math

Contradiction	Always false (e.g., p ∧ ¬p)	discrete math

Contingency	Neither tautology nor contradiction	discrete math

Logical Equivalence	p ≡ q means p ↔ q is a tautology	discrete math

Identity Laws	p ∧ T ≡ p<br> p ∨ F ≡ p	discrete math

Domination Laws	p ∨ T ≡ T<br> p ∧ F ≡ F	discrete math

Idempotent Laws	p ∨ p ≡ p<br> p ∧ p ≡ p	discrete math

Double Negation	¬(¬p) ≡ p	discrete math

Commutative Laws	p ∨ q ≡ q ∨ p<br> p ∧ q ≡ q ∧ p	discrete math

Associative Laws	(p ∨ q) ∨ r ≡ p ∨ (q ∨ r)<br> (p ∧ q) ∧ r ≡ p ∧ (q ∧ r)	discrete math

Distributive Laws	p ∨ (q ∧ r) ≡ (p ∨ q) ∧ (p ∨ r)<br> p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r)	discrete math

De Morgan's Laws	¬(p ∧ q) ≡ ¬p ∨ ¬q<br> ¬(p ∨ q) ≡ ¬p ∧ ¬q	discrete math

Absorption Laws	p ∨ (p ∧ q) ≡ p<br> p ∧ (p ∨ q) ≡ p	discrete math

Negation Laws	p ∨ ¬p ≡ T<br> p ∧ ¬p ≡ F	discrete math

Conditional-Disjunction Equivalence	p → q ≡ ¬p ∨ q	discrete math

Contrapositive Equivalence	p → q ≡ ¬q → ¬p	discrete math

Conditional Equivalence	¬(p → q) ≡ p ∧ ¬q	discrete math

Biconditional Equivalences	p ↔ q ≡ (p → q) ∧ (q → p)<br>p ↔ q ≡ (p ∧ q) ∨ (¬p ∧ ¬q)	discrete math

Universal Quantifier (∀)	"for all" [$$]\forall[/$$]<br>∀x P(x): P(x) is true for all x in domain	discrete math

Existential Quantifier (∃)	 "there exists" [$$]\exists[/$$]<br>- ∃x P(x): P(x) is true for at least one x in domain	discrete math

Order of Quantifiers: ∀x∃y vs ∃x∀y	The order of quantifiers significantly affects meaning:<br>- ∀x∃y P(x,y): "For every x, there exists some y such that P(x,y)"<br>- ∃x∀y P(x,y): "There exists some x such that for all y, P(x,y)"<br>These statements are generally NOT equivalent.	discrete-math

Negation of ∀x∀y P(x,y)	The negation is: ∃x∃y ¬P(x,y)<br>"There exists an x and there exists a y such that P(x,y) is false"<br>To negate nested quantifiers: flip each quantifier (∀↔∃) and negate the predicate.	#discrete-math

Modus Ponens	A fundamental rule of inference:<br>- Premises: p, p→q  <br>- Conclusion: ∴ q<br>If p is true and "p implies q" is true, then q must be true.<br>[$$]\displaystyle \frac{p, \quad p \rightarrow q}{q}[/$$]	#discrete-math 

Modus Tollens	Rule of inference using contrapositive reasoning:<br>- Premises: ¬q, p→q<br>- Conclusion: ∴ ¬p<br>If q is false and "p implies q" is true, then p must be false.<br>[$$]\displaystyle \frac{\neg q, \quad p \rightarrow q}{\neg p}[/$$]	#discrete-math

Universal Instantiation	Quantifier rule of inference:<br>- Premise: ∀x P(x)<br>- Conclusion: ∴ P(c)<br>If a property holds for all elements in the domain, then it holds for any specific element c.<br>[$$]\displaystyle \frac{\forall x \, P(x)}{P(c)}[/$$]	#discrete-math

Existential Generalization	Quantifier rule of inference:<br>- Premise: P(c)<br>- Conclusion: ∴ ∃x P(x)<br>If a property holds for some specific element c, then there exists an element with that property.<br> $$\displaystyle \frac{P(c)}{\exists x \, P(x)}$$	#discrete-math

Direct Proof Method	Proof technique for implications p→q:<br>1. Assume p is true (hypothesis)<br>2. Use definitions, axioms, and theorems<br>3. Derive q (conclusion) step by step<br>Most straightforward method when the implication is naturally structured.	#discrete-math

Proof by Contrapositive	To prove p→q, instead prove ¬q→¬p:<br>1. Assume ¬q is true<br>2. Derive ¬p using logical steps<br>3. Conclude p→q is true<br>Since p→q ≡ ¬q→¬p, proving the contrapositive proves the original statement.	#discrete-math

Proof by Contradiction	To prove a statement P:<br>1. Assume ¬P (negation of what you want to prove)<br>2. Derive a logical contradiction<br>3. Conclude P must be true<br>Also called "reductio ad absurdum" - reduction to absurdity.	#discrete-math

Mathematical Induction - Base Case	The first step in proof by induction:<br>Prove P(n₀) is true for the initial value n₀.<br>This establishes that the property holds for at least one value in the domain.<br>[$$]\displaystyle P(n_0) \text{ is true}[/$$]	#discrete-math

Mathematical Induction - Inductive Step	The second step in proof by induction:<br>Prove ∀k≥n₀ (P(k) → P(k+1))<br>Assume P(k) is true (inductive hypothesis), then prove P(k+1) is true.<br>[$$]\displaystyle \frac{P(k)}{P(k+1)}[/$$]	discrete-math

Strong Induction	Enhanced form of mathematical induction:<br>- Base Case: Prove P(n₀)<br>- Inductive Step: Assume P(n₀), P(n₀+1), ..., P(k) all true, then prove P(k+1)<br>Use when P(k+1) depends on multiple previous cases, not just P(k).	discrete-math

Well-Ordering Principle	Fundamental property of non-negative integers:<br> Every non-empty set of non-negative integers has a least element.<br>This principle is equivalent to mathematical induction and forms the foundation for many proofs about integers.	discrete-math

Hypothetical Syllogism	Rule of inference for chaining implications:<br>- Premises: p→q, q→r<br>- Conclusion: ∴ p→r<br>If p implies q, and q implies r, then p implies r.<br>[$$]\displaystyle \frac{p \rightarrow q, \quad q \rightarrow r}{p \rightarrow r}[/$$]	discrete-math

Disjunctive Syllogism	Rule of inference for elimination:<br>- Premises: p∨q, ¬p<br>- Conclusion: ∴ q<br>If "p or q" is true and p is false, then q must be true.<br>[$$]\displaystyle \frac{p \lor q, \quad \neg p}{q}[/$$]	discrete-math

De Morgan's Laws for Quantifiers	Negation rules for quantified statements:<br>- ¬∀x P(x) ≡ ∃x ¬P(x)<br>- ¬∃x P(x) ≡ ∀x ¬P(x)<br>"Not all" is equivalent to "some are not"<br>"None exist" is equivalent to "all are not"<br>[$$]\displaystyle \neg \forall x \, P(x) \equiv \exists x \, \neg P(x)[/$$]	discrete-math

Proof by Cases	Proof method using exhaustive case analysis:<br>1. Divide the domain into exhaustive, mutually exclusive cases<br>2. Prove the statement for each case<br>3. Conclude the statement holds for the entire domain<br>Useful when natural divisions exist (e.g., even/odd integers).	discrete-math

Converse vs Contrapositive	For statement p→q:<br>- <b>Converse</b>: q→p (NOT logically equivalent)<br>- <b>Contrapositive</b>: ¬q→¬p (logically equivalent)<br>The contrapositive is always equivalent to the original, but the converse is not.	discrete-math

Biconditional Statement	p↔q means "p if and only if q":<br>- p↔q ≡ (p→q) ∧ (q→p)<br>- True when p and q have the same truth value<br>- To prove: must prove both directions<br>[$$]\displaystyle p \leftrightarrow q \equiv (p \rightarrow q) \land (q \rightarrow p)[/$$]	discrete-math

Vacuous Proof	Special case of direct proof:<br>When the hypothesis p is always false, p→q is vacuously true.<br>"If 0 = 1, then unicorns exist" is vacuously true because 0 ≠ 1.	discrete-math

Trivial Proof	Special case of direct proof:<br>When the conclusion q is always true, p→q is trivially true.<br>"If it's raining, then 1 + 1 = 2" is trivially true because 1 + 1 = 2 regardless.	discrete-math

Counterexample	Method to disprove universal statements:<br>To disprove ∀x P(x), find one element c where P(c) is false.<br>A single counterexample is sufficient to disprove a universal claim.	discrete-math

Existential Instantiation	Quantifier rule of inference with restrictions:<br>- Premise: ∃x P(x)<br> - Conclusion: ∴ P(c) for some particular c<br>The constant c must be new to the proof and cannot be used to derive other existential statements.<br>[$$]\displaystyle \frac{\exists x \, P(x)}{P(c)}[/$$]	discrete-math

Universal Generalization/Inference	Quantifier rule requiring arbitrary element:<br>- Premise: P(c) for arbitrary c<br>- Conclusion: ∴ ∀x P(x)<br>The element c must be arbitrary (not a specific chosen element) for the generalization to be valid.<br>[$$]\displaystyle \frac{P(c)}{\forall x \, P(x)}[/$$]	discrete-math

Basic Rules of Inference	<table><tr><td>Rule Name</td><td>Form</td><td>Description</td></tr><tr><td>Modus Ponens</td><td>p, p→q ∴ q</td><td>If p is true and p implies q, then q is true</td></tr><tr><td>Modus Tollens</td><td>¬q, p→q ∴ ¬p</td><td>If q is false and p implies q, then p is false</td></tr><tr><td>Hypothetical Syllogism</td><td>p→q, q→r ∴ p→r</td><td>Chain of implications</td></tr><tr><td>Disjunctive Syllogism</td><td>p∨q, ¬p ∴ q</td><td>If p or q, and not p, then q</td></tr><tr><td>Addition</td><td>p ∴ p∨q</td><td>If p, then p or q</td></tr><tr><td>Simplification</td><td>p∧q ∴ p</td><td>If p and q, then p</td></tr><tr><td>Conjunction</td><td>p, q ∴ p∧q</td><td>If p and q separately, then p and q together</td></tr></table>	discrete-math

Quantifier Rules	<table><tr><td>Rule Name</td><td>Form</td><td>Conditions</td></tr><tr><td>Universal Instantiation</td><td>∀xP(x) ∴ P(c)</td><td>For any element c in domain</td></tr><tr><td>Universal Generalization</td><td>P(c) ∴ ∀xP(x)</td><td>For arbitrary c in domain</td></tr><tr><td>Existential Instantiation</td><td>∃xP(x) ∴ P(c)</td><td>For some particular c</td></tr><tr><td>Existential Generalization</td><td>P(c) ∴ ∃xP(x)</td><td>For any element c in domain</td></tr></table>	discrete-mnath
```
