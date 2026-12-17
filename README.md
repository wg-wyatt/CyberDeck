# CyberDeck

---

## Overview

---

## Key Features
- Linux OS
- x86 compatible
- Interchangeable hardware
- Optimized for signal communications and product development
---

## Problem Statement

Conventional portable computing platforms offer limited opportunities for hardware customization, component-level repair, and integration of specialized peripheral systems. Their fixed mechanical architectures, proprietary hardware configurations, and dependence on standardized input interfaces can restrict their adaptability to specialized computing and engineering applications.

The objective of this project is to design and develop a modular, portable, Linux-compatible computing platform utilizing repurposed hardware components and custom-designed electronics. The system will incorporate a purpose-built motherboard architecture, custom structural housing, integrated thermal management, and an ergonomically optimized human-machine interface.

The design will emphasize modularity, serviceability, power efficiency, and mechanical robustness while providing an expandable computing environment suitable for software development, hardware experimentation, and embedded systems integration.

---

## Design Requirements

### Computational and Processing Requirements
- Execute a Linux-based OS
- x86-compatible architecture
- Interchangeable processing and memory components
- 32 GB minimum, dual-channel, DDR5, expandable to 64 GB
- Interchangeable SSD memory units
- Processor: 8 cores, 16 threads, a Geekbench 6 single-thread performance score of 2000, 20 MB L3 cache, 20 W sustained power, DDR5 memory controller, integrated graphics, instruction sets AVX2
- Hardware-assisted virtualization (VT-x / AMD-V) and IOMMU (VT-d / AMD-Vi) support, exposed and configurable in system firmware (BIOS/UEFI).

### Electrical Integration Requirements
- Custom motherboard designed for interchangeable component interfacing
- Signal interfacing between processing platform, storage, display, human interface, power management system, and peripheral components
- Regulates and distributes power from a rechargeable battery
- accessible diagnostics and programming interfaces
- Supports modular hardware expansion
- Dedicated microcontroller for system management
- External debug interfaces

### Power management
- 6 hours of runtime under continuous mixed operation consisting of software compilation/IDE use, one active virtual machine, active Wi-Fi/Ethernet networking, display brightness at 50% (or ~200–250 nits), and ambient temperature of 20–25°C
- Rechargeable to full battery by USB-C within 3 hours of recharging with system off
- Provide regulated power to all internal systems
- Battery runtime telemetry that measures charge state, battery health, and remaining operating time
- Protect against overcurrent, overtemperature, and undervoltage.
- Provide controlled shutdown when battery capacity becomes insufficient
- Interchangeable battery packs

### Mechanical Requirements
- Thermal system maintains CPU operating temperature under 80C during sustained workload
- All processing and power components operate within rated temperature during sustained workload
- Dissipates processor and power electronics heat with minimal system impact
- Maximum weight of 8lbs
- Max footprint of 256 in^2
- Meets an ingress protection rating of IP 55 per IEC
- Enclosure shall withstand a 1000 N (220 lbs) static load uniformly distributed across the top surface, supported evenly across the bottom surface, for a minimum of 60 seconds without permanent deformation, structural cracking, or functional interference.
- Can withstand dynamic loading of 5g associated with drops and impacts

### Human Interface
- Provides text and command input
- Provides cursor and pointer control
- Allows access to system controls without requiring software interaction
- Satisfies OSHA recommendations for computer workstations
- Enables efficient typing defined by 60+ words per minute
- Visual interface provides a simple and accessible workflow
- Display supports ergonomic visual output 

### Networking, communications and instrumentation
- Ethernet, USB, and USB-C interfaces for component interaction and networking
- WiFI, Bluetooth, and external shortwave RF unit compatible
- Can accommodate Ethernet, CAN bus, UART, SPI, and I2C communication protocols
- Can acquire GNSS signals as needed
- Possesses a basic external interface package with modular attachments to support product development 

### Software
- Boot independently into Linux
- Support software installation and component management
- Support development software environments
- Provide hardware interface access for GPIO, serial interfaces, buses, and peripheral controllers
- Support visualization for system interfacing
- Support offline operation
- Support remote and local server management
- Provide recovery system and restoration

### Manufacturing and Serviceability
- Designed for easy access to internal components
- Permits replacement of major assemblies and critical electronics
- Uses standard fasteners and connectors
- Designed for comprehensive diagnostics and testing
- Accommodates future hardware revisions and component interfacing
---
## Design Requirements

### Computational and Processing Requirements

| ID | Requirement | Verification Criteria |
| :--- | :--- | :--- |
| **COMP-01** | The system shall execute a Linux-based operating system natively on an x86-compatible architecture. | Successful bare-metal boot and execution of a standard Linux distribution (e.g., Ubuntu, Debian, or Arch) with full driver support. |
| **COMP-02** | The processor shall feature 8 cores / 16 threads, a minimum 20 MB L3 cache, an integrated DDR5 memory controller, integrated graphics, AVX2 instruction set support, and a sustained TDP of ~20 W, achieving a Geekbench 6 single-core score ≥ 2,000. | Spec-sheet audit of the selected CPU/module, sustained power draw telemetry under load, and recorded Geekbench 6 benchmark results. |
| **COMP-03** | The system shall utilize modular, interchangeable processing and memory components supporting a minimum of 32 GB dual-channel DDR5 RAM, expandable to 64 GB. | Physical swap-out inspection of the compute/memory modules and OS memory detection (`free -h`, `dmidecode`) verifying dual-channel operation at both 32 GB and 64 GB. |
| **COMP-04** | The system shall support interchangeable solid-state storage (SSD) modules. | Tool-accessible mechanical removal and replacement test followed by successful OS recognition and read/write verification. |
| **COMP-05** | The platform shall support hardware-assisted virtualization (`VT-x` / `AMD-V`) and IOMMU (`VT-d` / `AMD-Vi`), exposed and configurable within the system firmware (BIOS/UEFI). | Visual confirmation of exposed firmware toggles and successful PCIe passthrough to an active hypervisor guest (e.g., KVM/QEMU). |

### Electrical Integration Requirements

| ID | Requirement | Verification Criteria |
| :--- | :--- | :--- |
| **ELEC-01** | A custom motherboard shall provide standardized interfacing and signal routing between the compute module, storage, display, human interface, power management system, and peripheral subsystems. | Schematic/PCB design rule check (DRC), continuity verification, and functional integration test across all connected subsystems. |
| **ELEC-02** | The motherboard shall regulate and distribute power from a rechargeable battery pack to all internal system rails within specified voltage tolerances. | Bench load testing with multimeter/oscilloscope confirming rail voltage stability and ripple under idle and peak loads. |
| **ELEC-03** | A dedicated system-management microcontroller shall oversee power sequencing, telemetry, and fault monitoring independently of the primary OS. | Functional bench test demonstrating controlled power-up/down sequencing and live telemetry readout via the microcontroller interface. |
| **ELEC-04** | The system shall provide accessible diagnostics, programming, and external debug interfaces (e.g., UART, JTAG/SWD, status LEDs) to support troubleshooting without full enclosure disassembly. | Successful firmware flashing and live serial console readout via the exposed headers while assembled. |
| **ELEC-05** | The electrical architecture shall support modular hardware expansion for specialized peripherals and signal-communication modules. | Integration test verifying power delivery and data communication with at least one auxiliary expansion module. |

### Power Management Requirements

| ID | Requirement | Verification Criteria |
| :--- | :--- | :--- |
| **PWR-01** | The system shall achieve a minimum of 6 hours of continuous battery runtime under mixed operation: active IDE/software compilation, one active virtual machine, active Wi-Fi/Ethernet networking, display at 50% brightness (~200–250 nits), and 20–25 °C ambient temperature. | Timed discharge test from 100% state-of-charge (SoC) to controlled low-battery shutdown under the specified workload, logging voltage, current draw, and ambient temperature. |
| **PWR-02** | The battery system shall recharge from 0% to 100% SoC via USB-C within 3 hours while the system is powered off. | Timed charge cycle test using a compliant USB-C PD charger, recording charge current, temperature, and time to full charge termination. |
| **PWR-03** | The power management subsystem shall provide regulated power to all internal systems across the full battery discharge curve. | Bench testing across minimum, nominal, and maximum battery voltages confirming all downstream rails remain within component tolerance. |
| **PWR-04** | The system shall provide battery runtime telemetry measuring state-of-charge, battery health, and estimated remaining operating time. | OS/firmware verification confirming real-time telemetry updates correlate accurately with measured discharge tests. |
| **PWR-05** | The power subsystem shall protect against overcurrent, overtemperature, and undervoltage faults. | Controlled fault-injection bench testing verifying automatic cutoff or throttling before component limits are exceeded. |
| **PWR-06** | The system shall execute a controlled, graceful OS shutdown when remaining battery capacity reaches a critical threshold. | Discharge test verifying clean filesystem unmount and controlled power-off sequence prior to hard battery cutoff. |
| **PWR-07** | The system shall utilize interchangeable battery packs. | Physical swap-out test verifying safe removal, replacement, and immediate power-on with a secondary pack. |

### Mechanical Requirements

| ID | Requirement | Verification Criteria |
| :--- | :--- | :--- |
| **MECH-01** | The thermal management system shall maintain CPU operating temperature below 80 °C during sustained maximum-TDP workloads, and all processing and power electronics shall remain within rated thermal limits with minimal acoustic/ergonomic impact. | Sustained 60-minute stress test (e.g., `stress-ng` / FurMark) at 20–25 °C ambient temperature logging internal CPU/VRM temperatures and external surface thermography. |
| **MECH-02** | The fully assembled system shall not exceed a total mass of 8 lb (3.63 kg). | Calibrated scale measurement of the complete, flight-ready unit including internal battery pack. |
| **MECH-03** | The enclosure footprint shall not exceed 256 in² (1,651.6 cm²) when closed. | Physical dimensional inspection (length × width) using calibrated calipers or ruler. |
| **MECH-04** | The closed enclosure shall meet an ingress protection rating of IP55 per IEC 60529 (dust-protected and protected against low-pressure water jets). | Design audit of gasket/seal compression and formal or representative dust and water-jet ingress testing. |
| **MECH-05** | The enclosure shall withstand a 1,000 N (220 lbf) static load uniformly distributed across the top surface, supported evenly across the bottom surface, for a minimum of 60 seconds without permanent deformation, structural cracking, or functional interference. | Static load fixture test followed by dimensional inspection and post-load functional boot/peripheral check. |
| **MECH-06** | The mechanical structure and internal mounting shall withstand dynamic shock loading of 5g associated with drops and impacts. | Static-equivalent FEA modal/shock simulation and/or controlled drop/shock test followed by visual and functional verification. |

### Human Interface (HMI) Requirements

| ID | Requirement | Verification Criteria |
| :--- | :--- | :--- |
| **HMI-01** | The system shall provide integrated text/command input and cursor/pointer control. | Functional test verifying responsive keyboard entry and accurate pointer tracking across the OS interface. |
| **HMI-02** | The system shall enable efficient typing sustained at 60+ words per minute (WPM). | Timed typing benchmark conducted on the integrated keyboard confirming ≥ 60 WPM at ≥ 95% accuracy. |
| **HMI-03** | The system shall provide hardware-level access to critical system controls (e.g., power, radio kill/brightness/reset) without requiring OS or software interaction. | Functional test demonstrating physical actuation of controls during BIOS, frozen OS, or powered-off states. |
| **HMI-04** | The physical layout and display geometry shall satisfy applicable OSHA recommendations for computer workstations and provide ergonomic visual output. | Ergonomic checklist audit covering viewing angle, wrist/typing posture, screen glare, and luminance contrast. |
| **HMI-05** | The visual interface shall present a clean, accessible workflow for system status and primary operations. | Usability walkthrough confirming key system metrics and launch actions are reachable within ≤ 2 navigation steps. |

### Networking, Communications, and Instrumentation Requirements

| ID | Requirement | Verification Criteria |
| :--- | :--- | :--- |
| **NET-01** | The system shall provide external Ethernet, USB-A, and USB-C interfaces for peripheral interaction and wired networking. | Continuity and loopback/throughput testing on each physical port using standard peripherals and network analyzers. |
| **NET-02** | The system shall support integrated Wi-Fi and Bluetooth connectivity, and accommodate an external shortwave RF unit. | Link establishment, range/throughput verification for Wi-Fi/BT, and physical/electrical interface check with a shortwave RF transceiver. |
| **NET-03** | The system shall accommodate Ethernet, CAN bus, UART, SPI, and I2C communication protocols. | Protocol-level loopback or sensor/device communication test verified via logic analyzer and OS utilities (`candump`, `minicom`, etc.). |
| **NET-04** | The system shall be capable of acquiring GNSS positioning signals as needed. | Open-sky cold-start acquisition test confirming valid NMEA/location fix readout. |
| **NET-05** | The system shall include a modular external interface package with interchangeable attachments to support field development and prototyping. | Mechanical fit and electrical signal verification across at least two interchangeable expansion attachments. |

### Software Requirements

| ID | Requirement | Verification Criteria |
| :--- | :--- | :--- |
| **SW-01** | The system shall boot independently into a local Linux operating system without external network or host dependencies. | Disconnected cold-boot test confirming full login shell/desktop availability. |
| **SW-02** | The OS shall support software package installation, component management, and standard development toolchains. | Installation and execution test of representative IDE, compiler, and package-manager workflows. |
| **SW-03** | The software stack shall expose low-level hardware access for GPIO, serial interfaces, buses, and peripheral controllers. | Scripted read/write verification targeting exposed GPIO, I2C, SPI, and UART nodes from userspace. |
| **SW-04** | The system shall provide visualization utilities for monitoring system telemetry and hardware interfacing. | Demonstration of real-time telemetry dashboards displaying CPU, thermal, power, and bus states. |
| **SW-05** | The system shall support full offline operation as well as remote and local server management. | Network-isolated functional check followed by SSH/web-based management session verification over local LAN. |
| **SW-06** | The system shall provide a dedicated recovery system and image-restoration mechanism. | Simulated OS corruption test followed by successful boot into recovery environment and full system restoration. |

### Manufacturing and Serviceability Requirements

| ID | Requirement | Verification Criteria |
| :--- | :--- | :--- |
| **MFG-01** | The enclosure shall be designed for rapid, straightforward access to internal components for maintenance and upgrades. | Timed disassembly/reassembly audit documenting access time to compute, storage, battery, and motherboard assemblies. |
| **MFG-02** | Major assemblies and critical electronics shall be individually replaceable without destructive disassembly. | Modular swap test verifying independent removal and reinstallation of key subassemblies. |
| **MFG-03** | The design shall standardize on common, off-the-shelf fasteners and connectors to minimize specialized tooling. | BOM and assembly audit confirming standard metric hardware and widely available connector series. |
| **MFG-04** | The architecture shall support comprehensive end-of-line diagnostics and functional testing. | Execution of a documented bring-up test checklist verifying power rails, buses, and subsystems using accessible test points. |
| **MFG-05** | Mechanical and electrical interfaces shall accommodate future hardware revisions and component updates. | Interface control audit confirming standardized mounting hole patterns, board-to-board headers, and spare clearance envelopes. |
## System Architecture

---

## Electrical Design


---

## Mechanical Design


---

## System Software

---

## Skills Demonstrated


---

## References

