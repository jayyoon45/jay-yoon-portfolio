---
layout: project
title: "Redesigning an automotive air conditioner for R-1234yf"
description: "How a refrigerant change affects compressor sizing and power at a fixed 6.50 kW cooling load."
technologies: ["Thermodynamics", "Refrigerant property tables", "Vapor-compression refrigeration"]
image: /assets/images/ac-conversion.png
imagealt: "Percent changes in mass flow, inlet volume flow, compressor power, and cooling COP when switching to R-1234yf."
featured: true
---

I evaluated an automotive air conditioner that switches from R-134a to R-1234yf while supplying the same 6.50 kW of cooling. I held the evaporator at 5 °C, the condenser at 50 °C, and compressor isentropic efficiency at 75%.

## Cycle analysis

I used saturation properties to find the compressor inlet, condenser outlet, and expansion-valve outlet states. At the condenser pressure, the ideal compressor outlet entropy fell between the saturated-liquid and saturated-vapor values. Interpolating gave a vapor quality of 0.972 and an ideal discharge enthalpy of 388.59 kJ/kg. Applying the compressor efficiency gave an actual discharge enthalpy of 395.94 kJ/kg, in the superheated region.

| Quantity | R-134a baseline | R-1234yf redesign |
| --- | ---: | ---: |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 |
| Refrigerant flow (kg/s) | 0.05031 | 0.06724 |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 |
| Compressor input (kW) | 1.79 | 1.98 |
| Cooling COP | 3.63 | 3.29 |
| Condenser heat rejection (kW) | 8.29 | 8.48 |

## Design implications

Each kilogram of the replacement fluid absorbs less heat in the evaporator. Maintaining capacity takes 33.65% more mass flow and, with speed and volumetric efficiency held fixed, 14.58% more compressor displacement. The expansion valve must pass that higher mass flow even as the available pressure drop falls from 9.563 to 9.292 bar. Compressor input increases by 0.188 kW, which the condenser must also reject.

[Download the calculations and state table (PDF)]({{ '/assets/MAE2210_HW11.pdf' | relative_url }})
