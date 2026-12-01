Proxmox Virtualization & Server Management Lab

A hands-on virtualization and server management project built with Proxmox VE, Windows Server, Ubuntu Server, and pfSense.

This project focuses on virtualization, resource allocation, virtual networking, firewall interfaces, snapshots, and backup management.

Project Objectives

The main objectives of this lab are:

* Install and configure Proxmox VE.
* Create and manage Windows Server and Ubuntu Server virtual machines.
* Allocate and manage CPU, RAM, and disk resources.
* Configure virtual networks using Linux Bridges.
* Configure and inspect pfSense WAN, LAN, and DMZ interfaces.
* Create virtual machine snapshots and backups.

1. Proxmox VE Installation

Proxmox VE 9.2.2 was installed on an HP laptop and configured as the virtualization host.

2. Virtual Machine Creation

Two primary virtual machines were created and managed:

* Ubuntu Server
* Windows Server

Virtual Machine Overview

Windows Server

Windows Server was installed as a virtual machine on Proxmox VE.

3. CPU, RAM and Disk Resource Management

The Windows Server virtual machine was configured with the following resources:

Resource	Allocation
CPU	2 Cores
RAM	4 GB
Disk	80 GB

4. Virtual Network Configuration

Proxmox Linux Bridges were configured to separate the main network, LAN, and DMZ segments.

Bridge	Purpose
vmbr0	Main network
vmbr1	pfSense LAN
vmbr2	pfSense DMZ

pfSense Firewall Interfaces

pfSense was configured with three network interfaces:

Interface	Network	IP Address
WAN	External Network	192.168.10.75/24
LAN	Internal Network	192.168.1.1/24
DMZ	DMZ Network	192.168.60.1/24

Network Connectivity Testing

Basic connectivity tests were performed between the virtual machines and the main network.

* Windows Server to Ubuntu Server: Successful.
* Windows Server to main gateway: Successful.
* Windows Server to pfSense WAN and LAN: No ICMP response.

The pfSense LAN and DMZ routing paths were not fully validated.

5. Snapshot and Backup Management

A snapshot was created for the Windows Server virtual machine.

Snapshot name: windows-server-kurulum

Virtual Machine Backup

A full VM backup was performed using Proxmox VE’s vzdump backup mechanism.

Setting	Value
VM ID	104
Backup Mode	Snapshot
Compression	ZSTD
Virtual Disk	80 GB
Backup File Size	5.26 GB
Backup Status	Successful

The backup process completed successfully with the status TASK OK.

Technologies Used

* Proxmox VE 9.2.2
* Windows Server
* Ubuntu Server 24.04 LTS
* pfSense
* Linux Bridge
* Virtualization
* ZSTD Compression
* VM Snapshots
* vzdump Backup

Skills Practiced

* Hypervisor installation and management
* Virtual machine deployment
* CPU, RAM, and storage allocation
* Virtual network configuration
* Firewall interface management
* Network connectivity testing
* Snapshot management
* Virtual machine backup and recovery concepts

⸻

Project: Proxmox Virtualization & Server Management Lab
Author: İsa Demirtaş


## Proje Görselleri

### Proxmox VE
![Proxmox Dashboard](01-proxmox-dashboard.png)

### Sanal Makineler
![Windows Server VM](02-virtual-machines.png)

![Ubuntu Server VM](03-virtual-machines.png)

### Windows Server
![Windows Server](04-windows-server.png)

![Windows Server Hardware](05-windows-hardware.png)

### Virtual Network
![Proxmox Network](06-proxmox-network.png)

### pfSense
![pfSense Interfaces](07-pfsense-interfaces.png)

### Snapshot
![Snapshot](08-snapshot.png)

### Backup
![Backup Success](09-backup-success.png)