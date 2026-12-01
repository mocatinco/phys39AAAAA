## Checking the Lumped Capacitance Approximation

To verify whether the lumped capacitance approximation is valid across the cross-section of the rod, we calculate the radial Biot number ($\text{Bi}_{\perp}$):

$$\text{Bi}_{\perp} = \frac{hR}{2k}$$

Taking $k = 167\ \text{W/(m}\cdot\text{K)}$:

$$\text{Bi}_{\perp} = \frac{\left(10\ \frac{\text{W}}{\text{m}^2\cdot\text{K}}\right)(0.0127\ \text{m})}{2 \left(167\ \frac{\text{W}}{\text{m}\cdot\text{K}}\right)} \approx 0.00038$$

Since $\text{Bi}_{\perp} \ll 1$, the lumped capacitance approximation is valid, and we can assume the rod has a uniform temperature throughout each cross-section.

Graph: 
![alt text](t2045.png)

1. Calculate $\Theta$_i = T_i - T_$\infty$ from the stationary temperatures.
TEC (A0): 45 - 22 = 23
A1: 39 - 22 = 17
A2: 36.5 - 22 = 14.5
A3: 34.5 - 22 = 12.5
A4: 33.3 - 22 = 11.3
A5: 32.5 - 22 = 10.5
 
2. Fit the finite-length profile first to obtain m and its uncertainty. This avoids assuming the semi-infinite limit before testing it.
At steady state a rod that loses heat from its sides obeys

$$\frac{d^2\Theta}{dx^2} = m^2\Theta,\qquad m^2 = \frac{hP}{kA_c}$$
With an insulated tip at x = L: 
$$\Theta(x) = \Theta_0\,\frac{\cosh\big(m(L-x)\big)}{\cosh(mL)}$$
L is fixed at L = 0.3048m. Then, the only unknows are $\Theta_0$ and $m$. 
Using least squares: $$\chi^2(\Theta_0, m) = \sum_{i=1}^{5}\left[\frac{\Theta_{i,\text{meas}} - \Theta(x_i;\Theta_0,m)}{\sigma}\right]^2,\qquad \sigma = 0.3\ ^\circ\text{C}$$ 
We get: $\Theta_0$  = 18.26 ± 0.32 °C and m = 4.041 + 0.14 m^-1
3. Use the measured diameter and the fitted 
m to calculate Bi_perp. Propagate the uncertainties in m and d.
$$\text{Bi}_\perp = \frac{h\,(d/2)}{k} = \frac{m^2 d^2}{8}$$ 
$$\text{Bi}_\perp = \frac{(4.036)^2(0.0127)^2}{8} = \frac{16.29\times1.613\times10^{-4}}{8} = 3.3\times10^{-4}$$
Now propagating the uncertainties: 
$$\frac{\sigma_{Bi}}{Bi} = \sqrt{\left(\frac{2\sigma_m}{m}\right)^2 + \left(\frac{2\sigma_d}{d}\right)^2}$$
We get 0.069 


4. Decide whether Bi<<1 adequately supports the assumption of a uniform temperature across each cross section.