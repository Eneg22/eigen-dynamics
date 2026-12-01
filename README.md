# Eigen Dynamics Visualizer

<img width="1710" height="906" alt="Screenshot 2026-12-01 at 15 50 13" src="https://github.com/user-attachments/assets/b1ed250b-d6fc-4ead-8997-02ea0ad036d6" />

An interactive visualization of how a matrix's eigenvalues and eigenvectors drive the motion of a particle in a 2D linear dynamical system $\frac{d\mathbf{u}}{dt} = A\mathbf{u}$.

**Live demo:** https://eigen-dynamics.vercel.app

## Features

- Phase portrait with a vector field, eigenvector directions and an animated particle
- Eigenmode decomposition $\mathbf{u}(t) = c_1 e^{\lambda_1 t}\mathbf{x}_1 + c_2 e^{\lambda_2 t}\mathbf{x}_2$, drawn as a live parallelogram
- Separate panels showing each mode growing or decaying on its own
- Log-scale plot showing which mode dominates over time
- Editable matrix $A$ and initial position $\mathbf{u}(0)$, with presets (saddle, nodes, spirals, centre, degenerate)
- Handles complex and repeated eigenvalues by computing $\mathbf{u}(t) = e^{At}\mathbf{u}(0)$
- Analytic solution checked against numerical integration

## Usage

Open the live demo, or open `index.html` in any browser. It is a single static file with no build step or dependencies.

## Default system

```math
\frac{d\mathbf{u}}{dt} = A\mathbf{u}, \qquad
A = \begin{bmatrix} 4 & -5 \\ 2 & -3 \end{bmatrix}, \qquad
\mathbf{u}(0) = \begin{bmatrix} 8 \\ 5 \end{bmatrix}
```

Eigenvalues $\lambda_1 = 2$ and $\lambda_2 = -1$, with eigenvectors

```math
\mathbf{x}_1 = \begin{bmatrix} 5 \\ 2 \end{bmatrix}, \qquad
\mathbf{x}_2 = \begin{bmatrix} 1 \\ 1 \end{bmatrix}
```

so the solution is

```math
\mathbf{u}(t) = e^{2t}\begin{bmatrix} 5 \\ 2 \end{bmatrix} + 3e^{-t}\begin{bmatrix} 1 \\ 1 \end{bmatrix}
```

---
Built with [Claude](https://claude.ai) by Anthropic.
