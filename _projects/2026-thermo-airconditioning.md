---
layout: project
title: Automobile Air Conditioning System
description: This project asked me to redesign an air conditioning system to work with R-1234yf instead of R-134a
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/fhttps://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRX8HHMzI5VjDNzxXgL2yF4UJgucYz5LNfzAGJXhhR8FVvAJkPUMApOEcfG&s=10
---

As part of a class project, we were asked to redesign an automobile air conditioning system to use R-1234yf instead of the previously used R-134a. We had to design it in a way that it still provides the same evaporator cooling capacity of 6.5kW at the same evaporator temperature temperature of 5°C and at the same condeser temperature of 50°C. 

Some assumptions we were asked to make were:

• Steady-state operation

• Negligible pressure losses in the evaporator, condenser, and connecting lines.

• Saturated vapor enters the compressor (zero suction superheat).

• Saturated liquid leaves the condenser (zero liquid subcooling).

• The expansion valve is isenthalpic: h4 = h3.

• Compressor isentropic efficiency is 75% for both refrigerants.

• Changes in kinetic and potential energy are negligible


This is how I solved the problem:

**Part A: Determining operating pressures**

| Quantity | Value |
|---|---|
| P<sub>1</sub> = P<sub>sat</sub>(5°C ) | 3.731 |
| P<sub>2</sub> = P<sub>sat</sub>(50°C) | 13.023 |
| Pressure Ratio r<sub>p</sub> = P2/P1 | 3.49 |


Compared to the pressure ratio of R-134a of 3.64, the pressure ratio of R-1234yf is 4% lower.

**Part B: Determining the 4 Thermodynamic States**

| State | P (bar abs) | T or phase | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---|---|---|---|
| 1 | 3.731 | 5 °C | 366.52 | 1.5987 | 0.048235 |
| 2s | 13.023 | saturated, x = 0.972 | 388.58 | 1.5987 | – |
| 2 | 13.023 | superheated | 395.93 | 1.6215 | – |
| 3 | 13.023 | 50 °C | 269.85 | 1.2312 | – |
| 4 | 3.731 | saturated, x = 0.396 | 269.85 | – | – |


Interpolations:

In State 2s, s<sub>2s</sub> = s<sub>1</sub> = 1.5987, since isentropic. 

s<sub>2s</sub> is less than s<sub>g</sub> at 13.023 bar, therefore it is in 2 phase/saturated. 

x<sub>2s</sub> = s<sub>2s</sub> - s<sub>f</sub>//s<sub>fg</sub> = 1.5987-1.2313/0.378 = 0.972

h<sub>2s</sub> = h<sub>f</sub> + x<sub>2s</sub>h<sub>fg</sub> = 269.85 + 0.972(122.13) = 388.58 kJ/kg

η = h<sub>2s</sub>-h<sub>1</sub>/h<sub>2</sub>-h<sub>1</sub>

h<sub>2</sub> = h<sub>1</sub>+(h<sub>2s</sub>-h<sub>1</sub>/η) = 395.3 kJ/kg

h<sub>4</sub> = h<sub>3</sub> = 269.85 kJ/kg
x<sub>4</sub> = h<sub>4</sub> - h<sub>f</sub>/h<sub>fg</sub> = 269.85-206.51/160.01 = 0.396

Interpolation to find T<sub>2</sub> and s<sub>2</sub>

Interpolating between 50°C and 55°C:

((395.93) - (392))/((398.3)-(392)) = 0.628

50 + 0.628(55-50) = 53.1°C

s<sub>2</sub> = 1.609 + 0.628(1.629-1.609) = 1.6215 kJ/kgK


**Part C: System Performance**

  a. Mass Flow:

q<sub>e</sub> = h<sub>1</sub>-h<sub>4</sub> = 366.52 - 269.85 = 96.67 kJ/kg

Mass flow rate = Q/q<sub>e</sub> = 6.5/96.67 = 0.06724 kg/s

  b. Compressor Power:

W = 0.06724(395.3-366.52) = 1.98kW

  c. COP:

Q/W = 6.5/1.98 = 3.29

  d. Condenser heat rejection:

Q<sub>c</sub> = Q<sub>e</sub> + W<sub>e</sub> = 8.48kW

  e. Compressor-inlet-volume-flow: 

V<sub>1</sub> = mv<sub>1</sub> = 0.06724(0.048235) = 0.003244 m^3/s * 3600 = 11.68 m^3/h

**Performance Comparison**

| Quantity | R-134a | R-1234yf | Change |
| Refrigeration Effect | 129.9 | 96.67 | -25.2% |
| Refrigeration Mass Flow Rate | 0.05031 | 0.06724 | +33.7% |
| Compressor power | 1.79 | 1.98 | 10.5% |
| Cooling COP | 3.63 | 3.29 | -9.5% |
| Condenser Heat Rejection | 8.29 | 8.48 | +2.3% |
| Compressor inlet volumetric flow rate | 10.19 | 11.68 | +14.6% |

Discussion:

Since the refrigeration effect of R-1234yf is 25% lower, the mass flow rate of R-1234yf must increase by 33.7% so that it can still deliver 6.50 kW. Since more refrigerant is now flowing through the compressor, the volumetric flow rate must also increase, which it does, by 14.6%. The specific volume also decreases since the mass flow rate has increased.This means the compressor needs about 14.6% more displacement to deliver the same cooling. The compressor power rises by about 10.5% and the COP falls from 3.63 to 3.29, so the compressor's motor or drive must supply more power. The condenser must also reject slightly more heat, from 8.29 kW to 8.48 kW. At the expansion valve, the quality entering the evaporator rises from 0.329 to 0.396, so more of the flow is vapor before it reaches the evaporator. Therefore, some changes which need to made to this system is that the compressor needs to be 15% bigger to handle the change in volume, the expansion valve also needs to be resdesigned to handle more refrigerant, and the condenser should also be redesigned since its rejecting more heat. 
