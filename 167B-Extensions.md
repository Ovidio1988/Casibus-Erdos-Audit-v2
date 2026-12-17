# Exceptional vertices and residual cuts in Tuza's inequality for split graphs

**Carlos Ibáñez Sánchez** · Casibus Perplexis project lead  
Erdős problem 167 · Audit edition 2 · 17 December 2026

**Contributions and status.** OpenAI ChatGPT and Codex (GPT-6) contributed substantially to the mathematical arguments, Lean proofs, checks and writing of this manuscript. This is a research draft for review. No independent human review or claim of priority is implied.

## Abstract

We give sufficient conditions for the inequality between triangle covers and edge-disjoint triangle packings in a split graph. For clique order $n$, it suffices that the sum of $\lfloor d(x)/2\rfloor$ over outside vertices of degree above four be at most $\lfloor n/2\rfloor$. Alternatively, the union of their neighbour pairs may have size at most $3\lfloor n/2\rfloor+1$. The first condition permits one arbitrary outside degree. A different argument permits unrestricted outside degrees whenever $8(|I|+1)\le n$, where $I$ is the independent set. We also give two certificates combining local choices with a global packing and derive necessary conditions on a hypothetical counterexample. None of the certificates is assumed to exist for every split graph.

## 1. Main results

For a finite simple graph $G$, write $\nu(G)$ for the maximum number of pairwise edge-disjoint triangles and $\tau(G)$ for the minimum number of edges meeting every triangle. Tuza's conjecture [1], [Erdős problem 167](https://www.erdosproblems.com/167), asks whether $\tau(G)\le 2\nu(G)$ always holds.

Throughout, $V(G)=K\sqcup I$, where $K$ induces a clique and $I$ is independent. Put

$$
n=|K|,\qquad j=\lfloor n/2\rfloor,\qquad
q=\binom n2,\qquad L(n)=\lfloor n^2/4\rfloor.
$$

Thus $2L(n)=q+j$. For $x\in I$ write $N(x)=N_G(x)\subseteq K$ and $d(x)=|N(x)|$. Call $x$ a *host*. Every triangle either lies in $K$ or has exactly one host $x$. In the second case the triangle $xuv$ has *base* $uv$ and *spokes* $xu,xv$. An exterior packing through $H\subseteq I$ consists of pairwise edge-disjoint triangles with hosts in $H$. Equivalently, a matching of bases is assigned to each $x\in H$ on its neighbours, with no base assigned at two hosts.

**Theorem 1 (exceptional vertices).** Choose $H\subseteq I$ containing every vertex with $d(x)>4$. Let $a$ be the maximum size of an exterior packing through $H$, and let $B_H=\bigcup_{x\in H}\binom{N(x)}2$ count distinct pairs. Each of the following conditions separately implies $\tau(G)\le2\nu(G)$.

1. $a\le j$.
2. $|B_H|<2a+j$.
3. $|B_H|\le 3j+1$.
4. $\sum_{x\in H}\lfloor d(x)/2\rfloor\le j$.

In particular any one host may have arbitrary degree when all other outside degrees are at most four. If that host sees the entire clique, one can also move it into the clique. The statement covers all its intermediate degrees as well. Condition 3 allows arbitrarily many exceptional hosts with neighbourhoods contained in a common set of eight clique vertices when $n=20$, since $\binom82=28\le31$.

**Theorem 2 (few hosts).** If $8(|I|+1)\le n$, then $\tau(G)\le2\nu(G)$ without any further restriction on the outside degrees.

Theorems 1 and 2 have different proofs. Section 3 proves Theorem 1 by allowing a prescribed set of clique edges to be selected whenever crossing. Section 4 chooses additional packing edges after learning which crossing triangles need them. Section 5 proves Theorem 2 by counting triangles in the residual graph. Section 6 records what a counterexample would require.

The companion degree-four paper [6] treats $H=\varnothing$ in Theorem 1. This paper reuses its residual and list arguments, proved again below for completeness. The cut reduction follows Traverso Gianini [2, Lemma 4]. Uyar [3] obtains, among other results, the case of outside degree at most three for all clique orders and a balanced-cut criterion. The sufficient conditions here may overlap with previous results. We do not infer novelty from the general question's status.

## 2. A bound for the cost of a cover

Choose a maximum exterior packing through all of $I$, of size $h$, independently of the packing through $H$. Delete its bases from the clique, leaving a graph $F$ with $m=q-h$ edges. Put $r=\nu(F)$. The two packings combine, giving $\nu(G)\ge h+r$.

A cut is a two-colouring, possibly constant. An internal edge has equal endpoint colours. An edge with different endpoint colours crosses. Let $b(F)$ be the minimum number of internal edges over cuts of $F$. Then

$$
\tau(G)\le 2h+b(F). \tag{1}
$$

Indeed select the deleted bases and all internal edges of a minimizing cut. This meets every clique triangle. The remaining crossing bases at host $x$ form a bipartite graph on $N(x)$. Its matching number is at most the number of bases assigned to $x$. Otherwise replace the assignment there with a larger matching of unused bases. By König's theorem [5] a vertex cover of this bipartite graph gives at most that many spokes meeting every remaining triangle at $x$. Over all hosts at most $h$ spokes suffice. This proves (1).

**Lemma 3 (residual estimate).** For any graph $F$ on $n$ vertices with $m$ edges and $r=\nu(F)$, we have $m\le L(n)+2r$. If $b(F)>2r$, then

$$
n\ge4,\qquad m+j\le L(n)+2r+1. \tag{2}
$$

**Proof.** Induct on $n$ from the empty graph, using a minimum-degree deletion as in the decomposition argument of Erdős, Goodman and Pósa [4]. Let $v$ have minimum degree $d$, and let a maximum matching in its neighbourhood $N$ have size $t$. Then $2d\le n+2t$. If $d=2t$ this is strict. Otherwise unmatched vertices of $N$ are independent, so each has at most $n-d+2t$ possible neighbours and at least $d$ neighbours.

Delete $v$ and the matching edges to obtain $F'$ with $m'=m-d-t$ edges and $r'=\nu(F')\le r-t$. Indeed the matching gives $t$ extra triangles through $v$. As $L(n)-L(n-1)=j$ and $d-t\le j$, induction gives

$$
m\le L(n-1)+2r+d-t\le L(n)+2r.
$$

Suppose now that $b(F)>2r$. Equality $2d=n+2t$ would force each unmatched vertex to see all $n-d+2t$ candidates. If $d=n-1$ the graph is complete. If $t=0$ every pair across $N$ and its complement is an edge and the two parts have equal size. Either situation gives a cut with $L(n)$ crossing edges, contradicting $b(F)>2r$. Otherwise $d-2t=n-d\ge2$ and $t>0$. Two unmatched vertices could be joined to the two endpoints of one matching edge to enlarge the matching. Thus $d-t\le\lfloor(n-1)/2\rfloor$.

If $b(F')>2r'$, induction gives $n-1\ge4$ and $m'\le L(n-2)+2r'+1$. Adding $d+t$ gives $m\le L(n-1)+2r+1$, equivalent to (2).

In the remaining case take a cut of $F'$ with at most $2r'$ internal edges. Both sides contain more than $t$ vertices of $N$, since otherwise placing $v$ on the smaller side of $N$ and restoring the matching would add at most $2t$ internal edges. In particular $d\ge2t+2$, so $n\ge4$. The crossing graph on $N$ in $F'$ has matching number at most $t$. By König's theorem, deleting at most $t$ vertices of $N$ leaves nonempty sets $X,Y$ on opposite sides with no crossing edge between them. There are at least $|X||Y|\ge |X|+|Y|-1\ge d-t-1$ missing crossing pairs. Hence

$$
m'\le 2r'+L(n-1)-d+t+1.
$$

Adding back $d+t$ edges gives (2). $\square$

If $b(F)\le2r$, then (1) already proves Tuza's inequality. In the rest of the argument we may therefore assume (2). Substituting $m=q-h$ and $2L(n)=q+j$ gives

$$
\frac q2+h+\frac j2 \le 2(h+r)+1\le 2\nu(G)+1. \tag{3}
$$

A cover of size strictly below the left side suffices by integrality. The strict comparison is needed even when the intermediate estimates attain equality.

## 3. Paying for selected bases and outstanding incidences

For a host $x$ an incidence $(x,uv)$ is covered by selecting any of $uv,xu,xv$. All averages here are over the same independent fair colouring of the clique.

**Lemma 4 (local lists).** At each host of a set $J\subseteq I$ prescribe any set $C_x$ of bases whose endpoints lie on at most four neighbours of $x$. There is an exterior packing through $J$ of some size $u$, using only these prescribed incidences, and for each cut a cover of their crossing incidences of mean size at most $u$.

Only the number of vertices supporting the prescribed pairs is bounded. The hosts' original degrees may be higher. A self-contained proof appears in the appendix.

**Theorem 5 (mixed cover).** Partition $I=H\sqcup J$. Choose any exterior packing $P$ through $H$ and a set $B$ of clique edges containing every base of $P$. Require both of the following.

- At each $x\in J$ the neighbour pairs outside $B$ are supported on at most four vertices.
- For every cut, all crossing incidences at hosts in $H$ with bases outside $B$ can be covered by at most $t$ additional edges, where $t$ is a fixed nonnegative integer.

Then $\tau(G)\le2\nu(G)$ provided

$$
|B|+2t\le 2|P|+j, \tag{4}
$$

with equality allowed only if $t>0$.

**Proof.** We may assume (3). Select all internal clique edges and all crossing members of $B$, at mean cost $(q+|B|)/2$. Apply Lemma 4 at $J$ to the pairs outside $B$. The resulting packing has size $u$ and combines with $P$ because the hosts and bases are disjoint, so $u+|P|\le h$. Add its crossing cover and the additional edges promised at $H$. Every triangle is met. The mean cost is at most

$$
\frac q2+\frac{|B|}2+u+t
\le \frac q2+h+\frac j2.
$$

Strict inequality in (4) makes the final comparison strict. In case of equality, $t>0$ and a constant colouring has positive probability. It requires zero additional edges at $H$, so the mean is strictly smaller than the displayed upper bound. Some cover thus has fewer than $2\nu(G)+1$ edges by (3). $\square$

For a direct choice of $t$, suppose each $x\in H$ has its remaining pairs supported on $W_x\subseteq N(x)$. Select its spokes to the smaller colour class in $W_x$. This meets all crossing pairs there and permits

$$
t=\sum_{x\in H}\lfloor |W_x|/2\rfloor.
$$

**Proof of Theorem 1.** Take $J=I\setminus H$ and a maximum packing $P$ through $H$ of size $a$. Let $A$ be its bases. With $B=A$ the replacement argument proving (1), applied only to $H$, supplies the second hypothesis of Theorem 5 with $t=a$. Now (4) is $a\le j$. In the only relevant branch (2) gives $j\ge2$, so equality implies $t>0$. This proves condition 1.

With $B=B_H$ no outstanding incidence at $H$ remains. Take $t=0$. Condition 2 gives the required strict inequality. If condition 3 holds and $a>j$, then $a\ge j+1$ and $|B_H|\le3j+1<2a+j$. This proves condition 3 using the first two cases. Finally each host contributes a matching on its neighbours, so $a\le\sum_{x\in H}\lfloor d(x)/2\rfloor$, proving condition 4. $\square$

**Example.** Let $n=21$. One host sees twenty clique vertices, and at least fourteen others each see the same eight of those twenty. Additional hosts of degree at most four are allowed. Put all the named hosts in $H$. At the first host match the eight to eight different neighbours outside the eight and pair up the remaining four. At fourteen further hosts assign fourteen distinct pairs within the eight, one pair per host. Thus $|P|=24$. Take $B$ to consist of all $28$ pairs within the eight and the ten pairs assigned to the first host. Only this first host requires a nonempty support $W_x$, of size twenty. Formula (4) holds at equality since $38+20=2\cdot24+10$ and $t=10$. Both the degree sum and the pair count in conditions 4 and 3 of Theorem 1 exceed their bounds.

## 4. Choosing reserves after a matching of requests

Choose one cut of $K$. Preselect an edge set $D$ containing every internal clique edge. A *request* at host $x$ is a crossing base $uv$ in its neighbourhood for which $D$ contains none of $uv,xu,xv$. Thus only request triangles still need to be covered.

**Theorem 6 (adaptive reserves).** Suppose the following data exist for this cut and $D$.

1. For each host with requests, one edge $s_x$ meets all its request triangles.
2. Each host has a pool $R_x$ of candidate bases on $N(x)$, and an integer $b_x\ge0$. The pools are pairwise disjoint as sets of edges. No requested base belongs to any pool.
3. At each host there is a matching of $b_x$ bases from its pool. For every individual request $uv$ at $x$ there also exists such a matching avoiding both $u$ and $v$. It may depend on the request.

If

$$
2|D|<q+j+2\sum_{x\in I}b_x,
$$

then $\tau(G)\le2\nu(G)$.

**Proof.** Form a bipartite graph between hosts and requested bases, with an edge for each request. Let $z$ be its maximum matching size. König's theorem gives a vertex cover of size $z$. For each chosen host use $s_x$, and for each chosen base use that base. Together with $D$ these edges cover every triangle, so $\tau(G)\le|D|+z$.

Use each matched request as an exterior triangle. A matched host now needs a reserve avoiding just the two endpoints of its one matched request. At an unmatched host choose any promised matching. Pool disjointness and exclusion of every requested base prevent repeated bases. Endpoint avoidance prevents repeated spokes. Thus $h\ge z+\sum_x b_x$. Applying (3) in the remaining branch gives

$$
2\tau(G)\le2|D|+2z<q+j+2h\le4\nu(G)+2.
$$

Integrality proves the result. $\square$

### 4.1. An example with repeated requests

Take $\ell\ge8$ and let the two sides of the clique be

$$
A=\{u,a_1,\ldots,a_{\ell-1}\},\qquad B=\{b_0,\ldots,b_{\ell-1}\}.
$$

With $b_\ell=b_1$, take precisely the hosts $x_1,\ldots,x_{\ell-1},y_1,y_2$ with

$$
N(x_i)=\{u,a_i,b_0,b_i,b_{i+1}\},
\qquad N(y_1)=N(y_2)=\{u\}\cup B.
$$

Include all internal clique edges and the $\ell-1$ spokes $x_i a_i$ in $D$. Every request at any host $x$ is met by $xu$. For $x_i$ set $R_{x_i}=\{a_i b_0,a_i b_i\}$ with reserve size one. For the request $ub_0$ use $a_i b_i$, and for either other request use $a_i b_0$. The remaining two hosts have empty pools and reserve size zero. For this balanced cut $2|D|=q-j+2(\ell-1)$, strictly below $q+j+2(\ell-1)$, as required.

In fact the request matching has size $\ell$. Assign $ub_i$ to $x_i$ and $ub_0$ to $y_1$. There are only $\ell$ requested bases. Consequently $2\ell-1\le h$, while the degree sum gives $h\le2(\ell-1)+2\lfloor(\ell+1)/2\rfloor\le3\ell-1$. All hosts have degree above four. Thus $H=I$ in Theorem 1 and $a=h>j=\ell$. The base union has size $\binom{\ell+1}2+4(\ell-1)>2h+\ell$ since the edges incident with each $a_i$ add four distinct pairs. Neither of the first two conditions of Theorem 1 applies.

There is also no balanced cut of the clique in which every host has at most one neighbour on some side, as in [3]. Such a cut would put a full side of size $\ell$ inside $N(y_1)$. If this side were $B$, every $x_i$ would see two neighbours on one side and three on the other. Otherwise the full side contains $u$ and omits exactly one point of $B$. Some $x_i$ sees the omitted point and $a_i$ on the opposite side and its other three neighbours on the full side. Again the stated cut property fails.

### 4.2. A limitation of uniform random proposals

The following example distinguishes a failed proof strategy from a failed conjecture. Fix four clique vertices and add $s$ further clique vertices $a_1,\ldots,a_s$. For each $i$ introduce two hosts whose common neighbourhood consists of the four fixed points and $a_i$. Let each host independently propose a uniformly chosen size-two matching on its five neighbours. Retain at most one proposal for each base.

There are six pairs within the fixed core. Each of the $4s$ edges from $a_i$ to that core appears with probability $2/10=1/5$ at each of its two hosts. The expected number of distinct proposed bases is therefore at most

$$
6+4s(1-(4/5)^2)=6+36s/25.
$$

For a fair cut let $k$ count the core points opposite $a_i$. The crossing bases from $a_i$ to these points require at least $\min(k,2)$ edges across the two hosts. When $k\ge2$ no single edge can meet the triangles at both hosts on all those bases. The available edges for these demands are disjoint for different indices. Since $k$ has the binomial distribution with four trials and probability $1/2$, the expected minimum cover of crossing exterior triangles is at least

$$
s\big(\Pr(k\ge1)+\Pr(k\ge2)\big)=13s/8.
$$

This exceeds the proposal bound for $s\ge33$. The direct comparison of these two averages therefore fails. A deterministic packing can still take two distinct bases incident with $a_i$, one per host, for each index. The example says nothing against the existence of other degree-five arguments.

## 5. Residual density

Let $S=\sum_{v\in K}d_F(v)^2$, with $F$ obtained from the maximum exterior packing fixed in §2.

**Theorem 7.** Each of the following conditions implies $\tau(G)\le2\nu(G)$.

1. $4S+3n\ge7nm$.
2. $16m\ge7n^2$, or equivalently $16h+8n\le n^2$.
3. $16\sum_{x\in I}\lfloor d(x)/2\rfloor+8n\le n^2$.

**Proof.** When $n=0$ there is no triangle. Otherwise assign the clique vertices distinct labels modulo $n$. Colour each triangle of $F$ by its label sum modulo $n$. Two distinct triangles sharing an edge have different third labels and hence different colours. Each colour class is a packing of size at most $r$. If $T$ counts the triangles of $F$, then $T\le nr$.

Each edge $uv$ has at least $d_F(u)+d_F(v)-n$ common neighbours. Summing this bound over the edges counts each triangle three times, so

$$
S-nm\le3T\le3nr.
$$

Under condition 1 this gives $7nm\le4nm+12nr+3n$, hence $m\le4r+1$. A fair cut has mean $m/2$ internal edges. Some cut therefore leaves at most $\lfloor m/2\rfloor\le2r$ internal edges. Now apply (1).

Cauchy–Schwarz gives $nS\ge(2m)^2$. Thus condition 2 implies $4S\ge7nm$. Substituting $m=q-h$ gives the equivalent expression in condition 2. Condition 3 implies it since the assigned bases at each host are a matching. $\square$

**Proof of Theorem 2.** Since $2\sum_{x\in I}\lfloor d(x)/2\rfloor\le n|I|$, the hypothesis $8(|I|+1)\le n$ implies condition 3 of Theorem 7. $\square$

The threshold $7n^2/16$ is classical in Tuza's density result [1]. Here it is applied to the graph left on the clique. The proof explicitly constructs the bound on internal edges needed in (1). Knowing only $\tau(F)\le2\nu(F)$ would not by itself supply this cut. For example, Theorem 2 covers a clique of order $80$ with nine hosts and any pattern of edges between the two parts.

**A second use of the colouring.** For $n\ge2$, colour all triangles of the clique itself in the same way. This gives $(n-1)(n-2)\le6\nu(G)$. Equation (1) with a fair cut of $F$ also gives $\tau(G)\le(q+3h)/2$. Thus the separate sufficient condition

$$
3q+9h\le2(n-1)(n-2)+3
$$

implies $6\tau(G)\le12\nu(G)+3$, which suffices by integrality. The cases $n<2$ are triangle-free.

## 6. Necessary conditions for a counterexample

Assume $\tau(G)>2\nu(G)$. Applying Theorem 1 with $H=I$ forces $h>j$. All $q$ clique edges give a cover, so $q>2(h+r)$. Equations (1) and (2) and the negation of the first two conditions of Theorem 7 give the simultaneous requirements

$$
n\ge4,\qquad b(F)>2r,\qquad q+2r<2m,
$$

$$
m+j\le L(n)+2r+1,\qquad m+j<q,\qquad j<2r+2,
$$

$$
16m<7n^2,\qquad 4S+3n<7nm.
$$

For the bound on $j$, double the first inequality of the second line and use $2L(n)=q+j$ and $2m>q+2r$. Ruling out all such residuals would suffice for the split case. Conversely, producing a graph satisfying these inequalities alone would not demonstrate a counterexample. No universal existence of the certificates above is proved.

## Appendix. Proof of the local list lemma

We prove Lemma 4 by allowing a second list $P_x\subseteq C_x$ of incidences available for packing. Call a pair of disjoint edges of $C_x$ an *option*. A base of $P_x$ is private at $x$ if it belongs to no other packing list. Require that both members of each option be in $P_x$ and that every host with $P_x\ne C_x$ have a private base. We will cover all crossing incidences from $C_x$ while packing only from $P_x$. Initially take $P_x=C_x$.

Induct on the total number of allowed packing incidences. When it vanishes the hypotheses force all $C_x$ to be empty. The following three steps reduce the parameter.

1. If a host has a private base and no option, delete the host and reserve the private base for it. The crossing graph on its prescribed pairs has matching number at most one. By König's theorem a single spoke suffices when that graph is nonempty.
2. Suppose a private base $e$ belongs to an option $\{e,f\}$ at $x$. Delete the host, reserve both bases and remove $f$ from both lists at every other host. Select $f$ when crossing to pay for these removed incidences. At $x$ fix one of the four supporting vertices and select spokes to the vertices of the opposite colour among the other three. This meets every crossing pair at $x$. The mean added cost is at most $1/2+3/2=2$.
3. At a host with a private base, a shared packing base outside every option may be removed from its packing list alone. The coverage requirement stays unchanged.

In the first two steps the reserved edges can always be assigned on return, and the added mean cost is at most the packing gain. In step 2 the deleted $f$ was private at no other host, as $x$ also owned it. Removing a member of both lists cannot create an option. Step 3 retains the pre-existing private base and every member of an option. The induction hypotheses are therefore preserved.

Once no step applies, write $E$ for the bases occurring in two or more packing lists. Call hosts without private bases ordinary. At these hosts one has $P_x=C_x\subseteq E$. Every other host, called special, has an option and thus four supporting vertices. Their six pairs partition into three perfect matchings. At least one of these matchings is only partially present in $C_x$ since a private base belongs to no option. There are $r_x=1$ or $2$ full matchings. Their members are precisely the shared packing bases at $x$ by steps 2 and 3.

Select all crossing edges of $E$. A special host with two full matchings has at most one uncovered pair, costing at most $1/2$ in expectation. With one full matching there are at most two uncovered pairs. If two, they intersect, since disjoint pairs would form another full matching. One spoke where they meet suffices whenever either pair crosses. The probability of this event on three distinct vertices is $3/4$. The same bound is valid for one or zero pairs. The resulting mean cost, multiplied by four, is at most

$$
2|E|+\sum_{x\ \mathrm{special}}(4-r_x). \tag{5}
$$

To match (5), process hosts without private bases first and special hosts last. Shared edges remain available until assigned. Give each available edge weight equal to its number of unprocessed owners in the packing lists, capped at two. Track the sum of four times the number of assigned bases, the weights of available shared edges and $4-r_x$ for every unprocessed special host. Initially this equals (5).

For an ordinary host, pad its support to four vertices with auxiliary points if needed. Restrict each of the three perfect matchings to available edges of $P_x$. For any such edge write $w$ for the weight after processing the host if the edge is left available. Its previous weight is $\min(2,w+1)$. Exactly one choice assigns this edge and two leave it available. Since $4+2w\ge3\min(2,w+1)$ for $w=0,1,2$, the three choices preserve the tracked sum on average. Choose one that does not decrease it.

At a special host assign both members of a full matching if they are available. The two edges cost at most four units of weight, the other full matchings lose at most $2(r_x-1)$ units, and the special term loses $4-r_x$. The total is at most eight, paid for by the two assigned bases. Otherwise at most one edge in each full matching is available. Assign a private base. The loss is at most $r_x+(4-r_x)=4$, paid for by this single assignment. Private bases are unique to their hosts and cannot conflict with assigned shared bases. At the end only four times the packing size remains, at least (5). This proves Lemma 4. $\square$

## Formal scope and reproducibility

The supplement [7] uses the finite graph model of [6]. The vertices have natural-number labels. Clique and independent-set lists are duplicate-free and disjoint, and the symmetric loopless edge relation has support in their union. Relabelling any finite graph preserves triangle intersections. Unused labels are isolated. In namespace `Casibus.Split.Unrestricted` the predicate `Partition` contains the split hypotheses without an exterior degree bound. `Model` records actual neighbour lists, obtainable from a partition. Conditions on packings, covers and pools in the certificate theorems are hypotheses that an application must supply.

- [Unrestricted.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/Unrestricted.lean) contains `model_of_exceptions`, `model_of_dense`, `split_one_exception`, `split_pair_budget` and `split_degree_budget` for Theorem 1. Its `obstruction` and `counterexample_window` provide the residual constraints.
- [Mixed.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/Mixed.lean) contains `mixed_cover` and `mixed_budget` for Theorem 5. [Pivot.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/Pivot.lean) contains `split_of_pivots` for Theorem 6.
- [Cyclic.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/Cyclic.lean) gives the clique colouring estimate. [Dense.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/Dense.lean) gives `Dense.square_cut`, `Dense.split_with_dense_residual`, `Dense.split_dense_budget`, `Dense.split_few_hosts` and `Dense.narrower` for §5 and §6. The square-degree criterion is a cut theorem transferred by (1).
- The shared arguments are in [Lists.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/Casibus/Lists.lean) and [MinMatchingResidual.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/Casibus/MinMatchingResidual.lean). The original rationale is documented in [6]. The examples in §3 and §4 and the random-proposal comparison are arguments on paper. [check_pivots.py](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/check_pivots.py) checks selected finite instances separately.

With Lean 4.37.0, Lake and Python 3, run the following in a fresh checkout of [revision 44b710c9](https://github.com/Ovidio1988/Erdos-167-Tuza/tree/44b710c944b04a76dced10cbf7e87af0311cdb5a).

```sh
python3 verify_split.py --fresh
```

The [driver](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/verify_split.py) builds the degree-four dependency, compiles all five additional modules, runs [CheckSplit.lean](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/CheckSplit.lean) and replays the imports with LeanChecker. A plain `lake build` omits the supplement at this revision. The [archived transcript](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/SPLIT_VERIFY.txt) records the original run. The declaration audit permits only `propext`, `Classical.choice` and `Quot.sound` as axiom dependencies. Replay uses Lean's own kernel. Independent review of the statement and its relationship to earlier work remains appropriate.

## References

1. Z. Tuza. [A conjecture on triangles of graphs](https://doi.org/10.1007/BF01787705). *Graphs and Combinatorics* **6** (1990), 373–380.
2. J. P. Traverso Gianini. [Tuza's conjecture for split graphs with a sufficiently large clique part](https://github.com/jtraverso/tuza-norin-sun-palomar/blob/main/manuscript/tuza-split-draft.md). Research draft v0.4, 3 December 2026, especially Lemma 4.
3. A. Uyar. [Tuza's Conjecture for All K₉-Free Split Graphs, Exact König Kernelization, and All-Order Degree-Three Split Graphs in Lean 4](https://aliuyar.dev/math/tuza-conjecture-split-graphs/). December 2026. [Zenodo record](https://doi.org/10.5281/zenodo.24765086).
4. P. Erdős, A. W. Goodman and L. Pósa. [The representation of a graph by set intersections](https://doi.org/10.4153/CJM-1966-014-3). *Canadian Journal of Mathematics* **18** (1966), 106–112.
5. R. Diestel. [Graph Theory](https://bpb-us-w2.wpmucdn.com/u.osu.edu/dist/0/72768/files/2020/02/Reinhard_Diestel2005III.pdf). Third edition, Springer, 2005, Theorem 2.1.1 (König's theorem).
6. Casibus Perplexis. [Tuza's inequality for split graphs of outside degree at most four](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/c23542b512c9cd67b1d35c2121e6932233c708c1/PROOF.md). Degree-four proof record, 16 December 2026, §§2–3.
7. Casibus Perplexis. [Beyond outside degree four in Tuza's conjecture](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/SPLIT.md). Supplement, 16 December 2026. See also [exceptional vertices](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/EXCEPTIONS.md), [adaptive reserves](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/PIVOTS.md) and [residual density](https://github.com/Ovidio1988/Erdos-167-Tuza/blob/44b710c944b04a76dced10cbf7e87af0311cdb5a/DENSE.md).
