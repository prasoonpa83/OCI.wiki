# Stateless vs Stateful Security List

In OCI, Stateful and Stateless security rules determine how network traffic is allowed in and out of the Security List in the Subnets of VCN. 

The key difference between Stateless and Stateful is whether OCI automatically permits the return traffic for a connection.

```
Feature                        | Stateful                                    | Stateless

Connection tracking            | Yes                                         | No
Return traffic                 | Automatically allowed                       | Must be explicitly allowed
Rules required                 | Usually one direction is sufficient         | Rules for both directions
Performance                    | Slight overhead for connection tracking     | Avoids connection-tracking overhead
Best suited for                | Web servers, application servers, databases | High-volume traffic and specific network-control requirements
Default for OCI security rules | Stateful                                    | Must be explicitly selected
```

For a 3-tier architecture, stateful rules are easier to manage.

Web tier: Allow inbound HTTP/HTTPS from permitted clients.

Application tier: Allow inbound application traffic only from the web tier.

Database tier: Allow inbound database traffic only from the application tier.


