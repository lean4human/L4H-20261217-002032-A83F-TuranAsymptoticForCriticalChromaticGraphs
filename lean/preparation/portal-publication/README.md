# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s Turán-type asymptotic for edge-critical chromatic graphs

## Original statement

    For integers $k\geq6$ and $n\geq k$, let $f_k(n)$ be the maximum number of edges in an $n$-vertex graph with chromatic number $k$ whose chromatic number drops when any edge is deleted. Is it true that for every fixed $k\geq6$,
    $$f_k(n)\sim\frac12\left(1-\frac{1}{\lfloor k/3\rfloor}\right)n^2\qquad(n\to\infty)?$$
    Equivalently, does $f_k(n)/n^2$ converge to $\frac12(1-1/\lfloor k/3\rfloor)$ for every such $k$?

## Source or original work

    Paul Erdős, Problems and results in chromatic graph theory (1969), §2, printed p. 28. Erdős Problems 917, question 3.

## Definitions and assumptions

    All graphs are finite, simple, and undirected. A graph qualifies if its chromatic number is exactly $k$ and deleting any one edge while retaining all vertices makes it $(k-1)$-colorable. Isolated vertices are allowed. For $n\geq k$, a complete graph on $k$ vertices with $n-k$ isolated vertices qualifies, so the maximum defining $f_k(n)$ exists at every such order. Asymptotic statements run over all sufficiently large integers $n$.
