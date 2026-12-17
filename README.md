# Flexible Antenna Sensor Design for Wireless Applications

## Project Overview

This project explores antenna design, electromagnetic simulation and flexible antenna sensor technology for wireless communication and sensing applications.

The work covers two related areas: a Bluetooth-oriented microstrip patch antenna designed for the 2.45 GHz frequency region, and the broader application of flexible antenna sensors for detecting physical changes such as bending and strain.

The main antenna study focuses on antenna geometry, feeding structure, electromagnetic modelling and RF performance analysis using ANSYS HFSS. The project also examines how flexible antenna structures can be used as sensing elements, where physical deformation can influence antenna characteristics such as resonant frequency and reflection coefficient.

The project connects fundamental concepts from RF engineering, microwave engineering, wireless communication and flexible electronics.

## Project Objectives

The main objectives of this project are:

1. To understand the fundamentals of microstrip patch antenna design for wireless applications.
2. To study antenna geometry, including the radiating patch, dielectric substrate, ground plane and feeding structure.
3. To examine the design requirements of an antenna operating in the 2.45 GHz frequency region.
4. To understand electromagnetic modelling and simulation using ANSYS HFSS.
5. To analyse antenna performance through S-parameters, electric-field distribution, radiation characteristics and gain.
6. To understand the working principles of flexible antenna sensors.
7. To explore how mechanical deformation can influence antenna response and enable wireless sensing.
8. To study the role of flexible materials and fabrication techniques in antenna-based sensing applications.

## Project Background and Working Principle

### Antenna Design for Wireless Communication

An antenna is a fundamental component of a wireless communication system. It converts guided electrical signals into electromagnetic waves during transmission and converts received electromagnetic waves into electrical signals during reception.

Microstrip patch antennas are widely used in wireless systems because of their compact structure, low profile and compatibility with printed circuit technologies.

The primary antenna design examined in this project is intended for Bluetooth-oriented wireless applications in the 2.45 GHz frequency region.

### Flexible Antenna Sensor Concept

A flexible antenna can perform both communication and sensing functions.

When an antenna is subjected to physical deformation, such as bending, stretching or compression, its geometry and effective electrical properties may change. These changes can influence its resonant frequency, impedance and reflection coefficient.

By monitoring these variations, an antenna can act as a wireless sensing element.

Potential applications include:
- Wearable and body-centric electronics
- Structural health monitoring
- Smart packaging
- Internet of Things (IoT) devices
- Strain and deformation monitoring
- Wireless sensing systems

## Antenna Design Specifications

### Main 2.45 GHz Antenna

The primary antenna study focuses on a microstrip patch antenna intended for Bluetooth-oriented wireless applications.

The following design parameters are documented in the antenna-design and HFSS sections.

| Parameter | Reported Value |
|---|---:|
| Intended application | Bluetooth / Wireless |
| Operating frequency stated in design description | 2.45 GHz |
| HFSS design frequency | 2.4 GHz |
| HFSS simulation range | 2–5 GHz |
| Substrate dimensions | 60 × 60 mm |
| Patch dimensions | 29.8 × 38 mm |
| Feed-line width | 3 mm |
| Feed-line length | 30 mm |
| Feed cut width | 5 mm |
| Feed cut length | 9.5 mm |

**Substrate note:** The available design information contains differing substrate descriptions. Therefore, the substrate material, dielectric constant and thickness are not stated here as final verified specifications.

## Antenna Geometry and Design Parameters

The main antenna structure consists of a ground plane, dielectric substrate, radiating patch and feed-line arrangement.

The following images document the antenna geometry and its design dimensions.

### 1. Ground Plane

![Ground Plane](images/01_ground_plane.png)

*Ground plane with the reported substrate dimensions of 60 × 60 mm.*

### 2. Dielectric Substrate

![Dielectric Substrate](images/02_substrate.png)

*Dielectric substrate used in the antenna geometry.*

### 3. Patch and Feed-Line Geometry

![Patch Geometry](images/03_patch_corrected_width_and_feed_marker.png)

*Radiating patch, feed-line structure and design parameters.*

The reported patch dimensions are 29.8 mm × 38 mm. The feed-line width is 3 mm, with the feed cut dimensions reported as 5 mm and 9.5 mm.

**Note:** The geometry images are prepared from the documented design information. They should be treated as visual representations of the reported geometry, not as independent CAD exports.

## HFSS Simulation and RF Analysis

### Simulation Overview

ANSYS HFSS (High Frequency Structure Simulator) is used in the main antenna study to examine electromagnetic behaviour and evaluate the RF characteristics of the designed structure.

The simulation process involves defining the antenna geometry, assigning material properties, setting the operating frequency range and analysing the electromagnetic response.

### Simulation Workflow

1. **Geometry Definition:** Establish the dimensions and arrangement of the patch, substrate, ground plane and feed structure.
2. **Material Definition:** Specify the electrical properties of the antenna materials.
3. **Simulation Setup:** Define the solution frequency and frequency sweep in HFSS.
4. **S-Parameter Analysis:** Examine the reflection coefficient (S11) to evaluate input matching and resonance.
5. **Electric-Field Analysis:** Visualise the electric-field distribution around the antenna.
6. **Radiation Analysis:** Examine the radiation characteristics and directional pattern.
7. **Gain Analysis:** Study the gain response across the investigated frequency range.

### RF Parameters Investigated

| Parameter | Engineering Significance |
|---|---|
| S11 / Reflection Coefficient | Evaluates input reflection and impedance matching |
| Resonant Frequency | Identifies the frequency of the antenna's resonant response |
| Electric-Field Distribution | Shows the electromagnetic field distribution around the antenna |
| Radiation Characteristics | Describes the spatial distribution of radiated energy |
| Maximum Gain | Indicates the peak directional radiation performance |
| Radiation Pattern | Shows how radiation is distributed in different directions |

## Simulation Results and Performance Analysis

The main antenna study includes the following electromagnetic simulation outputs.

### 1. Reflection Coefficient (S11) Analysis

The S11 parameter represents the reflection coefficient at the antenna input. It is used to evaluate how effectively the antenna is matched to its feeding system.

A lower S11 value indicates that a smaller proportion of the incident power is reflected back towards the source.

The reported HFSS plot shows a distinct resonance dip in the intended operating-frequency region. This response is useful for identifying the antenna's resonant behaviour and evaluating its impedance-matching characteristics.

### 2. Electric-Field Distribution

The electric-field distribution illustrates the electromagnetic field behaviour around the antenna structure.

The HFSS field visualisation helps examine the field distribution around the radiating element and feeding region. It provides insight into the electromagnetic behaviour of the antenna during operation.

### 3. Radiation Characteristics

The radiation plot provides a three-dimensional representation of the antenna's simulated radiation behaviour.

It helps visualise how electromagnetic energy is distributed in space and provides information about the antenna's radiation characteristics.

### 4. Maximum Gain Analysis

The maximum-gain plot represents the variation of the antenna's peak gain across the investigated frequency range.

Gain is an important parameter for evaluating the directional radiation performance of an antenna. The reported plot helps identify the frequency region in which higher gain is obtained.

### 5. Radiation Pattern Analysis

The radiation pattern represents the directional distribution of electromagnetic energy radiated by the antenna.

The simulated polar radiation pattern provides a visual understanding of the antenna's radiation behaviour in different directions.

### Overall Simulation Observation

The HFSS outputs provide insight into the antenna's resonant behaviour, input reflection, electric-field distribution, radiation characteristics and gain.

The project report's conclusion describes a gain of approximately 4 dB and a return loss of approximately −17 dB for the Bluetooth-oriented antenna, with a resonant frequency around 2.45 GHz. These are reported values and should be interpreted in the context of the original simulation results.

## Experimental RF Characterisation

The project also documents RF characterisation using a Vector Network Analyzer (VNA).

The VNA is used to observe the antenna's reflection response under different physical conditions. The report includes measurements and plotted responses associated with different antenna configurations, including flat and bent conditions.

MATLAB is also used in the documented workflow to display and analyse reflection-response data.

### Experimental Setup and Analysis

The documented experimental work includes:

- VNA-based reflection measurement.
- RF connection between the antenna and measurement instrument.
- Observation of the antenna response in different physical configurations.
- Comparison of responses associated with flat and bent antenna conditions.
- MATLAB plotting of the recorded reflection-response data.

These observations demonstrate how physical deformation can be investigated through changes in the antenna's RF response.

**Note:** Exact measurement values and bending-related frequency shifts are not stated here because they should be taken from clearly readable measurement data.

## Hardware and Software Used

### RF Measurement Equipment

**Vector Network Analyzer (VNA)**

A VNA is used to measure the antenna's RF response, particularly its reflection coefficient (S11). It helps evaluate input matching and observe changes in the antenna response under different configurations.

**Coaxial RF Cable and Connector**

The RF cable provides the measurement connection between the antenna and the VNA.

**Flexible Antenna Sample**

The antenna sample is used for RF characterisation under different physical configurations, including flat and bent conditions documented in the project.

### Design and Analysis Software

**ANSYS HFSS**
- Three-dimensional electromagnetic modelling.
- Antenna geometry and feeding-structure analysis.
- S-parameter simulation.
- Electric-field and radiation analysis.
- Gain evaluation.

**MATLAB**
- Plotting of RF response data.
- Visualisation of reflection-response curves.
- Comparison of antenna responses under different configurations.

## Related Flexible Antenna Sensor Study

In addition to the main 2.45 GHz Bluetooth-oriented antenna, the project discusses a separate flexible antenna sensor example based on laser-induced graphene (LIG).

This is a distinct antenna study and should not be confused with the main HFSS antenna design.

The described flexible sensor uses:
- A polyimide (PI) sheet as the flexible substrate.
- Laser-induced graphene as the conductive antenna material.
- Copper tape as part of the antenna structure.

The reported design is a compact rectangular patch antenna with dimensions of approximately 26.22 mm × 27.58 mm × 0.12 mm and an operating frequency of 5.8 GHz in the WLAN band.

The example discusses compressive and tensile strain sensing and demonstrates how deformation can influence the antenna's operating response.

This separate study illustrates the potential of flexible antenna technology for wireless strain sensing and IoT applications. Its 5.8 GHz operating frequency and LIG-based construction are different from the main 2.45 GHz Bluetooth-oriented HFSS antenna.

## Key Project Outcomes

The project provides an integrated understanding of antenna design, electromagnetic simulation, RF characterisation and flexible antenna sensing concepts.

The major outcomes are:

1. **Antenna Design Understanding:** Studied microstrip patch antenna geometry, including the radiating patch, substrate, ground plane and feeding structure.
2. **Design Parameter Analysis:** Examined the reported dimensions and frequency specifications of the main antenna.
3. **Electromagnetic Simulation:** Studied antenna modelling and RF analysis using ANSYS HFSS.
4. **Impedance and Resonance Analysis:** Examined S11 response and its importance in identifying antenna resonance and input matching.
5. **Field and Radiation Analysis:** Studied electric-field distribution, radiation characteristics and radiation patterns.
6. **Gain Evaluation:** Examined the maximum-gain response across the simulated frequency range.
7. **Experimental Characterisation:** Gained exposure to VNA-based RF measurement and the observation of antenna response under different physical configurations.
8. **Flexible Sensor Concepts:** Explored how bending and strain can influence antenna characteristics and enable wireless sensing.
9. **Wireless Application Understanding:** Connected antenna engineering concepts with Bluetooth, WLAN and IoT-oriented applications while keeping the different antenna studies distinct.

## Individual Contribution and Learning

This was collaborative academic project work involving antenna design concepts, electromagnetic simulation and RF performance analysis.

My project learning and involvement included:
- Understanding antenna geometry and design parameters.
- Studying the principles of 2.45 GHz wireless antenna operation.
- Examining HFSS simulation outputs and RF performance parameters.
- Understanding S11, resonance, gain and radiation characteristics.
- Learning about VNA-based antenna characterisation.
- Exploring the relationship between antenna deformation and wireless sensing.
- Studying flexible antenna materials and their potential applications.

### Technical Skills and Areas

- RF and Microwave Engineering
- Microstrip Patch Antenna Design
- 2.45 GHz Bluetooth-Oriented Applications
- Flexible Antenna Sensors
- ANSYS HFSS
- MATLAB
- S-Parameter Analysis
- Vector Network Analyzer (VNA)
- Radiation Pattern and Gain Analysis
- Wireless Sensing and IoT

## Conclusion

This project connects the fundamentals of antenna engineering with electromagnetic simulation, RF characterisation and flexible antenna sensor concepts.

The main 2.45 GHz antenna study provides an understanding of patch antenna geometry, HFSS-based electromagnetic analysis and important RF performance parameters. The experimental characterisation and separate flexible sensor example further demonstrate how antenna response can be investigated under physical deformation.

Overall, the work provides a foundation in wireless antenna design, simulation-based performance evaluation and the emerging role of flexible antennas in sensing and IoT applications.
