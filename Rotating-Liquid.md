# Introduction
This is an attempt to visualize the parabolic surface of a liquid in a cylindrical container at a uniform angular speed.

# Derivation
```math
\begin{flalign*}
&\text{Let the radius of the cylindrical container be } r_0 \text{, and the height of the liquid initially be } h_0. &\\
&\text{At an infinitesimal volume on the surface of the rotating liquid - }\\
&\hspace{1cm}\Delta\vec{F}=\Delta F_r \cdot \hat{r} + \Delta F_z \cdot \hat{z}, \ where \ \Delta F_r=\Delta mr\omega ^2, \Delta F_z=\Delta mg\\
&\text{The resultant force should be normal to the curve of the surface - }&\\
&\hspace{1cm}\frac{\Delta z}{\Delta r}=\frac{\Delta F_r}{\Delta F_z}=\frac{r\omega ^2}{g}\\
&\text{In the limiting case - }&\\
&\hspace{1cm}\frac{dz}{dr} = \frac{r\omega ^2}{g}\\
&\hspace{1cm}z = z_0+\frac{r^2\omega ^2}{2g}\\
&\text{The height of the liquid at the axis is computed by equating the volumes -}&\\
&\hspace{1cm}\pi r_0^2 h_0 = \int_{0}^{2 \pi} \int_{0}^{r_0} \int_{0}^{z_0+\frac{r^2\omega ^2}{2g}}r dz dr d\theta = \pi r_o^2 \bigg(z_0+\frac{r_o^2 \omega^2}{4g}\bigg)\\
&\hspace{1cm}z_0 = h_0 - \frac{r_o^2 \omega^2}{4g}\\
&\text{Equation of surface -}\\
&\hspace{1cm}z = h_0+\frac{\omega ^2}{2g} \bigg(r^2 - \frac{r_0^2}{2}\bigg)\\
&\text{Points to ponder -}\\
&\hspace{1cm}r = \frac{r_0}{\sqrt 2}, z=h_0\\
&\hspace{1cm}\omega > \frac{2 \sqrt{gh_0}}{r_0}, z_0 < 0\\

\end{flalign*}
```

# Usage

# Output

# Reference