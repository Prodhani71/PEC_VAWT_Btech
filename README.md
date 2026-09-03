# Power Electronic Interface Design of Variable-Speed Vertical Axis Wind Turbines

A MATLAB/Simulink simulation of a variable-speed Wind Energy Conversion System (WECS) based on a Permanent Magnet Synchronous Generator (PMSG).

The system utilizes an AC-DC conversion stage and a DC-DC boost converter governed by a Perturb and Observe (P&O) Maximum Power Point Tracking (MPPT) algorithm to optimize power extraction across varying wind profiles.

---

## System Architecture

* **Turbine Aerodynamics:** Models aerodynamic power conversion driven by wind velocity inputs.
* **PMSG (Generator):** Direct-drive machine converting mechanical shaft torque into variable-frequency, variable-voltage AC power.
* **Rectifier Stage:** AC-DC conversion stage providing unregulated DC power to the intermediate link.
* **Boost DC-DC Converter:** Regulates the DC bus voltage and adjusts generator loading dynamically to track the maximum power point.
* **MPPT Control (P&O):** Continuously perturbs the converter switching duty cycle ($D$) and observes power variation ($\Delta P$) to track the peak of the turbine power-speed characteristic.

---

## Operating Parameters & Specifications

| Parameter | Value |
| :--- | :--- |
| Rated Turbine Power | 1 kW |
| Rated Boost Converter Power | 1 kW |
| Maximum Operating Wind Speed | Up to 12 m/s |
| Reference Rotational Speed | 150 RPM |
| MPPT Algorithm | Perturb & Observe (P&O) |
| Output Stage | DC-DC Boost Converter |

---

## P&O MPPT Operating Logic

The MPPT controller tracks maximum power using the sign of the power-voltage derivative:

* If $\frac{\Delta P}{\Delta V} > 0$: The operating point is to the left of the MPP; duty cycle is adjusted to increase voltage.
* If $\frac{\Delta P}{\Delta V} < 0$: The operating point is to the right of the MPP; duty cycle is adjusted to decrease voltage.
* Steady State: The controller oscillates within a narrow band around the optimal operating point.
