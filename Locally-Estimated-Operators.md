# Locally Estimated Operators

These are versions of operators which take a function and an element in the domain of the function to give a locally weight estimation of those operators. Specifically, we'll be focusing on averages and variances. 

## Local Average Operator

Local average operators are a class of operators. An operator **A**: (I: T -> Y) * T -> Y, where T and Y are subsets of the set of real numbers R, is a local average operator if the following hold for some _b_, such that b is less than or equal to all _t_ in T, and some L: T * T -> Y :

1. ![**A**(I,t) = integral from _b_ to _t_ of L(_x_,_t_) * I(_x_) / _t_    d_x_](https://latex.codecogs.com/gif.latex?\dpi{150}\bg_black\textbf{A}(I,t)=\int_{0}^{t}\frac{\textbf{L}(x,t)*I(x)}{t}\mathrm{d}x)
1. ![integral from _b_ to _t_ of L(_x_,_t_) / t     dx = 1](https://latex.codecogs.com/gif.latex?\dpi{150}\bg_black\int_{b}^{t}L(x,t)*\frac{1}{t}\mathrm{d}x=1)
1. ![integral from _b_ to _t_ of L(_x_,_t_) * x / t^2     dx = 1](https://latex.codecogs.com/gif.latex?\dpi{150}\bg_black\int_{b}^{t}L(x,t)*\frac{x}{t^2}\mathrm{d}x\geq1)