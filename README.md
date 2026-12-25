# Hörmander densities for Markovian rough paths

**Zhouding Liu** · Preliminary research draft · 22 December 2026

[Read the paper (PDF)](Hormander_Densities_for_Markovian_Rough_Paths.pdf) · [LaTeX source](Hormander_Densities_for_Markovian_Rough_Paths.tex)

The draft obtains local Besov regularity of marginal densities below order 1/r when brackets through length r span. It treats measurable uniformly elliptic horizontal coefficients and includes an orbit formulation. This is the original manuscript dated 22 December 2026.

## Original question

[Chevyrev and Ogrodnik (2018), Remark 3.11](https://arxiv.org/abs/1701.03002) · [OP-01156](https://clopen.solutions/OP-01156/)

## Localization note · 25 December 2026

The PDF starts with globally bounded smooth fields having bounded derivatives of all orders. For the absolute continuity assertion in Remark 3.11, the following argument gives the smooth $\mathrm{Lip}^2$ setting of Section 3 of the original paper, assuming the ordinary bracket condition on the solution orbit.

Fix a positive time $t$ and an orbit volume null Borel set $N$. Cover the orbit by countably many open sets $D$ with each closure contained in a larger relatively compact coordinate neighborhood $D'$ inside a chart. The orbit has its intrinsic manifold topology. As in the final section of the PDF, local forward and backward solutions in charts, followed by ambient uniqueness, give continuity in this topology. Chart events are measurable because the inclusion is an injective Borel map of standard Borel spaces.

In each chart extend the coordinate fields by smooth compactly supported cutoffs agreeing with the original fields on a neighborhood of the closure of $D'$. The extended fields have all derivatives bounded. The bracket condition holds throughout $D'$, so the local part of Theorem 1 in the PDF gives zero endpoint probability to the coordinate image of $N\cap D$ for every deterministic start and every positive duration. An increasing union over finite bracket lengths suffices here.

For a fixed rational $s$ with $0\le s<t$, condition on the past up to $s$ on the event that $Y_s\in D'$. Start the extended equation at that coordinate with the same future driver. By the Markov property of the group diffusion, the preceding zero probability applies conditionally, for the realized starting group point and solution coordinate. On paths staying inside $D'$ from $s$ to $t$, uniqueness identifies the two solutions. Hence the event that the original path stays there and ends in $N\cap D$ has probability zero. We apply the zero bound before restricting to paths staying in the chart.

Every path ending in $D$ stays in $D'$ on some such rational terminal interval by continuity. Taking the countable union over times and charts proves absolute continuity. For a zero-dimensional orbit the claim follows from counting measure.

## Keywords

Markovian rough paths, Hörmander condition, Dirichlet forms, Besov regularity

This manuscript has not been peer reviewed. The question identifier refers to the problem statement and does not imply independent validation.
