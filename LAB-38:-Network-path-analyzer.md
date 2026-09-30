# Network path analyzer

OCI Network Path Analyzer (NPA) is a troubleshooting tool that lets you analyze whether network traffic can travel from a source to a destination through your OCI network. **Troubleshoot the expected path.**

NPA evaluates the networking configuration that affects the path, including:

Route tables, Security Lists, Network Security Groups (NSGs), VCNs, Subnets, Gateways, VNICs, DRG connectivity, IP addresses, Ports, Protocols.

NPA is primarily a configuration-based analysis tool. It evaluates the configured networking and security rules to determine the expected connectivity path. It isn't equivalent to actually sending packets, for eg: when we use the **ping** command over the ICMP Protocol for testing communication between servers.

**Networking --> Network path analyzer**

<img width="567" height="396" alt="image" src="https://github.com/user-attachments/assets/8ce425ff-3166-4864-9743-a1cf6aa37d83" />


First we need to **Set up Network Path Analyzer policies**

<img width="1451" height="737" alt="image" src="https://github.com/user-attachments/assets/c6863f49-d186-42a3-b385-30e9612a8169" />

Create a policy statement as per the details above.


**Network Path Analyzer --> Create Path Analysis**

Enter the name, Network compartment, TCP Protocol Port 22

Source IP: Public IP of Bastian server

Destination IP: Pvt IP of App Server

Direction: Bidirectional

**--> Run Analysis**


<img width="1296" height="685" alt="image" src="https://github.com/user-attachments/assets/4e23d203-55d3-4eae-b59c-de5cecff0d46" />

<img width="1448" height="731" alt="image" src="https://github.com/user-attachments/assets/e219b489-424f-4147-a8af-325f95ef2f0d" />


### Analysis Parameters over port 22

<img width="986" height="681" alt="image" src="https://github.com/user-attachments/assets/b8f3bae4-8a7e-4ff1-a3a6-900593409a88" />


### Analysis Parameters over port 80

<img width="1450" height="727" alt="image" src="https://github.com/user-attachments/assets/2987b8ea-6ab8-41a4-afc6-b9191422b487" />


**Path Analysis Result**

<img width="1170" height="689" alt="image" src="https://github.com/user-attachments/assets/0c8e3f81-0b79-4762-bea4-0cc91d45cfa5" />
