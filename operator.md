# An operator criterion for arbitrary graphs

Fix $D\ge2$ and an atomless law $F$ of nonnegative weights. Put $d=D-1$ and define on real $L^2([0,\infty),dx)$
$$
        (Tf)(x)=\int_{[x,\infty)} f(w-x)\,dF(w),\qquad
        \lambda=\|T\|_{2\to2}.
$$
Each fixed $w$ in this average gives reflection in $w/2$ on $[0,w]$ with zero elsewhere. Thus $T$ is positivity preserving, self-adjoint and has norm at most one. For example, for nonnegative test functions the defining bilinear form satisfies
$$
        \langle g,Tf\rangle=\int dF(w)\int_0^w g(x) f(w-x)\,dx .
$$
Cauchy–Schwarz bounds this by $\|g\|_2\|f\|_2$, which also shows the formula works for equivalence classes without a density of $F$. Testing on a long enough finite interval gives $\lambda>0$.

For **all** finite connected graphs of maximum degree at most $D$, without a cycle restriction, we prove
$$
     \boxed{\quad d\lambda\le1\quad\Longrightarrow\quad
      \rho_r(G,e)\le C e^{-cr}+\omega_F(e^{-cr}) .\quad}           \tag{26}
$$
Here $\omega_F(u)$ is the maximum interval mass at length $u$ (a supremum suffices), and $c>0,C<\infty$ depend only on $F,D$. In particular this gives exponential decay when $\omega_F$ has a power upper bound. There are examples at every degree, including purely singular laws. No moments are required. The non-strict inequality includes all exponential scale mixtures at $D=3$.

## 1. Propagating an interval of possible values

Use the self-avoiding recursions for the two successive endpoint removal costs in [rates, §3](rates.md). The central edge is absent from both. There are at most $d$ children at every step including the root. The bounds $[L,U]$ in (1) apply in the original weight units, and every occurrence at depth $r$ starts with $[0,\infty]$. We will bound the expected width truncated at one. Use the same argument for any starting subgraph with root degree at most $d$, truncating at any depth $r$ without further assumptions.

At a node, every positive point $x$ of the interval $(L,U)$ can be sent to a child with
$$
                        w-x\in (L_{\rm child},U_{\rm child})
$$
up to possible endpoints. Indeed one offer formed with its child's lower message is larger than $x$, and that same offer with the upper message is smaller. Iterating along a path $\gamma=(v_0,\ldots,v_r)$ selected in this way produces
$$
                  x_0=x,\qquad x_{i+1}=W_{v_i v_{i+1}}-x_i
                    \ge0\qquad(0\le i<r).                         \tag{27}
$$
Every competing offer formed with the upper message is smaller than $x_i$. Thus if $s$ is a neighbor still available at $v_i$ **outside the entire path** and $i\le r-2$, a necessary condition is
$$
               W_{v_i s}\le x_i+\max\big(\{0\}\cup
                 \{W_{sz}:sz\text{ remains after deleting }
                              v_0,\ldots,v_i\}\big).               \tag{28}
$$
This uses only (1) with positive remaining depth at $s$. All edges in (28) are outside the path. This interval argument gives an alternative to the derivative in [paths.md](paths.md).

## 2. Bounded thresholds without moment assumptions

Choose $K$ so large that $p=\Pr(W>K)<\lambda/2$. Integrate the probability of (27) for a fixed path against $dx_0$ on $[0,K]$. The answer is
$$
                  \int_0^K T^r \mathbf1(x)\,dx
                           \le 2K\lambda^r.                       \tag{29}
$$
Indeed partition by the last index $j$ with $x_j\le K$. The first $j$ steps with $x_j\in[0,K]$ contribute at most $\langle\mathbf1_{[0,K]},T^j\mathbf1_{[0,K]}\rangle\le K\lambda^j$, and each remaining step requires an independent weight above $K$. Sum $K\lambda^j p^{r-j}$ for $0\le j\le r$. This avoids applying an $L^2$ estimate to the constant function on the half-line.

Integrating over $(L,U)\cap[0,K]$ and summing over at most $d^r$ paths gives
$$
                     E[(U\wedge K)-(L\wedge K)]
                                \le 2K(d\lambda)^r .              \tag{30}
$$
If $d\lambda<1$ this already gives the required bounded-range estimate.

## 3. The endpoint $d\lambda=1$

First, $\lambda<1$ for every law in this problem. In (27) require the first weight to be at most a fixed finite $H$ with positive probability. Conditional on survival, $x_1\le H$. Require each subsequent pair of weights to have the first at least $b$ and the second at most $a$, choosing $a<b$ so both probabilities are positive. Each pair subtracts at least $b-a$ from the threshold if both steps survive. Thus some fixed number $m$ of steps fails with uniformly positive probability, independently of the starting value. This gives $T^m\mathbf1\le1-\delta$ with $\delta>0$. By symmetry and $2|f(x)f(y)|\le f(x)^2+f(y)^2$ in its kernel we have $\lambda^m=\|T^m\|\le1-\delta$. Consequently only $d\ge2$ needs consideration at equality.

### Counting opportunities for competition

For a fixed path of length $r$ write $d_i$ for the number of unvisited neighbors at $v_i$, $0\le i<r$. Paths with at least $r/16$ steps having $d_i<d$ number at most
$$
                        d^r(1-1/d)^{r/16}.
$$
Indeed their probabilities when choosing uniformly among the available neighbors are $\prod_i d_i^{-1}$, and sum to at most one. These paths make an exponentially small total contribution by (29).

For each remaining path there are at least $7r/8-O_D(1)$ indices $i\le r-2$ with a competitor outside the entire path. To see this, each index with $d_i=d$ and no such competitor sends $d-1$ chords to later vertices. Each chord ending at $v_j$ for $j<r$ consumes one of the $d-d_j$ missing choices there, since the predecessor is also unavailable. At the final vertex there are at most $d$ incoming chords. Hence at most $r/16+O_D(1)$ full-degree steps lack an outside competitor. The other missing indices are covered by the original $r/16$ steps and the final step.

### Small thresholds at many opportunities

Put $a=\inf\operatorname{supp}F$, $b=\sup\operatorname{supp}F$. When $b<\infty$ the test function $\mathbf1_{[0,b]}$ gives $\lambda\ge EW/b$. Since $\lambda\le1/2$ and $a<EW$, we have $a<b/2$. Take $H=b/2$. In each consecutive pair of path thresholds at least one is at most $H$, by (27). Thus at least $r/4$ of the indicated opportunities have $x_i\le H$ for large $r$.

When $b=\infty$ take $H$ large enough that $2d\sqrt{\Pr(W>H)}<1$. Paths having at least $r/2$ weights above $H$ have total contribution to the bounded integral at most $K(2d\sqrt{\Pr(W>H)})^r$ by a union bound, even without imposing (27). On every other surviving path at least $r/2$ thresholds have $x_i\le H$ since $x_i\le W_{v_i v_{i+1}}$. This again gives at least $r/4$ suitable opportunities for large $r$.

In both cases $H+a<b$. Conditional on $x_0$ and all path weights satisfying the stated restrictions, select one competitor $s$ at each suitable opportunity. With probability at least a fixed $\delta'>0$ condition (28) fails. Indeed take $\eta>0$ with $H+a+2\eta<b$, require $W_{v_i s}>H+a+2\eta$ and require each remaining edge incident to $s$ to have weight at most $a+\eta$. The required edges are distinct from the path edges. Each test uses at most $D$ edges and any one edge belongs to at most $2D$ tests, since the designated $s$ is one of its endpoints and occurs at most $D$ times. Greedy selection therefore gives at least $r/(8D^2)$ independent tests. Their joint success has probability exponentially small in $r$. Multiplying (29) by this factor and summing over at most $d^r$ paths proves in all cases that the left side of (30) is bounded by $C e^{-c r}$.

## 4. Removing the cutoff and testing the central edge

Let $M_r$ be the supremum of $E[(U-L)\wedge1]$ in the vertex recursions under consideration, setting $M_0=1$. The part of the interval above $K$ can only come from children reached over edges with $W>K$. The offer of each such child can cover at most the length of its own interval, or at most its width truncated at one when bounding the truncated total. More formally apply the one-step interval inclusion in §1 on $(K,\infty)$ and use subadditivity of $u\mapsto u\wedge1$. The entering weight is independent of its child's bounds. Thus
$$
                 M_r\le C e^{-cr}+d p M_{r-1}.
$$
Here $dp<1/2$, so $M_r\le C'e^{-c' r}$ for suitable constants. This step uses no tail estimate beyond the single fixed cutoff.

Apply the bound to the two removal costs. Except with probability at most $C''e^{-c' r/2}$ the sum of their widths is at most $e^{-c'r/2}$ by Markov's inequality. Both brackets are independent of the central weight as a pair. Conditioning on the graph weights other than the central one and testing the resulting threshold interval proves (26).

## 5. Examples

* **Lacunary supports in every degree.** Suppose $F$ is concentrated on intervals $[a_j,b_j]$ with $0<a_j<b_j$ and with $[a_j/2,b_j]$ pairwise disjoint. Let $p_j$ be the respective masses. In the bilinear form at least one of $x,w-x$ lies in $[a_j/2,b_j]$ for $w\in[a_j,b_j]$. Thus for $f\ge0$,
$$
       \langle f,Tf\rangle
         \le 2\sum_j p_j\|\mathbf1_{[a_j/2,b_j]}f\|_2\|f\|_2
         \le 2\left(\sum_j p_j^2\right)^{1/2}\|f\|_2^2 .
$$
By positivity and self-adjointness this bounds the norm. Equal masses on $m\ge4d^2$ such intervals suffice. The conditional laws can be arbitrary atomless laws, for instance affine copies of the Cantor law giving exponential decay.
* **Pareto tails.** For density $\alpha(1+w)^{-1-\alpha}$ on $w\ge0$, the kernel is bounded by $\alpha/(x+y)$. Its norm is at most $\pi\alpha$. Indeed integrate against $y^{-1/2}$ to obtain the bound $\pi\alpha x^{-1/2}$, then use the symmetric weighted Cauchy–Schwarz test. Consequently all $0<\alpha\le1/(\pi d)$ give exponential decay, even though the mean is infinite.
* **Scale mixtures of exponentials.** Each exponential law of rate $u>0$ gives the rank-one kernel $u e^{-u(x+y)}$ of norm $1/2$. All probability mixtures thus satisfy (26) at $D=3$. For example, at general $D$ use $d$ equal masses at rates $u_j=100^j$, $1\le j\le d$. The nonzero spectrum is that of the Gram matrix with entries $\sqrt{u_i u_j}/(d(u_i+u_j))$. The maximum row sum is at most $(1/2+2/9)/d$, which suffices.
