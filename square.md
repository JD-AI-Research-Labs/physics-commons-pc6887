# All subgraphs of the square lattice

For i.i.d. exponential edge weights and every finite connected nearest-neighbor subgraph of $\mathbb Z^2$, we prove
$$
                 \rho_r(G,e)\le C(5977/6000)^r .                 \tag{31}
$$
In particular this covers degree four with a positive density of short cycles. The subgraph may omit edges between its vertices. We take unit mean by scaling. The proof uses two **actual matchings** so that the constraints include bonds between nonconsecutive path vertices.

## 1. Removing one vertex

As in [rates, §3](rates.md), the threshold for the central weight is the sum of two successive vertex removal costs on graphs from which the central edge is absent. Fix one of these graphs $H$, its distinguished vertex $v_0$ and the family of allowed deletion sets $S$. All the vertices in these sets have graph distance at least $r$ from $v_0$. The family is fixed independently of the weights. Write $X(S)$ for the optimum matching weight of $H-S$ minus the optimum after also removing $v_0$, and put
$$
                       I=(\min_S X(S),\max_S X(S)).
$$
The expected length $E|I|$ bounds the contribution of this removal cost to the ambiguity probability, since the central weight has density bounded by one and is independent of the two intervals. Add the expected lengths from both recursions. This argument uses the ranges of the actual costs in place of their recursive bounds.

Fix $x\in I$. Attach a new leaf at $v_0$ with edge weight $x$. Two deletion sets give optimal matchings in which this edge is strictly preferred and strictly disfavored respectively. The component containing the leaf edge in their symmetric difference is a simple alternating path. It must reach a vertex in one of the deletion sets. Otherwise exchanging just this component between the matchings is feasible in both problems and would strictly decrease both optimum values despite preserving their sum. Thus the path visits at least $v_0,\dots,v_n$ after the leaf, with $n=r-1$. We take $r\ge4$, absorbing smaller radii in the final constant.

Put $x_0=x$, and let $x_i$ be the cost of switching the prefix from the leaf to $v_i$ in the matching containing the last prefix edge. This exposes $v_i$ and is feasible, since no vertex used in the prefix is in either deletion set. Consequently
$$
         x_i\ge0,\qquad W_{v_i v_{i+1}}=x_i+x_{i+1}
                   \quad (0\le i<n).                              \tag{32}
$$
The identity follows by alternation. We require two kinds of constraints at internal vertices $v_1,\ldots,v_{n-1}$.

* A chord $v_i v_j$ joining two of these vertices with $j>i+1$ necessarily has $j-i$ odd by bipartiteness. The alternating segment from $v_i$ to $v_j$ has both end bonds in one of the matchings. Switch this segment there, exposing both ends at a cost of $x_i+x_j$ by (32). Adding the chord proves
$$
                              W_{v_i v_j}\le x_i+x_j .              \tag{33}
$$
* Suppose $s$ outside the path $v_0,\dots,v_n$ is adjacent to an internal vertex $v_i$. It is present for both deletion choices, since its distance to the root is at most $i+1\le r-1$. In **either** matching it cannot be matched to any internal vertex, since those have partners along the path. Switching the prefix to $v_i$, removing any edge at $s$ and adding $v_i s$ thus proves
$$
          W_{v_i s}\le x_i+
            \max\big(\{0\}\cup\{W_{sw}: w\notin
                     \{v_1,\ldots,v_{n-1}\}\}\big).                \tag{34}
$$
Only actual incident edges enter the maximum. In particular it excludes *all* contacts to the internal vertices, even ones later on the path. The path endpoints are allowed in the maximum.

## 2. Integrating a fixed path

Sum over length-$n$ self-avoiding paths from $v_0$, imposing the necessary tests above. This bounds $E|I|$ after integrating over the leaf weight $x\ge0$. For a fixed path change variables from $x$ and its $n$ weights to $x_0,\ldots,x_n$ by (32). The absolute Jacobian is one. On the nonnegative orthant the density is
$$
                \exp\left(-x_0-x_n-2\sum_{i=1}^{n-1}x_i\right).
$$
Hence we gain $2^{-(n-1)}$ times a probability with independent internal variables $u_i=e^{-x_i}$ of density $2u$ on $[0,1]$. The endpoints integrate out. Each edge $f$ outside the path has independent uniform variable $Z_f=e^{-W_f}$.

Condition on all $u_i$ and on edges incident to no internal vertex. Integrating the still untested uniforms for (33)–(34) gives the product of factors
$$
     1-u_i u_j\quad\text{for each chord},\qquad
     \prod_{i\in A_s}(1-u_i M_s)\quad\text{for each }s,             \tag{35}
$$
where $A_s$ is the set of contacts in (34), and $M_s$ is the minimum of one and the uniforms on the edges in the maximum in (34). Each $s$ contributes **one** factor.

Each independent coordinate occurs in at most two factors. For $u_i$ this is because the two path edges already use two of the four directions. A remaining uniform can affect $M_s$ only at its endpoints. Therefore the expectation of the product is at most the product of the $L^2$ norms. Indeed integrate one coordinate at a time by Cauchy–Schwarz on the at most two factors using it, replacing each by its root mean square in that coordinate. The same argument applies successively to the remaining coordinates.

A chord has squared norm $1-2(2/3)^2+1/4=13/36$. If $|A_s|=t$, the squared norm for $s$ is at most
$$
          E\big[(1-4M/3+M^2/2)^t\big],                            \tag{36}
$$
where $M$ is the minimum of one and $4-t$ independent uniforms. This uses that the actual number in $M_s$ is at most $4-t$, and the polynomial inside the power is decreasing on $[0,1]$. For $t=1,2,3,4$ the respective values are
$$
             \frac{43}{60},\quad \frac{247}{540},\quad
             \frac{1661}{7560},\quad \frac1{1296}.
$$
One can expand (36) using $E[M^j]=1/\binom{j+4-t}{j}$. In each case the result is at most $(43/60)^t$.

Put $q=\sqrt{43/60}$, $h=1.182$, $z=0.84$. Then $q^{-1}\le h$ and $(\sqrt{13}/6)/q^2\le z$. Let $m_i=4-\deg_H(v_i)$ and let $C(\gamma)$ count the internal chords. The remaining two directions at each internal path vertex contribute a missing edge incidence, an internal chord incidence, an outside contact or an edge to a path endpoint. At most six incidences go to endpoints. Thus the path contributes at most
$$
          q^{-6}\,(43/120)^{n-1}\,
                    z^{C(\gamma)}\prod_{i=1}^{n-1} h^{m_i}.        \tag{37}
$$

## 3. Counting walks with missing edges

We prove
$$
          \sum_\gamma z^{C(\gamma)}\prod_{i=1}^{n-1}h^{m_i}
                                \le C (2.78)^{n-1}.               \tag{38}
$$
This is where we use the geometry of the square lattice. After the first edge, moves are straight, left or right relative to the incoming direction. Three consecutive identical turns are forbidden by self-avoidance. Whenever two consecutive turns are identical, the resulting vertex is adjacent in the lattice to the vertex three steps back. Call their possible edge the closing edge. When both vertices are internal and the closing edge is present, this accounts for one distinct chord. We use only these chords in bounding the sum from above.

The following rule places the factors on successive moves. At a vertex $v_i$ with $1\le i<n$, exclude reversal and a third identical turn. Call the remaining two or three directions admissible. Let $M$ be the set of missing directions among these, meaning that the corresponding edges are absent in $H$. Multiply by $h^{|M|}$ when leaving $v_i$. If a move completes a pair of identical turns, also multiply by $z$ if the closing edge is present, or by $h$ if missing. The latter accounts for a missing direction at the next vertex which will be excluded there as a third identical turn. Thus all missing incidences of internal vertices are paid exactly once. Accounting for the first and last possible closing edges even when one endpoint is $v_0$ or $v_n$ can reduce the weight by at most a factor $z^2$. The upper bound on the weighted sum from this rule therefore suffices up to a constant.

### Information retained along a walk

Use the following three types at the current vertex.

* Type A follows a straight move or the initial edge.
* Type B follows one left or right turn with no immediately preceding turn of the same kind.
* Type C follows two turns of the same kind.

Record the turn direction in B and C. Also retain two bits $l,r'$ indicating whether the directions to the left and right **at the preceding vertex, relative to the edge just traveled**, belonged to its missing set $M$. A direction outside that earlier admissible set is recorded as zero. For the initial edge use the actual absences at the starting vertex. In type B keep one more bit $k$ which identifies a missing closing edge if we now continue the same turn.

Here are the updates. A move giving type B uses $k_{\rm new}=l$ if turning left, and $k_{\rm new}=r'$ if turning right. This reads the side edge from two vertices before the new position. Continuing the turn once more would arrive exactly at the far end of that side edge. Thus a move giving type C uses the factor $h$ if the old $k=1$ and $z$ otherwise. This reading is exact along self-avoiding paths. Indeed if the side direction had been excluded as a reversal or third equal turn when its missing set was recorded, that direction led to an already visited vertex, which cannot be the endpoint of the pair of turns now being completed. For all moves the new $l,r'$ are computed from the current $M$ relative to the outgoing edge. In particular both new bits are zero when $M$ is empty.

### A positive bound for each state

Assign the following positive value $V$ to the state. All terminating decimals in this proof are exact rationals. In B and C write $j$ for the bit among $l,r'$ on the side opposite to the current turn direction.
$$
 \begin{array}{c|c}
    \text{type}&V\\ \hline
    A&1+0.031(l+r')\\
    B&0.886+0.084 k+0.031j\\
    C&0.680+0.031j
 \end{array}
$$
For each choice of missing directions, sum the new values times their move factors over the possible moves. The sum is at most $2.78 V$. For this upper bound allow all present admissible directions, even if some would revisit other vertices, using the given bit updates.

If $M$ is empty, the sums for the three types are bounded respectively by
$$
 \begin{aligned}
    &1+2(0.886)+0.084(l+r'),\\
    &1+0.886+0.084j+[z+(h-z)k]0.680,\\
    &1+0.886+0.084j.
 \end{aligned}
$$
The respective constant terms are at most $2.78$ times the constant terms of $V$, and $0.084\le2.78(0.031)$, $(h-z)0.680\le2.78(0.084)$.

If $M$ is nonempty, before the common factor $h^{|M|}$ a straight move costs at most $1.062$, a move giving B at most $1.001$, and a move giving C at most $h(0.711)<1.001$. With two moves left only types A or B are possible as the current state, and $h(1.062+1.001)<2.78(0.886)$. With one move left $h^2(1.062)<2.78(0.680)$. These exhaust the nontrivial cases.

Iterating the bound from the first edge, with at most four initial choices and $V$ bounded above and below by absolute positive constants, proves (38). By (37) the expected interval length is at most a constant times $(2.78\cdot43/120)^{n-1}$. Since $n=r-1$, this proves (31).
