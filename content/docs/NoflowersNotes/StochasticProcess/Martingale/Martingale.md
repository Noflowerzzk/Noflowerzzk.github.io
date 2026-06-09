
## Martingale

### A fair game

Let $\{X_t\}$ and $\{Z_t\}$ be two sequences of random variables.

If $X_t$ denotes the payoff of the $t$-th round and $Z_t$ denotes the total wealth after the $t$-th round, then the game is a **fair game** if

$$
\forall t \geq 0,\quad \mathbb{E}[X_{t + 1} | \sigma(X_1, \ldots X_t)] = 0
$$

i.e.

$$
\forall t \geq 0,\quad \mathbb{E}[Z_{t + 1} | \sigma(X_1, \ldots X_t)] = Z_t
$$

!!! warning-box "Martingale is not MC!"
    We do not require $X_t$s' independence!

### Definition of Martingale

Let $\mathcal{F}_t = \sigma(X_1, \ldots X_t)$

We say $\{Z_t\}$ is Martingale if 
- $\forall t \geq 0$, $Z_t$ is $\mathcal{F}_t$-measurable.
- $\forall t \geq 0$, $\mathbb{E}[Z_t | \mathcal{F}_t] = Z_t$

!!! remarks "Notes"

    $\{Z_t\}$ is a martingale w.r.t. $\{X_t\}$ if $\{Z_t\}$ is a martingale w.r.t. $\{\mathcal{F}_t\}$  
    $\{Z_t\}$ is a martingale if $\{Z_t\}$ is a martingale w.r.t. $\{Z_t\}$

    If $\mathbb{E}[Z_t | \mathcal{F}_t] \leq Z_t$, then we call it **super Martinegale**  
    If $\mathbb{E}[Z_t | \mathcal{F}_t] \geq Z_t$, then we call it **Sub Martinegale**

!!! normal-comment "To understand"

    The martingale keeps the expectation.


!!! remarks "Denotes"

    Let $\overline{X}_{i,j} = (X_i, \ldots, X_j)$

!!! examples "Examples"

    A 1-dimensional random walk whose each step is $X_n = \{\pm 1\}$ with probability of $1/2$, then $\displaystyle S_n = S_{n - 1} + X_n$ is a martingale.

#### Galton-Watson Process

The process digs into the population problems.

$G_t$ is the number of people in the $t$-th generation, $X_{t, k}$ be the number of offsprings of $k$-th individual in $t$-generation.

Let $\mathcal{F}_t$ be the information of the first $t$ generations, i.e.

$$
\mathcal{F}_t = \sigma(X_{1, 1}, \ldots, X_{t - 1, G_{t - 1}})
$$

and let $\displaystyle G_{t + 1} = \sum_{i = 1}^{G_t}X_{t, i}$.

Assume $\mathbb{E}[X_{t, i}] = \mu$ i.i.d. Then we have

$$
\mathbb{E}[G_{t + 1} | \mathcal{F}_t] = \mu G_t
$$

So $\mu^{-t}G_t$ is a martingale.

#### Polye's Urn

Assume a Urn contains some white balls and black balls. In each step we fetch a ball, write down its color and put it back. Then we add a ball of same color into the urn. At first the urn contains a white ball and a black ball.

We start at (we call) round $2$ (So at round $n$ the urn contains $n$ balls.) Let $X_n$ be the number of black balls after round $n$, and $Z_n = \dfrac{X_n}{n}$, then

$$
\mathbb{E}[Z_{n + 1} | \overline{X}_{2, n}] = \dfrac{1}{n + 1}\mathbb{E}[X_{n + 1} | \overline{X}_{2, n}] = \ldots = Z_n 
$$

#### Doob's Martingale

Given a Borel function $f: \mathbb{R}^n \to \mathbb{R}$, and $X_1, \ldots, X_n$. For $k = 0, 1, 2, \ldots, n$, 

$$
Z_k = \mathbb{E}[f(X_1, \ldots, X_n) | \overline{X}_{1, k}]
$$

is a martingale w.r.t. $\{X_k\}$, which is called **Doob's Martingale**

!!! remarks "Proof"

    Noting $Z_0 = \mathbb{E}[f]$ and $Z_n = f(x_1, \ldots, x_n)$

    $$
    \mathbb{E}[Z_{k + 1} | \overline{X}_{1, k}] = \mathbb{E}[\mathbb{E}[f | \overline{X}_{1, k + 1}] | \overline{X}_{1, k}] = \mathbb{E}[f | \overline{X}_{1, k}] = Z_k
    $$

Noting that $\mathbb{E}Z_t = \mathbb{E}Z_0$, then if $t = \tau$ is a stopping time, will the property still hold?

### Optional Stopping Theorem (OST)

If one of the following holds, then $\mathbb{E}[Z_\tau] = \mathbb{E}[Z_0]$
- $\tau$ almost surely bounded, i.e. $\exists n \in \mathbb{N}, \mathbb{P}[\tau \leq n] = 1$ [OST 1]
- $\mathbb{P}[\tau < \infty] = 1$ and $\exist M$ s.t. $\forall t \leq \tau, |Z_t| \leq M$ [OST 2]
- $\mathbb{E}[\tau] < \infty$ and $\exists c, \mathbb{E}[|Z_{t + 1} - Z_t| | \mathcal{F}_t] \leq c, \forall t \leq \tau$ [OST 3]


### Doob's Martingale Inequality

$\{X_t\}$ is a martingale, and $X_t \geq 0$. Then

$$
\mathbb{P}\left[\max_{0 \leq t \leq n}X_t \geq \alpha\right] \leq \frac{\mathbb{E}[X_0]}{\alpha}
$$

(This is stronger than Markov's inequality)

!!! remarks "Proof"

    Let $\tau = \min\{t | X_t \geq \alpha \} \land n$.

    Then we know that 

    $$
    \mathbb{P}\left[\max_{0 \leq t \leq n}X_t \geq \alpha\right] \overset{\text{Why?}}{=} \mathbb{P}[X_\tau \geq \alpha] \leq \frac{\mathbb{E}X_\tau}{\alpha} \overset{\text{OST 1}}{=} \frac{\mathbb{E}X_0}{\alpha}
    $$

### Azuma-Hoeffding Inequality

$\{Z_n\}$ is a martingale, and $|Z_{t} - Z_{t - 1}| \leq c_t$ with probability of $1$. Then

$$
\mathbb{P}[|Z_n - Z_0| \geq t] \leq 2 \exp \left(\frac{-t^2}{2\sum_{i = 1}^nc_i^2}\right)
$$
