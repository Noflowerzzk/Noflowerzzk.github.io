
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


