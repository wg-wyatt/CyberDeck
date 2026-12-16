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

