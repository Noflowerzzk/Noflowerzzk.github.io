
In integrations, if we know $x'(t)$ (or we say for any small $h$, $x(h) \approx x(0) + x'(0)\cdot h$) and $x(0)$, we can know the full information of $x(t)$

## Diffusion

Actually, diffusions can be built up from local Brownian motions in the same way as differentiable functions being built up from local linear functions.

Consider the small time interval $[t, h + t]$, the increment $X_{t + h} - X_t$ behaves like a normal random variable.

$$
X_h = X_0 + \mu(0, X_0)h + \sigma(0, X_0)\sqrt{h}\cdot Z_1
$$

And for all $k \in \mathbb{N}$, 

$$
X_{(k + 1)h} - X_{kh} \sim \mathcal{N}(\mu (kh, X_{kh})h, \sigma^2(kh, X_{kh})h)
$$

Let $h \to 0$, we have

$$
\mathrm{d}X(t) = \mu(t, X(t))\mathrm{d}t + \sigma(t, X(t))\mathrm{d}B(t)
$$

where $\{B(t)\}$ is a standard Brownian motion

!!! examples "Ornstein-Uhlenbeck process (OU-process)"

    $$
    \mathrm{d}X(t) = -X(t)\mathrm{d}t + \sqrt{2}\mathrm{d}B(t)
    $$

    the standard distribution is $\mathcal{N}(0, 1)$

!!! examples "Langevin diffusion"

    In gradient descent, we have $\mathrm{d}X(t) = -\nabla f(X(t))\mathrm{d}t$. If we add some stochastic noise:

    $$
    \mathrm{d}X(t) = -\nabla f(X(t))\mathrm{d}t + \sqrt{2}\mathrm{d}B(t)
    $$

    This process no longer just finds a single local minimum. Instead, the noise term allows the process to “jump out” of local minima and explore the entire state space.

    Its stationary distribution is $p(x) \propto \mathrm{e}^{-f(x)}$

Now we will precisely define what is $\mathrm{d}X(t) = \mu(t, X(t))\mathrm{d}t + \sigma(t, X(t))\mathrm{d}B(t)$ (SDE)

### Itô Integral

!!! remarks "Riemann Integral"

    Noting that $\displaystyle \int_0^T t \mathrm{d}t = \frac{T^2}{2}$ and $\displaystyle \int_0^T F(t) \mathrm{d}F(t) = \frac{F^2(T)}{2}$

    $$
    \begin{aligned}
        \int_0^Tx \mathrm{d}x = \lim_{\Delta \to 0}\left[ - \frac{1}{2}\sum_{i = 1}^n (t_i - t_{i - 1})^2 + \frac{1}{2}\sum_{i = 1}^n(t_i^2 - t_{i - 1}^2)\right] = \frac{1}{2}T^2
    \end{aligned}
    $$

    And $F(x)$ is the same. (If $F'(x)$ is bounded)

    $$
    \boxed{\int_0^TF(x) \mathrm{d}F(x) = \frac{1}{2}\left(F^2(T) - F^2(0)\right) - \lim_{\Delta \to 0} \frac{1}{2}\sum \left(F(t_i) - F(t_{i - 1})\right)^2}
    $$

However, $B'(t)$ is not bounded!

Let $\displaystyle Q_B(T) = \lim_{\Delta \to 0}\sum_{i = 1}^n(B(t_i) - B(t_{i - 1}))^2$ (The **Quadratic Variation of $B(t)$**)

Noting that 

$$
\mathbb{E}\left[Q_B(T)\right] = \lim_{\Delta \to 0}\sum_{i = 1}^n \mathbb{E}\left[(B(t_i) - B(t_{i - 1}))^2\right] = \lim_{\Delta \to 0}\sum_{i = 1}^n(t_i - t_{i - 1}) = T
$$

$$
\operatorname{Var}[Q_B(T)] = 2\lim_{\Delta \to 0}\sum_{i = 1}^n(t_i - t_{i - 1})^2 = 0
$$

So $\displaystyle \int_0^T B(t)\mathrm{d}B(t) = \frac{1}{2}B^2(T) - \frac{1}{2}T$!

So we define **Itô Integral**:

$$
\int_{0}^T F(t)\mathrm{d}B(t) = \lim_{\Delta \to 0}\sum_{i = 1}^n F(t_{i - 1})(B(t_i) - B(t_{i - 1}))
$$

!!! remarks "The limit here"

    $X_t \overset{\mathcal{L}_2}{\to} X$ iff $\mathbb{E}\left[(X_t - X)^2\right] \to 0$

    Mean-Square limit.

Here we set the left endpoint $F(t_{i - 1})$. Choosing the other points in $[t_{i - 1}, t_i]$ will get different integral value!

In Itô Integral we choose the left endpoint due to $F(t_{i - 1})$ is independent to $B(t_i) - B(t_{i - 1})$, which results in the expectation of $F(t_{i - 1})(B(t_i) - B(t_{i - 1}))$ being zero. (A martingale!)

### Derivative

**Itô Lemma**

Noting that

$$
\frac{\mathrm{d}f(g(t))}{\mathrm{d}t} = f'(g(t))g'(t) + \frac{1}{2}f''(g(t))\frac{(\mathrm{d}g(t))^2}{\mathrm{d}t}
$$

For a diffusion $\mathrm{d}X_t = \mu_t\mathrm{d}t + \sigma_t\mathrm{d}B_t$, we have

$$
\mathrm{d}f(X_t) = f'(X_t)( \mu_t\mathrm{d}t + \sigma_t\mathrm{d}B_t) + \frac{1}{2}f''(X_t)\sigma^2_t\mathrm{d}t
$$

!!! normal-comment "Noting"

    $\displaystyle Q_B(T) = \int_0^T(\mathrm{d}B(t))^2 = T \Rightarrow (\mathrm{d}B(t))^2 = \mathrm{d}t$

This is the way to get the derivatives and the integrals!

!!! examples "Examples"

    $$
    \mathrm{d}(B_t^2) = 2B_t\mathrm{d}B_t + \mathrm{d}t
    $$

    **Geometric Brownian motion** $Y_t = \mathrm{e}^{B_t}$, 

    $$
    \displaystyle\mathrm{d}Y_t = \mathrm{e}^{B_t}\left(\mathrm{d}B_t + \frac{1}{2}(\mathrm{d}B_t)^2\right) = Y_t\mathrm{d}B_t + \frac{1}{2}Y_t \mathrm{d}t
    $$

!!! examples "OU process (2)"

    We want to get the $X_t$

    Let $f(t, X_t) = \mathrm{e}^tX_t$

    $$
    \mathrm{d}f(t, X_t) = X_t\mathrm{e}^t \mathrm{d}t + \mathrm{e}^t\mathrm{d}X_t = \sqrt{2}\mathrm{e}^t\mathrm{d}B_t
    $$

    So 

    $$
    \mathrm{e}^TX_T - X_0 = \sqrt{2}\int_0^T \mathrm{e}^t\mathrm{d}B_t
    $$

    And

    $$
    \int_0^T\mathrm{e}^t\mathrm{d}B_t = \lim_{\Delta \to 0}\sum_{i = 1}^n\mathrm{e}^{t_{i - 1}}(B_{t_i} - B_{t_{i - 1}})
    $$

    Are the sum of $n$ gaussians with each variance $\mathrm{e}^{2t_{i - 1}}(t_i - t_{i - 1})$

    So 

    $$
    \sqrt{2}\int_0^T\mathrm{e}^t\mathrm{d}B_t \sim \mathcal{N}(0, \mathrm{e}^{2T} - 1)
    $$

    Then $\displaystyle X_t = \mathrm{e}^{-T}X_0 + \sqrt{1 - \mathrm{e}^{-2T}}\xi$, $\xi \sim \mathcal{N}(0, 1)$, and $X_t \to \xi$!