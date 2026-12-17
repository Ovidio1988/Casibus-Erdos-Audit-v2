# Follow-up checks on the three manuscripts

17 December 2026 · Casibus Perplexis · [Audited revision](https://github.com/Ovidio1988/Casibus-Erdos-Audit-v2/tree/daa8d5d92b405c2804f8a8fda2db97b2bcf7b7c9) · [Six completed jobs](https://github.com/Ovidio1988/Casibus-Erdos-Audit-v2/actions/runs/50020417505)

This addendum records checks prompted by separate AI-assisted reviews of the public manuscripts. The reviews did not run Lean, verify priority or constitute peer review. The computations below were checked separately from the six jobs. No original submission, theorem or hypothesis was changed.

## 167 · Degree four, Section 4

The edge bound $m\le\lfloor n^2/4\rfloor+2p$ alone follows from the classical Erdős–Goodman–Pósa decomposition used in this section. If a decomposition has $e$ single edges and $s$ triangles with $e+s\le\lfloor n^2/4\rfloor$, then $m=e+3s\le\lfloor n^2/4\rfloor+2s$. The argument in the manuscript needs the additional alternative concerning a cut or a stronger edge bound. No claim of novelty attaches to the classical bound. See also [the checks of partial options and vertex covers](CLARIFICATIONS.md).

## 167 · Supplement, Sections 3 and 4.1

In the example on 21 clique vertices, read “see the same eight” as **having neighbourhood exactly that eight-element set**. Choose fourteen such hosts for the displayed assignment. Extra hosts with that same neighbourhood can receive empty matchings. Allowing further neighbours would require checking the support bound again.

For the repeated-request family the base count exceeds $2h+\ell$ because $h\le 3\ell-1$ and

$$
\binom{\ell+1}{2}+4(\ell-1)-2h-\ell
\ge (\ell^2-5\ell-4)/2>0 \qquad(\ell\ge 8).
$$

The example illustrates Theorem 6 for every $\ell\ge 8$. It does not separate that criterion from every other result at all orders. In Theorem 7(3) the sum of the half-degrees rounded down is $2(\ell-1)+2\lfloor(\ell+1)/2\rfloor$. With $n=2\ell$, that criterion reduces to $\ell^2-16\ell+8\ge0$ for even $\ell$ and $\ell^2-16\ell+4\ge0$ for odd $\ell$. Hence it already covers this family from $\ell=16$ onwards. For $8\le\ell\le15$ the example separates Theorem 6 from criterion 7(3) only as far as this comparison goes.

There is also overlap with the classical density theorem cited in Section 5. For $i$ outside vertices the clique alone meets the sufficient density threshold when $n^2\ge(8+14i)n+7i^2$. For instance, $i=1$ and $n\ge23$ suffice. No priority claim is made for such overlaps.

## 644 · Sections 4 and 6.1

Read “two row types” in Section 4 as **two distinct rows of the same fourth-edge type**. The three applications are 69, 70, 70. All row numbers below are one-based.

The vector $(0,0,2,1,3,6)$ in row 69 provides a useful stress test. Excluding intersection size four alone does not remove it. In fact the profile $(3,5,6)$ is absent from the certificate. The second answer in row 69 has a dominating vector **equal** to the proposed vector. Its three ten-element blocks contain 17, 24 and 19 of the 60 candidate pairs. Each pair is covered exactly once. Removing any one of the three blocks leaves that many pairs uncovered. The other profile $(3,5,5)$ first appears in row 73 and is unavailable as an exclusion at rows 69–70.

Run the following standalone Python code in the extracted audit directory to reproduce the check.

```python
from itertools import combinations
from pathlib import Path
import json

rows = json.loads(Path("pinned/sets/final.json").read_text())
d, blocks = rows[68][3][1]
if d != [0, 0, 2, 1, 3, 6]:
    raise ValueError("unexpected row 69")
parts = [list(range(a, b)) for a, b in
         [(0, 3), (3, 6), (6, 12), (12, 15), (15, 18), (18, 24)]]
A, B, C = [set(parts[3+i] + parts[(i+1)%3] + parts[(i+2)%3])
           for i in range(3)]
R = {x for atom, n in zip(parts, d) for x in atom[:n]}
pairs = [set(p) for p in combinations(range(24), 2)
         if all(set(p) & e for e in [A, B, C, R])]
counts = [sum(p <= set(b) for p in pairs) for b in blocks]
if (len(pairs) != 60 or counts != [17, 24, 19] or
    any(len(b) > 10 for b in blocks) or
    any(sum(p <= set(b) for b in blocks) != 1 for p in pairs)):
    raise ValueError("coverage mismatch")
print(len(pairs), counts)
for profile in ([3, 5, 6], [3, 5, 5]):
    print(profile, [i for i, r in enumerate(rows, 1)
                    if len(r) == 4 and sorted(r[0]) == profile])
```

For the lower bound a profile with one or two positions intersects at most 10 or 20 profile occurrences respectively, counting its own occurrence. Within the triple profiles, repetitions contribute intersection size three. The parity construction and the lower bound are credited to the earlier work cited in the manuscript.
