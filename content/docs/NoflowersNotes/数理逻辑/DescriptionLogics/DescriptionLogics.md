
## $\mathcal{ALC}$ Concepts

We can define operators for constructing complex formulas with one free variable out of simple building blocks.

!!! remarks "We have definitions"

    **Atomic Concepts**: Represents an atomic formula with one free variable.

    $$
    Child \rightsquigarrow Child(x)
    $$

    and accordingly $\sqcap, \sqcup, \lnot$ denoting $\land, \lor, \lnot$.

    **Atomic Roles**: Represents an atom with two free variables

    $$
    Affects \rightsquigarrow Affects(x, y)
    $$

    and complex concepts

    $$
    \exist Damages.Joint \rightsquigarrow \exist y.(Damages(x,y) \land Joint(y))
    $$

    $$
    \forall Affects.(Child \sqcup Teen) \rightsquigarrow \forall y.(Affects(x,y) \rightarrow Child(y)\lor Teen(y))
    $$

    **General Concept Inclusion (GCIs) axioms**: 

    $$
    C \sqsubseteq D \rightsquigarrow \forall x. (\alpha_C(x) \rightarrow \alpha_D(x))
    $$

    $C \equiv D$ abbreviates a symmetric pair of GCIs $C \sqsubseteq D$ and $D \sqsubseteq C$
    
$\mathcal{ALC}$ is a basic description logic. ALC concepts are inductively defined from atomic concepts and roles:

- Every atomic concept is a concept
- $\top$ and $\perp$ are concepts
- If $C$ is a concept, then $\lnot C$ is a concept
- If $C$ and $D$ are concepts, then $C \sqcup D$ and $C \sqcap D$ are concepts.
- If $C$ a concept and $R$ is a role, then $\forall R.C$ and $\exist R.C$ are concepts.

### Data assertions

In $\mathcal{ALC}$ we have two types of data assertions, for a and b individuals: 

- $C(a)$, where $C$ is a concept
- $R(a, b)$, where $R$ is a role

and an **$\mathcal{ALC}$ knowledge base** $\mathcal{K} = (\mathcal{T}, \mathcal{A})$ consists of
- a **TBox** (Terminological Component) $\mathcal{T}$ finite set of GCIs
- an **ABox** (Assertional Component) $\mathcal{A}$ finite set of assertions

### Semantics via FOL translation

A concept can be translated into a FOL sentence with one free variable.

$$
A \rightsquigarrow \pi_x(A) = A(x)
$$

$$
\exist R.C \rightsquigarrow\pi_x (\exist R.C) = \exist y.(R(x, y) \land \pi_y (C))
$$

$$
\forall R.C\rightsquigarrow\pi_x (\forall R.C) = \forall y.(R(x, y) \rightarrow \pi_y (C))
$$

through these we can prove some ALC equivalences.

$$
\forall R.C \equiv \lnot(\exist R.\lnot C)
$$

**Direct (Model-Theoretic) semantics**

A **DL interpretation** $\mathcal{I} = \lang \Delta^\mathcal{I}, \cdot^\mathcal{I}\rang$ is a FOL interpretation over the DL vocabulary:
- Each individual $a$ is interpreted as an object $a^\mathcal{I} \in \Delta^\mathcal{I}$
- Each atomic concept $A$ is interpreted as a set $A^\mathcal{I} \subseteq \Delta^\mathcal{I}$
- Each atomic role $R$ is interpreted as a binary relation $R^\mathcal{I} \subseteq \Delta^\mathcal{I} \times \Delta^\mathcal{I}$

and the mapping $\cdot^\mathcal{I}$ extend to concepts as follows:

$$
\begin{aligned}
\top^{\mathcal{I}} &= \Delta^{\mathcal{I}} \\
\bot^{\mathcal{I}} &= \emptyset \\
(\neg C)^{\mathcal{I}} &= \Delta^{\mathcal{I}} \setminus C^{\mathcal{I}} \\
(C \sqcap D)^{\mathcal{I}} &= C^{\mathcal{I}} \cap D^{\mathcal{I}} \\
(C \sqcup D)^{\mathcal{I}} &= C^{\mathcal{I}} \cup D^{\mathcal{I}} \\
(\exists R.C)^{\mathcal{I}} &=
\{u \in \Delta^{\mathcal{I}} \mid
\exists w \in \Delta^{\mathcal{I}}\ \text{s.t.}\
\langle u,w\rangle \in R^{\mathcal{I}}
\text{ and } w \in C^{\mathcal{I}}\} \\
(\forall R.C)^{\mathcal{I}} &=
\{u \in \Delta^{\mathcal{I}} \mid
\forall w \in \Delta^{\mathcal{I}},\
\langle u,w\rangle \in R^{\mathcal{I}}
\text{ implies } w \in C^{\mathcal{I}}\}
\end{aligned}
$$

then we define $\models$:

$$
\mathcal{I} \models (C \sqsubseteq D) \Leftarrow C^\mathcal{I} \subseteq D^\mathcal{I} ...
$$

### Concept satisfiability

Concept satisfiability w.r.t. a TBox $\mathcal{T}$: $C$ is satisfiable iff a model $\mathcal{I} \models \mathcal{T}$ exists such that $C^\mathcal{T} \neq \emptyset$.  
In FOL setting, the above is equivalent as $\pi(\mathcal{T}) \land \exists x. (\pi_x(C))$ is satisfiable.

### Concept subsumption

Concept subsumption is detectable by solving the following problem:

$C$ is subsumed by $D$ w.r.t. $\mathcal{T}$ iff $C^\mathcal{I} \subseteq D^\mathcal{I}$ for each $\mathcal{I} \models \mathcal{T}$ 
