# Dynamic-USB-C-Power-Delivery-Interface-for-Selectable-DC-Voltage-Output
Hardware Project &amp; Research Paper | PIC16F1503-based USB-C PD voltage selection using CH224K, with PCB implementation and experimental validation.
# Dynamic USB-C Power Delivery Interface for Selectable DC Voltage Output

## Project and Research Overview

This repository presents both the hardware implementation and research work on a Dynamic USB-C Power Delivery Interface for Selectable DC Voltage Output.

The project focuses on developing a microcontroller-controlled USB-C Power Delivery system that allows users to select different DC output voltage levels using push buttons.

The system integrates a PIC16F1503 microcontroller and a CH224K USB-PD controller. The microcontroller generates configuration signals, while the CH224K handles voltage negotiation with a compatible USB-C PD power source.

The hardware implementation supports five selectable voltage levels: 5 V, 9 V, 12 V, 15 V and 20 V, depending on the source capabilities.

Along with the hardware development and testing, the work is documented in a research paper describing the system architecture, methodology, implementation and experimental results.

## Project Details

- **Project Type:** Hardware Implementation
- **Research Type:** Technical Research Paper
- **Domain:** Embedded Systems and Power Electronics
- **Controller:** PIC16F1503
- **USB-PD Controller:** CH224K
- **Implementation:** PCB-based hardware
- **Output Profiles:** 5 V, 9 V, 12 V, 15 V and 20 V

## Repository Contents

- `README.md` – Project overview, working principle and technical details.
- `Project_Report.pdf` – Detailed project documentation, if available.
- `Research_Paper.pdf` – Published or submitted research paper.

## Research Contribution

The research explores a user-controlled voltage selection method using a microcontroller and USB-C Power Delivery controller. It demonstrates how multiple voltage profiles can be requested from a single compatible USB-C PD power source without manually changing hardware configurations.
