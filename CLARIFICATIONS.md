# Clarifications for reviewers

This note records checks of possible objections to the three manuscripts. Section numbers refer to the audit edition. The hypotheses and proof sources in the submitted revisions are unchanged.

## 167 · Outside degree four

**Section 3.3, partially occupied options.** An option requires both its bases to be available. If no option is complete, at most one base per option is still available. Assigning the private base gains four and loses at most r + (4 − r). If a complete option exists, assign its two bases. For every other option only the bases that remain available can lose weight, at most one per base. The upper bound of two for that option covers the cases of zero and one as well.

**Section 4, vertex cover.** The relevant bipartite graph has vertex set N and crossing edges of the residual graph induced on N. All its matchings are matchings in the original neighbourhood graph. A cover of size at most t can be taken inside N, since discarding vertices outside N loses no incident edge. Each colour class started with more than t vertices of N, so a nonempty set on each side remains.

## 167 · Supplement

**Section 2, which packings combine.** Choose an exterior packing on I of maximum size h. Its h clique bases are removed before the r internal triangles are chosen in F. These internal triangles use none of those bases and no exterior spoke. Thus they combine with the h triangles. The packing through H introduced in the sufficient criteria is auxiliary and is never added to this sum. At a fixed host, replacing its assigned bases by a larger matching in F would affect no other host's spokes, and every new base is unused. This contradicts maximality of h.

**Section 3, multiplicity.** Exactly fourteen of the hosts with the same eight neighbours are needed for the displayed assignment. Any further such hosts remain in H but may be assigned the empty matching. Their possible bases are all in the same set of 28 pairs already included in B. They introduce no outstanding incidence. The example uses a feasible packing of size 24, without claiming that it is maximum.

## 644 · Transversals

**Section 4, quantifiers.** Rows 69 and 70 describe two restriction patterns. Their three applications concern the triples ABC, ABC and ABD in that order. The reply to the first application gives D. In the last application the available three-set is the complement of the second application's chosen three-set within the common six-set. Distinct five-subsets of the same six-set meet in four elements. All choices of the other pairs are harmless. The separate verifier performs 48,600 checks.

**Section 6.1, repetitions.** Both groups have even size and an edge meets both in odd size. The missing counts in each group at every position are therefore odd. Equal triple profiles contribute three, even when held by distinct people. Distinct intersecting triples contribute one once intersection size two has been excluded. For a profile of size at least four the positive intersection with the distinguished profile gives a contribution of at least five. For a triple the contribution is three plus two. The distinguished profile itself contributes eight. Hence the lower sum is 113 against the exact count 110.
