---
title: Linearity Across the Math Courses
---

A side thread, separate from the three-level ladders, for mathematical maturity. It follows one idea: Calc 3, differential equations and linear algebra are organized around the same object, the **linear map**. Linear algebra is the complete theory of linear maps. Calculus approximates nonlinear maps by linear ones near a point. Linear differential equations are linear maps on spaces of functions. The explanations, examples, exercises and figures are original; chapter references are approximate, so check them against your editions.

One matrix carries the first notebook:

$$
\frac{d}{dx}\ \text{on}\ \operatorname{span}\{\cos x, \sin x\}\ \longrightarrow\ \begin{pmatrix} 0&1\\ -1&0 \end{pmatrix} .
$$

It is a quarter-turn of the coefficients. Its eigenvalues $\pm i$ are the roots of the characteristic equation of $y'' + y = 0$, its eigenvectors are $e^{\pm ix}$, it is the system matrix of $y'' + y = 0$, and it reappears as the linearized pendulum near the bottom of its swing.

## Notebooks

| # | Notebook | Covers | Checkpoint before moving on |
|---|---|---|---|
| 1 | [One idea, three courses](01-one-idea-three-courses.ipynb) | function spaces, the matrix of an operator, $d/dx$ on sines and cosines, the characteristic equation as an eigenvalue equation, companion matrices and Jordan blocks, the Jacobian and Hessian, linearization, Fourier series as an eigenbasis | build the matrix of $d/dx$ on a solution space by hand and explain why its eigenvalues are the characteristic roots |

## Books

| Book | Best used for |
|---|---|
| Boas, *Mathematical Methods in the Physical Sciences* | linear operators and eigenvalues (ch. 3), partial differentiation (ch. 4), ODEs (ch. 8) |
| Zill, *Advanced Engineering Mathematics* | systems of linear ODEs solved by eigenvalues |
| Axler, *Linear Algebra Done Right* (suggested addition) | linear maps first and matrices second, which is the point of view of this thread |
| Hubbard & Hubbard, *Vector Calculus, Linear Algebra, and Differential Forms* (suggested addition) | the three subjects taught as one, through differential forms |

## Where it fits in the study order

Notebook 1 assumes [Level 2 M3](../../level-2/wave-2-first-formalism/06-m3-multivariable-calculus.ipynb), [M4](../../level-2/wave-2-first-formalism/08-m4-linear-odes-fourier.ipynb) and [M6](../../level-2/wave-3-variational-mechanics-and-fields/23-m6-linear-algebra.ipynb), so it can start any time after M6. It looks ahead to Sturm–Liouville theory ([Level 3 E-M1](../../level-3/wave-6-advanced-classical/63-l3-em-m1-greens-functions-sturm-liouville.ipynb)) and to Hilbert space in quantum mechanics ([Level 2 Q-M3](../../level-2/wave-4-maxwell-and-first-quantum/43-qm-m3-hilbert-space-dirac.ipynb)). The [study order page](../../study-order.md) lists the thread as a side thread.
