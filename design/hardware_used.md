# Hardware and Tools Used in the Project

## 1. Overview

This project involves antenna design, electromagnetic simulation and RF characterisation for wireless communication applications in the 2.45 GHz frequency region.

The documented work includes antenna structures, flexible substrate materials, conductive elements, RF feeding components and measurement equipment.

The hardware and materials described in this section cover the documented antenna-design and experimental characterisation activities. Different antenna designs are kept separate to avoid mixing their material specifications.

## 2. Antenna Materials and Components

### 2.1 Flexible Dielectric Substrate

A flexible dielectric substrate provides mechanical support and electrical insulation for the conductive antenna structure.

Polyethylene Terephthalate (PET) is documented as the substrate material for the compact flexible antenna design.

Important substrate properties include:
- Relative dielectric permittivity.
- Dielectric loss tangent.
- Physical thickness.
- Mechanical flexibility.
- Thermal stability.

**Note:** The substrate specifications of the larger HFSS antenna model require separate verification because the project documentation contains differing material descriptions.

### 2.2 Conductive Material

Silver-based conductive material is documented for the compact printed antenna structure.

The conductive material forms the radiating element and associated conductive antenna structures.

Its electrical conductivity and mechanical properties influence antenna performance and suitability for flexible applications.

### 2.3 SMA Connector

A SubMiniature Version A (SMA) connector provides an RF interface between the antenna and external measurement equipment.

It allows the antenna to be connected to a coaxial RF cable for characterisation using a Vector Network Analyzer.

### 2.4 RF Coaxial Cable

The RF coaxial cable carries high-frequency signals between the antenna and the measurement instrument.

It provides the RF connection required for measuring the antenna's reflection coefficient and evaluating its input characteristics.

### 2.5 Vector Network Analyzer (VNA)

An Anritsu Vector Network Analyzer is documented in the experimental measurement setup.

A VNA is used to characterise the RF behaviour of an antenna by measuring its scattering parameters.

The main parameter investigated in this project is:

**S11 (Reflection Coefficient):** Indicates the amount of incident signal reflected at the antenna input and helps evaluate impedance matching and resonant behaviour.

The measurement setup allows the antenna response to be investigated under different physical configurations.

### 2.6 Bending Test Support

A supporting surface is used to examine antenna behaviour under different physical configurations.

The documented configurations include:

- Flat antenna configuration.
- Bent antenna configuration.
- Antenna placed around a bottle-shaped surface.

These configurations help investigate how mechanical deformation can influence antenna geometry and its RF response.

## 3. Fabrication Equipment

### Voltera V-One Printer

The Voltera V-One is documented as printing equipment associated with the printed antenna work.

It is designed for printed electronics and can be used to deposit conductive materials onto suitable substrates.

Its relevance to this project is the fabrication of printed conductive structures for flexible antenna applications.

## 4. Software and Design Tools

| Tool | Application |
|---|---|
| ANSYS HFSS | Electromagnetic modelling and antenna simulation |
| MATLAB | RF measurement data processing and result visualisation |
| GitHub | Project documentation, file management and version control |

### 4.1 ANSYS HFSS

ANSYS HFSS is used to model antenna geometry and investigate its electromagnetic characteristics.

The simulation analysis includes:
- Reflection coefficient (S11).
- Electric-field distribution.
- Radiation characteristics.
- Maximum gain.
- Radiation patterns.

### 4.2 MATLAB

MATLAB is used to visualise and analyse RF response data.

It supports the presentation and comparison of reflection-response plots associated with different antenna configurations.

### 4.3 GitHub

GitHub is used to maintain the project's technical documentation, antenna geometry images, simulation results and design calculations.

## 5. Hardware Summary

| Component | Purpose |
|---|---|
| PET dielectric substrate | Flexible support for the compact printed antenna |
| Silver-based conductive material | Conductive antenna structure |
| SMA connector | RF feeding and measurement interface |
| RF coaxial cable | RF connection between antenna and VNA |
| Anritsu VNA | RF characterisation and S-parameter measurement |
| Bending support | Evaluation under different physical configurations |
| Voltera V-One printer | Printed-electronics fabrication equipment |

## 6. Wireless Application

The primary antenna design is intended for Bluetooth-oriented wireless applications in the 2.45 GHz frequency region.

The 2.4 GHz ISM band is widely used by Bluetooth and other wireless technologies.

The project focuses on antenna design, electromagnetic simulation and RF characterisation rather than implementation of a complete wireless communication system.

## 7. Conclusion

The hardware and software components documented in this project provide the foundation for antenna modelling, printed antenna development and RF performance evaluation.

The combination of flexible dielectric materials, conductive antenna structures, RF connectors and measurement equipment demonstrates the practical considerations involved in antenna development.

ANSYS HFSS and MATLAB support electromagnetic simulation and RF data analysis, while VNA-based characterisation provides a way to investigate antenna response under different physical conditions.

Together, these components connect antenna engineering fundamentals with practical wireless communication and flexible antenna technology.
