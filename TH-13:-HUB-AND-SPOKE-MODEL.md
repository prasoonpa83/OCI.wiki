# HUB AND SPOKE MODEL


The Hub-and-Spoke architecture is a network design where one central VCN acts as the Hub, and multiple other VCNs act as Spokes.

In OCI, the Dynamic Routing Gateway (DRG) is typically the central networking component that connects the Hub and Spoke VCNs.

```

                    On-Premises
                         |
                         ↓
                  ┌─────────────┐
                  │     DRG     │
                  └──────┬──────┘
                         |
                 ┌───────┴───────┐
                 │   HUB VCN     │    
                 └───────┬───────┘
                         |
          ┌──────────────┼──────────────┐
          ↓              ↓              ↓
       Spoke 1        Spoke 2        Spoke 3
       VCN            VCN            VCN
       Prod           Dev            Test
```

DRG Route Table Controls routing inside/through the DRG.

**Create DRG --> Attachment --> Route table --> Route rules for DRG --> Define the correct CIDR of VCN/Subnet**

