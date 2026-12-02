P control graph: 
![alt text](<Analysis output 1.png>)
Temp v Time 
Signed PWM v Time
![alt text](<Analysis output 2.png>)
PI control graph: 
![alt text](PIControl_by_signal.png)
![alt text](PIControl_all_Ki.png)

# Thermal Control & Model Behavior

Thermal lag causes the delay for cooling to travel from the TEC through the object and thermal grease, to the temperature sensor. Because the controller reacts to outdated temperature data, increasing the proportional gain makes it overcorrect, causing the temperature to bounce back and forth. Meanwhile, the integral term builds up excess "momentum" while waiting for the sensor to catch up, pushing the temperature even further past the target—a problem worsened by heat buildup on the TEC's hot side and driver current limits.

In a simplified model, system speed depends on thermal capacitance ($C_{th}$, in J/K), which is the energy needed to change the object's temperature by one degree. A higher $C_{th}$ (a heavier thermal load) makes the system respond sluggishly, giving the controller's integral term time to build up too much error and causing a large overshoot with slow temperature swings. Conversely, a lower $C_{th}$ (a lighter load) cools very quickly, which makes the fixed sensor delay much more noticeable and risks triggering rapid, high-frequency oscillations.