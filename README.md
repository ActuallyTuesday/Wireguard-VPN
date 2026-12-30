# Wireguard-VPN
Configured an Ubuntu WireGuard VPN server and Windows 11 client using VirtualBox NAT networking.

# Overview
This project is about deploying a WireGuard VPN server on Ubuntu Linux and configuring a Windows 11 laptop as a VPN client. My goal here was to make an encrypted connection between two operating systems, configure firewall permissions, troubleshoot connectivity issues, and verify successful VPN communication.

# In this lab environment I used the following: 
Host Operating System anda VPN Client, both of which are on Windows 11
Virtualization software with Oracle VirtualBox
VPN server being hosted on Ubuntu Linux
VPN software provided by WireGuard
Configuring the network with VirtualBox NAT with UDP port forwarding

To create the network structure I used the following network addresses:
For the Ubuntu VPN interface, it had an IP address of 10.0.2.15 to serve as the VirtualBox NAT address.
Ubuntu VPN Interface had an IP address of 10.8.0.1 to serve as the VPN server address
My windows VPN client had an IP adress of 10.8.0.2 to work as the VPN client address.
And finally WireGuard Port used UDP Port 51820 for VPN communication.
All this is essential so that Windows connects to the Ubuntu VM through VirtualBox NAT port forwarding.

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
Ubuntu's UFW firewall was blocking incoming connections at first because its default incoming policy was set to deny. To fix this I added a firewall rule allowing WireGuard traffic from the VirtualBox NAT gateway whit the code "sudo ufw allow from 10.0.2.2 to any port 51820 proto udp" then I verified the configuration of the firewall with "sudo ufw status verbose".
<img width="481" height="429" alt="image" src="https://github.com/user-attachments/assets/6d2903e8-0408-42d8-9509-fcb3ec5e6b9a" />

<img width="349" height="262" alt="image" src="https://github.com/user-attachments/assets/c5a9def2-05a6-4355-9d4d-d1aeba7bef36" />

<img width="389" height="253" alt="image" src="https://github.com/user-attachments/assets/c4df268e-98b0-4eb7-8688-11752f690c4a" />

# Testing and Verification
I had to use several commands and tools in order to ensure connectivity:


<img width="308" height="124" alt="image" src="https://github.com/user-attachments/assets/7ef541af-9f69-40ad-924e-020b9875ca96" />
