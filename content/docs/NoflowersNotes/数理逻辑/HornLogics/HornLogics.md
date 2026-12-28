
## PL Horn and FOL Horn

**PL Horn** only allows formulas of the form

$$
\begin{aligned}
    P_1 \land \ldots \land P_n \rightarrow Q & \quad \text{rules} \\
    P &\quad \text{facts}
\end{aligned}
$$

!!! remarks "Noting"

    $P_1 \land \ldots \land P_n \rightarrow \perp$ is also a rule.

and Horn Clauses are $\lnot P_1 \lor \ldots \lor \lnot P_n \lor Q$

We can prove that PL Horn entailment is solvable in polynomial time.

!!! remarks "i.e."

    Given a set of PL Horn $\mathcal{H}$, whether $\mathcal{H} \models P$ can be solved in polynomial time.

**First-Order Horn Clauses** are clauses containing at most one positive literal but the atom can contain variables, constants and functions.

### Horn Logics

**Horn Logics** are syntactic FOL fragments allowing only Horn Formulas.

!!! examples "Examples"

    $$
    \begin{aligned}
    & \forall x\, (Arthritis(x) \land JuvDisease(x) \rightarrow JuvArthritis(x)) \\
    & \forall x\, (Child(x) \land Adult(x) \rightarrow \bot) \\
    & \forall x \forall y\, (Affects(x,y) \rightarrow Person(y)) \\
    & \forall x\, (JuvDisease(x) \rightarrow \exists y\, (Affects(x,y) \land Child(y))) \\
    & \forall x \forall y \forall z\, (fatherOf(x,y) \land brotherOf(x,z) \rightarrow uncleOf(z,y)) \\
    & JuvDisease(JRA)
    \end{aligned}
    $$

!!! warning-box "Horn Logic cannot express these!"

    $$
    \begin{aligned}
        &\forall x(Person(x) \rightarrow Adult(x) \lor Child(x) \lor Teenager(x)) \\
        & \forall x(Person(x) \land \lnot Woman(x) \rightarrow Man(x))
    \end{aligned}
    $$

## Reasoning with Existential rules

**Fact entailment**: Given a pair of a set of rules $\mathcal{R}$ and a set of facts $\mathcal{F}$, a fact $P$ is true iff. $\lang \mathcal{R}, \mathcal{F} \cup \{\lnot P\}\rang$ is unsatisfiable.

### Skolemisation

**Skolemisation** removes the existence symbol $\exist$ and convert a clause into a Horn clause.

1. $\exists y \rightarrow f(x)$, replace $y$ with $f(x)$
2. Convert into conjunctions. $A \rightarrow (B \land C) \equiv (A \rightarrow B) \land (A \rightarrow C)$

This procedure preserves satisfiability of $\lang \mathcal{R}, \mathcal{F} \cup \{\lnot P\}\rang$, but not equivalence-preserving! (Due to the introduction of $f(x)$)