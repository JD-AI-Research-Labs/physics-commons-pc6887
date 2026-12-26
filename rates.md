# Rates and a bound for cyclic balls

Use the notation of [the tree comparison](comparison.md), in particular (4), (6), and (11). The results below are uniform in the deterministic shape. All constants may depend on $D$ and the law.

## 1. Two-sided power bounds on the support

Suppose $S$ is compact and uniformly perfect. Explicitly we use the property that for some $0<\xi<1$, for every $w\in S$ and $0<v\le v_0$, there is $y\in S$ with $\xi v\le|w-y|\le v$. Suppose also that for all $w\in S$, $0<u\le1$,
$$
          c u^A\le\Pr(|W-w|<u)\le C u^a,\qquad A\ge a>0.          \tag{13}
$$
In this file $a$ denotes the upper concentration exponent. Then for some $c_1>0$ the tree bound is
$$
                           \rho_r(G,e)\le C r^{-c_1}.              \tag{14}
$$

This includes all compact supports obeying (13) with $A=a$, since a sufficiently small concentric ball carries strictly less mass than the given ball. It also covers finite unions of nontrivial compact intervals with (13), even if the intervals are far from zero.

We will prove (6) with $N$ independent of $\varepsilon$. For interval supports there is a short modification of the perturbation in §3 of [the comparison](comparison.md). Choose $K,K'$ exceeding the support maximum. From every point $w$ in a component interval one can move a fixed distance $\eta>0$ in at least one direction, retaining the entire line segment in that interval. Take $\eta$ no larger than half the length of the shortest component, and use that move in place of (7). Choose $N$ fixed with $(N/4-1)\eta>K+1$. The argument by signs still gives at least one threshold shifted below $m_{v_j}-\varepsilon/4$. Now multiply all selected shifts by a common factor in $[0,1]$. At the first factor where any threshold reaches $m_{v_j}-\varepsilon/4$, every threshold is at least its corresponding lower bound minus $\varepsilon/4$. All modified weights belong to the support. Use the prefix ending at one of the reaching indices. The same neighborhoods of radius $\lambda=\varepsilon/(16N)$ give (6), now with fixed $N$.

### Gaps on all scales

For general uniformly perfect $S$ we interpolate a **sum** of signed changes, using a block of fixed length. Here is an elementary interval fact. Given $m$ anchors $w_i\in S$, any signs and $0<v\le v_0$, the sums of signed changes $w_i'-w_i$ with $w_i'\in S$ and $|w_i'-w_i|\le v$ contain an interval through zero of length at least $m\xi v/2$, for all $m$ larger than a constant depending only on $\xi$.

Build a compact binary subset at each anchor. Starting at center $w$ with radius $v$, take children centered at $w$ and at a point of $S$ at distance between $\xi v/2$ and $v/2$ from $w$, both of radius $\xi v/16$. Iterate with the child centers and radii. The nested construction stays within the parent interval. Its limits lie in $S$, and include every center since one can keep it at every subsequent step. The hull of the limits from a node of radius $u$ has length between $\xi u/2$ and $2u$. Both child hulls therefore have length at least $b=\xi^2/64$ times the parent length. These properties survive translations and sign changes.

The sum of the $m$ hulls is filled by sums of limit points. To realize a target in the sum, split a longest current hull into its two child hulls. At all times the shortest length is at least $b$ times the longest, by induction. Take $(m-1)b\ge1$. Then the sum of the other lengths is at least the longest length, so the two choices of child give overlapping intervals of attainable hull sums and together cover the old interval. Keep a child that preserves the target. Every hull shrinks to zero since at least one coordinate is split infinitely often and the lengths stay comparable. The resulting limit points prove the claim.

### Finding a block and varying the thresholds

Fix such an $m$ and put $L=m+1$. Take $q>0$ with $D^2 q^{1/L}<1/4$. Fix $h>0$ so small that $L\omega(h)<q/2$, and set $v=\min(v_0,h/(4L))$. Almost surely a draw $w$ has support points arbitrarily close on both sides. The exceptions among support points are endpoints of complementary intervals, a countable set. Thus one may fix $\tau>0$ so small that except with probability at most $q/2$ the first weight of an $L$-block has alternative support points in **both** directions with changes between $\tau$ and $\xi v/4$ in magnitude.

Consider (9), initially without changing the tuple. Partition the first half of a path of length $N=2nL$ into $n$ such blocks. For any one block declare failure if the first-weight condition fails, or if any of the thresholds $t_j$ generated in the block belongs to $[m_{v_j},m_{v_j}+h)$. Given every weight preceding the block the failure probability is at most $q$. For the threshold test simply condition on all weights before the relevant $j$ and use the fresh weight $w_j$. Call a tuple good if at least one block succeeds and all weights lie in the compact support. Then $D^N\Pr(\text{not good})\le D^N q^n\le1/2$, the replacement for (8) at any fixed initial threshold, path and shift. The dependence of goodness on those deterministic parameters is harmless in the expansion of (3).

At a successful block on a positive path (9), each generated threshold is at least $m_{v_j}+h$. The last $m$ weights of this block can realize the interval of signed changes just constructed, using signs $(-1)^i$ at path indices $i$. Translating by the two alternative signed changes of the first weight gives two intervals overlapping the initial interval. Thus *every* signed total in $[-\tau,\tau]$ is available, with intermediate thresholds perturbed by at most $Lv\le h/4$. For an index $j$ after this block, a signed total $z$ changes $t_j$ by $(-1)^j z$.

Choose $K,K'$ above the support maximum. In the last $N/2$ steps, at each weight select a possible change in $S$ of size in $[\xi u,u]$, with $u=\min(\tau,v_0)$. Use at least $N/4$ of common signed direction $\sigma$ as in §3 of [the comparison](comparison.md). Choose $n$ large enough that $(N/4-1)\xi u>K+1$. Using all such changes sends some threshold after the block below $m_{v_j}-\varepsilon/4$ by the same last-index argument.

Add these changes one at a time until the first time any threshold after the block would reach or fall below $m_{v_j}-\varepsilon/4$. Omit that last change. In its place vary the signed block total from zero to $\sigma$ times the magnitude of the omitted change. At the threatened index the final effect is exactly the same, since it is at or after the omitted index. All thresholds after the block vary linearly in the total, including thresholds before the omitted index. Stop at the first total at which any of them reaches its prescribed lower barrier. This is feasible even on a disconnected support because only the total needs to vary continuously. Earlier thresholds in and before the block remain at or above $m_{v_j}$. Thus we have the perturbed prefix needed in §4 of the comparison. Allowing neighborhoods of size $\varepsilon/(16N)$ again proves (6).

### Deduction and examples

By (13), both $p$ in (4) and $\nu$ in (10) are bounded below by fixed positive powers of $\varepsilon$ times constants, and $\omega(u)\le C' u^a$ by centering at a support point of any interval of positive mass. Consequently $\kappa\ge c\varepsilon^B$ for some $B<\infty$ and in (11) one may take $\Delta=c'\varepsilon^{B/a}$ with small enough $c'$. Thus $R(\varepsilon)\le C\varepsilon^{-B'}$ for some $B'>0$. Taking $\varepsilon=r^{-1/(2B')}$ leaves $P_r(\varepsilon)$ exponentially small in $r$ and proves (14).

This includes purely singular laws. For example take $W$ equal to a constant $b\ge0$ plus a binary expansion with independent digits of bias $p\in(0,1)\setminus\{1/2\}$. The strong law of large numbers for digit frequencies shows singularity relative to Lebesgue measure. There are no atoms. Each dyadic interval of level $j$ in the shifted unit interval has mass between $\min(p,1-p)^j$ and $\max(p,1-p)^j$. A ball centered on the support contains one dyadic interval of comparable length and meets at most a constant number of those intervals, giving (13).

For an example with disconnected support on all scales, take the usual equal-weight middle-thirds Cantor law. Then (13) holds with $A=a=\log 2/\log 3$ by the analogous argument on retained intervals. We obtain a polynomial rate here as well.

## 2. Arbitrary atomless laws and a controlled number of cycles

Let $B=B_r(e)$ be the induced ball in the question, with cycle rank
$$
                       k=|E(B)|-|V(B)|+1 .
$$
For $l=\lfloor(r+1)/(k+1)\rfloor-1\ge1$, put $C_k=64(k+1)$. Then for $K,t,\varepsilon>0$ with $\varepsilon\le1$,
$$
 \rho_r(G,e)\le \omega(2t)+
       C_k\left[D\Pr(W>K)+\frac{\varepsilon+K P_l(\varepsilon)}t\right].
                                                                    \tag{15}
$$
In particular, for each fixed atomless law and each fixed bound on $k$ the decay is uniform over the allowed graphs and edges. Under the assumptions of §1 giving (14), it is polynomial even for $k\le r^{c_2}$ with $c_2>0$ sufficiently small.

### Finding a smaller ball

Take a spanning tree of $B$ containing $e$ and connecting every other vertex to its preceding distance layer by a parent edge. The omitted $k$ edges have levels equal to the larger layer index of their endpoints. Sort these levels, adding 0 at the beginning and $r+1$ at the end. Take a largest gap, from $b$ to $b'$. It has length at least $(r+1)/(k+1)$. Put $B'=B_{b'-1}(e)$. All omitted edges in $B'$ have endpoints of distance at most $b$ from the central endpoints.

A change induced at the original boundary implies ambiguity under deletions at the boundary of $B'$ as well. If the two radii are equal this is immediate. Otherwise, restrict each optimal matching to $B'$. A vertex matched to the exterior is removed from $B'$, and these removed vertices can only be in the outermost layer of $B'$. The restriction is optimal after these removals, since an improvement would improve the whole matching. Every ambiguity between two deletion sets implies disagreement with the no-deletion choice for at least one set. This uses almost sure simultaneous uniqueness, as in the tree proof.

### A forest with at most two contacts per piece

Delete from $B'$ the surviving omitted edges and also $e$. We have two rooted trees at the endpoints of $e$. In these trees mark the endpoints of all the deleted edges, including the two roots. There are at most $2(k+1)$ marked vertices. Take the union of their paths to their respective roots. This entire subforest lies at levels at most $b$. Mark also each branching vertex in the subforest, that is, each having at least two children in it. There are now at most $4(k+1)$ marks since all leaves were already marked.

Cut every edge of the subforest incident with a mark and include those edges with the previously deleted edges in a set $J$. Then $B'\setminus J$ (edge removal) consists of at most $8(k+1)$ trees. Indeed there is one piece per mark and at most one further piece for the interior of each chain between successive marks, including all attached branches outside the subforest. Every piece has at most two distinct vertices incident to $J$. A piece at a mark has only the mark itself, and a chain piece has at most the two ends of the remaining chain. These contacts all lie at levels at most $b$ and thus at graph distance at least $b'-1-b\ge l$ from the outer layer of $B'$.

### Comparing the matching values

Fix any boundary deletion set $S_0$ in $B'$. All contacts remain present, so every matching $A\subseteq J$ is feasible. Compare the best matching using **exactly** $A$ among $J$ to the best one using none of $J$. Their value difference is
$$
             H_A(S_0)=\sum_{f\in A} W_f
                     -\sum_{P} X_{P,I_P(A)}(S_0),                \tag{16}
$$
where $P$ ranges over the pieces, $I_P(A)$ is the subset of contacts used in $P$, and $X_{P,I}(S_0)$ is the loss in optimum weight on deleting $I$ from the piece already restricted by $S_0$. This identity follows by optimizing separately within every piece. For each of its at most four subsets $I$, telescope the loss into at most two successive single-vertex removal costs by deleting the contacts of $I$ in a fixed order.

Each single cost is bracketed simultaneously for every $S_0$ by (1) on the radius-$l$ rooted tree in that piece after the fixed preceding removals, before deleting $S_0$. Indeed no possible boundary deletion is closer than $l$, and any messages entering at depth $l$ are permitted. These brackets use only piece edges. There are at most $C_k$ occurrences across all pieces, subsets and positions, since each subset in a given piece uses the same costs in every $A$ inducing that subset. For each bracket $[L,U]$ we have $\Pr(U>K)\le D\Pr(W>K)$ by (1), and
$$
 E[(U\wedge K)-(L\wedge K)]\le \varepsilon+K P_l(\varepsilon).
$$
For the latter integrate the shifted comparison of distribution functions over $[0,K]$. The shift costs at most $\varepsilon$ after integration, including any atom at zero.

Except with probability bounded by the bracket term in (15), all upper bounds are at most $K$ and the **sum** of widths over all occurrences is at most $t$, by the union bound and Markov's inequality. No independence of these brackets is needed.

Now maximize (16) separately over matchings containing $e$ with $W_e$ subtracted, and over matchings omitting $e$. Call the two resulting maxima $V_1(S_0),V_0(S_0)$. The decision threshold $V_0(S_0)-V_1(S_0)$ is independent of $W_e$ as a whole family over $S_0$. On the good event each of the two maxima varies by at most $t$ over the entire family, so all thresholds fit in an interval of length $2t$. Conditioning on all weights other than $W_e$ proves (15).

For fixed $k$, first take $t$ small, then $K$ large, then $\varepsilon$ small, and finally let $l$ grow using (11). Under the assumptions giving (14) take $K$ above the support maximum, $\varepsilon=l^{-1/(2B')}$ and $t=\sqrt{\varepsilon}$. Both the concentration term and the bracket before multiplication by $C_k$ decay polynomially in $l$. Since $l\ge c r^{1-c_2}$ for $k\le r^{c_2}$ with $0<c_2<1$, the linear factor in $k+1$ is absorbed for sufficiently small $c_2$.

## 3. Exponential weights and the number of cycles met along a path

For exponential weights we improve the cycle allowance to
$$
                   \rho_r(G,e)\le C\exp(-c r+C k).                 \tag{17}
$$
In particular the decay is exponential at $k\le c_3 r$ for sufficiently small $c_3>0$. We can use a smaller path-dependent count in place of $k$ as specified below. Scale the weights to unit mean.

Use the general vertex removal recursion and the exponential transform from [Lam and Sen, §§2–3](https://arxiv.org/pdf/2511.18861). We give the details to separate the steps at which correlation matters. Consider the cost of deleting a vertex $v$ from a graph $H$. It obeys the recursion at the start of [comparison.md](comparison.md) with the child messages now equal to the individual costs of deleting each neighbor $i$ in $H-v$. Indeed compare leaving $v$ free with matching it to each possible neighbor. Recurse in the component of $i$ in $H-v$, so each path is self-avoiding. The child costs can be dependent. Form the same lower and upper bounds (1) with unrestricted messages at depth $r$. They bracket every such cost if no boundary deletion occurs closer than $r$ in the starting graph. A deleted vertex encountered at depth $r$ is allowed by the infinite boundary value. When a later deletion disconnects the graph, removal costs in each component are unchanged by discarding the other components.

Write $p_v=E[e^{-L_v}]$ and $q_v=E[e^{-U_v}]$. At positive remaining depth
$$
 \begin{split}
 p_v &= E\,\Phi((e^{-U_i})_i),\qquad
 q_v = E\,\Phi((e^{-L_i})_i),\\
 \Phi(x)&=\int_0^1\prod_i(1-t x_i)\,dt .
 \end{split}                                                       \tag{18}
$$
This follows by conditioning on the graph after removal of $v$. The incident edge weights are independent of it and of one another, and $e^{-W}$ is uniform on $[0,1]$. Thus $1/(D+1)\le q_v\le p_v\le1$. At remaining depth at least two any nonleaf has $p_v\le1-1/(2(D+1))$ by retaining one factor of the product. For a leaf $p_v=q_v=1$.

At positive remaining depth set $T_v=\log(p_v/q_v)$. At remaining depth at least three, suppose first that $v$ lies on no cycle of its current component. Each child then lives in a separate component and by multilinearity $p_v=\Phi(q)$, $q_v=\Phi(p)$ on the child vectors. We claim
$$
                          T_v\le (1-c_D)\max_i T_i                 \tag{19}
$$
with $c_D>0$ (empty maximum zero). In logarithmic coordinates the absolute derivative sum over the varying inputs $p_i>q_i$ is
$$
              \frac{\sum_{i:\,p_i>q_i} x_i|\partial_i\Phi(x)|}
                   {\Phi(x)},\qquad q_i\le x_i\le p_i .
$$
The numerator summed over **all** inputs equals $\Phi(x)-\prod_i(1-x_i)$ by integration by parts. If no child is a leaf the subtracted product is at least $(2(D+1))^{-D}$. If there is a leaf, its derivative term is omitted and is at least $\int_0^1 t(1-t)^{D-1}\,dt>0$. As $\Phi(x)\le1$ this gives (19) by integration along a log-linear segment.

At any other step of remaining depth at least three we still have
$$
          T_v\le (D+1)(p_v-q_v)
             \le \tfrac12(D+1)\sum_i(p_i-q_i)
             \le \tfrac12 D(D+1)\max_i T_i .                       \tag{20}
$$
Indeed $|\partial_i\Phi|\le 1/2$ pointwise in (18), and $e^{-L_i}\ge e^{-U_i}$ under the actual coupling. This estimate needs no independence among children.

On each path there are at most $k$ uses of (20) for any starting subgraph of $B$. Each occurs at a vertex on a cycle, so deleting the vertex decreases the total cycle rank by at least one, even before discarding components. For instance two neighbors remain in the same component, so the number of new components is strictly less than the removed degree. Since $T_v\le\log(D+1)$ at remaining depth one or two, iteration gives
$$
                        T_{\rm root}\le C\exp(-c r+C k)
$$
for $r\ge1$.

Finally write $e=uv$. Compare the optimum without $e$ to the best matching containing $e$. The threshold for $W_e$ is the sum of the removal cost at $u$ in $B$ with edge $e$ removed, then the removal cost at $v$ with $u$ removed as well, each with the specified boundary deletions. The two depth-$r$ recursions bracket these costs simultaneously for every boundary choice. All their edges are independent of $W_e$. Conditional on the remaining weights the probability of ambiguity is bounded by the difference of the two exponential tails at the sums of lower and of upper bounds. The difference of the two products is at most the sum of the two individual differences. Taking expectations gives at most $\sum_{\rm roots}(p_v-q_v)\le\sum_{\rm roots} T_v$, proving (17). In place of $k$ we can take the largest number of vertices on current cycles encountered on a single recursion path in either tree up to depth $r-1$. This can be much smaller when the cycles are in different branches.
