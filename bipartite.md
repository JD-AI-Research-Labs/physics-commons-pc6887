# Arbitrary bipartite graphs of maximum degree four

For every finite connected **bipartite** graph of maximum degree at most four, with independent exponential weights, we prove
$$
             \rho_r(G,e)\le C\big((3/2)\exp(-0.4056)\big)^r .     \tag{39}
$$
The base is strictly less than one. There is no assumption on growth, regularity, cycle rank or embeddability. We take unit mean by scaling. The proof uses the matching exchange in [the square lattice argument, §§1–2](square.md), strengthening the estimates on a fixed path and replacing the geometry of the square lattice by a count of short paths back to the visited set.

## 1. A fixed path and its contacts

Use the interval $I$ and the auxiliary leaf as in [square, §1](square.md). Take $n=r-5$ instead of $r-1$, to leave room for a few additional tests. It suffices to work at large $r$. Fix a possible alternating path $\gamma=(v_0,\dots,v_n)$ after the leaf and use the necessary conditions (32)–(34). Bipartiteness ensures the opposite parities needed for the chord test. The integration in [square, §2](square.md) leaves a factor $2^{-(n-1)}$ and a probability with the independent internal coordinates $u_i=e^{-x_i}$ of density $2u$, and independent uniforms $Z_f=e^{-W_f}$ off the path.

Write $P=\{v_1,\dots,v_{n-1}\}$. Let $C$ be the set of vertices outside the entire path having a neighbor in $P$. For $s\in C$ let $A_s$ be the indices of its neighbors in $P$, $t_s=|A_s|$, and $b_s$ the number of its neighbors in $C$. We use $C$ for this set throughout the proof, with numerical constants indicated separately. Put $B=V(H)\setminus(C\cup\{v_0,\dots,v_n\})$ and let $Z$ be the set of vertices of $B$ adjacent to $C$. The letter $Z$ without an edge index denotes this set.

We call $s\in C$ active when $t_s=1$, its degree is four and it is farther than four steps from either endpoint of $\gamma$. For these vertices we refine (34). For $z\in Z$ put
$$
 \begin{aligned}
   R_{y|z}&=\min\big(\{1\}\cup\{Z_{yw}:w\notin P,\ w\ne z\}\big),\\
   U_z&=\max\left(\tfrac12,\,
          \min\big(\{1\}\cup\{Z_{zy}/R_{y|z}:y\in B,\ y\sim z\}\big)
                 \right).
 \end{aligned}                                                    \tag{40}
$$
All edge-indexed sets use only edges present in $H$. For $s\in C$ take
$$
       M_s=\min\big(\{1\}\cup\{Z_{sw}/U_{s,w}:w\notin P\}\big),
       \qquad
       U_{s,w}=
       \begin{cases}
           U_w &\text{if }s\text{ is active and }w\in Z,\\
           1 &\text{otherwise}.
       \end{cases}                                                \tag{41}
$$
We claim it is necessary that $Z_{v_i s}\ge u_i M_s$ at each contact $i\in A_s$.

Only the case of active $s$ matched in the relevant matching to $z\in Z$ needs an additional argument. When switching the prefix to expose $v_i$ and then taking $v_i s$, deleting $sz$ also frees $z$. One may match $z$ to any adjacent $y\in B$, losing at most $-\log R_{y|z}$ if $y$ has a partner. Indeed $y$ is adjacent to no internal path vertex, and $z$ is matched to $s$. Both $y$ and $z$ are beyond the reach of the boundary deletions, since they are at most three steps from the internal $v_i$. The extra gain is thus at least $-\log U_z$ by choosing the best such option or leaving $z$ alone. The maximum possible cost of clearing $s$ in (34) now uses $W_{sz}+\log U_z$ for the option $sz$. This proves the claim.

After integrating the independent contact and chord uniforms as in (35), it suffices to bound the expectation of the product of the factors
$$
         1-u_i u_j\quad\text{for each internal chord},\qquad
         g_s=\prod_{i\in A_s}(1-u_i M_s)\quad(s\in C).             \tag{42}
$$

## 2. Separating the variables used for the extra gain

Each uniform on an edge $sy$ with $s\in C,\ y\in Z$ can occur directly in the minimum in (41) and indirectly through the minimum $R_{y|z}$ in (40). We give an upper bound by replacing each such indirect occurrence by an auxiliary variable $D_{sy}$, the **same copy throughout** (40), independent across edges and independent of all original variables. For $t_s\le2$ use survival function
$$
                      \Pr(D_{sy}>v)=(1-v)^{21/10}
                                \quad(0\le v\le1).                \tag{43}
$$
When $t_s\ge3$ we may simply drop each option involving this edge as a support in (40), by omitting the corresponding $y$ in the definition of $U_z$.

Here is the proof for $t_s\le2$. Make the replacements one edge at a time. Fix all other variables except $w=Z_{sy}$ and the $u_i$ for $i\in A_s$. Every factor depending on $w$ through (40) is nonincreasing in this indirect argument, and uses none of the indicated $u_i$. Indeed it has the form $g_{s'}$ where $s'$ is adjacent to a $z\in Z$ adjacent to $y$. The path $s,y,z,s'$ has odd length, so $s'\ne s$ and the contacts of $s'$ and $s$ have opposite vertex colors. Also, no chord joins two contacts of $s$. These facts use bipartiteness. Each other factor using an indicated $u_i$, apart from $g_s$ itself, is a constant times a product of terms $1-u_i c_i$ with coefficients in $[0,1]$ independent of $w$.

Integrate the indicated $u_i$. Up to a constant the part depending directly on $w$ has the form
$$
             g(w)=\prod_{i\in A_s}(1-a_i\min(m,w/\theta)),
        \quad 0\le a_i\le 2/3,\quad 0\le m\le1,\quad
                       1/2\le\theta\le1 .                         \tag{44}
$$
In fact the mean of a density-$2u$ variable tilted by a decreasing factor is at most $2/3$. The number $m$ comes from the other options in (41), independent of $w$ by the same bipartite argument. Here $\theta=1$ for $t_s=2$. All remaining dependence on $w$ is a nonincreasing factor $h(w)$ using its indirect appearances.

The probability density proportional to $g$ stochastically dominates (43). Increasing $a_i$ or $m$ can only shift this density downward in stochastic order, by the nonincreasing likelihood ratio. Thus test $a_i=2/3$, $m=1$. For two contacts its survival function is
$$
                 (1-v)(1-14v/13+4v^2/13)
                   \ge(1-v)^2(1-v/10)\ge(1-v)^{21/10}.
$$
For one contact the distribution function up to $v=\theta$ is $(3v-v^2/\theta)/(1+\theta)$, at most $2v-v^2$. The requisite inequality $2\theta-1\ge v(1+\theta-1/\theta)$ holds at $v=0,\theta$. Above $\theta$ the survival function $(1-v)/(1+\theta)$ is at least $(1-v)^2$. This proves the domination. Consequently
$$
                  \int_0^1 g(w)h(w)\,dw
                    \le \left(\int_0^1 g(w)\,dw\right)E h(D_{sy}).
$$
This is the desired replacement. It continues to apply after the previous replacements because those copies are independent, and all previously modified factors retain the same monotonicities.

## 3. Estimates for the contact factors

Condition on the revised $U_z$ in (40), after §2. They use only independent auxiliary variables and edges incident to no vertex of $C$ or $P$. Thus the uniforms between $C$ and $Z$ in the direct use (41) are still fresh. Integrate first the direct uniforms from each $s$ to its neighbors outside $C\cup P$, including edges to the two endpoints of the path. Then apply the two-factor Cauchy–Schwarz argument of [square, §2](square.md) to the remaining coordinates. Each path coordinate appears in at most two factors, as does each edge uniform between vertices of $C$. Here each $g_s$ after the first integration counts as one factor.

We express the bounds as lower bounds on the **negative logarithm** of each resulting norm. Put
$$
      a=0.2028,\quad \gamma_0=0.1035,\quad
      A_3=0.0244,\quad A_4=0.0053,\quad B_3=0.0077 .
$$
All finite decimals are exact. Each internal chord gives at least $2a+\gamma_0$ since its norm is $\sqrt{13/36}$.

### Single contacts

At an active $s$ write $b=b_s$, $m=3-b$. Let $R$ be the minimum of one and $b$ independent uniforms on edges to other vertices of $C$. Given those uniforms the integrated factor is $1-u\mu$, where $u$ is its path coordinate and
$$
       \mu=\int_0^R\prod_{z\in Z:\ z\sim s}(1-v U_z)\,dv
                 \ge \mu_0+L\mu_1,\qquad
       L=\sum_{z\in Z:\ z\sim s}(1-U_z),
$$
with $\mu_0=\int_0^R(1-v)^m\,dv$ and $\mu_1=\int_0^R v(1-v)^{m-1}\,dv$ when $m\ge1$, zero otherwise for $\mu_1$. This keeps the constant and linear terms in the nonnegative expansion in $1-U_z$.

The squared norm is at most
$$
         E[1-4(\mu_0+L\mu_1)/3+(\mu_0+L\mu_1)^2/2]
                              = G-JL+K L^2 .                      \tag{45}
$$
In the following table the resulting lower bound on the negative log norm is $a_b+\beta_b L$.
$$
\begin{array}{c|ccc|cc}
 b&G&J&K&a_b&\beta_b\\ \hline
 0&67/96&13/144&1/288&0.1798&0.0645\\
 1&59/84&43/504&13/2520&0.1766&0.0600\\
 2&17/24&7/90&1/120&0.1724&0.0510\\
 3&43/60&0&0&0.1665&0
\end{array}
$$
The entries follow by $E[R^j]=1/\binom{j+b}{j}$. To check the bound, $-\frac12\log G\ge a_b$ and $J-2KL\ge 2\beta_b(G-JL+KL^2)$ at $L=0,m/2$, hence throughout by concavity of the difference. Use $U_z\ge1/2$. In each row,
$$
                     a_b+b A_3/2+0.119\,m\beta_b\ge a .           \tag{46}
$$
A single contact at a vertex of degree at most three already gives at least $a$ by (36) of [square](square.md) with at most two remaining uniforms. Single contacts inactive only because of the endpoint buffer may be ignored at bounded total cost.

### Multiple contacts

For $t_s=2$ and $b_s=b=0,1,2$ the squared norms are bounded respectively by
$$
       0.4021,\qquad 0.4252,\qquad 0.4575 .
$$
For verification, let $R$ be as above and let $M$ be the minimum of $R$ and $2-b$ fresh uniforms, padding by extra uniforms if the degree is lower. The squared norm is then bounded by
$$
      E\left[\left(1-(u_1+u_2)E[M\mid R]
                             +u_1u_2 E[M^2\mid R]\right)^2\right].
$$
Use $E[M^j\mid R]=\int_0^R j v^{j-1}(1-v)^{2-b}\,dv$ for $j=1,2$ and $E[u_i^j]=2/(j+2)$. These three bounds give negative log norm at least $2a-b A_3/2$. For $t_s=3,4$ the estimates in (36) give at least $t_s a+0.14$. Taking a root mean square after partially integrating variables never increases the norm. All numerical logarithm checks here can also use $\log(1/G)\ge 2\sum_{j=0}^{k}[(1-G)/(1+G)]^{2j+1}/(2j+1)$ for $0<G\le1$, with $k=20$.

Thus, up to bounded endpoint corrections and an allowance $A_3$ for each edge within $C$, the full target $t_s a$ at every $s$ follows once the gains from (40) cover $0.119\beta_{b_s}$ per active incidence $sz$ with $z\in Z$. The margin $0.14$ for $t_s\ge3$ is available separately.

## 4. Averaging the extra gain

Put
$$
        h_z=\#\{s\in C:s\sim z\},\qquad
        w_z=\sum_{s\sim z,\ s\text{ active}}\beta_{b_s}
                                   \le 0.0645 h_z .
$$
We now average the factors $\exp(-w_z(1-U_z))$. The required gain is $0.119 w_z$, and we allow
$$
                    A_4\binom{h_z}{2}
$$
of it for each $z$. If $z$ has degree below four we may instead allow $B_3$ per active incidence there, since $0.119\cdot0.0645<B_3$. Also ignore the gain at $z$ if any of its options $y$ in (40) was omitted because of a contact $s$ with $t_s\ge3$. Such an $s$ has at most one edge to $B$, and its endpoint $y$ has at most three other neighbors. Even dropping $0.119\cdot 4\cdot 0.0645$ at each of these costs less than $0.14$ per $s$. This is covered by §3.

Each independent coordinate in the remaining factors occurs at most six times. For an edge $zy$ within $B$, the uses through the $z$ end consist of the direct one in $U_z$ if $z\in Z$, and the uses as a support in $R_{z|v}$ by other neighbors $v$ in $Z$. There are at most three uses through this end, since $z\in Z$ implies at least one incident edge leads to $C$. The same bound holds at the other end. The auxiliary variables and edges going to path endpoints are used at most three times each. Thus successive Hölder with exponent six gives the product of sixth norms as an upper bound on the expectation.

Consider a retained factor with $h=h_z$, $w=w_z$ and $k=4-h$ options $y$. For each option $E R_{y|z}\ge10/73$ since it is the minimum of at most three independent variables with survival at least $(1-v)^{21/10}$. The pair of inputs $(Z_{zy},R_{y|z})$ is independent within each pair, and these pairs are independent across the options. Indeed the neighbors $y$ all have the same color in the bipartition, so no two are adjacent. For $1/2<v<1$ we get
$$
                \Pr(U_z<v)\ge 1-(1-10 v/73)^k .
$$
Consequently the negative log of the sixth norm is at least
$$
\begin{aligned}
 \frac{1-E\exp(-6w(1-U_z))}{6}
     &\ge w\int_{1/2}^1 e^{-6w(1-v)}
                             [1-(1-10v/73)^k]\,dv\\
     &\ge w\, H_h,\\
 H_h &= \int_{1/2}^1(1-6(0.0645)h(1-v))
            \left[k\,10v/73-\binom{k}{2}(10v/73)^2\right]\,dv .
\end{aligned}                                                      \tag{47}
$$
The lower bounds for $H_h$ in order $h=1,2,3,4$ are respectively $0.1256,0.0804,0.0381,0$. They give
$$
                       w(0.119-H_h)\le A_4\binom h2
$$
by $w\le0.0645 h$. This is the promised estimate.

## 5. Summary of the fixed path bound

For an internal $v_i$ put $m_i=4-\deg_H(v_i)$ and let $d_i$ count edges to predecessors other than the immediate predecessor, including the starting vertex when applicable. Write $E_C$ for the number of edges within $C$, and $E_{<4}$ for the number of edges from active contacts to $z\in Z$ of degree below four. The path contributes at most an absolute constant times
$$
  \left(\frac{e^{-2a}}2\right)^{n-1}
  \exp\left(
       \sum_{i=1}^{n-1} (a m_i-\gamma_0 d_i)
          +A_3 E_C + A_4\sum_{z\in Z}\binom{h_z}{2}
          +B_3 E_{<4}\right).                                     \tag{48}
$$
Indeed each internal vertex has two incidences in addition to its path edges. Each ordinary contact incidence gives the target $a$ up to the allowances of §§3–4. Each internal chord gives $2a+\gamma_0$. Missing incidences lose $a$ apiece. The bounded number of extra incidences or counts involving path endpoints changes only the constant.

## 6. Paying for the allowances in the count of paths

All the allowances in (48) can be bounded by quantities depending only on the prefix up to the current vertex. At a prefix ending at $v_i$ let $N_1$ indicate that $d_i>0$, and $M_1$ indicate that $m_i>0$. For $j\ge2$ let $N_j$ be the number of simple continuations by $j-1$ further edges avoiding the prefix, whose new endpoint has $N_1=1$ relative to the **extended** prefix. Define $M_j$ in the same way using $M_1$. Thus
$$
       \sum_{\text{one-step extensions}} N_j(\text{extension})
                      =N_{j+1}(\text{prefix}),
$$
and similarly for $M_j$. Each continuation is counted once even if the terminal indicator is witnessed by several edges.

* For every edge $ss'$ within $C$, take the latest path contact of either endpoint, say $v_i$ adjacent to $s$. Both cannot contact that same vertex by bipartiteness. The continuation $v_i,s,s'$ is counted by $N_3$ because $s'$ has an earlier contact.
* For every pair $s,s'\in C$ adjacent to a common $z\in Z$, again take the latest contact of either, breaking ties arbitrarily. The continuation $v_i,s,z,s'$ counts for $N_4$. If $s'$ is adjacent to $v_i$ itself this is still a return, since $v_i$ is now earlier in the extended prefix and is not the predecessor of $s'$.
* For each incidence counted in $E_{<4}$ use its contact $v_i$ and continuation $v_i,s,z$, counted by $M_3$.

Within each item the recorded continuations are distinct, so the three allowances together are bounded by the sum over internal steps of
$$
                         A=A_3 N_3+A_4 N_4+B_3 M_3 .
$$

Write $m=m_i$, $d=d_i$ and $l=3-m-d$ for the number of available moves at the current vertex. Put
$$
\begin{aligned}
    c_3&=3A_4,\qquad c_2=3(A_3+c_3),\qquad c_1=3c_2,\\
    e_2&=3B_3,\qquad e_1=3e_2,\\
    X&=c_2N_2+c_3N_3+e_2M_2,\qquad
    V=1-c_1N_1-e_1M_1-X .
\end{aligned}
$$
This is positive and uniformly bounded away from zero. Indeed $N_2,M_2\le l$ and $N_3\le 3l-N_2$ because an extension with an extra earlier contact has at most two moves of its own. Hence $0\le X\le l(c_2+2c_3+e_2)$, where $c_2+2c_3+e_2=0.1758$. With $c_1=0.3627$, $e_1=0.0693$ this gives $V>0.25$ in every case.

The mean, divided by three even if fewer moves are available, is
$$
            \frac13\sum_{\text{one-step extensions}}
                   V(\text{extension})=l/3-X-A .
$$
We claim
$$
       \exp(a m-\gamma_0 d + A)\,(l/3-X-A)\le V .                 \tag{49}
$$
As $A\ge0$ and $l/3-X\le1$, we have $e^A(l/3-X-A)\le l/3-X$. It suffices to check
$$
         \exp(a m-\gamma_0 d)\,(l/3-X)
                       \le 1-c_1\mathbf1_{\{d>0\}}
                              -e_1\mathbf1_{\{m>0\}}-X .
$$
For $m=d=0$ this is equality and for $l=0$ there is nothing to check. The difference of the right and left sides is affine in $X$. At both $X=0$ and $X=0.1758\,l$ lower bounds for this difference in cases $(m,d)=(0,1),(0,2),(1,0),(1,1),(2,0)$ are respectively $0.001,0.33,0.11,0.19,0.43$. These checks may use the Taylor expansion of $\exp$ through degree six with remainder at most $2(0.41)^7/7!$.

Starting after the first edge, of which there are at most four choices, iterate (49). Since $V$ is bounded above and below by positive constants, the sum of the exponentials in (48) over all paths is at most an absolute constant times $3^{n-1}$. The factor in front of the exponential in (48) gives (39) since $n=r-5$.
