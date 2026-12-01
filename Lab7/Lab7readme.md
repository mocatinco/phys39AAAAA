Checking the one lump approximation is valid: 
Bi_perp = hR/2k 
take k = 167 W/(mK)
then, 
\text{Bi}_{\perp} = \frac{\left(10 \, \frac{\text{W}}{\text{m}^2 \cdot \text{K}}\right) \left(0.0127 \, \text{m}\right)}{2 \left(167 \, \frac{\text{W}}{\text{m} \cdot \text{K}}\right)} = 0.0003 which is much smaller than 1 so we can approximate our rod to have one temperature throughout all of its cross sections. 
\text{Bi}_{\perp} = \frac{\left(10 \, \frac{\text{W}}{\text{m}^2 \cdot \text{K}}\right) \left(0.0127 \, \text{m}\right)}{2 \left(167 \, \frac{\text{W}}{\text{m} \cdot \text{K}}\right)} = 0.0003



Graph: 
![alt text](t2045.png)

## 1. Stationary temperatures $T_i$

Mean over the last 60 s (t = 1192.2–1252.0 s, 82 samples):

| Sensor | $T_i$ (°C) | Scatter in window (°C) |
|---|---|---|
| A0 (TEC) | 44.998 | 0.014 |
| A1 | 39.308 | 0.012 |
| A2 | 36.485 | 0.024 |
| A3 | 34.633 | 0.026 |
| A4 | 33.336 | 0.028 |
| A5 | 32.575 | 0.024 |

The rods are **not fully stationary**: they are still rising at about 0.10 (A1) to 0.21 (A5) °C per 100 s. Each rod point therefore gets a conservative uncertainty of $\sigma = 0.3$ °C instead of the 0.01–0.03 °C window scatter.

## 2. Excess temperature $\Theta_i = T_i - T_\infty$, with $T_\infty = 22.0$ °C

| Sensor | x (cm) | Calculation | $\Theta_i$ (°C) |
|---|---|---|---|
| A0 (TEC) | 0 | 44.998 − 22.0 | 22.998 (not used in the fit) |
| A1 | 2 | 39.308 − 22.0 | 17.308 |
| A2 | 6.5 | 36.485 − 22.0 | 14.485 |
| A3 | 12 | 34.633 − 22.0 | 12.633 |
| A4 | 17 | 33.336 − 22.0 | 11.336 |
| A5 | 22 | 32.575 − 22.0 | 10.575 |

A0 is left out of the fit so the TEC reading is not forced to be the rod boundary condition.

## 3. Fitting the finite-length profile

### Model

At steady state a rod that loses heat from its sides obeys

$$\frac{d^2\Theta}{dx^2} = m^2\Theta,\qquad m^2 = \frac{hP}{kA_c}$$

With an insulated tip at $x = L$ ($d\Theta/dx = 0$):

$$\Theta(x) = \Theta_0\,\frac{\cosh\big(m(L-x)\big)}{\cosh(mL)},\qquad L = 0.3048\ \text{m (fixed)}$$

Unknowns: $\Theta_0$ and $m$. The finite-length form is fitted **first**, as the task asks, so the semi-infinite limit is tested and not assumed.

### Least squares

$$\chi^2(\Theta_0, m) = \sum_{i=1}^{5}\left[\frac{\Theta_{i,\text{meas}} - \Theta(x_i;\Theta_0,m)}{\sigma}\right]^2,\qquad \sigma = 0.3\ ^\circ\text{C}$$

Minimized numerically (scipy `curve_fit`). Five points, two parameters: 3 degrees of freedom.

### Result

| Parameter | Value | Std. error |
|---|---|---|
| $\Theta_0$ | 18.26 °C | 0.32 |
| $m$ | **4.04 1/m** | 0.14 |

$\chi^2 = 2.10$ for 3 degrees of freedom: a good fit.

### Residuals

| x (cm) | Measured $\Theta$ | Model $\Theta$ | Residual |
|---|---|---|---|
| 2 | 17.308 | 17.079 | +0.230 |
| 6.5 | 14.485 | 14.811 | −0.327 |
| 12 | 12.633 | 12.699 | −0.066 |
| 17 | 11.336 | 11.326 | +0.009 |
| 22 | 10.575 | 10.416 | +0.159 |

The largest residual is 0.33 °C (about 1.1σ, at A2).

### Profile of $\chi^2$ versus $m$ (best $\Theta_0$ at each $m$)

| $m$ (1/m) | $\chi^2$ |
|---|---|
| 3.6 | 11.98 |
| 3.8 | 5.05 |
| 4.0 | 2.17 |
| 4.2 | 3.57 |
| 4.4 | 9.37 |

The minimum is near 4.04 ($\chi^2 = 2.10$). A $\Delta\chi^2 = 1$ interval is about 3.9 to 4.17 1/m, consistent with ±0.14.

### Semi-infinite comparison

Two-point estimate:

$$m = \frac{\ln(\Theta_{A1}/\Theta_{A5})}{x_{A5}-x_{A1}} = \frac{\ln(17.308/10.575)}{0.20} = \frac{0.493}{0.20} = 2.46\ \text{1/m}$$

A least-squares fit of $\Theta_0 e^{-mx}$ to A1–A5 gives $m = 2.56 \pm 0.15$ with $\chi^2 = 10.0$ for 3 degrees of freedom. The semi-infinite model is **rejected**: the measured profile flattens toward the tip. The finite-length model fits the same data with $\chi^2 = 2.1$.

### Check on the insulated-tip assumption

A convecting tip adds a term $\beta = h/(mk) = md/4 \approx 0.013$ (with the tip's $h$ equal to the side's $h$), modifying the profile to

$$\Theta = \Theta_0\,\frac{\cosh(m(L-x)) + \beta\sinh(m(L-x))}{\cosh(mL)+\beta\sinh(mL)}$$

Refitting with this gives $m = 4.01$ ($\chi^2 = 2.20$). The change is 0.03 1/m, far below the uncertainty, so an insulated tip is adequate.

## 4. Uncertainty in m

$T_\infty$ is taken as exactly 22.0 °C, so the uncertainty on $m$ is the fit's covariance alone, from $C = (J^T J/\sigma^2)^{-1}$:

$$\boxed{m = 4.04 \pm 0.14\ \text{1/m}}$$

**Sensitivity to the ambient temperature.** Refitting at $T_\infty$ = 21, 22 and 23 °C gives $m$ = 3.87, 4.04 and 4.23 1/m, so $dm/dT_\infty \approx +0.18$ 1/m per °C. If the room temperature is only known to ±0.7 °C, $m$ carries an extra ±0.13, giving $m = 4.04 \pm 0.18$.

## 5. Transverse Biot number

For a round rod, $P = \pi d$ and $A_c = \pi d^2/4$, so $m^2 = 4h/(kd)$ and $h = m^2 k d/4$. With $\text{Bi}_\perp = h(d/2)/k$ the conductivity cancels:

$$\text{Bi}_\perp = \frac{h\,(d/2)}{k} = \frac{m^2 d^2}{8}$$

(If the length scale is taken as $d/4$ instead of $d/2$, Bi is half of this.)

Using $m = 4.04$ 1/m and $d = 0.0127$ m:

$$\text{Bi}_\perp = \frac{(4.036)^2(0.0127)^2}{8} = \frac{16.29\times1.613\times10^{-4}}{8} = 3.3\times10^{-4}$$

### Propagation of uncertainty

$$\frac{\sigma_{Bi}}{Bi} = \sqrt{\left(\frac{2\sigma_m}{m}\right)^2 + \left(\frac{2\sigma_d}{d}\right)^2}$$

With $\sigma_m = 0.136$ and $\sigma_d = 0.1$ mm (assumed — no diameter uncertainty was supplied):

$$\frac{\sigma_{Bi}}{Bi} = \sqrt{(0.067)^2 + (0.016)^2} = 0.069$$

$$\boxed{\text{Bi}_\perp = (3.3 \pm 0.2)\times10^{-4}}$$

If $T_\infty$ is only known to ±0.7 °C, then $\sigma_m = 0.18$ and $\text{Bi}_\perp = (3.3 \pm 0.3)\times10^{-4}$.

## 6. Does Bi ≪ 1 support a uniform temperature across each cross-section?

Yes. Bi⊥ ≈ 3×10⁻⁴, about 300 times below the usual threshold of 0.1, and the uncertainty does not change that conclusion. (Using the $d/4$ length scale gives 1.6×10⁻⁴.) The temperature variation across a cross-section is negligible next to the variation along the rod, so the one-dimensional fin model is justified.

## Assumptions and caveats

- **Ambient temperature** is taken as 22.0 °C as instructed; the file has no logged room temperature. Results shift by about 0.18 1/m in $m$ per °C.
- **Diameter uncertainty** (±0.1 mm) is assumed.
- **Rod length** is taken as 12 in measured from the TEC end (x = 0); if x = 0 sits elsewhere the fit should be redone.
- **Not fully stationary:** the rods were still rising 0.1–0.2 °C per 100 s; covered by the 0.3 °C per-point allowance.
- $m$ lumps all side heat loss (convection plus radiation) into one effective $h$.
- If the rod is aluminium ($k \approx 170$–230 W/m·K), $m = 4.04$ gives $h \approx 8.8$–11.9 W/m²·K, a plausible natural-convection value. The material was not specified.
