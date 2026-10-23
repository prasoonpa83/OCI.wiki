# Network component alert

In Oracle Cloud Infrastructure (OCI), a Network Component Alert is an alert or notification indicating a potential problem, status change, or performance issue involving a network-related component.
```
Network component                  | Possible alert or issue

VCN (Virtual Cloud Network)        | Network configuration or connectivity issue
Load Balancer                      | Backend servers unhealthy or traffic distribution issue
DRG (Dynamic Routing Gateway)      | Routing or connectivity problem between networks
VPN / FastConnect                  | Tunnel down or connectivity interruption
Network interface (VNIC)           | Interface configuration or connectivity issue
Network monitoring                 | High latency, packet loss, or a metric crossing a defined threshold
```

**Observability & Management --> Events Service --> Rules**

<img width="872" height="444" alt="image" src="https://github.com/user-attachments/assets/38ba08a6-e7ce-4122-a658-faec717d5ef8" />

The Rules are created based on the compartment. We need to select the right compartment. Here, we are selecting the root compartment.

### **Conditions have been set as below:**

**_Condition_:** Event Type 

**_Service name_:** Networking

**_Event Type_:** DRG, Internet Gateway, NAT Gateway, Service Gateway, VCN, Subnet, Security List, Route Table

**Actions**

Action Type: Notifications 

Topic: monitoring_team_notification (Topic was created earlier)

<img width="1463" height="728" alt="image" src="https://github.com/user-attachments/assets/25a42551-49ff-4458-8a91-cb3ce2f82766" />

**Topics --> Monitoring Subscriptions**

<img width="1358" height="331" alt="image" src="https://github.com/user-attachments/assets/b59a4a2e-898c-4fb7-85dc-efbd0efd9dba" />
