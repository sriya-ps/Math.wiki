# Introduction
To find the converging point of division between two points on the real line, that are successively divided ad infinitum in the same ratio.

# Derivation
```math
\begin{flalign*}
&\text{Consider the two points on the real line } x_1=(a) \ and \ x_2=(b),\ a < b.&\\
&\text{We successively divide the line joining the two points in the ratio } m:n \ (m,n > 0) \text{ ad infinitum.}\\
&\hspace{1cm}x_{k+2}=\frac{mx_{k+1}+nx_{k}}{m+n}, x_1=a, x_2=b, k \in \mathbb{N}\\
&\text{We need to find } \lim_{k \to \infty} x_k\\
&\text{We use Binet's method to obtain } x_{k} \ \text{by constructing the quadratic equation -}\\
&\hspace{1cm}y^2-\frac{m}{m+n}y-\frac{n}{n+m}=0\\
&\text{The roots of the equation are -}\\
&\hspace{1cm}\alpha=1, \beta=\frac{-n}{m+n}\\
&\text{The sequence of division points can be written as -}\\
&\hspace{1cm}x_k=c\cdot\alpha^{k-1}+d\cdot\beta^{k-1}\\
&\text{Solving for c and d with initial values -}\\
&\hspace{1cm}c=\frac{(m+n)b+na}{(m+n)+n}, d=\frac{(a-b)(m+n)}{m+2n}\\
&\text{Therefore -}\\
&\hspace{1cm}\lim_{k \to \infty} x_k = \lim_{k \to \infty} c+d\cdot\beta^{k-1} = c, \ (\alpha=1, |\beta|<1)\\
&\hspace{1cm}\lim_{k \to \infty} x_k = x_{\infty} = \frac{(m+n)b+na}{(m+n)+n}\\
&\text{The final point } x_{\infty} \text{ divides } a \text{ and } b \text{ in the ratio } (m+n):n\\
\end{flalign*}
```