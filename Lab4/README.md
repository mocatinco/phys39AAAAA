# PWM Temperature Chart

| Direction | PWM (%) | Start Temperature (°C) | Steady Temperature (°C) | Time Waited (s) |   Notes   |
|-----------|---------|------------------------|-------------------------|-----------------|-----------|
| Heat      | 0       | 22.69                  | 23.10                   | 85.7            | Raw PWM 0 |
| Heat      | 25      | 25.45                  | 29.08                   | 222.9           | Raw PWM 10|
| Heat      | 50      | 24.20                  | 33.91                   | 244.0           | Raw PWM 21|
| Heat      | 75      | 24.95                  | 39.14                   | 347.4           | Raw PWM 30|
| Heat      | 100     | 23.20                  | 44.31                   | 279.1           | Raw PWM 42|
| Cool      | 0       | 23.21                  | 23.35                   | 48.2            | Raw PWM 0 |
| Cool      | 25      | 22.54                  | 20.38                   | 205.3           | Raw PWM 21|
| Cool      | 50      | 23.40                  | 16.70                   | 324.7           | Raw PWM 42|
| Cool      | 75      | 25.15                  | 13.90                   | 213.9           | Raw PWM 63|
| Cool      | 100     | 21.91                  | 9.76                    | 278.4           | Raw PWM 84|

*Linear Fit:
![alt text](lab4part5.png)
# Graphing Slopes

- **Slope ($m_h$):** $0.505$
- **Slope ($m_c$):** $0.157$
- **Slope Ratio ($\frac{m_h}{m_c}$):** $3.22$

## PWM average-current proof

Derivation for:

$$\langle I \rangle = \frac{1}{\tau}\int_0^{\tau} I(t)\,dt$$

We can split this into two integrals for when the PWM is on and off:

$$\frac{1}{\tau}\int_0^{\tau} I(t)\,dt = \frac{1}{\tau}\int_0^{\tau_{on}} I\,dt + \frac{1}{\tau}\int_{\tau_{on}}^{\tau} 0\,dt$$

Where $\tau = \tau_{on} + \tau_{off}$. Because $\tau_{off}$ is the time between two $\tau_{on}$, we can integrate it from $\tau_{on}$ to $\tau$.

$$\frac{1}{\tau}\int_0^{\tau} I(t)\,dt = \frac{1}{\tau_{on}}\int_0^{\tau_{on}} I\,dt + 0,\qquad \frac{1}{\tau}\int_0^{\tau} I(t)\,dt = \frac{1}{\tau}\left[I(\tau_{on})\right],\qquad \frac{1}{\tau}\int_0^{\tau} I(t)\,dt = I\left(\frac{\tau_{on}}{\tau}\right) = ID$$

Thus, $\langle I \rangle = ID$

Derivation for:

$$\langle I^2 \rangle = \frac{1}{\tau}\int_0^{\tau} I(t)^2\,dt$$

We can split this into two integrals for when the PWM is on and off:

$$\frac{1}{\tau}\int_0^{\tau} I(t)^2\,dt = \frac{1}{\tau}\int_0^{\tau_{on}} I^2\,dt + \frac{1}{\tau}\int_{\tau_{on}}^{\tau} 0\,dt$$

$$\frac{1}{\tau}\int_0^{\tau} I(t)^2\,dt = \frac{1}{\tau}\int_0^{\tau_{on}} I^2\,dt + 0$$

$$\frac{1}{\tau}\int_0^{\tau} I(t)^2\,dt = \frac{1}{\tau}\left[I^2\tau_{on}\right] = I^2\left(\frac{\tau_{on}}{\tau}\right) = I^2 D$$

Thus,

$$\langle I^2 \rangle = I^2 D$$

$\langle I\rangle^2 = D^2 I^2$, $\langle I^2\rangle = D I^2$, which leads to the relation $\langle I^2\rangle D = \langle I\rangle^2$. This is common because the average of a square is greater than the square of the average. Since both heating and cooling curves are linear, it follows that they are all linearly dependent wrt D (PWM).

## Steady-state slope derivation

$$C\frac{dT}{dt} = \dot{Q}_{TEC} - G(T - T_0)$$

For steady state, $\dfrac{dT}{dt} = 0$. So:

$$C \ast 0 = \dot{Q}_{TEC} - G(T - T_0)$$

$$0 = \dot{Q}_{TEC} - G(T - T_0)$$

$$\dot{Q}_{TEC} = G(T - T_0)$$

Starting with:

$$\dot{Q}_{TEC} = d\dot{Q}_p + |d|\dot{Q}_J$$

For $d > 0$:

$$\dot{Q}_{TEC} = d(\dot{Q}_p + \dot{Q}_J)$$

For $d < 0$:

$$\dot{Q}_{TEC} = d(\dot{Q}_p - \dot{Q}_J)$$

Taking the steady-state solution:
$$\dot{Q}_{TEC} = G(T - T_0)$$

Plug it into the equation:

$$G(T - T_0) = d(\dot{Q}_p \pm \dot{Q}_J)$$

Then take derivative with respect to d:

$$G\left(\frac{dT_h}{dd} - 0\right) = (\dot{Q}_p + \dot{Q}_J)$$

$$\frac{dT_h}{dd} = \frac{\dot{Q}_p + \dot{Q}_J}{G}$$

Then the other possibility:

$$G\left(\frac{dT_c}{dd} - 0\right) = (\dot{Q}_p - \dot{Q}_J)$$

$$\frac{dT_c}{dd} = \frac{\dot{Q}_p - \dot{Q}_J}{G}$$

Take the ratio of the two:

$$r = \frac{m_h}{m_c} = \frac{\dot{Q}_p + \dot{Q}_J}{\dot{Q}_p - \dot{Q}_J}$$

$$r(\dot{Q}_p - \dot{Q}_J) = r\dot{Q}_p - r\dot{Q}_J = \dot{Q}_p + \dot{Q}_J$$

$$\dot{Q}_p(r - 1) = \dot{Q}_J(1 + r)$$

$$\dot{Q}_J = \frac{\dot{Q}_p(r - 1)}{(1 + r)}$$

$$\frac{\dot{Q}_J}{\dot{Q}_p} = \frac{(r - 1)}{(1 + r)}$$

For $r = 3.22$:

$$\frac{\dot{Q}_J}{\dot{Q}_p} = \frac{(3.22 - 1)}{(1 + 3.22)} = 0.53$$

## Laird data sheet

The cited Laird data-sheet values, your explanation of their meanings and operating conditions, and the resulting calculation and predicted ratio.

- module resistance 1.5 ohms: the resistance of the device
- maximum current 8.6 Amps: maximum voltage for this device.
- maximum cold-side heat pumping 71.3 Watts: the max energy heat plate can absorb from cool plate
- maximum temperature difference 70.5 °C: the max delta T between heat and cold plate.

$$\dot{Q}_{J,max} = \frac{1}{2}I_{max}^{2}R_m = \frac{1}{2}(8.6)^2 \times 1.5 = 55.47$$

$$\dot{Q}_{P,max} = Q_{c,max} - \dot{Q}_{J,max} = 71.3 - 55.47 = 15.83$$

$$r_{Laird,max} = \frac{71.3}{55.47 - 15.83} = 1.799$$

## Comparison

A comparison of the measured and data-sheet ratios.

$r = 3.22$, $r_{Laird,max} = 1.799$

They are very different because the data sheet is the maximum current condition.

When the object is heating, the heat is flowing into the object and the object is dissipating heat to the surrounding. When the object is cooling, the heat is flowing out of the object and the object is absorbing heat from the surrounding.

If the passive conduction is symmetrical, then the slope for heating and cooling should be the same. However they are not.