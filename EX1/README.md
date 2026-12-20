# Identification of Network Hardware and Network Troubleshooting

Aim: To identify standard network hardware components such as NICs, switches, routers and cables, and to use network configuration and diagnostic commands to troubleshoot connectivity issues in a small office network.

## Objectives
- Identify the functions of a Network Interface Card (NIC), switch, router and Ethernet cable.
- View the IP configuration of a Windows computer.
- Use basic network configuration and diagnostic commands.
- Test connectivity and identify common network problems.

## Hardware and Software Requirements

![Figure 1. Common network hardware components](hardware.png)

| Component | Purpose |
|---|---|
| NIC (Network Interface Card) | Provides a computer with a wired or wireless network interface. |
| Network switch | Connects multiple devices within the same Local Area Network (LAN). |
| Router | Connects different networks and commonly provides access to the Internet. |
| Ethernet cable (Cat5e/Cat6) | Carries data between computers, switches and routers. |
| Computer with Windows 10/11 | Used to inspect hardware and execute commands. |
| Command Prompt (CMD) | Used to run network configuration and diagnostic commands. |

## Important Commands and Their Uses

| Command | Purpose |
|---|---|
| `ipconfig` | Displays basic IP configuration. |
| `ipconfig /all` | Displays detailed adapter configuration, MAC address, DHCP and DNS information. |
| `ping 127.0.0.1` | Tests the local TCP/IP stack. |
| `ping 192.168.1.1` | Tests connectivity to the default gateway. |
| `ping 8.8.8.8` | Tests reachability to an external IP address. |
| `nslookup google.com` | Tests DNS name resolution. |
| `tracert google.com` | Displays the route to a destination. |
| `getmac` | Displays MAC addresses of network interfaces. |
