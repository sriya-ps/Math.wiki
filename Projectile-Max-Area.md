# Introduction
To find the angle of projection for which the maximum area swept by an object with respect to the horizontal is maximum.

# Derivation
```math
\begin{flalign*}
&\text{Consider the parabola - }&\\
&\hspace{1cm} x^2 = 4ay\\\\
&\text{The area bounded by the parabola and the line } y = y_0 \text{ is given by - }\\
&\hspace{1cm} \int_{0}^{y_0} x \, \mathop{dy} = 2x_0 y_0 - \int_{-x_0}^{x_0} y \, \mathop{dx} = \frac{4}{3} x_0 y_0\\
&\text{Consider the projectile motion with initial velocity, u, and angle of projection, } \theta.\\
&\text{Its horizontal range is } 2x_0 = \frac{u^2sin2\theta}{g}\\
&\text{And its maximum height is } y_0 = \frac{u^2sin^2\theta}{2g}\\
&\text{Therefore, area bounded} = \frac{4}{3} \times \frac{u^2sin2\theta}{2g} \times \frac{u^2sin^2\theta}{2g} = \frac{2u^4}{3g^2} \times sin^3\theta cos\theta\\
&\text{For area to be maximized, } sin^3\theta cos\theta \text{ needs to be maximized}\\
&\hspace{1cm} \frac{d(sin^3\theta cos\theta)}{d \theta} = 3sin^2\theta cos^2\theta - sin^4\theta\\\\
&\text{The above is maximum when equal to 0.}\\
&\text{Therefore, } \theta = 60\degree\\
\end{flalign*}
```
