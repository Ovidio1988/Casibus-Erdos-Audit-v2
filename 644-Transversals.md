# An exact value for the seven-edge transversal problem at uniformity twelve

**Carlos Ibáñez Sánchez · Casibus Perplexis**  
Audit edition · 17 December 2026 · Research manuscript for independent review  
Developed with assistance from ChatGPT and Codex (OpenAI GPT-6) in the mathematical search, code, verification and exposition.

## Abstract

We give a computer-assisted proof that every family of 12-element sets in which every seven members can be hit by two points admits a transversal of size at most ten. The argument imposes no bound on the size of the ground set. A finite certificate rules out potential counterexamples by successively excluding intersection sizes and configurations of three edges. In one case we compare the replies to three requests on two related triples to force an already excluded intersection size. The known parity construction on 22 points attains ten. Together these results give $f(12,7)=10$. The result leaves both asymptotic questions in Erdős problem 644 unresolved.

## 1. Statement and context

A *transversal* of a family $\mathcal H$ of sets is a set meeting every member of $\mathcal H$. Write $\tau(\mathcal H)$ for the minimum size of a transversal. We call the members *edges*. Write $f(k,r)$ for the maximum of $\tau(\mathcal H)$ over families of $k$-element sets with the following property.

$$
\mathcal F\subseteq\mathcal H,\quad |\mathcal F|\le r
\quad\Longrightarrow\quad \tau(\mathcal F)\le 2.
$$

**Theorem.** $f(12,7)=10$.

The answer is the same if one requires the property only for exactly seven distinct edges. A family with at least seven edges allows us to extend any smaller sample to seven. A family with fewer edges can be hit using at most six points. Repeated edges in a sample can always be discarded.

[Erdős problem 644](https://www.erdosproblems.com/644) asks whether $f(k,7)/k$ tends to $3/4$ and, more generally, whether $f(k,r)/k$ has a limit for every fixed $r\ge 3$. The theorem determines a single term. It gives no conclusion about either limit.

Fon-Der-Flaass, Kostochka and Woodall [1, Theorem 2] proved $f(k,7)\le\lceil 7k/8\rceil$ for $k\ge 8$, giving 11 at $k=12$. Earlier work in the public repository [2] gives the bound

$$
\tau(\mathcal H)\le \left\lceil\frac{n-k}{3}\right\rceil
                  +2\left\lceil\frac{k}{4}\right\rceil
$$

using one fixed edge on an $n$-point ground set. This already gives ten when $k=12$ and $n\le 24$. We draw on the work on finite strategies in [2] and, in particular, on Xiang's analysis of intersection sizes, six regions determined by three edges and adaptive coverings [3]. Below we give the full argument needed to check the upper bound directly from a table of small sets. We make no claim of priority. The note and its accompanying files are offered for independent scrutiny.

## 2. How to exclude a configuration

Suppose, for a contradiction, that $\mathcal H$ has the stated local property and $\tau(\mathcal H)>10$. We may then choose any set $T$ of at most ten points and obtain an edge $R\in\mathcal H$ disjoint from $T$. We call $T$ a *request* and $R$ a *reply*. This is just the negation of the statement that $T$ is a transversal.

**Covering lemma.** Fix $t\le 7$ edges, called anchors, including three with empty common intersection. Suppose there are at most $7-t$ sets of at most ten points each, called blocks, such that every two-point transversal of the anchors is **contained in a single block**. Then these anchors cannot occur in $\mathcal H$.

*Proof.* For each block choose an edge avoiding it. The anchors together with the chosen edges form a sample of at most seven edges. Any transversal of size at most two of this sample must have exactly two points, since the distinguished three anchors have no common point. It must hit the anchors. Some block therefore contains both points, so the edge avoiding that block misses the transversal. This contradicts the local property. $\square$

The lemma is applied separately to each sample. Once a configuration has been proved impossible in $\mathcal H$, we may freely use that conclusion in subsequent arguments. We never need the union of all samples taken in different arguments to have a two-point transversal.

### Three anchors and their labels

Let $A_0=A$, $A_1=B$, $A_2=C$ be edges with $A\cap B\cap C=\varnothing$. For $\{i,j,h\}=\{0,1,2\}$ define

$$
P_i=A_j\cap A_h,\qquad
Q_i=A_i\setminus(A_j\cup A_h),\qquad
p_i=|P_i|,\qquad q_i=12-p_j-p_h.
$$

The six sets $P_0,P_1,P_2,Q_0,Q_1,Q_2$ partition $W=A\cup B\cup C$, with empty parts allowed. In particular $|Q_i|=q_i$ and $n=|W|=36-p_0-p_1-p_2$. The ordered vector $p=(p_0,p_1,p_2)$ determines the three edges up to relabelling. Permuting the anchors induces the same permutation of the indices of the $P_i$. Hence an exclusion of one ordering excludes all orderings, and we store the *profile* as the sorted vector.

For checking a particular row, use the order of $p$ given in that row. Label the points from $0$ to $n-1$ consecutively within the six parts in the displayed order. **Both points of any two-point transversal of the triple lie in $W$.** With one point outside, the other would have to belong to all three edges. The candidate pairs thus consist of a point in each of two different $P_i$, or a point in $P_i$ and one in $Q_i$ for the same $i$. Equivalently, one can enumerate all unordered pairs in $W$ and keep those meeting each of the three edges. The verifier uses this latter test.

## 3. Certificate rules

The file [final.json](https://github.com/Ovidio1988/Erdos-644-Transversals/blob/ddcf125da5e2d552d168c5869e3abdea1c480774/final.json) is a JSON array, read from first row to last. The invariant of the calculation is that no two edges in the hypothesized family have an intersection size in a set $I$, and no three edges with empty common intersection have a profile in a set $J$. Both sets start empty. All references to $I$ and $J$ in a test use only exclusions already established.

### 3.1. Four blocks for three anchors

A row `[p, blocks, [], []]` with a nonempty list of blocks certifies that at most four blocks of at most ten labels each cover all candidate pairs by containment. The covering lemma with $t=3$ permits inserting the profile of $p$ into $J$.

For example, row 6 has $p=(0,0,5)$. Every candidate pair joins $P_2$ of size five to $Q_2$ of size twelve. Partition $Q_2$ into sets of sizes two, five and five. Adjoin all of $P_2$ to each of these sets. These three blocks suffice. The fourth block in the row is empty.

### 3.2. A fourth edge followed by three blocks

A row `[p, [], cap, answers]` starts with the same three anchors. Write $S_0,\ldots,S_5$ for their six parts in label order and $s_i=|S_i|$. The vector `cap` gives integers $c_i$ with

$$
0\le c_i\le s_i,\qquad n-\sum_{i=0}^5 c_i\le 10.
$$

In each $S_i$ choose **any** $c_i$ points to leave available. Request all remaining points of $W$. A reply $R$ exists, and the vector $x_i=|R\cap S_i|$ satisfies

$$
0\le x_i\le c_i,\qquad \sum_{i=0}^5x_i\le 12.
$$

We enumerate every integer vector in this range. The difference $12-\sum_i x_i$ accounts for the points of $R$ outside $W$.

For any vector $z$ with $0\le z_i\le s_i$, let $L(z)$ consist of the first $z_i$ labels in each $S_i$. A permutation within each part sends $R\cap W$ to $L(x)$ and preserves the three anchors. No symmetry of $\mathcal H$ is assumed. The relabelling describes just the displayed edges, and we can transport any proposed blocks back to their original labels.

For each $x$ use the following tests.

1. Form the four sets $A,B,C,L(x)$. If any pair has intersection size in $I$, discard $x$. If any three have empty common intersection and a profile in $J$, discard $x$. These intersection tests are exact even when $|L(x)|<12$. Every intersection tested involves an original anchor, so points of $R$ outside $W$ contribute nothing.
2. Each entry `[d, blocks3]` of `answers` supplies a vector $0\le d_i\le s_i$ and at most three blocks of size at most ten. Check directly that each candidate pair meeting $L(d)$ is contained in some such block. This entry discards **every** $x$ with $x_i\le d_i$ for all $i$. Indeed $L(x)\subseteq L(d)$, and the only two-point transversals of the four actual edges are candidate pairs meeting the trace of $R$. Transporting the blocks back and applying the covering lemma with $t=4$ proves the exclusion. The vector $d$ itself need not describe an actual reply.

If no vector remains, the presumed triple cannot exist, so its profile enters $J$. Two consecutive rows are treated jointly in Section 4. In those rows the surviving vectors instead give necessary conditions on a reply for **every** choice of the available points.

### 3.3. From profiles to a forbidden intersection size

A two-integer row `[a, u]` assumes $|A\cap B|=a$ for two edges and checks $0\le u\le 10-a$. Request all $a$ common points, $u$ points in $A\setminus B$ and $10-a-u$ points in $B\setminus A$. Both private parts have size $12-a$, so the request is possible. Its reply $C$ gives an empty common intersection. Put $b=|A\cap C|$ and $c=|B\cap C|$. Necessarily

$$
0\le b\le 12-a-u,\qquad
0\le c\le 2+u,\qquad
b+c\le 12.
$$

The last inequality follows because the two intersections inside $C$ are disjoint. For every integer pair in this range, the verifier checks that one of $a,b,c$ lies in $I$ or that the sorted triple $(a,b,c)$ lies in $J$. This exhausts the possible replies and permits inserting $a$ into $I$.

## 4. The coupled case $(3,3,6)$

The certificate has **two row types and three applications** in this step. Row 69 first forces an edge $D$. Row 70 is applied once to the original triple to produce $E$ and once to a new triple containing $D$ to produce $F$. The choices in the third application depend on the second. In particular we are not claiming that two requests on the original triple suffice. By row 65, $4\in I$. Rows 69 and 70 concern the same ordered triple, with part sizes

$$
(|P_0|,|P_1|,|P_2|,|Q_0|,|Q_1|,|Q_2|)=(3,3,6,3,3,6).
$$

Both rows use the exclusions in force **before** row 69. The tests of Section 3.2 leave exactly one vector in each row.

| Row | Available sizes $c$ | Only surviving vector $x$ |
| --- | --- | --- |
| 69 | $(0,0,2,3,3,6)$ | $(0,0,0,3,3,6)$ |
| 70 | $(0,0,3,3,3,5)$ | $(0,0,3,2,2,5)$ |

Both requests remove ten of the 24 points. Both surviving vectors sum to twelve, so no reply has a point outside the union.

First use row 69. The forced reply is $D=Q_0\cup Q_1\cup Q_2$. Next choose a three-element set $U\subset P_2$ and a five-element set $V\subset Q_2$. Use row 70 with exactly $U$ and $V$ available in these two parts. Its reply $E$ consists of $U$, $V$ and two points from each of $Q_0,Q_1$.

Now consider $A,B,D$. These edges have empty common intersection. In order, their six parts are

$$
Q_1,\quad Q_0,\quad P_2,\quad P_1,\quad P_0,\quad Q_2.
$$

Thus they have the very same ordered profile, with the two six-element parts unchanged. Apply row 70 to this triple, leaving $P_2\setminus U$ available in the first six-element part and a five-element set $V'\ne V$ in the second. Its reply $F$ consists of $P_2\setminus U$, $V'$ and two points from each of $P_1,P_0$. Consequently

$$
E\cap F=V\cap V',\qquad |E\cap F|=4.
$$

This contradicts $4\in I$. We can now insert $(3,3,6)$ into $J$. The proof uses the universal choice of available positions from Section 3.2 twice. It never assumes that we can prescribe which two points of a three-element part a reply contains.

## 5. End of the upper-bound argument

Here is the complete order of the deductions, numbering rows from one. For each intersection exclusion, the ordered pair in the last column is $(a,u)$ from Section 3.3.

| Rows | Deduction | Parameters for pair requests |
| --- | --- | --- |
| 1–52 | Direct coverings of triples | |
| 53–64 | Fourth-edge tests | |
| 65 | Exclude intersection size 4 | $(4,3)$ |
| 66–68 | Fourth-edge tests | |
| 69–70 | Joint exclusion of $(3,3,6)$ | |
| 71–72 | Exclude sizes 6 and 2 | $(6,2)$, $(2,4)$ |
| 73 | Fourth-edge test | |
| 74–75 | Exclude sizes 3 and 5 | $(3,3)$, $(5,1)$ |
| 76–77 | Fourth-edge tests | |
| 78–79 | Exclude sizes 0 and 1 | $(0,5)$, $(1,4)$ |

The finite checks in Section 7 validate each step. Induction on this table using Sections 2–4 gives $\{0,1,2\}\subseteq I$. Choose any edge $A$ of the supposed counterexample, which is nonempty since its transversal number exceeds ten. Request ten points of $A$. Some edge $B$ avoids them, whence $|A\cap B|\le 2$, a contradiction. This proves $f(12,7)\le 10$.

All enumeration was local to the union of three anchors and the trace of one reply. The number of points outside that union never needed a bound. The proof therefore applies to infinite ground sets and infinite edge families as well.

## 6. The known lower bound

The parity construction is due to Fon-Der-Flaass, Kostochka and Woodall [1, Theorem 1], who treated uniformity $4m$ for $m\ge 10$ and discussed $m\ge 4$ in a remark. The case $m=3$ was checked computationally in [4]. Agustin [5] subsequently gave a structural argument for every $m\ge 3$.

Let $S$ have 22 points, fix a set $X\subset S$ of size twelve and take

$$
\mathcal B=\{B\subseteq S\mid |B|=12,\ |B\cap X|\text{ is odd}\}.
$$

Every member meets $S\setminus X$, since $X$ itself fails the parity condition. Conversely, the complement of any nine-point set has thirteen points and meets both $X$ and its complement. Deleting a point in one part or in the other gives opposite parities for the intersection with $X$. One choice produces a member of $\mathcal B$ avoiding the nine points. Thus $\tau(\mathcal B)=10$.

For a short proof of the local property one can invoke [5] at $m=3$. If seven members had no two-point transversal, one would be the symmetric difference of two others. This is impossible because the symmetric difference of two sets meeting $X$ oddly meets $X$ evenly. Smaller nonempty samples can be extended to seven members. This proves $f(12,7)\ge 10$, completing the proof. $\square$

### 6.1. A separate finite verification of the lower bound

Here is a second route to the local property, independent of [5]. Choose seven edges, allowing repetitions. For a point $u$ let $P(u)$ be the set of indices of edges missing $u$. If no two points hit all seven edges, then any two profiles intersect. Each index occurs in exactly ten profiles. A profile of size at most two can intersect at most twenty profiles, by counting incidences with multiplicity. Thus every profile has size at least three. Their sizes sum to 70, just four above the minimum of 66, so at least 18 are triples.

The following lemma is the only computational input needed for the parity argument below.

**Lemma.** In an intersecting multiset of 22 subsets of seven positions with every size at least three and every position occurring ten times, distinct triples cannot share exactly two positions.

**Finite proof.** Relabel two such triples as $123$ and $124$. The residual frequencies are $(8,8,9,9,10,10,10)$. Place another 16 triples in nondecreasing binary mask order. Repetitions are allowed. Each new triple must meet every previous one. Subtract the incidence vector from the residual frequencies. If $r$ profiles remain, each residual frequency must lie between zero and $r$, and the sum of residual frequencies over each previously placed profile must be at least $r$. These are necessary because each remaining profile must hit every placed one. Sorting the unassigned triples loses no possibility. The depth-first search in the accompanying lower.cpp visits 3,668,085 nodes and reaches no admissible prefix of 18 triples. The Lean proof of this lemma takes a different route, using a tree of weight inequalities.

**Parity argument.** Split the points into $X$ and its complement. At each position the number missing from each part is odd. Both parts have even size. In either part the excess of the sum of profile sizes over three times the size of the part is therefore odd. The two excesses sum to four, so they are one and three. The part of excess one contains a unique point $v$ with profile of size four and all other profiles there are triples.

For any triple profile $T$ in either part, sum $|T\cap P(u)|$ over the part containing $v$. The sum is odd by the parity of the three position counts. Except at $v$ each summand is one or three, by the lemma. These summands are odd in number. Hence the summand at $v$ is even and positive, so it equals two. Now sum $|P(u)|+|P(u)\cap P(v)|$ over all 22 points. The total is $70+4\cdot10=110$. Every point other than $v$ contributes at least five, and $v$ contributes eight. This gives at least $21\cdot5+8=113$, a contradiction.

## 7. Reproducing the finite upper-bound checks

Place [verify.py](https://github.com/Ovidio1988/Erdos-644-Transversals/blob/ddcf125da5e2d552d168c5869e3abdea1c480774/verify.py) and [final.json](https://github.com/Ovidio1988/Erdos-644-Transversals/blob/ddcf125da5e2d552d168c5869e3abdea1c480774/final.json) in the same directory. From that directory run the following command with Python 3 and its standard library.

```sh
python3 -I -S -B verify.py final.json
```

The SHA-256 digest of the 19,164-byte certificate used for this note is

```text
6e2385e690937af4c9bee06a68c48e02dc71944544337ad96233961ebbf11a7f
```

A successful run finishes with exit status zero. The counts provide checks on a reimplementation.

| Quantity | Value |
| --- | ---: |
| Rows | 79 |
| Direct rows | 52 |
| Fourth-edge rows, including the two coupled rows | 20 |
| Entries of the form `[d, blocks3]` across all rows | 133 |
| Candidate fourth-edge vectors before exclusions, summed over rows | 6,279 |
| Distinct excluded profiles | 71 |
| Excluded pairwise intersection sizes | 0 through 6 |

The verifier reconstructs the six parts and the three anchors in `atoms_of`. The function `direct` checks the sizes of the supplied blocks, their label ranges and containment of each required pair. The loop in `verify` enumerates the bounded integer vectors and carries the two exclusion sets, called `dead` and `bad`. For rows 69–70, `bridge` also checks all $9\times9=81$ choices of the two unspecified pairs of points in each of $E$ and $F$ for fixed admissible $U,V,V'$. Finally the program requires that sizes zero, one and two have all been excluded.

An independent C++17 implementation also checks all $\binom{6}{3}\cdot 6\cdot5=600$ choices of $U,V,V'$ and all 81 choices for the remaining pairs for each of them. This gives 48,600 explicit intersections. It rejects sixteen targeted corruptions and six malformed inputs, and accepts three equivalent encodings.

The original program reads only the certificate. No search program, optimizer, random choice or floating-point calculation enters the verification. The checker establishes the finite premises of the upper-bound argument. The deduction from those premises and the separate lower-bound argument are set out above.

## 8. Lean verification

The audit adds an extensional formulation for arbitrary ground types and an explicit finite obstruction on $\mathrm{Fin}\,22$. Both directions were formalized with the standard library in Lean 4.37.0. [Exact644.lean](https://github.com/Ovidio1988/Erdos-644-Transversals/blob/ddcf125da5e2d552d168c5869e3abdea1c480774/Exact644.lean) contains the combined theorem `Casibus.Erdos644.sharp_bound`. The finite exclusions are checked as Lean propositions, so the resulting proof does not depend on executing Python or trusting the JSON reader. [AnyLabels.lean](https://github.com/Ovidio1988/Erdos-644-Transversals/blob/ddcf125da5e2d552d168c5869e3abdea1c480774/AnyLabels.lean) also proves the transfer from natural labels to arbitrary types via a finite obstruction argument.

For the correspondence of the numbered edges to the Lean variables, build instructions and the axiom audit, see the [proof map](https://github.com/Ovidio1988/Erdos-644-Transversals/blob/ddcf125da5e2d552d168c5869e3abdea1c480774/README.md#lean-proof-map) and [verification transcript](https://github.com/Ovidio1988/Erdos-644-Transversals/blob/ddcf125da5e2d552d168c5869e3abdea1c480774/VERIFICATION.txt).

## References

1. D. G. Fon-Der-Flaass, A. V. Kostochka and D. R. Woodall, [*Transversals in uniform hypergraphs with property (7,2)*](https://kostochk.web.illinois.edu/docs/2000/dm1999FlaWoo.pdf), *Discrete Mathematics* **207** (1999), 277–284. DOI [10.1016/S0012-365X(99)00114-4](https://doi.org/10.1016/S0012-365X%2899%2900114-4).
2. The erdos644 project, [cartiyoungercousin/erdos644](https://github.com/cartiyoungercousin/erdos644), public research repository, November 2026. See the [one-anchor argument](https://github.com/cartiyoungercousin/erdos644/blob/d5cd717a869581b48e942823103668c55a64c951/reports/PAPER.tex#L152) and [Theorem A](https://github.com/cartiyoungercousin/erdos644/blob/d5cd717a869581b48e942823103668c55a64c951/Lean644/TheoremA.lean#L181).
3. Chucheng Xiang, [*Kernel-Verified Transversal Upper Bounds for Uniform Hypergraphs with Properties (7,2) and (8,2)*](https://aixiv.online/pdf/2612.03865), preprint, December 2026.
4. Erdős Problem a Day, [working report for problem 644](https://www.erdosproblemaday.com/report/644), 28 July 2026. Computational verification of the lower bound for $m=3$.
5. Jonathan Agustin, [submission on problem 644](https://www.erdosproblemaday.com/submission/veurfg), 12 December 2026. [Zenodo record](https://doi.org/10.5281/zenodo.25128486).
