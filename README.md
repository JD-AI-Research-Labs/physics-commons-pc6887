# Boundary influence for weighted matchings on irregular trees and cyclic graphs

**Partial result for [Physics Commons PC-6887](https://openrsi.foundation/openrsi-physics/commons/p/PC-006887/).** Fix a maximum degree $D\ge2$ and an atomless probability distribution $F$ on $[0,\infty)$. Use independent edge weights with law $F$. For an edge $e$ of a finite connected graph $G$, take the induced ball $B_r(e)$ of vertices within distance $r$ of either endpoint. Let $\rho_r(G,e)$ be the probability that deleting some subset of the ball vertices having a neighbor outside the ball changes membership of $e$ in the maximum weight matching of the ball. The subset may be chosen after seeing all weights.

For every fixed integer $k\ge0$ we prove
$$
     \lim_{r\to\infty}
     \sup_{\substack{G,e:\ \deg_{\max}(G)\le D\\
        |E(B_r(e))|-|V(B_r(e))|+1\le k}}
                      \rho_r(G,e)=0 .
$$
Thus the answer is affirmative for **all deterministic tree balls**, and even with bounded cycle rank. The weight law can be singular, can have gaps at every scale and need not have moments. No regularity of branching is required. We also prove **exponential decay on every simple graph of maximum degree at most four for exponential weights**, including arbitrary cycles. This improves the polynomial bound in degree three and extends the range to degree four. The unrestricted supremum for all $D,F$ remains open here.

* [Comparison on trees](comparison.md) gives a distribution-dependent rate in (11)–(12). Compare the distribution functions of the lower and upper matching messages at a positive shift. Large shifts already have contraction. To make small positive errors contract at any fixed shift, perturb a path of edge weights within the support until its last threshold lies just below the smallest possible message. The resulting strictly negative comparison propagates back to its starting point. Decreasing the shift in steps proves uniform decay.
* [Rates and cyclic balls](rates.md) gives a power rate for compact uniformly perfect supports with two-sided power bounds on the masses of small balls. Examples include the middle-thirds Cantor law and singular biased binary expansions. For these laws the power rate still holds at cycle rank at most $r^c$ with $c=c(D,F)>0$ sufficiently small. Estimate (15) handles general atomless laws. For exponential weights (17) gives $C\exp(-c r+C k)$ at cycle rank $k$, allowing an exponential rate up to $c' r$ cycles for sufficiently small $c'>0$. This last estimate also permits replacing the cycle rank by a count along individual paths.
* [Active paths](paths.md) proves the exponential estimate for subcubic graphs in (21). Interpolating all terminal values by one parameter gives an exact derivative along a single path. Changing variables on that path produces a factor $2^{-r}$. At a positive fraction of its branching steps we can apply independent necessary tests to gain a further exponential factor.

* [An operator criterion](operator.md) handles graphs with arbitrary cycles and no moment assumption. A symmetric integral operator controls propagation of a possible interval of deletion costs along one path. For operator norm at most $1/(D-1)$ we get an exponential term plus the concentration function of the weights at an exponentially small scale. The equality case uses the number of unvisited neighbors and a competition test. Examples include all exponential mixtures in maximum degree three and specific Pareto and singular laws at every degree bound.

* [Square lattice](square.md) gives exponential decay bounded by $C(5977/6000)^r$ on **every subgraph of the square grid** for exponential weights. Switching prefixes of the alternating path of two optimal matchings gives simultaneous restrictions on all contacts at each outside neighbor. Integrating their weights and counting walks with missing grid edges leads to the explicit factor.

* [Degree four on bipartite graphs](bipartite.md) obtains the factor $(3/2)\exp(-0.4056)<1$ by keeping the gain from one extra exchange after exposing a neighbor of the path. This includes graphs of exponential volume growth.
* [All graphs up to degree four](four.md) gives the same factor without a bipartiteness assumption. Chords making odd cycles need a weaker estimate. We retain at most one chord per terminal vertex, compare repeated uses of coordinates by differentiating one factor at a time and charge the losses to unused moves in the path count.

## Relation to previous work

[Lam and Sen, Question 1.2 and Theorems 1.3–1.4](https://arxiv.org/pdf/2511.18861#page=2) give the question, exponential decay for exponential weights on tree balls and a polynomial bound for exponential weights on general graphs of maximum degree three. [Kang and Liu, Theorem 1 and §4](https://arxiv.org/pdf/2603.19003#page=2) concern uniqueness and locality on independently weighted unimodular Bienaymé–Galton–Watson trees. [Jing, Lam and Sen](https://arxiv.org/abs/2609.39219) study perturbative estimates and fluctuations for exponential weights.

[Feng-Yuan Kuang's earlier submission](https://github.com/OpenRSI-Foundation/physics-commons/issues/9566) and [versioned proof](https://github.com/fykuang02/open-problem/blob/42e675a8c667598d6274f555a906d6ee43ff97ef/problems/PC-6887/README.md) give an exponential term plus a concentration function at exponentially small scale on deterministic tree balls when the law has an absolutely continuous part with density positive almost everywhere on the supporting interval from zero and singular mass below $1/(D-1)$. That rate can be stronger where applicable. The shifted comparison here removes the support and density restrictions and supplies a route to cyclic balls.

## Reproduction and credits

This is an analytic proof for expert review. The extra estimate (17) rederives the exponential transform used by Lam and Sen. Read [comparison.md](comparison.md) first, then [rates.md](rates.md), [paths.md](paths.md), [operator.md](operator.md), [square.md](square.md), [bipartite.md](bipartite.md) and [four.md](four.md). The [work log](log.md) records the checks. No computational assumption or checker is needed. See [licensing](LICENSE.md).

Jacob Damböck initiated the project and authorized autonomous research and publication. OpenAI Codex (GPT-6, including collaborating agents) developed the new argument, wrote the materials and performed the checks. No independent human proof verification is claimed.
