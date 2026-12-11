# Physical Host Hardware Inventory

## 1. Purpose

Before implementing the virtual home lab, I conducted
a hardware inventory to identify the specifications
and capabilities of my physical host computer.

This assessment will help determine appropriate
resource allocations for virtual machines while
maintaining sufficient resources for the host
operating system.

## 2. Hardware Specifications

| Component | Specification |
|---|---|
| Processor | AMD Ryzen 7 9700X |
| CPU Architecture | x86-64 (AMD64) |
| Physical CPU Sockets | 1 |
| Physical CPU Cores | 8 |
| Logical Processors | 16 |
| Base Clock Speed | 3.8 GHz |
| RAM Capacity | 32 GB |
| RAM Technology | DDR5 |
| Graphics Card | AMD Radeon RX 9070 |
| Motherboard | ASUS PRIME B850-PLUS WIFI |
| Available Storage | 1.16 TB |

## 3. System Configuration

| Setting | Configuration |
|---|---|
| Host Operating System | Windows 11 Pro |
| System Architecture | 64-bit |
| Firmware Mode | UEFI |
| Secure Boot | Enabled |
| Hardware Virtualisation | Enabled |
| Virtualisation-Based Security | Running |
| Hypervisor | VMware Workstation Pro |
| Hypervisor Version | 26H1u1 |
| Physical Network Connection | Ethernet |

## 4. Diagnostic Tools Used

| Tool | Purpose |
|---|---|
| Windows System Information (msinfo32) | Identify hardware and system configuration |
| Task Manager | Investigate CPU, memory and virtualisation information |
| File Explorer | Identify available storage capacity |
| VMware Workstation Pro | Verify hypervisor installation and version |

## 5. Hardware Suitability Assessment

### 5.1 Processor
My AMD Ryzen 7 9700X contains eight physical cores and supports sixteen logical processors through simultaneous multithreading (SMT). This allows the processor to handle multiple workloads concurrently, making it suitable for virtualisation. VMware can allocate virtual CPUs to individual virtual machines according to their requirements while preserving processing capacity for the host operating system.

### 5.2 Memory
RAM is volatile memory used to temporarily store data and instructions required by the operating system and running applications. My 32 GB of DDR5 RAM provides sufficient capacity to run multiple virtual machines while maintaining resources for the host operating system. Excessively allocating memory to virtual machines could leave insufficient RAM for the host, potentially causing paging and reduced system performance.

### 5.3 Storage
Virtual machines require physical storage to hold their operating systems, applications, configuration files and user data. My 1.16 TB of available storage is sufficient for the initial home lab, considering that the first virtual machine has a maximum virtual disk capacity of 40 GB. Dynamically allocated virtual disks consume physical storage as data is written, whereas preallocated disks reserve their full capacity during creation.

### 5.4 Graphics Card
A GPU is responsible for graphics rendering and can also accelerate highly parallel computational workloads. Although my AMD Radeon RX 9070 is a powerful graphics card, it is not essential for the initial home lab because most of the planned tasks focus on networking, operating systems and infrastructure. VMware provides the guest operating system with a virtual graphics adapter, which can utilise the host's graphics capabilities through supported acceleration features.

### 5.5 Hardware Virtualisation
Hardware virtualisation allows multiple virtual computer systems to operate using the resources of a single physical computer. A hypervisor manages virtual machines and coordinates their access to physical hardware. My processor supports hardware-assisted virtualisation, allowing me to run guest operating systems efficiently. I selected VMware Workstation Pro, which is conventionally classified as a Type 2 hypervisor, as it allows me to create and manage virtual machines through my existing Windows 11 operating system.

## 6. Resource Management Considerations
Allocating all available physical resources to a single virtual machine is unnecessary for most workloads and could negatively affect the host operating system and other virtual machines. Resource allocations should instead reflect the intended purpose and requirements of each system. Appropriate resource management helps minimise resource contention, maintain system performance and improve the overall efficiency of the home lab.

## 7. Knowledge Gained
Throughout this exercise, I developed a better understanding of physical and logical processors, virtual CPUs, memory allocation, storage provisioning, hypervisors and hardware-assisted virtualisation. I also learned how to assess physical hardware capabilities and make appropriate resource allocation decisions based on the intended workload of a virtual machine.

## 8. Conclusion
My physical computer is suitable for the proposed home lab due to its modern eight-core processor, sixteen logical processors, 32 GB of DDR5 RAM, extensive available storage and hardware virtualisation support. These specifications provide sufficient resources to create and operate multiple virtual machines without requiring additional hardware purchases, provided that resources are allocated appropriately.
