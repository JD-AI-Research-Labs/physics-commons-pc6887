# All graphs of maximum degree at most four

For every finite connected simple graph $G$ of maximum degree at most four, with independent exponential edge weights of the same mean, we prove
$$
                 \rho_r(G,e)\le C\big((3/2)\exp(-0.4056)\big)^r .   \tag{50}
$$
This base is less than one. There is no restriction on cycles, growth or boundary sets beyond those in the definition of $\rho_r$. Use unit mean by scaling.

We give the changes to [the bipartite proof](bipartite.md). We need the notation and tests from its §1, the contact norm estimates from §3, the counting of variable uses at the start of §4, and the walk counts from §6. The estimates below handle odd cycles both on and off the path. In particular we replace the independence argument of its §2.

## 1. Chords

Use the auxiliary leaf, interval and alternating path of [square, §§1–2](square.md), with $n=r-5$ as in [bipartite, §1](bipartite.md). Work at large $r$. Fix a possible path $v_0,\dots,v_n$ after the leaf. The two actual optimal matchings and tests (32), (34), (40)–(41) are valid here. These exchanges only require that the internal path vertices already have their partners on the alternating path, with the prefix and local tests clear of the boundary. All choices of retained tests below depend just on the graph and path.

At each internal terminal index $j$ with chords to earlier internal vertices retain one of them, preferring one to $v_i$ with $i<j-2$ whenever possible. A retained chord with $j-i$ odd still satisfies (33). If $j-i$ is even put $K_j=\{j-1,j-3\}\cap(i,j)$. Then
$$
           W_{v_i v_j}\le x_i+x_j+x_k\qquad (k\in K_j).           \tag{51}
$$
Indeed the predecessor edges into $v_i$ and $v_j$ are in the same matching. Switch the prefix through $v_i$ there, and also the segment $v_k,\ldots,v_j$, whose two end edges belong to this matching. These pieces are vertex-disjoint. By (32) the losses are $x_i$ and $x_k+x_j$, and now $v_i v_j$ can be added.

Use the integration after (32), so there is a factor $2^{-(n-1)}$ and the remaining internal coordinates $u_i$ have independent densities $2u$ on $[0,1]$. After testing the chord and contact uniforms as in (42), the product whose expectation we must bound has these factors.
* Each retained chord contributes $1-u_i u_j$ if $j-i$ is odd, and otherwise
$$
                         1-u_i u_j\max_{k\in K_j}u_k .              \tag{52}
$$
* Each contact $s\in C$ contributes $g_s=\prod_{i\in A_s}(1-u_i M_s)$ with (40)–(41). In the special case of no edges from $s$ outside $P$, weaken $M_s=1$ to $M_s=3/4$.

## 2. A comparison for repeated uses of a coordinate

Take independent coordinates, including one denoted by $w$. Use $w$ in some places directly and put $t$ in all its remaining places. Write the resulting product as $\Phi(w,t)$, suppressing the other coordinates. Suppose $\Phi$ is nonnegative, nonincreasing and absolutely continuous in $t$, and put $\psi(w,t)=-\partial_t\Phi(w,t)$. We can upper bound the expectation at $t=w$ by that at an independent $t=D$ if, for almost every fixed $v$, the law of $w$ weighted by $\psi(w,v)$ dominates $D$ in stochastic order. Here we average over the other coordinates too, and skip zero total weight. Indeed
$$
  E\Phi(w,w)=E\Phi(w,1)+\int_0^1 E[\mathbf1_{\{w\le v\}}\psi(w,v)]\,dv
       \le E\Phi(w,1)+\int_0^1\Pr(D\le v) E\psi(w,v)\,dv .        \tag{53}
$$
The last expression is $E\Phi(w,D)$. A sum of nonnegative terms in $\psi$ can be checked term by term. In our applications the functions are piecewise smooth with finite one-sided limits and are continuous before taking the derivative. The minima and maxima have finitely many pieces, with denominators bounded away from zero for each fixed choice of the positive random inputs where needed. A quotient by a support approaching zero in (40) is clipped at one, so it causes no endpoint singularity.

We will use the following simple check. Suppose a weight on $w$ after integrating other coordinates is $g(p(w))$, where $p$ is nondecreasing with values in $[0,1]$ and
$$
                 g(p)=E\left[H\prod_{i=1}^{t_0}(1-pa_i)\right],
             \qquad 0\le a_i\le1,\quad H\ge0 .
$$
Assume the mean of each $a_i$, weighted by $H\prod_{j\ne i}(1-pa_j)$, is at most $c<1$ for every $p<1$. Then $g(p)/(1-cp)^{t_0}$ is nondecreasing. To see it, differentiate the product. Each term in $-g'(p)$ is bounded by $c g(p)/(1-cp)$ by the weighted mean inequality. The comparison extends by continuity. Hence the law of $w$ weighted by $g(p(w))$ dominates its law weighted by $(1-cp(w))^{t_0}$, by monotone likelihood ratio.

## 3. Separating the maxima in (52)

Replace each $u_k$ in all maxima only by one common independent $D_k$ with distribution function
$$
      F(v)=32v^2/9-32v^3/9+v^4,\qquad 0\le v\le1 .
$$
The $D_k$ are independent across indices. This substitution increases the expectation in the weak sense. Here are the details.

Apply (53) one index at a time with $w=u_k$. Each nonzero derivative term differentiates one chord maximum with respect to the indirect input. This gives
$$
               u_i u_j\,\mathbf1_{\{\text{other inputs of this maximum}\le v\}},
$$
times all undifferentiated factors with this indirect input fixed at $v$. The indicated chord does not have $k$ as endpoint. All remaining uses of $w$ are direct and give at most two terms $1-wa$ since the path takes two incidences. Pad with zeros if needed. Apply the check at the end of §2 with $p(w)=w$, $t_0=2$, $c=3/4$. We verify its mean condition for each direct coefficient.

* For a chord from $k$ to $l$ we have $a\le u_l$. Fix everything except $u_l$ in the weighted mean excluding the factor under consideration. Apart from the original density $2u_l$ and at most one factor $u_l$ from $u_i u_j$, the weight is nonincreasing in $u_l$. This includes the derivative indicator and the other direct factor. Thus the mean of $u_l$ is at most the mean under density $3u_l^2$, which is $3/4$.
* For a contact use $a=M_s$. If there is a neighbor $y$ outside $P$, then $a\le\min(1,2 Z_{sy})$. The weight excluding the factor in question is nonincreasing in this uniform. Indeed all other direct uses of $Z_{sy}$ in (41) have that sign in the product. Any use as a support in (40) increases $R_{y|z}$, decreases $U_z$ and so can only increase the corresponding $M$ in (41). The mean is therefore bounded by $\int_0^1\min(1,2x)\,dx=3/4$. If there is no such neighbor the weakening in §1 applies.

Consequently the weighted law dominates the density proportional to $2w(1-3w/4)^2$, whose distribution function is $F$. This reasoning permits shared variables, including an endpoint of one chord used inside another maximum, and is unchanged by preceding substitutions. Freeze all $D_k$ for the next step.

## 4. Separating the supports in (40)

As in [bipartite, §2](bipartite.md), for $s\in C,y\in Z$ distinguish the direct occurrence of $w=Z_{sy}$ in (41) from its uses in (40) through $R_{y|z}$. For $t_s\ge3$ omit the options using $sy$ as a support, as there. For $t_s\le2$ replace the support uses by a common independent copy $D_{sy}$ with survival
$$
                     \Pr(D_{sy}>v)=(1-v)^{23/10}.                 \tag{54}
$$
Use independent copies across edges. We prove this upper bound by (53), one edge at a time.

Put $t$ in all support uses of $w$. In the direct factor we have
$$
                         M_s=\min(m(t),w/\theta),
                     \qquad 1/2\le\theta\le1.
$$
Here $m(t)$ is nondecreasing and independent of $w$. If $s$ is active then $\theta=U_y$, which uses no copy of this edge since each $R_{z|y}$ in $U_y$ excludes the edge back to $y$ and $z\in B$. Otherwise $\theta=1$. Dependence of $m$ on $t$ is possible only at active $s$, in particular only if $t_s=1$. Every other factor depending on $t$ also comes from an active contact with one path index and has form $1-u_l M(t)$ with $M$ nondecreasing and independent of $w$. All $M$ here are independent of **all** the $u$ coordinates.

In a derivative term of (53) at $t=v$ there are two possibilities.

1. If the differentiated contact is $s$ itself, the weight contains $u_l m'(v)\mathbf1_{\{w>\theta m(v)\}}$ times factors independent of $w$. This weights the uniform by an upper interval, giving the required domination.
2. Otherwise the differentiated factor gives $u_l M'(v)$. The dependence on $w$ is through the direct factors $\prod_{i\in A_s}(1-u_i p(w))$, with $p(w)=\min(m(v),w/\theta)$. Fix all inputs except $w$ and the $u_i$ in $A_s$. Each of these $u_i$ has mean at most $3/4$ under the weight excluding its own direct factor, exactly as in §3. Only the single multiplier $u_l$ can tilt upwards. A chord between two such indices weighs downwards in each. Thus the check in §2 bounds the weighted law from below by the law of a uniform tilted by $(1-3p(w)/4)^{t_s}$.

To compare the latter with (54), increasing $m(v)$ to one can only decrease the law, by likelihood ratios. Write $g(w)=(1-(3/4)\min(1,w/\theta))^{t_s}$. Then
$$
           \frac{1}{1-w}\int_w^1 g(x)\,dx\ \ge\ \frac7{16}g(w).
$$
For $t_s=2$ we have $\theta=1$, and $g(w+(1-w)t)/g(w)\ge(1-3t/4)^2$. For $t_s=1$ the only case to check is $w<\theta$. Put $p=1-w/\theta$. The average on the left equals
$$
           1/4+(3/8)p\,\frac{\theta-w}{1-w}
              \ \ge\ 1/4+(3/8)p^2/(1+p)
              \ \ge\ (7/16)(1/4+3p/4).
$$
Use $\theta\ge1/2$, then $(1-p)(3-p)\ge0$. The density divided by the remaining mass is thus at most $16/(7(1-w))$, which by integration gives survival at least $(1-w)^{16/7}\ge(1-w)^{23/10}$. This proves (54) as an upper-bound substitution even when the path $s,y,z,s'$ in the support argument returns to $s$ or ends at another contact of the same path vertex.

## 5. Norms on the fixed path

Condition on the revised $U_z$ and all $D_k$ and apply [bipartite, §3](bipartite.md). As there, direct uniforms between $C$ and $Z$ are fresh, and after the first integration every remaining coordinate occurs in at most two factors. The estimates for contacts are unchanged. In the weakened case of §1 the norm is $(\sqrt{9/32})^{t_s}$, since $E(1-3u/4)^2=9/32$. This gives more than $a=0.2028$ per incidence and the extra $0.14$ for $t_s\ge3$ whenever required.

For (52), with $v$ the maximum of the $D_k$ used, the resulting norm is
$$
                          G(v)=\sqrt{1-8v/9+v^2/4}.
$$
Each $D_k$ occurs at most twice since only terminals $j=k+1,k+3$ can use it and each terminal has at most one retained chord. By successive Cauchy–Schwarz in these coordinates, a chord with $m=|K_j|$ costs at least $-\tfrac12\log I_m$ in negative log of the upper bound, where
$$
         I_m=\int_0^1 G(v)^2 m F(v)^{m-1} F'(v)\,dv,\qquad
         I_1=\frac{1531}{2430},\quad I_2=\frac{41546}{76545}.
$$
Thus the penalty is at least $b_\triangle=0.20$ for $j-i=2$ and $b=0.30$ for $j-i\ge4$ even. The ordinary chord with $j-i$ odd also gives at least $b$ since its norm is $\sqrt{13/36}$.

## 6. Shared supports in the extra gain

We prove exactly the allowance of [bipartite, §4](bipartite.md), still with $A_4=0.0053$. Its first steps remain valid. Ignore $z$ of degree below four at cost $B_3=0.0077$ per active incidence. The neighborhoods affected by omitted options at $t_s\ge3$ are paid for by the margin $0.14$ per such $s$. Each coordinate used in the remaining factors occurs at most six times, by the same incidence count, so use sixth norms. We check the new sixth norm bound.

Fix a retained $z$ of degree four with $h=h_z$ neighbors in $C$ and $0<w=w_z\le W=0.0645 h$, the case $w=0$ being immediate. There are $k=4-h$ options $y$ in $B$ as in (40). Indeed, $z$ has an active neighbor, so is clear of the two path endpoints, and it has no neighbor in $P$. Put $r_*=10/79$. For $1/2<v<1$ we claim
$$
                 \Pr(U_z<v)\ \ge\ k r_* v-\binom{k}{2}r_*^2 v^2 . \tag{55}
$$
In the option $y$ we can decrease its support $R_{y|z}$ by padding to three inputs, each either a uniform on an edge to **another option** of this $z$, or a variable with survival (54). Indeed the other inputs are unshared among these supports and each dominates (54). Use independent padding and quantile coupling, preserving the shared uniforms. Denote the decreased supports by $R_y^*$. They are independent of all the option uniforms $Z_{zy}$. Writing $t_y$ for the number of edges from $y$ to other options, we have
$$
 r_y=E R_y^*=\frac{1}{1+t_y+(3-t_y)23/10}\ge r_*.
$$
For two different options $y,y'$,
$$
 E[R_y^*R_{y'}^*]\ \le\
         r_*^2+\tfrac12\big[(r_y-r_*)+(r_{y'}-r_*)\big].
$$
For nonadjacent options this follows from independence and $r_y,r_{y'}<1/2$. For adjacent ones, omit their shared uniform in both minima. This gives independent variables with means $1/(t_y+(3-t_y)23/10)$ and the corresponding expression for $y'$. Substitution of $(t_y,t_{y'})=(1,1),(1,2),(2,2)$ gives the inequality since $k\le3$.

Use the first two inclusion-exclusion terms for the union of the events $Z_{zy}<v R_y^*$. Each surplus $r_y-r_*$ in the sum of the single probabilities is used at most twice with coefficient $v^2/2$ in the pair terms. This proves (55).

The function $-\log E\exp(-6w(1-U_z))$ is concave in $w$ and vanishes at zero. Thus we can estimate its ratio to $w$ from below by the value of the ratio at $W$. Write $L(t)=1-t+t^2/2-t^3/6$. Integration as in (47) gives
$$
  E\exp(-6W(1-U_z))\le Q_h
  =1-6W\int_{1/2}^1 L(6W(1-v))
                 \left[k r_* v-\binom{k}{2} r_*^2v^2\right]\,dv .
$$
Here $L(t)\le e^{-t}$ for $t\ge0$. For $h=1,2,3$ the respective lower bounds on $-\log Q_h/(6W)$ are $0.12062,0.07871,0.03795$. For $h=4$ use zero. This yields
$$
             -\tfrac16\log E e^{-6w(1-U_z)}
                       \ \ge\ 0.119 w-A_4\binom h2 .
$$
The polynomial integrations above are rational. All the log checks in §§5–6 may use $-\log u\ge 2\sum_{j=0}^{20}((1-u)/(1+u))^{2j+1}/(2j+1)$ for $0<u\le1$.

## 7. Counting paths

Use the notation of (48) and [bipartite, §6](bipartite.md). Split $N_1$ into $T_1$ when $d=1$ and the only extra predecessor is two steps back, and $J_1=N_1-T_1$ for every other return. Propagate both indicators by counting continuations as there, so $N_j=T_j+J_j$. The estimates through §6 give (48) with its exponent summand $a m_i-\gamma_0d_i$ replaced by
$$
                  a m_i+2a d_i-bJ_1-b_\triangle T_1              \tag{56}
$$
at prefix $i$. Indeed each chord costs two incidences in the baseline count. Our choice of retained chord gives the stated penalty at each return, up to bounded endpoint corrections for chords to $v_0$. Contributions of chords to $v_n$ also affect only the constant. The three other allowances of (48) are unchanged.

Use its three assignments of continuations, with these details. On an edge $ss'$ inside $C$, if both have their latest contact at the same $v_i$, break ties arbitrarily. The continuation $v_i,s,s'$ still counts for $N_3$, since $s'$ has an edge back to $v_i$. For a pair of contacts with common $z\in Z$, the assigned continuation $v_i,s,z,s'$ counts for **$J_4$**. Its terminal vertex has a contact in the prefix up to $v_i$, so it cannot have only a return two steps back. This distinction will pay for the weaker penalty on triangles.

At a prefix ending with $v_i$ denote possible next vertices by $s$. Evaluate the counts at the extension by $s$ using the argument $(s)$. Define
$$
        H_s=\min\{0.0732,\ A_3 N_2(s)+A_4 J_3(s)+B_3 M_2(s)\},
                       \qquad A_3=0.0244 .
$$
For a path actually taking the next vertex $q$, the allowances assigned at this prefix total at most $\sum_{s\ne q}H_s$. Every assigned continuation begins by going to an **outside** contact, so none begins with $q$. The cap is valid because at such an $s$ at most three edges remain besides the incoming edge. Each one going to a contact can contribute at most $A_3$. Each going to $z\in Z$ can contribute at most $3A_4+B_3=0.0236$ from pairs and degree deficiency together. This gives $3 A_3=0.0732$.

Put $\kappa=2.076$ and
$$
 \begin{aligned}
 c_3&=\kappa A_4,\qquad c_2=3c_3+\kappa A_3,\qquad c_1=3c_2,\\
 f_2&=\kappa A_3,\qquad f_1=3f_2,\qquad
 e_2=\kappa B_3,\qquad e_1=3e_2,\\
 X&=c_2J_2+f_2T_2+c_3J_3+e_2M_2,\qquad
 V=1-c_1J_1-f_1 T_1-e_1M_1-X .
 \end{aligned}
$$
All coefficients are smaller than the corresponding ones of [bipartite, §6](bipartite.md), so again $1\ge V>0.25$. Write $l=3-m-d$ for the number of moves at the current vertex and $V_s$ for the value at extension $s$. Then
$$
             \sum_q e^{\sum_{s\ne q} H_s} V_q
               \le \sum_q(V_q+\kappa H_q)\le l-3X .              \tag{57}
$$
For the first inequality $V_q\le 1-\kappa H_q$ by the choice of coefficients. Its deficit from this upper bound is multiplied by at least one on the left. It remains to show $\sum_q(1-\kappa H_q)e^{\sum_{s\ne q}H_s}\le l$. For $0\le u\le0.0732$, $\kappa u\ge2(e^u-1)\ge(l-1)(e^u-1)$ by convexity and the endpoint check. Thus
$$
        \sum_q(1-\kappa H_q)e^{-H_q}
           \le l\left(1-\sum_q(1-e^{-H_q})\right)
           \le l\prod_q e^{-H_q}.
$$
The second inequality of (57) follows by summing the count recursions, since
$$
         \sum_q V_q=l-3X-\kappa(A_3N_3+A_4J_4+B_3M_3).
$$

Finally
$$
       e^{a m+2a d-bJ_1-b_\triangle T_1}(l/3-X)
                 \le 1-c_1J_1-f_1T_1-e_1M_1-X .                  \tag{58}
$$
For $l=0$ this is immediate. The exponential is at least one, so otherwise it suffices to check $X=0$. Equality holds at $m=d=0$. For $(m,d)=(0,1),(0,2),(1,0),(1,1),(2,0)$ with $T_1=0$ respective lower bounds for the difference between right and left are $0.008,0.193,0.135,0.247,0.451$. For $T_1=1$ the cases $(0,1),(1,1)$ give $0.029,0.298$. For these checks and the endpoint in (57) use the exponential through degree seven with remainder at most $3u^8/8!$ for argument $0\le u\le1$.

Iterate (57)–(58) after the first move. The weighted count with (56) and the unused-move allowances is bounded by an absolute constant times $3^{n-1}$. The factor before the exponential in (48) proves (50).
