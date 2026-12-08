---
layout: project
title: Automobile Air Conditioning System
description: This project asked me to redesign an air conditioning system to work with R-1234yf instead of R-134a
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/function-graph.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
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

Part A: Determining operating pressures
| Quantity | Value |
|---|---|
| P1 = P_sat(5°C ) | 3.731 |
| P2 = P_sat(50°C) | 13.023 |
| Pressure Ratio r_p = P2/P1 | 3.49 |

Compared to the pressure ratio of R-134a of 3.64, the pressure ratio of R-1234yf is 4% lower.

Part B: Determining the 4 Thermodynamic States
| State | Pressure | Temperature/Phase | Enthalpy | Entropy (if applicable) |
|---|---|---|---|---|
| 1 | 3.731 | 5°C | 366.52 | 1.5987 | 0.048235 |
| 2s | 13.023 | Two Phase | 388.58 | 1.5987 | - |
| 2 | 13.023 |




