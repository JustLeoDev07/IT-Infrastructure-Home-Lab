# Lab 001 - Creating and Configuring a Virtual Machine

**Date started:** 11 December 2026  
**Status:** In Progress

## 1. Objective

The objective of this practical lab is to create, configure and install an Ubuntu Linux virtual machine using VMware Workstation Pro.

This exercise aims to develop practical knowledge of virtualisation, hardware allocation, storage provisioning, virtual networking and manual operating system installation.

## 2. Requirements

- VMware Workstation Pro 26H1u1
- Ubuntu Desktop 26.04.1 LTS (AMD64) ISO
- A host computer supporting hardware virtualisation
- Sufficient CPU, memory and storage resources
- Internet connectivity

For physical host specifications, see the [Hardware Inventory](../Hardware-Inventory.md).

## 3. Planned Tasks

### Planning and Configuration

- [x] Assess physical host hardware.
- [x] Select a suitable hypervisor.
- [x] Download operating system installation media.
- [x] Select hardware compatibility.
- [x] Select guest operating system and architecture.
- [x] Configure virtual processor allocation.
- [x] Configure memory allocation.
- [x] Select virtual networking mode.
- [x] Select storage controller.
- [x] Select virtual disk type.
- [x] Configure disk capacity and provisioning.
- [x] Review and verify the proposed configuration.

### Implementation

- [ ] Create the virtual machine.
- [ ] Attach Ubuntu ISO installation media.
- [ ] Boot from the installation media.
- [ ] Install Ubuntu manually.
- [ ] Configure the initial user account.
- [ ] Install operating system updates.
- [ ] Verify or install open-vm-tools.

### Testing and Documentation

- [ ] Verify successful operating system boot.
- [ ] Verify virtual CPU allocation.
- [ ] Verify memory allocation.
- [ ] Verify virtual storage capacity.
- [ ] Verify network connectivity.
- [ ] Collect practical evidence.
- [ ] Complete technical documentation.
- [ ] Evaluate configuration decisions.

## 4. Virtual Machine Configuration

| Setting | Selected Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Configuration method | Custom (Advanced) |
| Hardware compatibility | Workstation 25H2 or later |
| Installation method | Manual ISO installation |
| Guest OS | Ubuntu Desktop LTS |
| Architecture | x86-64 (AMD64) |
| Virtual processors | 1 |
| Cores per processor | 4 |
| Total vCPUs | 4 |
| Memory | 7168 MB (7 GB) |
| Network mode | NAT |
| SCSI controller | LSI Logic |
| Virtual disk type | SCSI |
| Disk capacity | 40 GB |
| Disk provisioning | Dynamically allocated |
| Disk file structure | Single VMDK file |
| VM storage location | C:\Ubuntu VM1 |

## 5. Technical Design Decisions

### 5.1 Hypervisor Selection
A hypervisor is software that allows a single physical computer to host multiple virtual machines by managing their access to physical hardware resources.

I selected VMware Workstation Pro based on recommendations and because I already had it installed on my computer. It provides the functionality required for this project, including virtual hardware configuration, virtual networking and snapshots.

Alternative hypervisors include VirtualBox and Microsoft Hyper-V. However, there was no immediate requirement to install an alternative when VMware already met the project's requirements.

### 5.2 Custom Configuration and Hardware Compatibility
I selected Custom (Advanced) rather than Typical configuration because it provided greater control over the virtual hardware and allowed me to allocate resources according to the requirements of the project.

Hardware compatibility determines which virtual hardware features are available and which versions of VMware can support the virtual machine.

I selected Workstation 25H2 or later because it was the recommended compatibility option for my installed version of VMware. Backwards compatibility with older versions is not currently required.

### 5.3 Installation Method
I selected "I will install the operating system later" to avoid VMware's automated Easy Install process.

An ISO file is a disk image that can contain operating system installation files. VMware allows an ISO to be attached to a virtual CD/DVD drive, allowing the virtual machine to boot from the installation media.

Manually installing an operating system allows me to experience the installation process as if I were configuring a new physical computer. This will help develop my understanding of operating system installation, bootable media, storage configuration and initial system setup.

### 5.4 Guest Operating System and Architecture
I selected Ubuntu Desktop because it is a free and accessible Linux distribution suitable for developing Linux administration, programming and infrastructure skills.

Linux is widely used in software development, server administration, cybersecurity and cloud computing, making it relevant to several potential career paths.

I selected Ubuntu 64-bit and downloaded the AMD64 ISO because my AMD Ryzen 7 9700X uses the x86-64 processor architecture. ARM64 uses a different instruction set and is therefore unsuitable for this conventional virtual machine configuration.

### 5.5 Processor Allocation
I allocated one virtual processor with four cores, providing a total of four virtual CPUs (vCPUs).

This allocation should provide sufficient processing capacity for general Linux usage, programming and multitasking without unnecessarily overprovisioning resources.

One processor with four cores and two processors with two cores both provide four vCPUs. However, they present different virtual CPU socket configurations to the guest operating system.

Allocating all sixteen logical processors would be unnecessary for the intended workload and could increase resource contention between the host and virtual machines.

The four vCPUs are not permanently assigned to four specific physical cores. Instead, processing time is scheduled across the host's available processing resources.

### 5.6 Memory Allocation
I allocated 7 GB (7168 MB) of RAM as a middle ground between VMware's recommended 6 GB and the suggested allocation of 8 GB.

This provides additional working memory for Ubuntu while preserving sufficient resources for the host operating system and future virtual machines.

Increasing RAM allows a system to accommodate larger workloads and more applications simultaneously, while insufficient RAM can result in increased paging or swapping and reduced performance.

Allocating excessive memory could negatively affect the host operating system and other virtual machines. The allocation can be adjusted later according to the requirements of the workload.

### 5.7 Virtual Networking
I selected Network Address Translation (NAT) as the networking mode for the Ubuntu virtual machine.

NAT allows the virtual machine to operate on a separate virtual subnet while accessing the internet through the host computer's network connection.

Bridged networking allows the virtual machine to operate as a separate device on the physical network. Host-only networking creates a private network between the host and virtual machines without internet access by default.

I selected NAT because it provides internet access for software installation, updates and general experimentation while reducing direct exposure to other devices on my household network.

However, NAT does not provide complete network isolation. More restrictive networking configurations may be required for future cybersecurity exercises.

### 5.8 I/O Controller and Virtual Disk Type
I/O stands for Input/Output. A storage controller manages communication between a computer system and its storage devices, allowing the operating system to perform read and write operations.

I selected the recommended LSI Logic controller and SCSI virtual disk type. SCSI stands for Small Computer System Interface and is a storage communication standard historically used in enterprise computing environments.

Alternative virtual disk types included IDE, SATA and NVMe.

I selected the recommended configuration because it provides suitable compatibility and should meet the requirements of the intended workload.

Selecting virtual NVMe storage would not automatically provide the performance improvements associated with a physical NVMe SSD, as virtual storage performance also depends on the underlying physical storage, virtual controller and workload.

### 5.9 Disk Capacity
I allocated a maximum virtual disk capacity of 40 GB instead of VMware's recommended 20 GB or the suggested 50 GB.

I selected 40 GB as a balance between providing sufficient storage for the operating system, applications, software updates and project files while limiting unnecessary disk growth.

Insufficient storage could prevent software installations, operating system updates and other practical activities from being completed.

The virtual disk capacity can be expanded in the future if the requirements of the virtual machine increase.

### 5.10 Storage Provisioning
I selected dynamically allocated storage by leaving the "Allocate all disk space now" option unticked.

Dynamically allocated storage consumes physical disk space as data is written to the virtual disk, whereas preallocated storage reserves the configured disk capacity during creation.

This means the virtual machine can access a virtual disk with a maximum capacity of 40 GB without immediately consuming the full 40 GB of physical storage.

I selected dynamic allocation to improve storage efficiency and avoid reserving physical storage before it is required.

However, available physical storage must still be monitored as virtual disk files and snapshots can grow over time.

### 5.11 Virtual Disk File Structure
I selected the option to store the virtual disk as a single VMDK file.

VMDK stands for Virtual Machine Disk and is a file format used by VMware to store virtual disk data.

A single-file configuration stores the base virtual disk in one main disk file, whereas a split configuration divides the virtual disk into multiple smaller files. The guest operating system sees one virtual storage device regardless of the chosen configuration.

I selected a single file for simpler file management. A split configuration could be beneficial when transferring virtual disks between storage devices with file size limitations.

Additional files may still be generated when creating snapshots or modifying the virtual machine.

## 6. Implementation

### 6.1 Virtual Machine Creation

### 6.2 Installation Media Configuration

### 6.3 Operating System Installation

### 6.4 Initial System Configuration

## 7. Troubleshooting

## 8. Testing and Verification

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| System boot | Ubuntu boots successfully | Pending | Not Tested |
| CPU allocation | 4 virtual CPUs detected | Pending | Not Tested |
| Memory allocation | Approximately 7 GB detected | Pending | Not Tested |
| Storage capacity | 40 GB virtual disk detected | Pending | Not Tested |
| Network connectivity | Working network connection | Pending | Not Tested |
| DNS resolution | Domain names resolve successfully | Pending | Not Tested |
| System updates | Updates install successfully | Pending | Not Tested |

## 9. Practical Evidence

Screenshots and command outputs will be added as the practical exercise progresses.

## 10. Knowledge Gained

## 11. Reflection

### What went well?

### What challenges did I encounter?

### What could I improve?

### What would I do differently next time?

## 12. Conclusion

To be completed following successful implementation and testing.

## 13. References

- [Ubuntu Official Website](https://ubuntu.com/)
- [VMware Documentation](https://techdocs.broadcom.com/)
- [CompTIA A+](https://www.comptia.org/certifications/a)
