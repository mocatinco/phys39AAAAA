## 18.1 & 18.2

![Rod temperatures, current and PWM vs time](rods_signals.png)

*Figure: Rod temperatures (Rods 1–5 and TEC), signed current, and signed PWM vs. time. Current was 0 for the entire run. PWM shows a ~255 pulse starting near 30 s and a ~100 pulse from ~130 s to ~245 s. TEC peaks near 63 °C and 60 °C; rod temperatures decay toward ~23–25 °C by ~880 s.*

## 18.3: Graph

![Zero-centered PWM at 100, 200, 300 s](oscillation_periods.png)

## 18.3: Data Analysis

| Period (s) | Mean minus room (room = 22 °C) (°C) | Amplitude (°C) | Phase lag (deg) |
|---|---|---|---|
| 100 | 6.47 | 3.91 | 70 |
| 200 | 6.34 | 6.61 | 58 |
| 300 | 5.98 | 8.47 | 50 |

(Lag is reported as a positive number: the TEC temperature lags the PWM.)

## 18.3: Simulating the time-varying temperature

| Period (s) | Xc (°C/PWM) | Mean minus room (°C) | Amplitude (°C) | Phase lag (deg) | Residual amplitude (°C) |
|---|---|---|---|---|---|
| 100 | 0.23 | 3.661 | 3.366 | 78.7 | 0.240 |
| 100 | 0.46 | 0 | 4.488 | 78.7 | 0 |
| 200 | 0.23 | 3.661 | 6.377 | 68.3 | 0.473 |
| 200 | 0.46 | 0 | 8.503 | 68.3 | 0 |
| 300 | 0.23 | 3.661 | 8.840 | 59.2 | 0.695 |
| 300 | 0.46 | 0 | 11.787 | 59.2 | 0 |

**Comparison.** With the same PWM amplitude (u_b = 50), the measured temperature amplitude grows from 3.91 °C at 100 s to 8.47 °C at 300 s, so a fixed PWM amplitude does *not* give a fixed temperature amplitude: the TEC behaves as a first-order low-pass filter. The measured lag decreases with period (70° → 50°), as the model predicts, but the simulation overestimates it by about 9–10°. The unequal-susceptibility model also reproduces the positive mean shift (measured ≈ 6 °C; the χc = 0.23 simulation gives 3.7 °C) and a small residual that repeats at twice the drive frequency. It falls short on the mean offset and on the 100 s amplitude (3.37 vs 3.91 °C for χc = 0.23).

## 18.4 Graph

![Positive-only drive](tec_pwm.png)

## 18.4: Data Analysis

| 100 s Drive | Ua (PWM) | Ub (PWM) | Fundamental amplitude (°C) | Residual amplitude (°C) |
|---|---|---|---|---|
| Zero-centered | 0 | 50 | 3.91 | 0.67 |
| Positive-only | 55 | 50 | 5.79 | 2.95 |

## 18.4: Simulating the time-varying temperature

| 100 s Drive | Ua (PWM) | Ub (PWM) | Fundamental amplitude (°C) | Residual amplitude (°C) |
|---|---|---|---|---|
| Zero-centered | 0 | 50 | 3.67 | 0.24 |
| Positive-only | 55 | 50 | 4.49 | 0 |

### Compare the experiment and simulation

Positive-only PWM did **not** produce a more sinusoidal temperature in the experiment: the residual rose from 0.67 °C to 2.95 °C. The simulation predicted the opposite (residual 0), because it has no slow thermal drift. In the data the mean TEC temperature keeps climbing over the six cycles (roughly 40 → 48 °C), so the record has not settled and the drift inflates the residual. The amplitude (5.79 vs 4.49 °C) is also higher than simulated. These open-loop trials show how the actuator behaves; reaching a mean near 40 °C sets up the Stage 3 comparison, where amplitude and phase also matter.

## 18.5 and 18.6

| 100 s case | Ua (PWM) | Ub (PWM) | Mean TEC temperature (°C) | Oscillation amplitude (°C) | Phase lag relative to setpoint (deg) |
|---|---|---|---|---|---|
| S18.5 | -5 | 160 | 39.65 | 12.04 | 27.9 |
| S18.6 | -10 | 255 | 38.33 | 19.54 | 23.0 |

> **Check:** the S18.5 row has the same mean, amplitude (0.753 × 16 = 12.04 °C) and lag as the P-only run in 18.7. Confirm which file it came from; if it is the P-only run, the feedforward *prediction* row should be recomputed from u_a = (T_a − T_room)/χ_h and u_b = T_b/χ_h.

## 18.7 Graph: PWM Saturation Graph

![PWM by period](pwm_by_period.png)

## 18.7: Data Analysis

| Period (s) | Trial | Kp | Ki | Sample interval | Mean TEC (°C) | Amplitude ratio (TEC/setpoint) | Phase lag (deg) | RMS tracking error (°C) | PWM saturation | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| 100 | P only | 10 | 0 | 0.76 s | 39.65 | 0.753 | 27.9 | 5.56 | Never | PWM stayed between -162 and +162 |
| 100 | Initial PI | 10 | 1 | 0.76 s | 37.85 | 1.21 | 35.5 | 9.09 | Heating and cooling | |
| 100 | PI tuning trial | 40 | 1 | 0.76 s | 41.83 | 0.913 | 22.2 | 9.45 | Heating and cooling | |
| 200 | PI with selected 100 s gains | 40 | 1 | 0.76 s | 40.06 | 1.001 | 8.3 | 1.75 | Heating only | at 14.4 s |
| 200 | PI retuning | 40 | 1 | 0.76 s | 39.92 | 1.02 | 6.1 | 1.40 | Heating only | at 13.6 s and ~25–37 s |
| 300 | PI with selected 200 s gains | 40 | 1 | 0.76 s | 40.03 | 1.018 | 3.6 | 0.78 | Heating only | |
| 300 | PI retuning | 40 | 1 | 0.76 s | 40.00 | 1.011 | 5.1 | 1.05 | Cooling only | (gains unchanged in the log; record the values used) |

Units: Kp in PWM counts per °C; Ki in PWM counts per (°C·s).

## 18.8

### 100 s waveform-shape trial

| Drive | Run link | Fundamental amplitude (°C) | Residual amplitude (°C) |
|---|---|---|---|
| Zero-centered PWM (S18.3) | 18.3 csv | 3.91 | 0.67 |
| Positive-only PWM (S18.4) | 18.4 csv | 5.79 | **2.95** |

(The earlier table listed 0 for the positive-only residual; that is the simulation value. The measured value is 2.95 °C.)

### 100 s tracking trial

| Trial | Run link | Mean error (°C) (TEC − setpoint) | Fitted/requested amplitude | Phase lag relative to setpoint (deg) | RMS tracking error (°C) |
|---|---|---|---|---|---|
| Feedforward (S18.6) | 18.6 csv | -1.77 | 1.22 | 23.0 | 7.28 |
| P only (S18.7) | 18.7 P only | -0.40 | 0.753 | 27.9 | 5.56 |
| PI, Kp 40 / Ki 1 (S18.7) | 18.7 PI tuning | +1.83 | 0.913 | 22.2 | 9.45 |

At 100 s no method met the target: PI saturates the PWM on both branches. At 200 s and 300 s, PI with Kp = 40, Ki = 1 met mean error < 0.1 °C, amplitude ratio within 2%, and lag ≤ 8°.

---

## 18.9 Graph

![Pilot amplitude and phase vs position](f189_amp_phase_v2.png)
![Per-sensor sinusoid fits](f189_fits_v2.png)
100 s pilot, fit window 200–700 s (quadratic baseline + sinusoid). Sensors A1–A5 at 2, 6.5, 12, 17, 22 cm: amplitude 5.21 → 0.0837 °C, lag 39° → 262°. Slopes: q = 19.7 m⁻¹, q′ = 19.5 rad/m, so κ = ω/(2qq′) ≈ 8.2×10⁻⁵ m²/s (82 mm²/s).
![alt text](18.10_200s_fits.png)
![alt text](18.10_300s_fits.png)
![alt text](18.10_400s_fits.png)
![alt text](18.10_500s_fits.png)

---

# Part 2

## Question 1

Uncompensated sinusoidal PWM does not produce a sinusoidal temperature with the desired mean, amplitude and phase: the TEC acts as a low-pass filter (amplitude depends on period, lag 50–70°), and the heating/cooling asymmetry shifts the mean. Positive-only drive removed the cooling branch but let the temperature drift, and its measured residual was larger (2.95 vs 0.67 °C). Feedforward overshot the amplitude (ratio 1.22) and still lagged by 23°.

P-only control corrects by the instantaneous error, so it leaves a droop (amplitude ratio 0.75) and a lag of about 28° at 100 s. The integral term Ki accumulates past error and supplies the steady power needed to cancel ambient losses, driving the mean error to ~0. PI with Kp = 40, Ki = 1 met the targets at 200 s and 300 s (mean within 0.1 °C, amplitude ratio 1.00–1.02, lag 3.6–8.3°). At 100 s the PWM saturated at ±255 on both branches, so no gain choice tracked the 16 °C amplitude; a smaller T_b or a longer period is needed there. See the 18.7 table for the full gain log.

The rod-base thermistor T1 supplies the Angstrom boundary condition because it is the temperature that actually enters the rod. The setpoint or the embedded TEC sensor includes actuator dynamics and contact resistance that the rod model does not describe.

---

# Part 3

## Question 2

**Model.** With θ = T − T∞, energy conservation plus Fourier's law give

∂θ/∂t = κ ∂²θ/∂x² − νθ, κ = k/(ρc), ν = 4h/(ρc d).

Boundary conditions: θ(0,t) = θ_b cos ωt, and (finite rod, insulated tip) ∂θ/∂x = 0 at x = L. The settled solution is the sum of a stationary mean and an oscillation:

T(x,t) = T∞ + (T_a − T∞) cosh[m(L−x)]/cosh(mL) + Re{ T_b cosh[s(L−x)]/cosh(sL) e^{iωt} }

with m = √(ν/κ) and s = q + iq′ = √((ν + iω)/κ). For a long rod the oscillation reduces to T_b e^(−qx) cos(ωt − q′x), where

q² − q′² = ν/κ, 2qq′ = ω/κ.

**Characteristic lengths.** ℓ_mean = 1/m is where the mean excess temperature falls by a factor e. ℓ_amp = 1/q is where the oscillation amplitude falls by a factor e (to about 37%, not ⅔). ℓ_phase = 1/q′ is the distance for one radian of phase lag. With no side loss q = q′ = √(ω/2κ), so ℓ_amp and ℓ_phase grow roughly as √P. ℓ_mean does not depend on period.

**Measured lengths** (converted with an average sensor spacing Δ ≈ 5 cm from the pilot map; the earlier table used 2.54 cm):

| P (s) | ℓmean = 1/m (cm) | ℓamp = 1/q (cm) | ℓphase = 1/q′ (cm) | κ (10⁻⁵ m²/s) |
|---|---|---|---|---|
| 100 | ≈22 ± 10 (unreliable) | 4.1 ± 0.4 | 5.1 ± 0.2 | 6.8 |
| 200 | 33 ± 2 | 6.8 ± 0.2 | 7.3 ± 0.2 | 8.0 |
| 300 | 35 ± 3 | 8.1 ± 0.1 | 8.9 ± 0.2 | 7.5 |
| 400 | 37 ± 3 | 9.4 ± 0.3 | 9.9 ± 0.3 | 7.3 |
| 500 | 27 ± 2 | 9.9 ± 0.4 | 11.4 ± 0.3 | 7.0 |

[characteristic length, amplitude decay, phase shift length](char_lengths_all.png)
*Figure: (left) characteristic lengths vs. drive period in units of sensor spacing Δ, with a √P guide; the 100 s ℓmean is unreliable and rod 3 is excluded from the mean fit. (right) Amplitude decay vs. sensor index on a log scale for P = 100–500 s; open markers have SNR < 4 and are not fitted.*

Longer periods penetrate farther (larger ℓ_amp) but accumulate less phase per unit length; shorter periods give strong signals near the base that decay quickly. Sensors should lie within roughly 1–3 ℓ_amp of the source, and the phase step between neighbours should stay well below a half cycle. ℓ_amp < ℓ_phase at every period, which is the signature of side loss (q > q′). κ is steady at (7.0–8.0)×10⁻⁵ m²/s, consistent with 6061 aluminum.

**Caution on ℓ_mean.** The finite-tip fit below gives ℓ_mean = √(κ/ν) ≈ 20 cm, but the mean-profile fits give 27–37 cm. The mean is still drifting upward in these records, so ℓ_mean is the least reliable of the three lengths.

## Question 3

**Method.** For each sensor I fitted T_i(t) = a_i + b_i t + c_i t² + B_i cos(ωt + φ_i) over 300–1200 s of the 300 s PI run. Amplitudes B_i and phase lags relative to rod 1 were then fitted against position, using the pilot positions measured from rod 1 (x = 0, 4.5, 10, 15, 20 cm).

| Rod | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Amplitude B (°C) | 8.01 | 4.31 | 2.39 | 1.31 | 0.797 |
| Lag vs rod 1 (deg) | 0 | 31.8 | 63.1 | 95.2 | 132.9 |

Cross-check with the cycle-by-cycle index fits: q index 0.5906, q′ index 0.5591 per sensor step, which with Δ ≈ 5 cm gives q ≈ 11.8 m⁻¹ and q′ ≈ 11.2 m⁻¹.

**Semi-infinite slopes (rods 1–5):**

- q = 11.5 ± 0.3 m⁻¹, q′ = 11.4 ± 0.3 rad/m
- κ = ω/(2qq′) = (8.0 ± 0.3)×10⁻⁵ m²/s, k = ρcκ = 194 ± 9 W/(m·K)
- ν = κ(q² − q′²) = (2 ± 8)×10⁻⁴ s⁻¹, so q ≈ q′ and **ν and h are unresolved by the slopes alone**.

**Finite insulated-tip fit** (L = 0.30 m, all four complex amplitude ratios):

| Quantity | Value | Unit |
|---|---|---|
| κ | (7.3 ± 0.3)×10⁻⁵ | m²/s |
| k = ρcκ | 177 ± 10 | W/(m·K) |
| ν | (1.8 ± 0.3)×10⁻³ | s⁻¹ |
| h = ρc d ν/4 | 14 ± 2 | W/(m²·K) |

with ρc = 2700 × 896 J/(m³·K) and d = 12.7 mm. Uncertainties combine sensor positions (±2 mm), L (±2 cm), the spread from dropping sensors, and ρc (±4%). κ varied by about 1% across fit windows. The result is 6% above the 167 W/(m·K) literature value for 6061-T6.

**Limits.** The sensor map for this run was assumed equal to the pilot map; κ scales with position squared, so this must be confirmed (with 2.54 cm spacing κ would be 2.0×10⁻⁵ m²/s, which disagrees with both the pilot and the literature). The far sensors are still drifting upward, so the run is not perfectly settled. h is not measured independently, and the finite-length and transverse-Biot checks have not been done.

## Question 4

**How well do theory, experiment and simulation agree?** For the 300 s run, the finite-tip model fitted to rods 2–5 reproduces the measured amplitude ratios and lags to a few percent:

| Rod | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Amplitude ratio, model | 0.572 | 0.288 | 0.151 | 0.079 |
| Amplitude ratio, measured | 0.538 | 0.298 | 0.164 | 0.100 |
| Lag (deg), model | 29.5 | 65.2 | 98.0 | 135.0 |
| Lag (deg), measured | 31.8 | 63.1 | 95.2 | 132.9 |

The largest discrepancy is the amplitude at rod 5 (0.100 vs 0.079), which also shows the sensitivity of the far sensors to noise, drift and the tip boundary condition. The simulation reproduces oscillation, decay and phase lag along the rod, but it tracks T_set more closely than the experiment does, and it lacks the heating/cooling asymmetry and slow drift seen in the data. The theory therefore describes the observations well at the level of a few percent in amplitude ratio and a few degrees in phase, with the main open questions being sensor positions, settling, and the independent check of h.