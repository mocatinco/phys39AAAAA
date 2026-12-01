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
