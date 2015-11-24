Reference: Shawn Hedman - A First Course in Logic, An Introduction to Model Theory, Proof Theory, Computability, and Complexity - Oxford University Press (2004)

# 1. Definition

### Atomic Formula
For example,

 Id | Symbol | Translation
:--:|:------:|:-----------:
 1 | *A* | It is raining
 2 | *B* | It is cloudy

### Formula
Formula is an atomic formula or constructed by atomic formulas using propositional logic syntax.

### Syntax
There are only two rules for propositional logic syntax

1. If *F* is a formula, then *~F* (not F) is a formula.
2. If *A*, *B* is a formula, then *(A&B)* is a formula.

### Sementic

#### Order of operation

*~* has priority over *&*.

#### Truth table for *~A*

 *A* | *~A*
:-:|:--:
 F | T
 T | F

#### Truth table for *(A&B)*

 *A* | *B* | *(A&B)*
:-:|:-:|:-----:
 F | F | F
 F | T | F
 T | F | F
 T | T | T

### Terminology
#### Assignment
Given a set of atomic formula *S = \{A1, A2, A3, ...\}*, an assignment *A \: S -> \{F, T\}* is a function assigning true or false to element in *S*.

Note that *S* is a set of atmoic formulas instead of formulas, so to write out all possible assignments in truth table (each row represents one assignment), you **must** start with columns of atomic formulas.

#### Valid formula, Tautology
A formula is *valid*, or a tautology if it is true under any assignment. E.g. *(A\|~A)*

#### Satisfiable
A formula is *satisfiable* if it is true under some assignment.

#### Unsatisfiable, Contradiction
A formula is *unsatisfiable*, or a contradiction if it is false under any assignment. E.g. *(A&~A)*

#### Models
We say an assignment *A* models a formula *F* if *A(F) = T*. We write *A\|=F*.

We say an assignment *A* models a *set of formula F' = \{F1, F2, ...\}* if for all *i*, *A\|=Fi*. We write *A\|=F'*.

#### Consequence
A formula *G* is a consequence of formula *F* if for all assignment *A*, *A\|=F* then *A\|=G*. We write *F\|=G*. 

It can be proofed that *F\|=G* if and only if *F->G* is a tautology.

A formula *G* is a consequence of *set of formula F'* if for all assignment *A*, *A\|=F'* then *A\|=G*. We write *F'\|=G*.

#### Equivalent
For formula *F, G*, if both *F\|=G* and *G\|=F*, we say *F* and *G* are equivalent. We write *F==G*. It can be proofed that *F==G* if and only if *F<->G* is a tautology.

# 2. What do we mean when we say we want to proof a theorem?
When we say we want to proof a theorem (e.g. a formula *G* is true), there is a set of formula/premises/axioms *F' = \{F1, F2, ...\}* that we would like to start with.

It will be great to show that *G* is a tautology, however, it is useful enough to show that *F'|=G*. That is when *A* an assignment models *F'*, then we know that *A models G* as well. Note that the exact assignment *A* is not important, as long as it models *F'*. Whether there exists such an *A* is another problem.

An analog example will be the Peano axioms for natural number. Roughly, natural number satisfied the Peano axioms. On the other hand, some set-theoretical construction could also resemble natural number in a sense that satisfied Peano axioms. Therefore, theorem proven by Peano axioms is true for both models. (?)

In summary, to proof a theorem *G* from set of axioms *F'*, its the same as saying that we want to show *F'|=G*. By soundness theorem of propositional logic, we know that 

|if *F'|-G*, then *F'|=G*.

Therefore, a proof is the step by step boil down of showing *F'\|-G*. There are plenty of such rules. For example, Modus Ponen could be written as *\{A, (A->B)\}\|-B*. Now what do we mean a set of formula *F'\|-G*? We mean the formula *(F1 & F2 & ...) \|- G*, i.e. *((F1 & F2 & ...)->G)* is a tautology. In other word, if *F1, F2, ...* are true, *G* is also true.

These rules like Modus Ponen could be verify independently, we want to show that if *\{A, (A->B)\}\|-B*, i.e. *((A & (A->B))->B)* is a tautology, then *\{A, (A->B)\}|=B*. This could be done by checking truth table.

# 2. What exactly is a proof
The framework for constructing a proof consists of:

1. A formula *G* to be proven to be true.
2. Set of premises, denote by *F' = {F1, F2, ...}*
3. The assignment *A* that models *F'*.

A proof is trying to show that *F' \|= G*. In other words, for all assignment *A*, if *A \|= F'* then *A \|= G*. Note that the exact assignment *A* is not important.

A universal method to show *F' \|= G* by truth table. However this is not efficient with increasingly more premises in *F'*. That why a logic system is usually equipped with rules to *derive* formula.

# 3. Deriving formula
Recall from previous section that our target is to show *F' \|= G*, i.e. *G* is a **consequence** of *F*. A logic system is equipped with rules that allow us to **derive** formula *G* from a set of formula *F'*, we write *F' \|- G*. Whenever the formula *G* **derived** is really a **consequence** of *F'*, we say that the logic system is sound.

**Soundness:** A logic system is sound if *F' \|- G* then *F' \|= G*.

It is known that propositional logic is sound. This is because every single rule equipped by propositional logic is verified such that it is sound. We show for example, that the rule Modus Ponen is sound. 

Modus Ponen is a rule written as *\{A, (A -> B)\} \|- B*. We want to verify that *\{A, (A -> B)\} \|= B*. Below is an useful proposition for the job.

**Proposition:** For any formula *F* and *G*, *F \|= G* if and only if *(F -> G)* is a tautology.

By the above proposition, for Modus Ponen, if *((A & (A -> B)) -> B)* is a tautology, then we have *(A & (A -> B)) \|= B*. With the help of another rule call And-introduction (you may assume that it have been verified to be sound), we know that *\{A, (A->B)\} \|= (A & (A->B))*. Therefore, we could draw the conclusion *\{A, (A -> B)\} \|= B* if we show that *((A & (A -> B)) -> B)* is a tautology. This could be done by a truth table.

*A* | *B* | *(A->B)* | *((A & (A->B))->B)*
:--:|:---:|:--------:|:-------------------:
T | T | T | T
T | F | F | T
F | T | T | T
F | F | T | T

That are many more rules than just Modus Ponen in propositional logic. Which could all be verified to be sound in a similar fashion. By verifying that all these rules are sound, we proved that propositional logic is sound. Below list some of the rule used by propositional logic. As long as a rule is sound, we could add them to the propositional logic system using as an intermediate proof step.

 Name | Formula 
:----:|:-------:
Premise | *\{A\} \|- A*
Double Negation | *\{A\} \|- ~~A*
And-Introduction | *\{A, B\} \|- (A&B)*
De Morgan's laws 1 | *\{(A & B)\} \|- ~(~A \| ~B)*

# 3. Representation of Theorem for Propositional Logic
### Application level
We share refer to a theorem/axiom/lemma/proposition/premises derived as a **consequence**. We will first have some predefined premises. Each consists of a unique Id and its translation. For consequence, they have their own Id, translation, formula, type and a proof. 

Note that for propositional logic, it is known that if a formula is derived from a set of formula, then it is a consequence (soundness). However, we are not going into the details here.

#### Axiomatic System
An axiomatic system include axioms, logic system. User must pick one on the axiomatic system while working on a proof. Example axiomatic system might include PA, ZF, ZFC or some user defined axiomatic system.

 Id | Axiomatic System Name | Axioms | Logic System
:---|:---------------------:|:------:|:------------:
AS1 | User definied AS | \{A1, (A1->A2)\} | Propositional Logic
AS2 | PA | PA axioms | First order logic (?)
AS3 | ZFC | ZFC axioms | Second order logic (?)

#### Rules
A proof is a set of statements. A proof can be constructed by smaller/shorter existing proof. Existing proof includes some primitive like And Introduction, De Morgan's laws, Double Negation, which are predefined, and existing proof. Below is an example of proof schema:

Id | Name | Formula 
:--|:----:|:-------:
P1 | Premise | \{A\}\|-A
P2 | Double Negation | \{A\}\|-~~A
P3 | And Introduction | \{A,B\}\|-(A&B)
P4 | De Morgan's laws 1 | \{(A&B)\}\|-~(~A|~B)

#### Proof
Id | Translation | Formula | Proof | Axiomatic System
:--|:-----------:|:-------:|:-----:|:----------------:
F1 | It is raining | A1 | Premise (AS1) | AS1
F2 | It is raining only if it is cloudy | (A1->A2) | Premise (AS1) | AS1
F3 | It is cloudy | A2 | Modus Ponens (F1,F2) | AS1
F4 | It is raining and it is cloudy | (A1&A2) | And Introduction (F1,F3) | AS1
F5 | It is not "not raining or not cloudy" | ~(~A1\|~A2) | De Morgan's laws (F4), Double Negation (F1, F3) | AS1

Note that we don't need to construct a wiki page for each immediate result, but only the important one.

#### Parser
Our parser should support parsing **UTF8** string which composes of the following. Any axioms, propositions, theorems are represented by their id (non-zero trailing ).

1. Not ~A
2. And (A&B)
3. ~~Or (A|B)~~
4. ~~If and only if (A<->B)~~
5. ~~If (A<-B)~~
6. ~~Only if (A->B)~~
