# Overview : OCI Fastconnect

OCI FastConnect is a dedicated, private network connectivity service that establishes a high-bandwidth connection between your on-premises data centre or corporate network and Oracle Cloud Infrastructure.

Unlike a normal internet connection, FastConnect provides a private connection with more predictable network performance, lower latency, and greater reliability.

<img width="661" height="377" alt="image" src="https://github.com/user-attachments/assets/69fb5bdd-1bbb-4b63-b8f7-acf29c10eaff" />

## How OCI FastConnect works?
1. The organisation has an on-premises data centre or office network.
2. We establish a dedicated network connection through a supported connectivity provider or colocation facility.
3. The connection reaches an OCI FastConnect location.
4. FastConnect connects your network to an OCI Virtual Cloud Network (VCN) through a Virtual Circuit.
5. The applications and servers can communicate privately between your data centre and OCI.

## Key components
```
Component                     |            Purpose

FastConnect                   | Provides private connectivity to OCI.
Virtual Circuit               | Logical connection between your network and OCI.
DRG (Dynamic Routing Gateway) | Connects your on-premises network to your OCI VCN.
VCN                           | Private network environment inside OCI.
BGP                           | Exchanges routing information between your network and OCI.
CPE                           | Customer Premises Equipment, typically your on-premises router.
```

## Benefits of FastConnect
- Low latency: More predictable network response times.
- High bandwidth: Supports high-volume data transfers.
- Private connectivity: Traffic does not traverse the public internet.
- Reliable performance: Suitable for business-critical applications.
- Hybrid cloud: Connects on-premises infrastructure with OCI.
- Data migration: Helps transfer large volumes of data to OCI.