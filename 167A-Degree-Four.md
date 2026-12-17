# Tuza's inequality for split graphs of outside degree at most four

**Carlos Ibáñez Sánchez** · Casibus Perplexis project lead  
Erdős problem 167 · Audit edition 2 · 17 December 2026

**Contributions and status.** OpenAI ChatGPT and Codex (GPT-6) contributed substantially to the mathematical arguments, Lean proofs, checks and writing of this manuscript. This is a research draft for review. No independent human review or claim of priority is implied.

## Abstract

Let a finite simple graph be partitioned into a clique and an independent set. If every vertex of the independent set has degree at most four, then the graph's triangles can be met by at most twice as many edges as there are triangles in a maximum edge-disjoint packing. The clique may have any order, and neighbourhoods in the independent set may repeat arbitrarily. We compare two covers with a single packing. For one cover, a local matching argument controls the average cost of crossing triangles. For the other, a minimum-degree induction on the remaining clique edges either produces a suitable cut or gives enough room for the first cover. We state the intermediate results separately to identify exactly where the degree bound enters.

## 1. Statement and context

For a finite simple graph $G$, let $\nu(G)$ be the maximum cardinality of a family of pairwise edge-disjoint triangles. Let $\tau(G)$ be the minimum cardinality of an edge set containing at least one edge of every triangle. Tuza's conjecture [1], listed as [Erdős problem 167](https://www.erdosproblems.com/167), asks whether $\tau(G)\le 2\nu(G)$ for every such graph.

**Theorem 1.** Suppose $V(G)=K\sqcup I$, where $K$ induces a clique and $I$ is independent. If $|N_G(x)|\le 4$ for every $x\in I$, then

$$
\tau(G)\le 2\nu(G).
$$

The hypothesis refers to the displayed partition. There is no bound on the degrees of vertices in $K$, the number of vertices in $I$, or the number of common neighbours in $I$ of two clique vertices.

Traverso Gianini [2] gives a reduction using a maximum packing through the independent set and proves a result for sufficiently large clique order. Uyar [3] treats outside degree at most three at every order, as well as a criterion based on a balanced cut of the clique. Section 5 gives a degree-four example for which that cut criterion fails. This comparison concerns one particular criterion. It does not settle whether other results in the literature imply Theorem 1.

The companion paper, *Exceptional vertices and residual cuts in Tuza's inequality for split graphs* [7], uses two lemmas below to obtain additional sufficient conditions. The present proof uses none of those extensions. Neither paper settles the question for arbitrary split graphs.

## 2. Exterior triangles and two covers

Write $n=|K|$, $q=\binom n2$ and $N(x)=N_G(x)\subseteq K$ for $x\in I$. Call $x$ a *host*. Every triangle lies in $K$ or has the form $xuv$ for a unique host $x$. In the latter case its *base* is $uv$ and its *spokes* are $xu,xv$. An exterior packing assigns to each host a matching of bases in $\binom{N(x)}2$, with no base assigned twice over all hosts. These are precisely the packings of exterior triangles. The matching condition prevents the reuse of a spoke.

Fix a maximum exterior packing of size $h$ and delete its $h$ bases from the clique. The resulting graph $F$ on $K$ has $m=q-h$ edges. Every packing of $p$ triangles of $F$ gives

$$
\nu(G)\ge h+p. \tag{1}
$$

A cut means a two-colouring, possibly constant. An edge is *internal* if its endpoints have the same colour and *crossing* otherwise. Every triangle has an internal edge.

**Lemma 2 (residual cut, after [2, Lemma 4]).** If a cut of $F$ leaves $b$ internal edges, then

$$
\tau(G)\le 2h+b. \tag{2}
$$

**Proof.** Select the deleted bases and all internal edges of $F$. This includes every internal clique edge. At host $x$ the remaining bases are the crossing edges of $F$ on $N(x)$. They form a bipartite graph. Its matching number is at most the number of bases assigned to $x$ in the fixed packing. A larger matching could replace that assignment because all its bases are unused. By König's theorem [5] a vertex cover of the bipartite graph has size at most the same number. Select the spokes from $x$ to this cover. Over all hosts at most $h$ spokes are added, proving (2). $\square$

A second construction uses independent fair colours on $K$. Its mean is the arithmetic mean over all $2^n$ colourings. Selecting the internal clique edges costs $q/2$ on average. Lemma 3 below will supply a cover of the crossing exterior triangles of mean size at most $h$. Both costs are evaluated on the same colouring. Their sum bounds the size of the union, even if a selected edge occurs more than once. Some colouring therefore gives

$$
2\tau(G)\le q+2h. \tag{3}
$$

Here is how the two covers fit together. Lemma 4 will give a packing of size $p$ in $F$ such that some cut has $b\le 2p$, or $2m\le q+4p$. In the first case (2) gives $\tau(G)\le 2(h+p)$. In the second, $m=q-h$ gives $q\le 2h+4p$, so (3) gives the same conclusion. In either case (1) finishes the proof of Theorem 1 once the two lemmas are established.

## 3. Covering crossing triangles on four neighbours

For each host let $C_x$ be any set of bases on at most four of its neighbours, and let $P_x\subseteq C_x$. The bases in $C_x$ specify the triangles to cover when crossing. Those in $P_x$ are allowed in the packing. An *option* consists of two vertex-disjoint edges of $C_x$. A base of $P_x$ is *private* at $x$ if no other $P_y$ contains it.

**Lemma 3 (lists).** Assume that every member of every option at $x$ is in $P_x$, and that $P_x\ne C_x$ implies that $x$ has a private base. Then there exists an exterior packing using only the allowed bases and, for each colouring, a cover of all crossing incidences $(x,uv)$ with $uv\in C_x$, such that the mean cover size is at most the packing size.

An incidence is covered by selecting any of $uv,xu,xv$. One selection of $uv$ works for every host. With $P_x=C_x=\binom{N(x)}2$, the hypotheses are automatic under Theorem 1. The packing in Lemma 3 then has size at most $h$, which is all that (3) needs. It can differ from the packing that defined $F$.

### 3.1. Reductions

Induct on $\sum_x |P_x|$. If it is zero, every $C_x$ is empty by the private-base hypothesis. Otherwise apply any of the following reductions when possible, using induction on the resulting instance.

**A private base at a host without an option.** Delete the host and assign it that base on return. For any cut, the crossing edges of $C_x$ are pairwise intersecting. Their bipartite graph has matching number at most one, so one spoke suffices by König's theorem. The added cost is at most the packing gain of one.

**A private base in an option.** Suppose $e$ is private at $x$ and $\{e,f\}$ is an option there. Delete $x$ and remove $f$ from both lists at every other host. On return assign both $e,f$ to $x$. Select $f$ if it crosses, at mean cost $1/2$. This covers the incidences erased at other hosts. At $x$ fix one of the four neighbours supporting the option. Select spokes to those among the other three of opposite colour to the fixed neighbour. This covers every crossing base at $x$ at mean cost $3/2$. The packing gains two, as required.

**A shared base outside all options at a host with a private base.** Suppose $x$ has a private base and $e\in P_x$ belongs also to another packing list but to no option at $x$. Delete $e$ from $P_x$ alone. No cover requirement changes and the resulting packing is still allowed.

Removing a host cannot destroy privacy at another host. In the second reduction $f$ was in $P_x$, so it was private at no other host. Erasing it from both lists cannot create an option. The third reduction keeps a private base, removes no member of an option and changes no other list. Thus the hypotheses persist, and every reduction strictly decreases the induction parameter.

### 3.2. Cost when no reduction applies

Let $E$ be the set of bases occurring in at least two packing lists. Call a host *ordinary* if it has no private base, and *special* otherwise. At an ordinary host $C_x=P_x\subseteq E$.

A special host has an option, hence four supporting vertices. The six edges on these vertices partition into three perfect matchings. Each such pair of opposite edges contributes zero, one or two edges to $C_x$. The full pairs are the options. Their edges are all shared by the second reduction, and every shared edge of $P_x$ belongs to an option by the third. A private base occurs alone in its pair. The number $r_x$ of options is consequently one or two.

Select all crossing edges of $E$, at mean cost $|E|/2$. At a special host the as yet uncovered bases lie among the single edges of the remaining pairs. If $r_x=2$, at most one such edge remains, costing at most $1/2$ on average. If $r_x=1$, at most two remain. Two such edges intersect because their being disjoint would make an option. Select a spoke at the common endpoint whenever either edge crosses. On three distinct vertices the probability of seeing both colours is $1-2/8=3/4$. The same bound holds for zero or one remaining edge. Hence four times the mean cost is at most

$$
D=2|E|+\sum_{x\ \mathrm{special}}(4-r_x). \tag{4}
$$

### 3.3. A packing that pays for this cost

Fix a private base at each special host. These bases are distinct and outside $E$. Process the ordinary hosts first and then the special ones. A shared base is available until assigned. Write $a$ for the number of assigned bases, $U$ for the unprocessed hosts and $E'$ for the available shared bases. For $e\in E'$ put $w(e)=\min(2,|\{x\in U:e\in P_x\}|)$. Consider

$$
\Phi=4a+\sum_{e\in E'}w(e)
+\sum_{x\in U\ \mathrm{special}}(4-r_x).
$$

Initially $\Phi=D$. We show how to process each host without decreasing it.

At an ordinary host extend the supporting set to four points with local dummy points if necessary. Restrict each of the three perfect matchings to available edges of $P_x$. This gives three choices, each a valid local assignment. Fix an available $e\in P_x$ and let $w$ denote its weight after processing $x$ if left available. Its current weight is $\min(2,w+1)$. Exactly one choice assigns $e$, contributing four to the first term. The other two each contribute $w$ to the second. Since

$$
4+2w\ge 3\min(2,w+1)\qquad (w=0,1,2),
$$

summing over the bases gives an average new potential at least as large as the old one. Unaffected terms agree for all choices. Select a choice attaining at least that average.

At a special host assign both edges of an available option if one exists. Their weight loss is at most four. Each other option loses at most two because each of its two available edges loses at most one unit when the host leaves $U$. Including the last term of $\Phi$, the total loss is at most

$$
4+2(r_x-1)+(4-r_x)\le 8.
$$

The assignment contributes eight. If there is no available option, at most one edge of each option remains available. Assign the fixed private base. The loss is at most $r_x+(4-r_x)=4$, equal to the gain.

All assignments are local matchings, and the availability and privacy rules prevent any repeated base. At the end $\Phi=4a\ge D$, which proves Lemma 3 by (4). $\square$

## 4. A residual packing with two possible bounds

Put $L(n)=\lfloor n^2/4\rfloor$ and $q(n)=\binom n2$. The next lemma uses the minimum-degree deletion method associated with the edge-and-triangle decomposition of Erdős, Goodman and Pósa [4]. We give the full argument because the extra unit in the second alternative matters in the companion paper.

**Lemma 4 (residual graph).** Every graph $F$ of order $n$ and size $m$ has a packing of $p$ triangles with $m\le L(n)+2p$ and at least one of the following properties.

1. Some cut has at most $2p$ internal edges.
2. $n\ge4$ and $m\le L(n-1)+2p+1$.

For $n\ge1$, direct substitution of even and odd $n$ gives

$$
L(n)-L(n-1)=q(n)-2L(n-1)=\lfloor n/2\rfloor.
$$

In particular the second alternative implies $2m\le q(n)+4p$.

**Proof.** The empty graph on zero vertices satisfies the first alternative with $p=0$. For $n>0$ take a minimum-degree vertex $v$, put $d=d_F(v)$ and $N=N_F(v)$, and choose a maximum matching of size $t$ in $F[N]$. We first show

$$
2d\le n+2t, \tag{5}
$$

with equality only when some cut has $L(n)$ crossing edges. If $N$ is saturated, then $d=2t<n$ and the inequality is strict. Otherwise unmatched vertices of $N$ are independent. Each can see at most the $n-d$ vertices outside $N$ and the $2t$ matched endpoints. Its degree is at least $d$, giving (5).

Under equality each unmatched vertex sees all those possible neighbours. When $d=n-1$ the graph is complete by minimality, and a balanced cut works. When $t=0$ the two sets $N$ and its complement have size $n/2$ and all pairs between them are edges. In the remaining case $d\le n-2$ and $t>0$. There are $d-2t=n-d\ge2$ unmatched vertices. Replace one matching edge by edges from two of them to its distinct endpoints. This contradicts maximal cardinality and proves the equality assertion.

Delete $v$ and the $t$ matching edges. The remaining graph $F'$ has $n-1$ vertices and $m'=m-d-t$ edges. Apply induction, obtaining a packing of size $p'$. The matching with $v$ gives $t$ triangles disjoint in edges from one another and from $F'$. Set $p=p'+t$. By (5),

$$
m\le L(n-1)+2p+d-t\le L(n)+2p.
$$

Equality in (5) now yields the first alternative by the cut just constructed. Hence assume $d-t\le\lfloor(n-1)/2\rfloor$.

If the second alternative holds in $F'$, then $n-1\ge4$ and

$$
m\le L(n-2)+2p+1+d-t\le L(n-1)+2p+1,
$$

which suffices. Otherwise take a cut of $F'$ with at most $2p'$ internal edges. If one side contains at most $t$ members of $N$, put $v$ there. Its incident edges add at most $t$ internal edges and the matching adds at most $t$ more. This yields the first alternative.

Suppose both sides contain more than $t$ members of $N$. The crossing graph on $N$ in $F'$ is bipartite, with matching number at most $t$ since it is a subgraph of $F[N]$. By König's theorem remove at most $t$ vertices of $N$ meeting all its crossing edges. The surviving sets $X,Y$ on the two sides are nonempty and $|X|+|Y|\ge d-t$. Every pair in $X\times Y$ is missing in $F'$. There are at least

$$
|X|\,|Y|\ge |X|+|Y|-1\ge d-t-1
$$

such pairs. There were at most $L(n-1)$ possible crossing pairs, so

$$
m'\le 2p'+L(n-1)-d+t+1.
$$

Restoring $d+t$ edges gives $m\le L(n-1)+2p+1$. Here $d\ge2t+2$, whence $n\ge4$ by (5). This proves Lemma 4 and completes the proof of Theorem 1. $\square$

## 5. A balanced-cut obstruction on 29 vertices

Take $K=\{0,\ldots,15\}$ and add thirteen hosts with neighbourhoods $\{0,1,i,i+1\}$ for $2\le i\le14$. The pair $01$ has thirteen common outside neighbours. Every balanced cut of $K$ divides some host's neighbourhood two against two.

Indeed, assume the contrary. If $0$ and $1$ are separated, each consecutive pair along $2,\ldots,15$ must have equal colours. Fourteen vertices then lie on one side. If $0$ and $1$ have the same colour, each of the seven disjoint pairs $\{2,3\},\{4,5\},\ldots,\{14,15\}$ contributes at most one vertex of the opposite colour. That colour has at most seven vertices. Both conclusions contradict balance. Theorem 1 therefore applies even where the balanced-cut hypothesis of [3] fails for the displayed partition.

## 6. Formal scope and reproducibility

The underlying record [6] is [the degree-four proof at revision c23542b5](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/PROOF.md). The Lean model assigns distinct natural-number labels to vertices and requires every edge to lie on the finite support $K\cup I$. Unused labels are isolated. Any finite graph can be relabelled in this way, preserving triangles and their edge intersections. The two lists have no duplicates and are disjoint. A base is recorded in increasing order.

- [Graph.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/Casibus/Graph.lean) and [SplitSupport.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/Casibus/SplitSupport.lean) define packings, covers, the graph hypotheses and the attained extrema.
- [CrossBridge.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/Casibus/CrossBridge.lean), [Lists.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/Casibus/Lists.lean) and [MinMatchingResidual.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/Casibus/MinMatchingResidual.lean) contain the residual cover, exterior list argument and residual alternatives, respectively.
- [DegreeFour.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/Casibus/DegreeFour.lean) combines the bounds. In namespace `Casibus.Split`, `split_degree_four` supplies witnesses and `split_degree_four_numeric` states the inequality for the attained minimum and maximum. The hypothesis `SplitHypotheses G K I` contains no cover or packing certificate.
- [SplitExample.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/Casibus/SplitExample.lean) contains the example in §5. It is separate from the proof for all orders.

With Lean 4.37.0 and Lake, run the following in a clean checkout of revision [c23542b5](https://github.com/Ovidio1988/Erdos-167-Tuza/tree/c23542b512c9cd67b1d35c2121e6932233c708c1).

```sh
lake build
lake env lean -t0 AuditDegreeFour.lean
```

The [audit](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/AuditDegreeFour.lean) inspects dependencies, allowing `propext`, `Classical.choice` and `Quot.sound`. The [archived transcript](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/VERIFICATION.txt) records the original run. The optional command `python3 -B reproducir.py --fresh` also runs LeanChecker and separate numerical experiments, using Python 3.9 or later and a C++17 compiler. The deliberately false control in that script should be rejected. LeanChecker replays declarations with Lean's kernel. These tests do not establish priority or independently certify the translation of the informal question into Lean.

## References

1. Z. Tuza. [A conjecture on triangles of graphs](https://doi.org/10.1007/BF01787705). *Graphs and Combinatorics* **6** (1990), 373–380.
2. J. P. Traverso Gianini. [Tuza's conjecture for split graphs with a sufficiently large clique part](https://github.com/jtraverso/tuza-norin-sun-palomar/blob/main/manuscript/tuza-split-draft.md). Research draft v0.4, 3 December 2026, especially Lemma 4.
3. A. Uyar. [Tuza's Conjecture for All K₉-Free Split Graphs, Exact König Kernelization, and All-Order Degree-Three Split Graphs in Lean 4](https://aliuyar.dev/math/tuza-conjecture-split-graphs/). December 2026. [Zenodo record](https://doi.org/10.5281/zenodo.24765086).
4. P. Erdős, A. W. Goodman and L. Pósa. [The representation of a graph by set intersections](https://doi.org/10.4153/CJM-1966-014-3). *Canadian Journal of Mathematics* **18** (1966), 106–112.
5. R. Diestel. [Graph Theory](https://bpb-us-w2.wpmucdn.com/u.osu.edu/dist/0/72768/files/2020/02/Reinhard_Diestel2005III.pdf). Third edition, Springer, 2005, Theorem 2.1.1 (König's theorem).
6. Casibus Perplexis. [Tuza's inequality for split graphs of outside degree at most four](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/PROOF.md). Original proof record, 16 December 2026.
7. Casibus Perplexis. *Exceptional vertices and residual cuts in Tuza's inequality for split graphs*. Companion manuscript, audit edition 2. See the [original supplement](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/SPLIT.md), 16 December 2026.
