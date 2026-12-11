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
- Processing capability
- Interchangeable processing and memory components
- 32 GB DDR5-compatible dual-channel RAM
- Reimagible SSD
- Processor: 8 cores, 16 threads, a Geekbench 6 single-thread performance score of 2000, a Geekbench 6 multicore performance score of 12000, 20 MB L3 cache, 20 W sustained power, DDR5 memory controller, same + IOMMU, integrated graphics, instruction sets AVX2

### Electrical Integration Requirements
- Custom motherboard designed for interchangeable component interfacing
- Signal interfacing between processing platform, storage, display, human interface, power management system, and peripheral components
- Regulates and distributes power from a rechargeable battery
- accessible diagnostics and programming interfaces
- Supports modular hardware expansion
- Dedicated microcontroller for system management
- External debug interfaces

### Power management
- 6 hours of runtime
- Rechargeable to full battery by USB-C within 3 hours recharge
- Provide regulated power to all internal systems
- Battery runtime telemetry that measures charge state, battery health, remaining operating time
- Protect against overcurrent, overtemperature, and undervoltage.
- Provide controlled shutdown when battery capacity becomes insufficient
- Interchangeable battery packs

### Mechanical Requirements
- Thermal system maintains operating temperature under 80C
- Dissipates processor and power electronics heat with minimal system impact
- Maximum weight of 5lbs
- Max footprint of 256 in^2
- Meets an ingress protection rating of IP 55 per IEC
- Can withstand a maximum load of 220 N (50lb)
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
- WiFI, Bluetooth, and shortwave RF compatible
- Can accommodate Ethernet, CAN bus, UART, SPI, and I2C communication protocols
- Can acquire GNSS signals as needed
- Possesses a basic external interface package with modular attachments to support product development 

### Software
- Boot independently into Linux
- Support software installation and component management
- Support development software environments
- Provide hardware interface access
- Support visualization for system interfacing
- Support offline operation
- Support server management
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

