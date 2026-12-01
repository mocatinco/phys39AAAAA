## 18.1 & 18.2

![alt text](rods_signals.png)

*Figure: Rod temperatures (Rods 1–5 and TEC), signed current, and signed PWM vs. time. Current was 0 for the entire run. PWM shows a ~255 pulse starting near 30 s and a ~100 pulse from ~130 s to ~245 s. TEC peaks near 63 °C and 60 °C; rod temperatures decay toward ~23–25 °C by ~880 s.*

## 18.3: Graph

![alt text](oscillation_periods.png)

## 18.3: Data Analysis

| Period (s) | Mean Minus Room (take rt = 22) (°C) | Amplitude (°C) | Phase Lag (deg) |
|---|---|---|---|
| 100 | 6.47 | 3.91 | -70 |
| 200 | 6.34 | 6.61 | -58 |
| 300 | 5.98 | 8.47 | -50 |

## 18.3: Simulating the time-varying temperature

| Period (s) | Xc (C/PWM) | Mean Minus Room | Amplitude | Phase Lag | Residual Amplitude |
|---|---|---|---|---|---|
| 100 | 0.23 | 3.661 | 3.366 | 78.7 | 0.240 |
| 100 | 0.46 | 0 | 4.488 | 78.7 | 0 |
| 200 | 0.23 | 3.661 | 6.377 | 68.3 | 0.473 |
| 200 | 0.46 | 0 | 8.503 | 68.3 | 0 |
| 300 | 0.23 | 3.661 | 8.840 | 59.2 | 0.695 |
| 300 | 0.46 | 0.000 | 11.787 | 59.2 | 0 |

Compare the measured fundamental amplitudes at all three periods. Did holding the PWM amplitude fixed produce the same temperature amplitude?

Use the 100 s run for a model–experiment comparison. In the one-lump model, use your measured room and initial temperatures, and match the applied PWM amplitude and period. Overlay the simulated and measured TEC temperatures on a common time axis. Compare their settled means, fundamental amplitudes, and phase lags relative to PWM. Use sinusoidal-fit residuals to assess waveform distortion. Which features does the unequal-susceptibility model reproduce, and where does it fall short?


## 18.4 Graph: 

![alt text](tec_pwm.png)

## 18.4: Data Analysis

| 100 s Drive | Ua (PWM) | Ub (PWM) | Fundamental Amplitude (°C) | Residual Amplitude (°C) |
|---|---|---|---|---|
| Zero-centered | 0 | 50 | 3.91 | 0.67 |
| Positive-only | 55 | 50 | 5.79 | 2.95 |

## 18.4: Simulating the time-varying temperature

| 100 s Drive | Ua (PWM) | Ub (PWM) | Fundamental Amplitude (°C) | Residual Amplitude (°C) |
|---|---|---|---|---|
| Zero-centered | 0 | 50 | 3.67 | 0.24 |
| Positive-only | 55 | 50 | 4.49 | 0 |

### Compare the experiment and simulation

Did positive-only PWM produce a more sinusoidal temperature response? Use the residuals from both tables to support your answer and describe any remaining distortion.

These raw-PWM trials establish how the actuator responds in an open loop. Reaching a mean near 40 °C sets up the Stage 3 comparison, where amplitude and phase also matter.

## 18.5 and 18.6

| 100 s case | Ua (PWM) | Ub (PWM) | Mean TEC temperature (°C) | Oscillation amplitude (°C) | Phase lag relative to setpoint (deg) |
|---|---|---|---|---|---|
| S18.5 | -5 | 160 | 39.65 | 12.04 | 27.9 |
| S18.6 | -10 | 255 | 38.33 | 19.54 | 23.0 |

## 18.7 Graph: PWM Saturation Graph
![alt text](pwm_by_period.png)

## 18.7: Data Analysis

| Period | Trial | Kp | Ki | Sample Interval | Mean TEC (°C) | Amplitude Ratio (TEC/setpoint) | Phase Lag | RMS tracking error | PWM Saturation | Run Link and notes |
|---|---|---|---|---|---|---|---|---|---|---|
| 100 | P only | 10 | 0 | 0.76 s | 39.65 | 0.753 | 27.9 | 5.56 | Never | PWM stayed between -162 and +162 |
| 100 | Initial PI | Same as P only | 1 | 0.76 s | 37.85 | 1.21 | 35.5 | 9.09 | Both heating and cooling | |
| 100 | PI tuning trial | 40 | 1 | 0.76 s | 41.83 | 0.913 | 22.2 | 9.45 | Reached limit for both heating and cooling | |
| 200 | PI with selected 100 s gains | 40 | 1 | 0.76 s | 40.06 | 1.001 | 8.3 | 1.75 | Heating only | at 14.4 s |
| 200 | PI retuning if needed | 40 | 1 | 0.76 s | 39.92 | 1.02 | 6.1 | 1.4 | Heating only | at 13.6 s and from ~25–37 s |
| 300 | PI selected 200 s gains | 40 | 1 | 0.76 s | 40.03 | 1.018 | 3.6 | 0.78 | Heating only | |
| 300 | PI retuning if needed | - | - | 0.76 s | 40.00 | 1.011 | 5.1 | 1.05 | Cooling only | |

## 18.8

### 100 s waveform-shape trial

| Drive | Run Link | Fundamental amplitude (°C) | Residual amplitude (°C) |
|---|---|---|---|
| Zero-centered PWM (S18.3) | 18.3 csv | 3.91 | 0.67 |
| Positive-only PWM (S18.4) | 18.4 csv | 5.79 | 0 |

### 100 s tracking trial

| Trial | Run Link | Mean Error (°C) (TEC − setpoint) | Fitted/requested amplitude | Phase lag relative to setpoint (deg) | RMS tracking error (°C) |
|---|---|---|---|---|---|
| Feedforward (S18.6) | 18.6 csv | -1.77 | 1.22 | 23.0 | 7.28 |
| P only (S18.7) | 18.7 P only | -0.40 | 0.753 | 27.9 | 5.56 |
| Selected PI (S18.7) | 18.7 PI selected | -2.31 | 1.21 | 35.5 | 9.09 |

---

## 18.9 Graph:
![alt text](f189_amp_phase_v2.png)
![alt text](f189_fits_v2.png)

# Part 2

## Question 1 

Uncompensated sinusoidal PWM fitted the PWM with a sine function and did not track the output, so there was always an amplitude and phase offset between the target temperature and the temperature output by the program. P-only control was better than uncompensated sinusoidal PWM because it would correct the PWM based on the error between the current temperature and target temperature. However, P-only control has a significant phase shift between the set temperature and the temperature it was outputting. PI control was able to fix the phase shift between the set temperature and the output temperature so they matched. The 300 s and the 200 s period measurements approached the 40 + 16 sin(2πt/τ) target as they met every criterion. The data sets with Kp of 40 and a Ki of 1 came closest.

For the table, refer to the table in 18.7. The integral Ki is for fixing the steady-state droop. Because P control requires a non-zero temperature error to maintain the heat flow needed to counteract ambient thermal leaks, there is a permanent offset called the steady-state droop. The integral term, Ki, sums past errors over time, and the accumulated integral term holds a steady baseline output power while also driving error to 0 and thus eliminating the steady-state droop error.

The measured rod-base T1 supplies the Angstrom boundary condition because it is the actual temperature measured directly at the base and it captures the exact thermal wave that enters the rod. Because the Angstrom method relies on comparing downstream sensors, using the setpoint or the embedded TEC would include more than just the thermal diffusivity of the rod material and thus result in an inaccurate solution for the differential equation.

---

# Part 3

## Question 2

What do the characteristic lengths mean in T(x,t)? Give the temperature expression, its boundary conditions, and the forms used for the mean and oscillation. Reuse the Stage 6 characteristic-length plot generated from measured parameters over 100–500 s, including fitted lengths and uncertainties. Identify the terms controlling mean excess temperature, oscillation amplitude, and phase. Interpret ℓmean = 1/m, ℓamp = 1/q, and ℓphase = 1/q′. Explain how period affects the lengths, signal quality, and sensor placement. Point to these effects in the Question 4 histories and reference the finite-rod checks and derivation in your notes.

![alt text](<18.10characteristic length.png>)
*Figures: (left) Characteristic lengths vs. drive period — ℓamp, ℓphase, and ℓmean with a √P guide; the 100 s ℓmean is marked unreliable and rod 3 is excluded. (right) Amplitude decay vs. sensor index (x/Δ) on a log scale for P = 100–500 s; open markers are points with SNR < 4 and are not fitted.*

| P (s) | ℓmean = 1/m (cm) | ℓamp = 1/q (cm) | ℓphase = 1/q′ (cm) | α = ω/(2qq′) (Δ²/s) |
|---|---|---|---|---|
| 100 | ≈11 ± 5 (unreliable) | 2.1 ± 0.2 | 2.6 ± 0.1 | 0.027 |
| 200 | 16.7 ± 1.1 | 3.45 ± 0.08 | 3.73 ± 0.08 | 0.032 |
| 300 | 18.0 ± 1.4 | 4.11 ± 0.05 | 4.50 ± 0.10 | 0.030 |
| 400 | 18.6 ± 1.5 | 4.78 ± 0.13 | 5.03 ± 0.13 | 0.029 |
| 500 | 13.7 ± 1.2 | 5.05 ± 0.20 | 5.77 ± 0.15 | 0.028 |

The characteristic lengths represent how far it takes for the temperature to decay until ⅔ of its original temperature at the base.

The temperature expression: T(x,t) = T₀ + ΔT·exp(−x/L꜀)·cos(ωt − x/L꜀), and the characteristic length L꜀ = sqrt(2a/ω), where a is the thermal diffusivity of the rod. The boundary conditions are:

1. At the surface (x = 0): the temperature oscillates sinusoidally around a constant mean: T(0,t) = T₀ + ΔT·cos(ωt).
2. The temperature remains bounded and approaches the constant mean temperature even when x goes to infinity: lim x→∞ T(x,t) = T₀.

Mean: T_mean(x) = T₀, where T₀ is the temperature at the base. Oscillation: T_osc(x,t) = ΔT·exp(−x/L꜀)·cos(ωt − x/L꜀).

Period sets how far the thermal wave travels because the oscillation decays as a diffusive wave with q ≈ q′ ≈ √(ω/2α), so ℓamp and ℓphase grow roughly as √P. As for signal quality, short periods gave strong signals near the base but decayed quicker. The sensor should be placed roughly 1–3 ℓamp of the source but not longer than ℓphase, so the phase lag between neighbours stays well below a half cycle and unambiguous.

## Question 3

How do the measurements determine diffusivity and heat loss?

From 300 s PI control:

| Period | Q index | Q′ index |
|---|---|---|
| 1 | 0.6086 | 0.5962 |
| 2 | 0.5929 | 0.5382 |
| 3 | 0.5812 | 0.5597 |
| 4 | 0.5979 | 0.5793 |
| **Average (2–4)** | **0.5906** | **0.5591** |

- q = 23.25 ± 0.34 m⁻¹
- q′ = 22.01 ± 0.81 m⁻¹
- κ = (2.05 ± 0.09) × 10⁻⁵ m²/s
- ν = (1.16 ± 0.76) × 10⁻³ s⁻¹

Cycle 2 shows the greatest deviation of the phase coefficient (q′). The three retained cycles are reasonably consistent with a shared spatial model. The mean temperature supports all five sensors. An exponential fit to the cycle-averaged sensor temperatures gives an R² of approximately 0.9995, with an RMS residual of approximately 0.045 °C and a maximum absolute residual of approximately 0.069 °C.

One big limitation is that the sensor temperatures continue to rise, indicating that the experiment has not reached perfect thermal equilibrium. This drift can affect data precision. In addition, the heat loss to the surroundings was not quantified. Overall, the finite-length and transverse-Biot assumptions remain to be checked using the apparatus geometry and material properties.

## Question 4

How well do theory, experiment, and simulation agree?

The simulation and experiment roughly agree. They both have oscillatory behavior, phase shift with respect to length of the rod, and temperature decay. Both models can be oscillatory when we try to break the model. Except with the same parameters, the simulation was aligning with T_set too well, while switching between heating and cooling, there was asymmetry in experimental data. The theory correctly predicted oscillation, and since the simulation predicts experiment pretty well, there is a theory that mostly correctly describes the observation.

