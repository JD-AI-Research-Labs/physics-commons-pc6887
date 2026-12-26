# Exponential decay for every subcubic graph

Here the edge weights are exponential. We prove that for **all** finite connected graphs of maximum degree at most three,
$$
                       \rho_r(G,e)\le C e^{-c r}.                   \tag{21}
$$
This strengthens the polynomial estimate of [Lam and Sen, Theorem 1.4](https://arxiv.org/pdf/2511.18861#page=3). There is no restriction on the cycle rank. More generally the proof gives a weighted count of self-avoiding paths for any degree bound $D$.

## 1. The derivative on an active path

Use the two vertex recursions at the end of [rates, §3](rates.md), and take exponential weights of mean one by scaling. Each recursion starts at one of the central endpoints with the central edge already removed. At a node $v$ only the current subgraph remains, after deleting the preceding vertices on the path from the root. Give every edge $f$ its original variable $Z_f=e^{-W_f}$, uniform on $[0,1]$ independently across edges. All copies of the same edge in the recursion use the same variable.

At every terminal of depth $r$ set the transformed message to $t\in[0,1]$. At every earlier node the recursion is
$$
                  Y_v(t)=\min\left(1,\min_i Z_{vi}/Y_i(t)\right)   \tag{22}
$$
with division by zero giving positive infinity. In particular early leaves have value one. At $t=0,1$ the two values at the root are $e^{-L}$ and $e^{-U}$ in some order, by order reversal. For $r\ge1$ put
$$
                      M=E|Y_{\rm root}(1)-Y_{\rm root}(0)|.
$$
It suffices to add the two bounds for $M$ by the central-edge threshold argument of [rates, §3](rates.md).

For almost every sample, each message is monotone, continuous on $[0,1]$ and piecewise a constant, a multiple of $t$ or a multiple of $1/t$ on finitely many intervals in $(0,1]$. This follows by induction from (22), with positive raw variables. A nonterminal is constant near zero. For any fixed $t>0$ the minimum at each nonterminal is unique almost surely, by the independence of its incident uniforms from the whole graph after its removal. Thus uniqueness holds for almost every $t$ almost surely.

Starting at the root follow the minimizing neighbor until the constant option one wins or the path reaches depth $r$. In the second case call that path active. At differentiability and uniqueness points the absolute derivative at the root is zero in the first case and $Y_{\rm root}(t)/t$ in the second, by taking logarithmic derivatives. Monotonicity then gives
$$
          M=\sum_\gamma \int_0^1 E\left[
             \frac{Y_{\rm root}(t)}t
                 \mathbf1_{\{\gamma\ \mathrm{active}\}}\right]dt,   \tag{23}
$$
summing over the possible length-$r$ self-avoiding paths.

Fix such a path $\gamma=(v_0,\ldots,v_r)$ and condition on all nonpath uniforms. On activity, writing $x_i=Y_{v_i}(t)$ for the occurrences along the selected path, we have
$$
              x_r=t,\qquad Z_{v_iv_{i+1}}=x_i x_{i+1}
                             \quad (0\le i<r).
$$
For fixed $t>0$ this change of variables from $0<x_i<1$ for $i<r$ to the path uniforms is injective by backward substitution. Its image lies in the unit cube and contains the activity region up to null sets. The Jacobian is $\prod_{i=0}^{r-1}x_{i+1}$ by triangularity. Multiplication by $x_0/t$ leaves $\prod_{i=0}^{r-1}x_i$.

Thus the contribution of the path in (23) is at most $2^{-r}$ times the probability of **any necessary conditions for activity** under the following independent variables. Give $x_0,\ldots,x_{r-1}$ density $2x$ on $[0,1]$, give $x_r$ uniform law there (integrating $t$), and keep every nonpath $Z$ independent uniform. Use $Z_{v_iv_{i+1}}=x_ix_{i+1}$ in the conditions. This identity avoids any assumption of independence between competing subgraphs.

## 2. A loss at branching steps

At step $i$ write $d_i$ for the number of unvisited neighbors available at $v_i$, including the chosen $v_{i+1}$. Let $B(\gamma)$ count steps $0\le i<r$ with $d_i\ge2$. For every such step except the last possible step $i=r-1$, select a deterministic competing edge $v_i s$ different from the chosen one. In the graph after deleting $v_0,\ldots,v_i$, let
$$
               m_s=\min\big(\{1\}\cup\{Z_{sw}:sw
                                      \text{ still present}\}\big).
$$
Its competing message is at least $m_s$ by (22) because all inputs are at most one and this occurrence of $s$ is at depth $i+1<r$. Hence activity requires
$$
                            Z_{v_i s}\ge x_i m_s.                  \tag{24}
$$

Under the independent variables above, (24) fails with probability at least $\delta_D>0$ uniformly. Indeed the competing edge is a nonpath edge, absent from the graph defining $m_s$. Require its uniform to be below $1/8$, all nonpath uniforms in $m_s$ to be above $1/4$, and $x_i$ and every path variable used in $m_s$ to be above $1/2$. This gives the claimed violation using only a bounded number of independent coordinates. It works even when $s$ is a later path vertex.

Each test uses at most $2+2D$ coordinates. A nonpath uniform can be selected as the competing edge at most once and can occur in $m_s$ only when $s$ is one of its two endpoints. Each endpoint can be selected at most $D$ times. A path coordinate $x_j$ can occur as the explicit factor at most once and otherwise through one of at most two path edges. This requires $s$ to be among $v_{j-1},v_j,v_{j+1}$ when defined. Thus a coordinate occurs in at most $1+3D$ tests. Greedily keeping tests and discarding every test sharing a coordinate yields at least
$$
                 \frac{B(\gamma)-1}{(2+2D)(1+3D)}
$$
independent tests. Consequently for constants depending only on the degree bound
$$
                 M\le C_D\,2^{-r}
                      \sum_{\gamma} e^{-c_D B(\gamma)} .           \tag{25}
$$

## 3. Summing over paths

When $D\le3$ every $d_i$ on either recursion path is one or two, since the central edge was removed at the root and at subsequent steps the predecessor has been removed. At each step choose uniformly among the still available neighbors, stopping on failure. The probability of following a given length-$r$ path is $2^{-B(\gamma)}$, so the sum of these probabilities over the paths is at most one. Since
$$
                 2^{-r}e^{-c_D B(\gamma)}
                   \le 2^{-B(\gamma)}e^{-r\min(c_D,\log 2)},
$$
(25) proves (21).
