# Block Diagram
<img width="766" height="471" alt="image" src="https://github.com/user-attachments/assets/781a3827-4a79-4ab4-8fec-f053d09dc26b" />

# Working
**Battery:**
The battery's positive terminal (EB+) is connected to the circuit's input through VDD, while the negative terminal (EB-) is connected to ground through VSS.The circuit monitors the voltage and current at these points to protect the battery.
Resistor and Capacitor:-
R1 (220Ω) is connected between VDD and the input to the protection IC. It likely acts as a current limiter.
C1 (0.1uF) is a bypass capacitor connected between VDD and VSS. It helps to filter out noise and stabilize the supply voltage to the IC.


->The circuit uses several comparators (represented as triangles with a positive and negative input):
1. **Over-discharge Comparator:** Monitors battery voltage. If the voltage falls below a threshold, it signals the control logic to disconnect the battery from the load.
2. **Over-charge Comparator:** Monitors for overvoltage conditions. If the battery exceeds a safe charge voltage, it signals the circuit to stop charging.
3. **Discharge Over-current Comparator:** Detects high discharge currents (e.g., if a device connected to the battery draws too much current).
4. **Charge Over-current Comparator:** Detects excessive current during charging.
5. **Short-circuit Comparator:** Monitors for any short-circuit conditions on the battery's output terminals.

**->Charger Detection:**  
 Monitors when a charger is connected and ensures the charging process is properly controlled to avoid overcurrent or overvoltage situations.

**->0V Battery Charge Function:**  
Allows the battery to be charged safely even if its voltage is very low (close to 0V), helping recover the battery from deep discharge.


**->Oscillator:** Provides clock signals for timing and synchronization within the logic circuit.

**->Counter/Logic:** This block processes the signals from the comparators and makes decisions to open or close the MOSFETs to control charging and discharging.
