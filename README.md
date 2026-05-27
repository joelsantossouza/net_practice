*This project has been created as part of the 42 curriculum by joesanto.*

# NetPractice

## Description

NetPractice is a 42 school project designed to develop practical understanding of computer networking fundamentals. The goal is to solve 10 network configuration exercises by correctly configuring IP addresses, subnet masks, and routing tables so that all devices in a given network diagram can communicate with each other.

Each level presents a non-functioning network diagram with one or more objectives. The student must analyse the topology and adjust the available fields — IP addresses, masks, and routes — until the network operates correctly.

## Instructions

### Running the Training Interface

1. Clone or download the repository.
2. From the repository root, run the launch script:

```bash
bash run.sh
```

This script starts a local web server and automatically opens the NetPractice interface in your default web browser.

### Using the Interface

- Enter your login (`joesanto`) in the login field to load your personal configuration.
- Alternatively, use the **"evaluation"** tab to generate a random configuration, which is also suitable for peer evaluations.
- For each level, a non-functioning network diagram is displayed alongside one or more objectives to achieve.
- Use the following buttons as needed:
  - **[Check again]** — verifies whether your current configuration is correct.
  - **[Get my config]** — downloads your configuration file for the current level.
- Once a level is completed successfully, a new button will appear — click it to advance to the next level.

### Exporting Configurations

After completing each level, click **[Get my config]** to export and save the configuration file for that level. Repeat this for all 10 levels.

### Submission Requirements

Complete all 10 levels and place each exported configuration file at the **root of your Git repository** — one file per level, totalling 10 configuration files. Push them to your repository before the submission deadline.

## Resources

### Networking Concepts

**TCP/IP Addressing**
A strategy to uniquely identify every device on the internet, enabling controlled and guaranteed communication between them. There are two versions: IPv4, divided into 4 parts of 1 byte (e.g. `255.255.255.255`, 32 bits total), and IPv6, divided into 8 groups of 2 bytes (e.g. `2001:db8:1234:0000:0000:f350:2256:f3dd`, 128 bits total).

**Subnet Masks**
A subnet mask specifies which portion of an IP address identifies the network and which identifies the host. It is used to verify whether two IP addresses belong to the same network (e.g. `192.168.0.1` and `192.168.0.99` with mask `255.255.255.0` both resolve to network `192.168.0.0`). Subnet masks also enable the creation of subnetworks by further dividing the host space.

**Default Gateways**
When a destination IP address does not belong to the current network, the device consults its routing table to find the appropriate next hop. A default gateway serves as a fallback route — if no specific entry in the routing table matches the destination, traffic is forwarded to the default gateway.

**Routers**
Routers are devices that forward network traffic between different networks. They form the bridge between local (LAN) communication and external networks, directing packets toward their destination based on routing tables.

**Switches**
Switches operate within a single LAN and redirect traffic to the correct device. They provide a centralised connection point, eliminating the need for direct links between every pair of computers on the network.

**OSI Model**
The OSI (Open Systems Interconnection) model is a standardised framework that allows computers with different underlying designs to communicate in a compatible and organised way. It is divided into 7 layers:

| Layer | Name | Role |
|-------|------|------|
| 7 | Application | Human interaction layer (e.g. websites, apps) |
| 6 | Presentation | Ensures data is in a usable format |
| 5 | Session | Manages sessions and internet services |
| 4 | Transport | Data transmission via protocols (TCP/UDP) |
| 3 | Network | Path selection for delivering data |
| 2 | Data Link | Physical identifiers and device-to-device links |
| 1 | Physical | Raw bit transmission via cables, wireless, etc. |

### References

- [NetPractice walkthrough – YouTube](https://youtu.be/s_Ntt6eTn94?si=vg2SOnLyOjntCsiS)
- [42sp NetPractice reference repository – GitHub](https://github.com/caroldaniel/42sp-cursus-netpractice)

### AI Usage

- Drafting and structuring this `README.md` file based on provided notes and 42 requirements.
- Reviewing and organising explanations of networking concepts (TCP/IP, subnets, OSI model) for clarity and accuracy.
