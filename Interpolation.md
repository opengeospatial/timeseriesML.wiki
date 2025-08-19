This is separate from the other page, which reflects interpolation in OGC standards. As well as the original ISO19123:2005 list, there are have some comments/thoughts/issues to tackle:
1.	The interpolation methods are dimensionally dependent. For example, quadratic interpolation could be done separately along each dimension, or could be done for 2, 3, …, n dimensions at the same time. The difference is in the cross-terms (e.g. x^2, x and a; y^2, y and b, versus terms like xy)
2.	Sciences beyond meteorology and oceanography often use logarithmic interpolation. Other functions are be used too. E.g. polynomials, trigonometric, Hermite, Legendre, Chebyshev, hypergeometric, non-uniform rational beta splines, spectral decomposition and eigen functions, etc. Should these be acknowledged or even addressed?
3.	The historical hierarchy of interpolation techniques used in Numerical Weather Prediction  the last 75 years are:
* Nearest neighbour (aka Cressman)
* Linear
* Quadratic
* Cubic 
* High powered polynomials (e.g. x^64)
* Optimal interpolation (after Gandin, 1963, in 1, 2, 3, …, n dimensions. Needs the error statistics of individual measurements.)
* Variational Analysis (Solution is constrained to obey some function or equations)
* Currently, interpolation approximations to probability distribution functions underly ensembles of forecasts

The first four above are represented in the Annex to ISO 19123

Multi-dimensional versions could be labelled:
* Bi-Linear, Tri-Linear, ... nD-Linear
* Bi-Quadratic, Tri-Quadratic, ... nD-Quadratic
* Bi-Cubic, Tri-Cubic, ... nD-Cubic
