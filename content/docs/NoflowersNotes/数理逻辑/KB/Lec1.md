
## SPARQL and Knowledge Graph

A **Knowledge graph** can be understood as multiple triples $(\text{subject},\text{predicate},\text{object})$

A knowledge graph consists of _entities_, _relations_ and _attributes_.

!!! examples "Examples"

    ```
    ZhejiangUniversity --locatedIn--> Hangzhou  (Relation)
    Einstein --field--> Physics                 (Relation)
    Einstein --name--> "Albert Einstein"        (Attribute)
    ```

But the knowledge graph can not deduce more relations, so we needs logic.

## Revise: Propositional logic and first order logic

**Propositional alphabet** contains of:
1. Propositional variables
2. The symbols $\top$ (truth) and $\perp$ (falsehood)
3. punctuations
4. "(" and ")"

**Interpretations**

An interpretation $\mathcal{I}: \mathbf{PL} \to \{\text{true}, \text{false}\}$

!!! examples "Examples"

    $\alpha: p \land q$, $p^\mathcal{I} = \text{true}, q^\mathcal{I} = \text{true}$, then $\alpha$ is true in interpretation $\mathcal{I}$

We say that **$\mathcal{I}$ is a model of $\alpha$**, written $\mathcal{I} \models \alpha$

And in first order logic (**FOL**), we have domains and variables.

## Knowledge Base

In a **knowledge base**, we have **Data** and **Terminological Axioms**.

**Data** such as $Student(Alice), Likes(Alice, Bob)$ are sentences without variables and preps, which describes the properties of objects.  
**Terminological Axioms** such as $\forall x (Student(x) \rightarrow Person(x))$ describes general rules.

By adding knowledge into a KB we gain knowledge and reduce models of the KB

So how to build a correct model based on a KB?

!!! remarks "FOL satisfiability is an undecidable problem."

    FOL satisfiability is an undecidable problem — given any set of first order sentences $\mathcal{S}$, there is no procedure that always terminates and return true iff. $\mathcal{S}$ is satisfiable.

    We can reduce the problem to the halting problem of a Turing Machine to prove that.