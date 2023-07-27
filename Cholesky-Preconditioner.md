The pseudo-cholesky preconditioner identity-izes the P matrix of a PD/PSD diagonal quadratic-objective QP through computation of a cholesky-equivalent factorization and applying said factorization onto the primal variables. It then row normalizes the constraint matrix.

As is typical for PIPG.jl, the problem is defined as

$$
\begin{array}{cc}
\text{minimize}& \frac{1}{2} z^t P z + q^t z \\
\text{s.t. } & H z -g \in K, z \in D
\end{array}
$$

For the purposes of this preconditioner, we assume that $P$ is of the form $\text{diag}(p)$ where each $p_i \geq 0$. Based on this, we can factor $P = L^tML$ where $L = \text{diag}(l)$ where

```math 
l_i = \left\{\begin{array}{ll}\sqrt{p_i}&\text{if}\; p_i \gt 0 \\ 1.0 &\text{otherwise}\end{array}\right.
```
and $M = \text{diag}(m)$ where 
```math 
m_i = \left\{\begin{array}{ll}1.0&\text{if}\; p_i \gt 0 \\ 0.0 &\text{otherwise}\end{array}\right.
```

This then transforms the problem into


$$
\begin{array}{cc}
\text{minimize}& \frac{1}{2} z^t L^t M L z + q^t z \\
\text{s.t. } & H z -g \in K, z \in D
\end{array}
$$

we can then further propagate the scaling by defining $z' = L z$,

$$
\begin{array}{cc}
\text{minimize}& \frac{1}{2} z'^t M z' + q^t L^{-1} z' \\
\text{s.t. } & H L^{-1} z' - g \in K, z' \in L^{-1} D
\end{array}
$$

The resulting constraint matrix $H L^{-1}$ is then row normalized.