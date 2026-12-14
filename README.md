# Optimization for Machine Learning: interactive animations

Interactive animations for a master's course on optimization for machine learning.
Each animation is a standalone web page built with [Plotly](https://plotly.com/javascript/).

**Open them at <https://marcevrard.github.io/optim-animations/>.**

The pages are grouped by section of the course notes, as below.
They are also listed [by module of the course](https://marcevrard.github.io/optim-animations/modules.html).

## Animations

### Section 3: Smooth unconstrained optimization

- **[Gradient descent in one dimension](https://marcevrard.github.io/optim-animations/smooth/gradient-descent/gradient-descent.html)**

  This page shows gradient descent, $x_{k+1} = x_k - \alpha f'(x_k)$, on $f(x) = (x - 3)^2 + 4$ and $f(x) = e^x - 2x$.
  Sliders set the step size $\alpha$, the start $x_0$, and the iteration $k$.
  Press play to add the iterates one by one.
  The left plot shows the iterates on the graph of $f$.
  The right plot shows their error $|x_k - x^\star|$ on a log scale, with the rate $|1 - 2\alpha|^k \, |x_0 - x^\star|$.
  On the quadratic, the error is multiplied by exactly $|1 - 2\alpha|$ at each step.
  The iterates converge for $0 < \alpha < 1$, alternate around $x^\star$ for $\alpha > 1/2$, and diverge for $\alpha > 1$.
  On $e^x - 2x$, the same factor holds near $x^\star = \ln 2$.
  A checkbox adds Newton's method, which reaches $x^\star$ in one step on the quadratic and converges quadratically on $e^x - 2x$.
  Add `#quad` or `#exp` to the URL to choose the starting function.

- **[Condition number and step size](https://marcevrard.github.io/optim-animations/smooth/condition-number/condition-number.html)**

  Gradient descent on $\frac{1}{2}(x_1^2 + \kappa x_2^2)$: it slows down as $\kappa$ grows, zigzags for long steps, and diverges past $2/L$.
  A checkbox adds Nesterov's method.

### Section 4: Linear models

- **[Hard and soft margins of the SVM](https://marcevrard.github.io/optim-animations/linear/svm-margins/svm-margins.html)**

  Turn $w$ to find the separating hyperplane with the widest margin.
  When the classes overlap, no hyperplane separates them.
  A second view (add `#soft` to the URL) allows slacks, at a cost $C$: as $C$ grows, the margin narrows and the total slack decreases.

### Section 6: Sparsity and the LASSO

- **[Why the LASSO sets weights to zero](https://marcevrard.github.io/optim-animations/sparsity/lasso-ridge/lasso-ridge.html)**

  Least squares over an $\ell_1$ ball (LASSO) and over an $\ell_2$ ball (ridge regression), whose radius grows.
  The LASSO solution follows an axis, with a weight exactly at zero, and the ridge solution does not.
  A second view (add `#soft` to the URL) shows the problem with one weight: its objective, and soft-thresholding.

### Section 7: Constraints, duality, and the SVM

- **[Design a cone and its normal cone](https://marcevrard.github.io/optim-animations/duality/cone-design/cone-design.html)**

  A cone $S = \lbrace x \mid f(x) \le 0 \rbrace$ given by its formula: linear inequalities, generators, a norm, a quadratic form, or positive semidefinite matrices of size 2.
  Edit its matrix to see the cone, the level sets of $f$, and the normal cone at the vertex.
  The closest point of $S$ to $z$ is the vertex when $z$ is in the normal cone.

- **[Weak and strong duality](https://marcevrard.github.io/optim-animations/duality/dual-function/dual-function.html)**

  As the price $\lambda$ rises, the lowest point of the Lagrangian draws the dual function, a lower bound on the optimal value.
  At $\lambda^\star = 2$, the bound reaches it.

### Section 8: First-order algorithms for machine learning

- **[ISTA and subgradient descent on a LASSO](https://marcevrard.github.io/optim-animations/algorithms/ista-subgradient/ista-subgradient.html)**

  The weights of a LASSO at each iteration.
  ISTA sets some of them exactly to zero, whereas subgradient descent never does.

- **[Training an SVM by dual coordinate ascent](https://marcevrard.github.io/optim-animations/algorithms/svm-dual-ascent/svm-dual-ascent.html)**

  Each step updates the multiplier of one example and moves the boundary, until the duality gap is zero.

- **[Stochastic gradient descent](https://marcevrard.github.io/optim-animations/algorithms/sgd/sgd.html)**

  SGD and gradient descent for the same number of examples seen.
  The step size, its decay, and the size of the mini-batches control the noise.

### Appendix A: Mathematical background

- **[Norm balls and norm cones](https://marcevrard.github.io/optim-animations/background/norm-balls/norm-balls.html)**

  The unit ball of $\mathbb{R}^2$ and the norm cone of $\mathbb{R}^3$ for the $\ell_p$ norms, $p$ from $1/2$ to $\infty$, with the dual norm on demand.

- **[Minimal elements and the production frontier](https://marcevrard.github.io/optim-animations/background/production-frontier/production-frontier.html)**

  The cheapest production method for every price, on a frontier with or without a dent.

## Using the pages

- Move the sliders, and press play (or the space bar).
  The button next to it restores the default parameters.

- The pages work offline.
  Download or clone the repo and open `index.html` in a browser.
  Keep the folders together, since every page loads the shared `plotly.min.js` from the root.

## Layout

```text
index.html                          home page, by section of the course notes
modules.html                        the same animations, by module of the course
plotly.min.js                       Plotly library shared by all pages
<section>/<animation>/<page>.html   one folder per animation
module<N>/                          redirects from the first addresses of the pages
                                    (linear/separating-hyperplane/ is one too)
```

## How the pages are made

This repo only holds the published pages.
Each page is generated by a Python script, with Plotly, from the course materials, which are kept elsewhere.
Please do not edit the HTML files by hand, since the next update overwrites them.
To report a problem or suggest an improvement, open an issue.
