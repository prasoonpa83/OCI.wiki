# IP and RFC 1918(10.0.0.0/16,172.16.0.0/12:, 192.168.0.0/16)

An **IP address** (Internet Protocol address) is a unique numerical label assigned to every device connected to a computer network that uses the Internet Protocol for communication.

## IP addresses are also split by where they are allowed to go

**Public IP Address**: Your entire home or office network shares one public IP address assigned by your Internet Service Provider (ISP). This address is visible to the global internet.

**Private IP Address**: Within your local network (behind your router), your router hands out unique internal IPs (usually starting with 192.168.x.x or 10.x.x.x, as defined by RFC 1918). These addresses allow your phone to talk to your laptop locally, but they cannot be seen by the outside world directly.

Range of IP from 0.0.0.0 to 255.255.255.255

It has 4 octets. Each octet has 8 bits

## CIDR Notation (Classless Inter-Domain Routing)
CIDR notation is the most common way to define IP ranges. It looks like an IP address followed by a forward slash and a number (e.g., 10.0.0.0/16).

The number after the slash represents the prefix length (how many bits are locked for the network identity). An IPv4 address has 32 bits (8+8+8+8) total.

## RFC 1918
**RFC 1918** is a foundational networking standard that defines Private IP address spaces. These are IP addresses reserved exclusively for internal use within a private network. Eg: home Wi-Fi, an office local network, or a Virtual Cloud Network in cloud providers like OCI or AWS.

Because these addresses are private, they are not routable on the public internet. This provides a layer of security and prevents the global exhaustion of IPv4 addresses.

1. The 10.0.0.0/8 (Large Networks)
IP Range: 10.0.0.0/8 to 10.255.255.255/8

Total Addresses: 16,777,216

Use Case: Large enterprises and enterprise cloud topologies.

2. The 172.16.0.0/12 (Medium Networks)
IP Range: 172.16.0.0/12 to 172.31.255.255

Total Addresses: 1,048,576

Use Case: Medium-sized corporate networks, internal software-defined environments, or secondary staging environments in the cloud.

3. The 192.168.0.0/16 (Small Networks)
IP Range: 192.168.0.0/16 to 192.168.255.255

Total Addresses: 65,536

Use Case: Home networks, small consumer routers, and default local lab setups. 

## Network ID and Broadcast ID

1. **The Network ID** (The First IP)
The Network ID is the logical name and identifier of the network itself. It tells routers where this specific neighborhood of devices begins.

Binary rule: It is created when all the host bits (the open bits) are set to all 0s.

Analogy: Think of it as the street name. If your street is "Main Street," your house isn't named "Main Street"—your house has a specific number on Main Street.

Example: In the subnet 192.168.1.0/24, the Network ID is exactly 192.168.1.0.

2. **The Broadcast ID** (The Last IP)
The Broadcast ID is a special address used to send data to every single device on that specific subnet simultaneously.

Binary rule: It is created when all the host bits are set to all 1s.

How it works: If a server wants to announce something to every device in its subnet without sending 200 individual messages, it sends one packet addressed to the Broadcast ID. Every device on the subnet is programmed to listen to this address.

Example: In the subnet 192.168.1.0/24, the Broadcast ID is exactly 192.168.1.255.

