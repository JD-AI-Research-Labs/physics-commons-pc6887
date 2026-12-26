# Uniform boundary decay on irregular trees

Let $D\ge2$ be a degree bound and $F$ an atomless probability distribution on $[0,\infty)$. We write $W$ for a variable of this law, $S$ for its closed support and
$$
          \omega(u)=\sup_{x\in\mathbb R}\Pr(x\le W\le x+u).
$$
Thus $\omega(u)\to0$ as $u\downarrow0$. All trees below are deterministic with independent weights of law $F$. No moment or density assumption is made.

We prove the affirmative answer to [Lam and Sen, Question 1.2](https://arxiv.org/pdf/2511.18861#page=2) **for all tree balls**, with a distribution-dependent quantitative bound. [Additional cases](rates.md) include a polynomial rate and an extension beyond tree balls.

## 1. Two messages and a shifted comparison

For a rooted finite tree the difference between the optimum matching weight and the optimum after removal of its root satisfies
$$
          X_v=\max\{0,\ \max_{i}(W_{vi}-X_i)\} ,
$$
where $i$ ranges over the children of $v$. Indeed one may leave the root alone, or match it to a child at the expense of that child's message. Deletion of a child is represented by its message being $+\infty$.

Truncate at an arbitrary depth $h$. At depth $h$ allow the whole interval $[0,\infty]$. At earlier vertices form the lower and upper messages by
$$
 \begin{aligned}
 L_v&=\max\{0,\ \max_i(W_{vi}-U_i)\},\\
 U_v&=\max\{0,\ \max_i(W_{vi}-L_i)\}.
 \end{aligned}                                                    \tag{1}
$$
Vertices with no children before the truncation have $L_v=U_v=0$. These bounds include every boundary deletion, by order reversal. Use at most $D$ children. The remaining depth at a vertex is the truncation depth minus its own depth, even if its subtree ends earlier.

For $d>0$ define
$$
    e_v(t,d)=\Pr(L_v\le t)-\Pr(U_v<t+d),
    \qquad
    P_r(d)=\sup_{v,\,t\in\mathbb R}[e_v(t,d)]_+ ,
$$
taking all trees and vertices of remaining depth at least $r$. We use the notation $[a]_+=\max(0,a)$. In particular $P_r$ decreases weakly in $r$ and in $d$. For $t<0$ the difference cannot be positive.

At a vertex of positive remaining depth and $t+d>0$, set
$$
 \begin{aligned}
      A_i&=\Pr(W_{vi}-U_i\le t),&
      B_i&=\Pr(W_{vi}-L_i<t+d).
 \end{aligned}
$$
Independence gives
$$
  A_i-B_i=\int e_i(w-t-d,d)\,dF(w),\qquad
  e_v(t,d)\le\prod_i A_i-\prod_i B_i,                              \tag{2}
$$
with equality in the second relation for $t\ge0$. This is where the proof uses disjoint descendant trees. In particular for any $t$,
$$
  [e_v(t,d)]_+\le \mathbf{1}_{\{e_v(t,d)>0\}}
                  \sum_i\int [e_i(w-t-d,d)]_+\,dF(w),
 \qquad P_{r+1}(d)\le D\Pr(W\ge d)P_r(d).                          \tag{3}
$$
For the last bound use $t\ge0$ at a positive difference and $w-t-d\ge0$ at a positive child difference. Large shifts therefore decay exponentially fast.

## 2. A uniformly accessible minimum

There is a fixed integer $H$, depending only on the support, with the following property at every vertex of remaining depth at least $H$. There is a deterministic $m_v\ge0$ depending on the local shape for which
$$
       L_v\ge m_v\ \text{almost surely},\qquad
       \Pr(U_v<m_v+\varepsilon/2)\ge p=p(\varepsilon,D,F)>0        \tag{4}
$$
uniformly for each fixed $\varepsilon>0$.

To check this, put $a=\inf S$. Take $b=\sup S$ when finite, and otherwise take any finite $b>2a$ with $b>0$. Thus $g=b-a>0$. Choose $J\ge1$ with $Jg>a$, and $H=2J+1$. Consider an operation from grandchildren values $z_{ij}\in[0,a]$ up to $v$, where $j$ runs over children of $i$. Use the maximum of the following options.

* Always include zero.
* Include $a$ if $v$ has a leaf child.
* For every nonleaf child $i$ include $\min_j z_{ij}-g$.

Apply $J$ such two-level operations from depth $2J$ upwards. They give the same result $m_v$ whether initialized at zero or $a$. Indeed a strict difference would require a maximizing nonleaf option in the larger computation, carrying a strict difference at some grandchild with value at least $g$ larger. At a minimum over grandchildren one may take a minimizer of the smaller computation. Iteration would produce a value above $a$. Early leaves simply give zero.

For bounded support the operation starting from zeros is a lower bound for $L_v$ by (1), using entering weights at least $a$ on the first step and at most $b$ on the second. For unbounded support all nonleaf options are negative, and the same lower bound follows just from the leaf option and zero.

For the other direction require weights leaving even depths through $2J$ to be at most $a+\theta$ and those leaving odd depths to be at least $b-\theta$, with $\theta=\varepsilon/(4H)$. At depth $2J$ the upper message is at most $a+\theta$. Applying the operations with initialization $a$ now bounds $U_v$ from above up to error $H\theta$. Indeed a nonleaf child has lower message at least $b-\theta$ minus the smallest grandchild upper message. Taking maxima costs no further error. The event has probability at least
$$
 p=\min\{\Pr(W\le a+\theta),\Pr(W\ge b-\theta)\}^{\,\sum_{j=1}^H D^j}>0 .
$$
This proves (4). A consequence used below is that at $d\ge\varepsilon$,
$$
 \begin{cases}
  \Pr(U_v<t+d)\ge p &\text{if }t\ge m_v-\varepsilon/2,\\
  e_v(t,d)\le-p &\text{if } m_v-\varepsilon/2\le t<m_v .
 \end{cases}                                                       \tag{5}
$$

## 3. Perturbing a path of thresholds

Fix $0<\varepsilon\le1$. We will give $N<\infty$ and $\kappa>0$ depending only on $D,F,\varepsilon$, uniform in $d\ge\varepsilon$, such that
$$
        P_{r+N}(d)\le \tfrac12 P_r(d)
            \qquad\text{if }r\ge H,\quad P_r(d)\le\kappa .        \tag{6}
$$

Choose $K$ so large that $2D\sqrt{\Pr(W>K)}<1/4$. For each $w\in S\cap[0,K]$ there is $w'\in S$ with
$$
                       \eta\le |w'-w|\le \varepsilon/8            \tag{7}
$$
for a common $\eta>0$. Indeed no point of the support is isolated by atomlessness. First choose a distinct point at distance less than $\varepsilon/16$ for each $w$, then use a finite subcover by neighborhoods on which that same point works with a positive lower bound.

Choose $N$ sufficiently large that $(N/4-1)\eta>K+1$. Take $K'\ge K+1$ large enough that $D^N N\Pr(W>K')<1/4$. In an $N$-tuple of independent weights, call a tuple good if all weights belong to $S\cap[0,K']$ and at least $N/2$ are at most $K$. Then
$$
     D^N\Pr(\text{tuple not good})
       \le D^N\{2^N\Pr(W>K)^{N/2}+N\Pr(W>K')\}\le1/2 .             \tag{8}
$$

Consider any downward path $v_0,\ldots,v_N$ with remaining depth at least $H$ throughout. For a fixed $d\ge\varepsilon$, suppose a good tuple $w_1,\ldots,w_N$ gives thresholds
$$
             t_i=w_i-t_{i-1}-d,\qquad e_{v_i}(t_i,d)>0
                    \quad(0\le i\le N),                          \tag{9}
$$
where the recursion starts at $i=1$. Necessarily $t_i\ge m_{v_i}\ge0$, and whenever $w_i\le K$ both $t_{i-1}$ and $t_i$ are at most $K$. We describe an alternative tuple from the support.

For every such $i$ select an alternative as in (7). Group the changes by the sign of $(-1)^i(w_i'-w_i)$ and use a group of at least $N/4$ indices. Leave all other weights unchanged. If the common sign is $\xi$, the new threshold at $j$ differs from $t_j$ by $\xi(-1)^j$ times the sum of magnitudes of changes through index $j$. For at least one downward-shifted threshold this pushes the new value below $m_{v_j}-\varepsilon/4$. Indeed at the last group index or the index immediately preceding it, one threshold shifts downward by at least $(N/4-1)\eta$ and had value at most $K$.

Take the first index $k$ at which the new value is at most $m_{v_k}-\varepsilon/4$. Reduce the changes through $k$ to just enough of them to reach this threshold at $k$, adding them one at a time until the threshold is reached. The overshoot is at most $\varepsilon/8$ by (7). At earlier indices any downward displacement only decreased, and any upward displacement still leaves the value at or above the original one. Thus all earlier values are at least $m_{v_j}-\varepsilon/4$ and the final one is between $m_{v_k}-3\varepsilon/8$ and $m_{v_k}-\varepsilon/4$.

Set $\lambda=\varepsilon/(16N)$. Allowing every one of these first $k$ alternative weights, including unchanged ones, to vary within $\lambda$ of its designated value changes every intermediate threshold by at most $\varepsilon/16$. Each allowed neighborhood has probability at least
$$
      \nu=\inf_{w\in S\cap[0,K']}\Pr(|W-w|<\lambda)>0              \tag{10}
$$
by compactness of the indicated part of the support. Throughout this product of neighborhoods all thresholds through $k$ are at least $m_{v_j}-\varepsilon/2$, and the final one is strictly below $m_{v_k}$.

## 4. Contraction and descent in the shift

Take $r\ge H$, write $P=P_r(d)$ and suppose (9) holds with remaining depth at least $r$ throughout. For a node on the perturbed prefix and its prescribed next child $i$, the product difference in (2) is at most
$$
       D P + \left(\prod_{\ell\ne i} B_\ell\right)
                    \int e_i(w-t-d,d)\,dF(w).
$$
Indeed replace the other $A_\ell$ by $B_\ell$ in succession, using $A_\ell-B_\ell\le P$. On this prefix $\prod_{\ell\ne i}B_\ell\ge\prod_\ell B_\ell\ge p$ by (5). Restrict the integral of the negative part to the designated neighborhood of the next perturbed value. For all other contributions the positive part is at most $P$. Hence
$$
 e_v(t,d)\le (D+1)P
    - p\int_{\text{next neighborhood}}[-e_i(w-t-d,d)]_+\,dF(w).
$$
At the final node $k$ the difference is at most $-p$ by (5). Iterating backwards using (10), and keeping the initial threshold fixed, gives
$$
             e_{v_0}(t_0,d)\le k(D+1)P-p(p\nu)^k .
$$
For example a uniform upper bound $j(D+1)P-p(p\nu)^j$ at a child gives the same bound with $j+1$ at the parent, by taking the positive part of its negative in the integral. The calculation works also at negative intermediate thresholds as $t+d>0$ throughout the perturbed prefix.

Set
$$
                       \kappa=\frac{p(p\nu)^N}{2N(D+1)} .
$$
If $P\le\kappa$, the last estimate contradicts (9). Expand (3) from a vertex of remaining depth at least $r+N$ along each possible path of length $N$. The integrand contributes only when all visited thresholds have positive differences, and is bounded by $P$ at the last node. By the contradiction just proved, each contribution is bounded by $P$ times the probability of a tuple failing (8). There are at most $D^N$ paths. This proves (6).

To make the rate explicit, take $d_0\ge1$ with $D\Pr(W\ge d_0)\le1/2$. Choose $r_0\ge H$ with $2^{-r_0}\le\kappa/2$. By (3), $P_{r_0}(d_0)\le\kappa/2$. At positive remaining depth a message in an interval of positive values of length $u$ requires at least one offer there. Conditioning on its child message and taking a union bound gives
$$
     P_r(d')\le P_r(d)+D\omega(d-d')\qquad (r\ge1,\ 0<d'\le d).
$$
Indeed only thresholds $t\ge0$ need consideration, so the interval from $t+d'$ to $t+d$ stays away from zero. Choose $\Delta>0$ with $D\omega(\Delta)\le\kappa/2$. Reduce the shift from $d_0$ to $\varepsilon$ by steps of size at most $\Delta$, applying (6) after each step. This gives
$$
 \begin{aligned}
   R(\varepsilon)&=r_0+N\lceil(d_0-\varepsilon)/\Delta\rceil,\\
   P_r(\varepsilon)&\le
           2^{-1-\lfloor(r-R(\varepsilon))/N\rfloor}\kappa
                       \qquad(r\ge R(\varepsilon)).
 \end{aligned}                                                     \tag{11}
$$

## 5. The central edge

Let $e$ be the central edge of an induced radius-$r$ tree ball. Its deletion splits the ball into two rooted trees, rooted at the endpoints. All possible boundary vertex deletions occur at depth $r$. The central edge belongs to the optimum precisely when its weight exceeds the sum of the two root messages. The choice is tie-free simultaneously for every boundary deletion almost surely, by conditioning on any one differing edge of two matchings and taking a finite union. Thus ambiguity requires
$$
                      L_1+L_2\le W_e\le U_1+U_2 .
$$
Here the two pairs are independent of each other and of $W_e$. For any fixed $t$, applying the shifted comparison twice gives
$$
    \Pr(L_1+L_2\le t)\le
          \Pr(U_1+U_2<t+2\varepsilon)+2P_r(\varepsilon).
$$
For example, condition first on $L_2$ and then on $U_1$, using a non-strict inequality for the intermediate sum. Subtract the probability that $U_1+U_2<t$ and average over $t=W_e$. This proves
$$
       \boxed{\quad \rho_r(G,e)\le
                  \omega(2\varepsilon)+2P_r(\varepsilon).\quad}    \tag{12}
$$
Taking $r$ large at fixed $\varepsilon$, then $\varepsilon\downarrow0$, proves the uniform decay claim.
