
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

We say $\{W(t)\}$ is a **Standard Brownian (Winner) Process** if

- $W(0) = 0$
- $\forall 0 \leq t_0 \leq \ldots \leq t_n$, $W(t_i) - W(t_{i - 1})$ are independent
- $\forall s, t > 0, W(s + t) - W(s) \sim \mathcal{N}(0, t)$
- $W(t)$ is almost continuous

### Gaussian Process

!!! remarks "Gaussian Distribution"

    $(X_1, \ldots, X_n)$ is a **Gaussian Distribution** if all the linear combinations of $X_i$ is a one-dimension gaussian distribution.

Given a stochastic process $\{X(t)\}$, if for all $0 \leq t_0 \leq t_1 \leq \ldots \leq t_n$, $(X(t_0), \ldots, X(t_n))$ is a gaussian distribution, then we call the process a **Gaussian Process**

We call a stochastic process $\{W(t)\}$ a Standard Brownian (Winner) process if
- $\{W(t)\}$ is a almost surely continuous Gaussian process
- $\forall s \geq 0, \mathbb{E}[W(s)] = 0$
- $\forall 0 \leq s \leq t$, $\operatorname{Cov}(W(s), W(t)) = s$

!!! remarks "Proving the equality of the two definitions"

    (Omitted)

### Properties of Brownian process

**Hitting time** is the time when the Brownian motion first arrives at position $b$:

$$
\tau_b = \inf \{t \geq 0 | W(t) > b\}
$$

