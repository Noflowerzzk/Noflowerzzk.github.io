
## Time Continuous Markov Chain (Discrete state)

Given a sequence of random variables $(X(t))_{t \in \mathbb{R}_{\geq 0}}$, we call it a **time continuous MC** iff. $\forall 0 \leq t_0 \leq \ldots \leq t_n$ and $\forall i_0, \ldots, i_n$, 

$$
\mathbb{P}[X(t_n) = i_n | X(t_{n - 1}) = i_{n - 1}, \ldots, X(t_0) = i_0] = \mathbb{P}[X(t_n) = i_n | X(t_{n - 1}) = i_{n - 1}]
$$

### The transition probability

Let $P_t(i, j) = \mathbb{P}[X(t) = j | X(0) = i], (t \in \mathbb{R}_{\geq 0})$

!!! remarks "Chapman-Kolmogorov Equation"

For all $i, j \in \Omega$,

$$
P_{s + t}(i, j) = \sum_{k \in \Omega}P_s(i, k)P_t(k, j)
$$

## Standard Brownian Motion

We say $\{W(t)\}$ is a **Standard Brownian Process** if

- $W(0) = 0$
- $\forall 0 \leq t_0 \leq \ldots \leq t_n$, $W(t_i) - W(t_{i - 1})$ are independent
- $\forall s, t > 0, W(s + t) - W(s) \sim \mathcal{N}(0, t)$
- $W(t)$ is almost continuous

