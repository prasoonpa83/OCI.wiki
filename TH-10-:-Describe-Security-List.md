# Describe Security List

In Oracle Cloud Infrastructure (OCI), a Security List is a virtual firewall attached to a subnet. It controls what network traffic is allowed to enter or leave all resources (such as compute instances) within that subnet.

**Key Features**

* Applied at the subnet level.
* Contains Ingress Rules (incoming traffic).
* Contains Egress Rules (outgoing traffic).
* Rules are stateful by default, meaning return traffic is automatically allowed.
* Multiple security lists can be associated with a subnet.

### Components of Security List

1. Source: Traffic Coming into resource
2. Destination: Traffic leaving your resource
3. Port: A port identifies a specific type of network service that traffic is trying to access.
```
Port   | Common use
22     | SSH – remote server access
80     | HTTP – normal web traffic
443    | HTTPS – secure web traffic
3306   | MySQL database
1521   | Oracle Database
```
4. Protocol: Protocol means the rules for how they connect. A protocol tells OCI what type of network communication the traffic is using. Think of it as a **language or method used to communicate**.

TCP: Two-way Communication. Reliable Connection. Eg: Web, SSH, databases
UDP: One-way communication. Faster, connectionless. Eg: DNS, video streaming
ICMP: Testing purpose. Network diagnostic messages. Eg: Ping

**Two Rules**

1. Ingress Rules: Traffic coming into your resource.

Internet --> Web Server

We define - Source, Port, Protocol

2. Egress Rules: Traffic leaving your resource.

Web Server --> Internet

We define - Destination, Port, Protocol

