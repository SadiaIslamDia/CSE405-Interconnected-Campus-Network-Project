# Interconnected Multi-Building Campus Network

A Cisco Packet Tracer project for **CSE405 – Computer Networking**.

## Project Overview

This project focuses on designing an interconnected network for five facilities of an educational institution using EIGRP dynamic routing, DHCP, DNS, and a Web Server.

### Connected Facilities

1. Main Campus
2. Library Center
3. Computer Lab
4. Faculty Offices
5. Administration Block

## Network Components

- 5 Routers (one for each facility)
- 15 Client PCs (3 per facility)
- 5 DHCP Servers
- 1 DNS Server
- 1 Web Server
- EIGRP Dynamic Routing (AS 1)

## Main Features

- Dynamic routing using EIGRP.
- Automatic IP address assignment using DHCP.
- DNS configuration for domain name resolution.
- Web hosting in the Administration Block.
- Inter-facility communication using Ping.
- Class A and Class B IP addressing with subnetting.

## Website

The Web Server is hosted in the Administration Block.

**Web Server IP Address:** `150.0.0.240`

**Access URL:** http://150.0.0.240

**Configured Domain Name:** www.universitynetwork.com

## How to Run the Project

### Requirements

- Cisco Packet Tracer installed on your computer.
- The project file (`405_project.pkt`).

### Steps to Run

1. Download or clone this repository from GitHub.
2. If downloaded as ZIP, extract the ZIP file.
3. Locate the `405_project.pkt` file.
4. Open Cisco Packet Tracer.
5. Go to **File → Open**.
6. Select the `405_project.pkt` file.
7. Wait for the network topology to load.
8. Once loaded, you can explore the network topology and configurations.

## How to Test the Network

### 1. Check IP Configuration (DHCP)

1. Click on any PC.
2. Go to **Desktop → IP Configuration**.
3. Select **DHCP**.
4. Check whether the PC receives an IP address automatically.

### 2. Test Network Connectivity (Ping)

1. Open any PC.
2. Go to **Desktop → Command Prompt**.
3. Enter the following command:

```bash
ping 20.0.0.3
```

4. Check whether successful replies are received.

### 3. Test Website Access

1. Open any PC.
2. Go to **Desktop → Web Browser**.
3. Enter the following URL:

```text
http://www.universitynetwork.com
```

4. Click **Go** to access the hosted website.

**Note:** Ensure that routers, servers, and network configurations are properly loaded before performing the tests.

## Connectivity Testing

The project demonstrates:

- Automatic IP assignment through DHCP.
- Domain name resolution through DNS.
- Access to the Web Server from different facilities.
- Successful ping communication between the 2nd PC of the Library Center and the 3rd PC of the Administration Block.

## Project Files

| File | Description |
|---|---|
| `405_project.pkt` | Cisco Packet Tracer network topology and configuration |
| `Project_Report_405.pdf` | Detailed project report and documentation |

## Course Information

- **Course Code:** CSE405
- **Course Title:** Computer Networking
- **Semester:** Fall 2025
- **Section:** 05
- **Project Title:** Designing an Interconnected Multi-Building Network

## Instructor

**Md. Khalid Mahbub Khan**

Department of Computer Science & Engineering

## Student Information

- **Name:** Sadia Islam Dia
- **Student ID:** 2022-3-60-062

---

*Academic project submitted for CSE405 – Computer Networking.*
