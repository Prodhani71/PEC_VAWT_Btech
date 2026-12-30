# Design and Compensation of a Buck DC-DC Converter (Type-III)

This repository contains the small-signal modelling, K-factor Type-III compensator design, and frequency-domain verification of a 100 kHz, 60 V → 15 V (2 A, 30 W) voltage-mode buck DC-DC converter in MATLAB (with an optional TINA-TI SPICE reference).The plant model includes inductor winding resistance ($r_L = 25\ \text{m}\Omega$) and output capacitor ESR ($r_C = 400\ \text{m}\Omega$), and uses TI LM5146 controller specifications ($V_{\text{ref}} = 0.8\ \text{V}$, feedforward gain $k_{\text{FF}} = 15$, error-amplifier $A_{\text{OL}} = 94\ \text{dB}$, $\text{GBW} = 6.5\ \text{MHz}$).

---

System Specifications

Parameter

Symbol

Value

Input Voltage

$V_S$

$60\ \text{V}$

Output Voltage

$V_o$

$15\ \text{V}$

Nominal Output Current

$I_o$

$2\ \text{A}$ ($R = 7.5\ \Omega$)

Switching Frequency

$f_s$

$100\ \text{kHz}$

Steady-State Duty Cycle

$D$

$0.25$

Inductance & DCR

$L, r_L$

$300\ \mu\text{H},\ 25\ \text{m}\Omega$

Output Capacitance & ESR

$C, r_C$

$20\ \mu\text{F},\ 400\ \text{m}\Omega$

Inductor Current Ripple

$\Delta I_L$

$0.375\ \text{A}$ ($18.8\%$ of $I_o$)

Reference Voltage

$V_{\text{ref}}$

$0.8\ \text{V}$ (LM5146)

PWM Ramp Amplitude

$V_{\text{ramp}}$

$V_S / 15 = 4\ \text{V}$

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
