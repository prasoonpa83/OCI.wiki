# CIDR and IP Subnetting with MXToolbox

## CIDR
CIDR stands for Classless Inter-Domain Routing. It is the standard method used to allocate IP addresses and route internet traffic.
CIDR introduced a flexible way to slice networks to any size using a forward slash followed by a number, known as CIDR notation (e.g., /24).

An IPv4 address consists of 32 bits divided into 4 segments. 
The number after the slash (/) tells you exactly how many of those bits are locked for the network identity, leaving the remaining bits for your actual devices (hosts).

## IP Subnetting with MXToolbox

### Subnetting

Subnetting is the process of taking a large block of IP addresses and mathematically slicing it into smaller networks (subnets) according to the amount of IP addresses needed.

### Subnet Masking

Subnet Masking is similar to IP Subnetting, where we lock some parts (eg. /8).

10.0.0.0/24: The first 24 bits are locked (10.0.0.). The remaining 8 bits are free for devices, giving 2^8 = 256 total addresses. 

10.0.0.0/16: The first 16 bits are locked (10.0.). The remaining 16 bits are free, giving 2^16 = 65,536 total addresses.

## MX ToolBox

https://mxtoolbox.com/subnetcalculator.aspx

<img width="1453" height="632" alt="image" src="https://github.com/user-attachments/assets/c9974915-6731-478d-a565-54ac018c5c95" />

Enter the IP address (255.255.255.255/1) --> Calculate

<img width="844" height="394" alt="image" src="https://github.com/user-attachments/assets/506815e6-79c8-43da-ad1c-750ec02f3754" />

Enter the IP address (255.255.255.255/32) --> Calculate

<img width="824" height="654" alt="image" src="https://github.com/user-attachments/assets/f06cacfa-c39d-4592-96e9-9a2008fb3d3b" />

## CIDR Notation

<img width="175" height="345" alt="image" src="https://github.com/user-attachments/assets/33b556eb-c8bd-4dbf-811f-15b4fc078b31" />




