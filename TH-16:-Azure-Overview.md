# Microsoft Azure Overview

**Microsoft Azure** is **Microsoft's cloud computing platform**. It provides infrastructure and services that organisations can use to host applications, store data, manage networks, and run workloads without maintaining physical data centres.

The three main cloud service models are:

**IaaS**: Infrastructure such as virtual machines, networking and storage.

**PaaS**: A managed platform to develop and deploy applications.

**SaaS**: Ready-to-use applications delivered over the internet.

## Azure Services

```
Category     |       Azure Service    |      Purpose

Compute      | Virtual Machines       | Runs operating systems and applications
Networking   | Virtual Network (VNet) | Creates private cloud networks
Networking   | NSG                    | Controls inbound and outbound traffic
Networking   | Load Balancer          | Distributes network traffic
Networking   | VPN Gateway            | Connects Azure with external networks
Storage      | Blob Storage           | Stores unstructured data
Storage      | Managed Disks          | Provides VM storage
Database     | Azure SQL              | Managed relational database
Security     | Entra ID               | Identity and access management
Security     | Key Vault              | Stores keys, secrets and certificates
Monitoring   | Azure Monitor          | Monitors cloud resources
```

## Azure vs OCI – My Technical Comparison

```
    Concept          |          Azure      |     OCI

Virtual Network      |           VNet      |     VCN
Virtual Machine      |        Azure VM     | Compute Instance
Subnet Security      |           NSG       | NSG / Security List
Object Storage       |      Blob Storage   | Object Storage
Block Storage        |    Managed Disks    | Block Volume
Identity             |        Entra ID     |    IAM
Load Balancer        | Azure Load Balancer | OCI Load Balancer
Key Management       |        Key Vault    | Vault
Monitoring           |     Azure Monitor   | OCI Monitoring
Private Connectivity |      ExpressRoute   | FastConnect
```

## My Understanding

What I find interesting about Azure is that its fundamental architecture follows many of the same cloud computing principles as OCI.

The service names and implementation differ, but concepts such as compute, virtual networking, subnetting, routing, access control, storage, and load balancing remain relevant across both platforms.

Understanding these similarities makes it easier to approach different cloud environments from an infrastructure architecture perspective.