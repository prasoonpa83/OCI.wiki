# Network path analyzer

OCI Network Path Analyzer (NPA) is a troubleshooting tool that lets you analyze whether network traffic can travel from a source to a destination through your OCI network. **Troubleshoot the expected path.**

NPA evaluates the networking configuration that affects the path, including:

Route tables, Security Lists, Network Security Groups (NSGs), VCNs, Subnets, Gateways, VNICs, DRG connectivity, IP addresses, Ports, Protocols.

NPA is primarily a configuration-based analysis tool. It evaluates the configured networking and security rules to determine the expected connectivity path. It isn't equivalent to actually sending packets, for eg: when we use the **ping** command over the ICMP Protocol for testing communication between servers.