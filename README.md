# Wireguard-VPN
Configured an Ubuntu WireGuard VPN server and Windows 11 client using VirtualBox NAT networking.

Overview
This project is about deploying a WireGuard VPN server on Ubuntu Linux and configuring a Windows 11 laptop as a VPN client. My goal here was to make an encrypted connection between two operating systems, configure firewall permissions, troubleshoot connectivity issues, and verify successful VPN communication.

In this lab environment I used the following: 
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



