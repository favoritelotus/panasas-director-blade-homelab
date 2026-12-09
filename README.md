# Panasas ActiveStor PAS11 DirectorBlade - Homelab KVM Hypervisor

**Repurposing enterprise-grade storage hardware for a powerful, low-power home lab.**

This project documents the reverse-engineering, hardware modification, and software deployment of a decommissioned Panasas ActiveStor PAS11 DirectorBlade. Originally designed to operate only within a proprietary 4U chassis with a custom backplane, this blade has been given a second life as a standalone, silent, and remarkably power-efficient KVM hypervisor running Debian 13.

---

## Project Overview & Motivation

Enterprise hardware is often discarded simply because it cannot function outside its original, monolithic enclosure. The Panasas PAS11 is a perfect example: a powerful dual-core 64-bit server with no standard ATX power connector or I/O shield.

The goal was to "domesticate" this blade-to bypass its proprietary chassis dependencies (power, cooling, and backplane signaling) and repurpose it as a versatile, always-on home lab server for testing HPC workflows and modern infrastructure-as-code practices.

---

## Hardware Modifications & Reverse Engineering

### 1. Power Delivery (The Backplane Bypass)
The DirectorBlade relies on a proprietary edge connector for power. Through careful probing with a multimeter, the pinout for the 3.3V, 5V, and 12V rails was mapped out. 

- **Custom Power Circuit:** A standard 12V/5A (60W) notebook power supply was used as the primary input. DC-DC step-down regulators were soldered directly to the board to derive the required 5V and 3V rails from the 12V source.
- **Efficiency:** The blade is surprisingly power-efficient, drawing well within the 48W even under load.

### 2. Thermal Management (The Cooling Solution)
The original chassis used high-RPM, proprietary fans mounted in PSUs that were both noisy and designed for rack-wide airflow. 

- **Active Cooling:** A 90mm silent fan was mounted in a custom 3D-printed shroud directly over the massive passive CPU heatsink.
- **Acoustics & Performance:** The system is now virtually silent, with CPU temperatures staying comfortably below 50C even under heavy load.

### 3. Stand & Enclosure
A custom 3D-printed stand was designed to hold the blade vertically, providing stable footing and allowing for optimal airflow through the CPU heatsink.

---

## Software Stack & Configuration

- **Operating System:** Debian 13.7 with Kernel 6.12.
- **Virtualization:** KVM / libvirt.
- **HPC Workload:** A fully functional Slurm cluster is running on top of KVM, simulating a mini-HPC environment.
    - `slurmctl` (Controller)
    - `login` (Login Node)
    - `node[1-3]` (Compute Nodes)
- **Purpose:** The lab is used for testing Slurm scheduler configurations, running lightweight MPI jobs and practicing Infrastructure as Code (Terraform, Ansible, etc.). 

---

## Visual Documentation

### 01. Front View
![Front View](images/01-front-view.jpg)
*The front panel in all its glory. The blade is mounted in a custom 3D-printed stand. A green copper SFP+ cable is connected to the 10GbE port, and the bright blue and green LEDs indicate power and system activity.*

### 02. Left Side View
![Left Side View](images/02-left-side-view.jpg)
*The side profile showing the robust metal casing. You can clearly see the external power adapter plugged into the custom power input, and the 3D-printed stands providing a stable vertical base.*

### 03. Right Side View
![Right Side View](images/03-right-side-view.jpg)
*The opposite side highlights the custom active cooling modification. A 90mm fan is secured within a 3D-printed bracket and bolted directly over the internal passive CPU heatsink to ensure proper thermal management outside the rack.*

### 04. Rear View
![Rear View](images/04-rear-view.jpg)
*A closer look at the rear I/O area. Visible are the power jack, a custom toggle switch (ON/OFF) installed for the power rails, and the exhaust of the cooling fan.*

### 05. Power Modification
![Power Mod](images/05-power-mod.jpg)
*The core of the reverse-engineering effort. The custom power delivery circuit is visible: 5V and 3.3V DC-DC step-down converters and custom wiring (yellow, black, pink, red) soldered to the board to distribute the 5V and 3.3V rails derived from the main 12V input.*

### 06. Hardware Info
![Hardware Info](images/06-hardware-info.png)
*Terminal output confirming the system identity and OS. `dmidecode` confirms the manufacturer as "Panasas" and the product name as "MtElbert", while `uname -a` shows Debian 13.7 running on the modern Linux 6.12 kernel.*

---

## References & Resources

- **Original Reddit Discussion:** [Panasas ActiveStore Pas11 director blade used as a home lab KVM server](https://www.reddit.com/r/homelab/comments/1xz7st7/panasas_activestore_pas11_director_blade_used_as/)
- **Author:** Pavel Golubinskiy [favoritelotus](https://github.com/favoritelotus) (Open Source Contributor: CFEngine Core, FreeBSD Ports)

---

## Disclaimer

This project involves working with exposed high-voltage electronics and modifying enterprise hardware. Do not attempt unless you are experienced in electronics and hardware reverse-engineering. The author is not responsible for any damage to persons or property.
