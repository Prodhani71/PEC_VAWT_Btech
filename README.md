# Design and Compensation of a Buck DC-DC Converter

Closed-loop voltage-mode control design and small-signal frequency-response analysis of a **100 kHz, 60 V → 15 V (2 A, 30 W)** buck DC-DC converter in **MATLAB**, modelled with **TI LM5146** controller parameters and compensated using a **K-factor Type-III** error amplifier.

---

## 1. Converter Specifications & Power Stage

| Parameter | Symbol | Value |
| :--- | :---: | :---: |
| Input DC Voltage | $V_S$ | 60 V |
| Output DC Voltage | $V_o$ | 15 V |
| Rated Output Current / Power | $I_o$ / $P_o$ | 2 A / 30 W |
| Load Resistance | $R = V_o / I_o$ | 7.5 Ω |
| Switching Frequency | $f_s$ | 100 kHz |
| Nominal Duty Cycle | $D = V_o / V_S$ | 0.25 |
| Filter Inductance & DCR | $L$ / $r_L$ | 300 µH / 25 mΩ |
| Output Capacitance & ESR | $C$ / $r_C$ | 20 µF / 400 mΩ |
| Target Output Voltage Ripple | $\Delta V_o / V_o$ | ≤ 1% (design spec) |

### Key Steady-State Checks
- **Inductor current ripple:**
  $$\Delta I_L = \frac{(V_S - V_o)\,D}{f_s L} = 0.375\text{ A}\quad (18.8\%\text{ of } I_o,\text{ CCM})$$
- **Output ripple note:** With $r_C = 400\text{ m}\Omega$, the ESR ripple alone is $\Delta I_L \cdot r_C = 150\text{ mV}$ ($1.0\%$ of $15\text{ V}$), while the capacitive ripple is $\Delta I_L / (8 f_s C) \approx 23.4\text{ mV}$ (worst-case sum $\approx 173.4\text{ mV}$, or $\sim 1.16\%$). Using a lower-ESR capacitor would pull this comfortably under $1\%$.
- **Critical plant frequencies:**
  - LC double pole: $f_{LC} = \dfrac{1}{2\pi\sqrt{LC}} \approx 2.05\text{ kHz}$
  - Capacitor ESR zero: $f_{ESR} = \dfrac{1}{2\pi r_C C} \approx 19.9\text{ kHz}$

---

## 2. Controller Parameters (TI LM5146)

| Parameter | Symbol | Value |
| :--- | :---: | :---: |
| Reference Voltage | $V_{\text{ref}}$ | 0.8 V |
| PWM Feedforward Gain | $k_{FF} = V_S / V_{\text{ramp}}$ | 15 V/V ($V_{\text{ramp}} = 4\text{ V}$) |
| Modulator Gain | $M$ | 15 (23.52 dB) |
| Error Amplifier Open-Loop DC Gain | $A_{OL}$ | 94 dB (50,119 V/V) |
| Error Amplifier Gain-Bandwidth Product | $\text{GBW}$ | 6.5 MHz |
| Error Amplifier Dominant Pole | $f_{pe} = \text{GBW}/A_{OL}$ | 129.7 Hz |

---

## 3. Small-Signal Model & Why Type-III Compensation

Including inductor DCR ($r_L$) and capacitor ESR ($r_C$), the filter-and-load transfer function is:

$$F(s) = \frac{1 + r_C C s}{1 + \dfrac{r_L}{R} + \left(\dfrac{L}{R} + (r_L + r_C)C + \dfrac{r_L r_C C}{R}\right)s + \left(1 + \dfrac{r_C}{R}\right)LCs^2}$$

At the target crossover frequency $f_t = 10\text{ kHz}$ ($f_s / 10$):
- Plant magnitude: $|F(j\omega_t)| = 0.04636\ (-26.68\text{ dB})$
- Plant phase: $\angle F(j\omega_t) \approx -146^\circ$

Because the ESR zero ($19.9\text{ kHz}$) lies **above** the $10\text{ kHz}$ crossover frequency, the LC double pole has already dropped the plant phase sharply. Targeting a **$55^\circ$ phase margin** requires:
- Compensator gain: $|G_3(j\omega_t)| = \dfrac{1}{M\,|F(j\omega_t)|} = 1.438\ (3.16\text{ dB})$
- Compensator phase: $\phi_{\text{comp}} = 201^\circ$ (net $+21^\circ$ phase lead beyond the $180^\circ$ inversion)

A **Type-II** compensator cannot provide positive net phase lead above $0^\circ$ (its phase stays between $-90^\circ$ and $0^\circ$), so a **Type-III** compensator with two zeros and two poles (plus an integrator pole at the origin) is used.

---

## 4. K-Factor Type-III Compensator Design

Using the K-factor method:

$$K = \tan^2\!\left(\frac{\phi_{\text{comp}} + 90^\circ}{4}\right) = \tan^2\!\left(\frac{201^\circ + 90^\circ}{4}\right) \approx 10.4$$

This places the nominal double zero near $f_z = f_t / \sqrt{K} \approx 3.1\text{ kHz}$ and double pole near $f_p = f_t \sqrt{K} \approx 32.2\text{ kHz}$. Selecting $R_1 = 200\text{ k}\Omega$ gives:

| Component | Formula | Value |
| :---: | :--- | :---: |
| $R_1$ | Selected upper feedback resistor | 200 kΩ |
| $R_2$ | $|G_3(j\omega_t)|\,R_1 / \sqrt{K}$ | 89.18 kΩ |
| $C_1$ | $1 / (\omega_t R_2 \sqrt{K})$ | 55.34 pF |
| $C_2$ | $\sqrt{K} / (\omega_t R_2)$ | 575.5 pF |
| $C_3$ | $\sqrt{K} / (\omega_t R_1)$ | 256.6 pF |
| $R_3$ | $1 / (\omega_t C_3 \sqrt{K})$ | 19.23 kΩ |
| $R_4$ | $\dfrac{V_{\text{ref}}}{V_o - V_{\text{ref}}} R_1$ | 11.27 kΩ |

*(Resistor divider $R_1$ and $R_4$ scales $V_o = 15\text{ V}$ down to $V_{\text{ref}} = 0.8\text{ V}$.)*

---

## 5. Closed-Loop Frequency-Response Results (MATLAB)

- **Crossover frequency:** $\approx 10\text{ kHz}$
- **Achieved phase margin:** $\approx 58^\circ$ (target: $55^\circ$)
- **Note on the $+3^\circ$ shift:** The simplified Type-III analytical approximation assumes $R_1 \gg R_3$ and $C_2 \gg C_1$. With the synthesized ratio $R_1 / R_3 \approx 10.4$ (alongside the finite error-amplifier pole at $129.7\text{ Hz}$), the actual zeros and poles sit slightly shifted ($\sim 2.83\text{ kHz} / 3.10\text{ kHz}$ and $\sim 32.25\text{ kHz} / 35.35\text{ kHz}$), resulting in a slightly higher phase margin of $\sim 58^\circ$.

---

## 6. MATLAB Verification Script

Requires MATLAB with **Control System Toolbox**.

```matlab
clear; clc; close all;

s = tf('s');

% Specifications & Power Stage
Vs = 60; Vo = 15; Io = 2;
R  = Vo / Io;
fs = 1e5;
L  = 300e-6; rL = 25e-3;
C  = 20e-6;  rC = 400e-3;

% TI LM5146 Parameters
Vref  = 0.8;
Vramp = Vs / 15;
M     = Vs / Vramp;
A_DC  = 50119;        % 94 dB
GBW   = 6.5e6;
f_pe  = GBW / A_DC;   % 129.7 Hz

% Small-Signal Filter & Load Plant F(s)
F = (1 + rC*C*s) / ...
    (1 + rL/R + (L/R + (rL + rC)*C + rL*rC*C/R)*s + (1 + rC/R)*L*C*s^2);

% Design Objective
ft = 0.1 * fs;        % 10 kHz crossover
wt = 2 * pi * ft;
PM_target = 55;

F_wt   = evalfr(F, 1j * wt);
magF   = abs(F_wt);
phF    = angle(F_wt) * 180 / pi;
K_comp = 1 / (M * magF);

phi_lead     = (PM_target - 180) - phF;
phi_comp_rad = (180 + phi_lead) * pi / 180;
K            = (tan(0.25 * (phi_comp_rad + pi/2)))^2;

% Type-III RC Synthesis
R1 = 200e3;
R2 = K_comp * R1 / sqrt(K);
C1 = 1 / (wt * R2 * sqrt(K));
C2 = sqrt(K) / (wt * R2);
C3 = sqrt(K) / (wt * R1);
R3 = 1 / (wt * C3 * sqrt(K));
R4 = Vref * R1 / (Vo - Vref);

% Exact Compensator (with finite error-amp pole) & Loop Gain
Z1     = 1 / (1/R1 + 1/(R3 + 1/(s*C3)));
Z2     = 1 / (s*C1 + 1/(R2 + 1/(s*C2)));
A_OL   = A_DC / (1 + s / (2*pi*f_pe));
G_comp = (Z2 / Z1) / (1 + (1 + Z2 / Z1) / A_OL);

G_loop = minreal(M * F * G_comp);

figure;
margin(G_loop);
grid on;
title('Open-Loop Bode Plot — 60V to 15V Buck (Type-III Compensator)');
```

---

## 7. Key Takeaways
- Low-ESR vs. high-ESR trade-off directly dictates both output ripple and whether **Type-II** or **Type-III** compensation is required.
- Always cross-check simplified K-factor formulas against the exact RC transfer function and finite error-amplifier gain-bandwidth before finalising hardware values.

## References
- Texas Instruments, *LM5146 100-V Synchronous Buck Controller Datasheet*.
- CAN Education (CanBijles), *DC-DC Buck Converter Controller Design Using Type 3 Compensator* (reference design walkthrough).
