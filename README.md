# Wireguard-VPN
Configured an Ubuntu WireGuard VPN server and Windows 11 client using VirtualBox NAT networking.

# Overview
This project is about deploying a WireGuard VPN server on Ubuntu Linux and configuring a Windows 11 laptop as a VPN client. My goal here was to make an encrypted connection between two operating systems, configure firewall permissions, troubleshoot connectivity issues, and verify successful VPN communication. 

Disclaimer: Just to let others know, this project is so I can demonstrate a local VPN connection between a Windows 11 host and an Ubuntu virtual machine using VirtualBox NAT port forwarding. The VPN was tested locally and was not configured for remote access over the public internet.

### Why WireGuard?
I chose WireGuard because it provides encrypted VPN communication with a relatively simple configuration and a public-key-based authentication model. Its straightforward peer configuration is what appealed to me for building and troubleshooting a small VPN environment.

OpenVPN was also a choice but it has a bigger codebase and is slower. WireGuard being smaller makes it easier to secure and reconnect.

# Key Management
WireGuard uses public/private key pairs to authenticate VPN peers.

For this project:

Generated separate key pairs for the Ubuntu server and Windows client.

Configured each peer with the other system's public key.

Kept private keys in their respective local configurations.

Used AllowedIPs to specify the VPN addresses each peer was permitted to communicate with.

Private keys are not included in this repository.

# Lab Environment: 
| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization Software | Oracle VirtualBox |
| VPN Server | Ubuntu Linux |
| VPN Software | WireGuard |
| VPN Client | Windows 11 |
| Network Configuration | VirtualBox NAT with UDP port forwarding |

### Network Addresses

| Device | IP Address | Purpose |
|---|---|---|
| Ubuntu VM | 10.0.2.15 | VirtualBox NAT address |
| Ubuntu VPN Interface | 10.8.0.1 | VPN server |
| Windows VPN Client | 10.8.0.2 | VPN client |
| WireGuard Port | UDP 51820 | VPN communication |

All this is essential so that Windows connects to the Ubuntu VM through VirtualBox NAT port forwarding.

### Network Diagram
<img width="579" height="242" alt="image" src="https://github.com/user-attachments/assets/10a2e922-5a0d-4134-8bae-40d216013c63" />

    
# Implementation
Installing WireGuard on Ubuntu was pretty simple. Used code "sudo apt install wireguard -y" to do so and to create the configuration directory "sudo mkdir -p /etc/wireguard" was used.

# Public and Private Key Generation
Created the separate public/private key pairs for the Ubuntu server and Windows client.
WireGuard uses public-key cryptography to authenticate VPN peers and establish encrypted communication.

# Ubuntu VPN Server Configuration
Configured the Ubuntu server with:

VPN address: 10.8.0.1/24

Listening port: UDP 51820

Windows client address: 10.8.0.2/32

# Windows VPN Client Configuration
I installed the official WireGuard Windows application and created a client tunnel. Then I configured the Windows client with:

VPN address: 10.8.0.2/32

Ubuntu server public key

Server endpoint: 127.0.0.1:51820

Allowed IP: 10.8.0.1/32

<img width="477" height="288" alt="image" src="https://github.com/user-attachments/assets/435fd7cb-bd4e-4b33-8628-4476329e4fb5" />

# VirtualBox Network Configuration
I had to configure VirtualBox NAT port forwarding to allow Windows to communicate with the Ubuntu VPN server
<img width="316" height="200" alt="image" src="https://github.com/user-attachments/assets/8f0262d4-de46-4609-852c-71d09ef53d90" />

# Firewall Configuration
Ubuntu's UFW firewall was blocking incoming connections at first because its default incoming policy was set to deny. To fix this I added a firewall rule allowing WireGuard traffic from the VirtualBox NAT gateway with the command "sudo ufw allow from 10.0.2.2 to any port 51820 proto udp" then I verified the configuration of the firewall with "sudo ufw status verbose".

<img width="481" height="429" alt="image" src="https://github.com/user-attachments/assets/6d2903e8-0408-42d8-9509-fcb3ec5e6b9a" />

<img width="349" height="262" alt="image" src="https://github.com/user-attachments/assets/c5a9def2-05a6-4355-9d4d-d1aeba7bef36" />

<img width="389" height="253" alt="image" src="https://github.com/user-attachments/assets/c4df268e-98b0-4eb7-8688-11752f690c4a" />

# Testing and Verification
I had to use several commands and tools in order to ensure connectivity:

To verify the WireGuard Interface, I used "sudo wg show wg0"

To verify the server IP addresses, I used "hostname -I"

To make sure UDP listening port was active I used "sudo ss -lunp | grep 51820"

To capture network traffic I used "sudo tcpdump -ni any udp port 51820". This tcpdump was to capture incoming UDP traffic on port 51820 and verify that WireGuard handshake packets were reaching the Ubuntu virtual machine through VirtualBox NAT port forwarding.

To verify the VPN handshake I used "sudo wg show wg0" after I added the rule to allow UDP Port 51820.

Finally to test client connectivity, I pinged 10.8.0.1 on Windows to make sure the connection was both ways.

Finally a successful WireGuard handshake confirmed that the Windows client and Ubuntu server authenticated each other. The successful ping responses confirmed communication through the VPN tunnel.

<img width="509" height="325" alt="image" src="https://github.com/user-attachments/assets/d0c01089-8d3f-4ba2-b503-5a185915f680" />

<img width="432" height="99" alt="image" src="https://github.com/user-attachments/assets/7f37c307-d0a7-4738-9807-81bea8d673da" />

<img width="307" height="127" alt="image" src="https://github.com/user-attachments/assets/12ac68a7-280e-454b-80ea-777da9392651" />

<img width="407" height="350" alt="image" src="https://github.com/user-attachments/assets/0cfac396-c88d-4c4d-b09c-84a503a5b734" />

# Troubleshooting
While I was creating my VPN, I did run into a few problems.

### Problem 1: WireGuard interface unavailable after reboot

The Ubuntu WireGuard interface was not automatically active after restarting the virtual machine.

I fixed this by manually starting the interface using "sudo wg-quick up wg0".

### Problem 2: Windows could not communicate with Ubuntu

Windows at first was experiencing connection failures.

To see what was the problem, I used tcpdump to see whether UDP packets were reaching the Ubuntu virtual machine.

I made sure that VirtualBox NAT port forwarding was functioning.

### Problem 3: Ubuntu firewall blocking VPN traffic

What I didn't know at the start was that UFW was configured to deny incoming connections by default.

To fix this I had to add a firewall rule allowing incoming UDP traffic on port 51820 from the VirtualBox NAT gateway.

To confirm that this worked I used "sudo wg show wg0" which showed that Ubuntu successfully established a WireGuard handshake afterward.

# What I learned from this
I learned a lot from this, including but not limited to:
Linux system administration

VPN deployment and configuration

WireGuard VPN technology

Public-key authentication

Firewall configuration and management

Network troubleshooting

Packet capture and traffic analysis

VirtualBox networking and virtualization

Windows and Linux networking

# Future Improvements
This is the start of what I intend to be the creation of my homelab. I plan to use this and learn more and build upon this in the future though(but not limited to):

Configuring remote VPN access from an external network.

Adding additional VPN clients.

Implement network monitoring and logging.

Expand the environment into a larger cybersecurity home lab.

Adding Network-Level Security (DNS Filtering)

Implementing Host Hardening & Intrusion Prevention

Building Visibility and Monitoring (SOC Skills)

I could also automate deployment with Infrastructure-as-Code (IaC)
