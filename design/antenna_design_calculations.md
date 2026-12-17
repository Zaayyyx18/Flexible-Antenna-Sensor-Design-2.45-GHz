# Antenna Design Calculations

## 1. Design Calculation Overview

The antenna design calculations establish the dimensions of the microstrip patch antenna and determine its effective dielectric constant.

The calculation procedure considers the operating frequency, substrate dielectric properties and substrate thickness to obtain the initial antenna dimensions.

The following flowchart summarises the design calculation procedure.

![Antenna Design Calculation Flowchart](../images/antenna_design_calculation_flowchart.jpeg)

*Figure 1: Flowchart illustrating the antenna design calculation procedure.*

## 2. Design Input Parameters

The calculation procedure uses the following input parameters:

| Parameter | Description |
|---|---|
| Operating frequency | Intended antenna operating frequency |
| Relative permittivity (εᵣ) | Dielectric constant of the substrate material |
| Substrate thickness (h) | Thickness of the dielectric substrate |
| Free-space wavelength (λ₀) | Wavelength corresponding to the operating frequency |

## 3. Antenna Dimension Calculation

The flowchart describes the following calculation stages:

### 3.1 Patch Width Calculation

The initial patch width is determined using the operating wavelength and the substrate's relative permittivity.

The width calculation establishes the transverse dimension of the radiating patch.

### 3.2 Effective Dielectric Constant

The effective dielectric constant accounts for the electromagnetic field distribution in both the dielectric substrate and the surrounding air.

It is used to determine the effective electrical properties of the antenna structure.

### 3.3 Length Extension (ΔL)

The effective electrical length of a microstrip patch antenna differs from its physical length because of fringing fields at the radiating edges.

The length extension parameter (ΔL) accounts for this effect.

### 3.4 Effective Patch Length

The effective patch length is determined using the resonant frequency and effective dielectric properties.

The physical patch length is then obtained by accounting for the length extension at the radiating edges.

## 4. Design Calculation Considerations

The following factors are important during antenna dimension calculation:

- Operating frequency determines the electrical dimensions of the antenna.
- Relative permittivity influences the wavelength within the dielectric structure.
- Substrate thickness affects the field distribution and fringing-field behaviour.
- Effective dielectric constant is used in estimating the antenna's electrical length.
- Length extension is considered when converting effective length into physical patch length.

## 5. Calculation Outcome

The calculation procedure provides the initial dimensions required for developing the microstrip patch antenna model.

These calculated dimensions form the basis for the antenna geometry and subsequent electromagnetic simulation using ANSYS HFSS.

The simulated antenna response can then be evaluated through reflection coefficient, electric-field distribution, gain and radiation characteristics.
