# Describe ICMP Protocol

ICMP (Internet Control Message Protocol) is a network protocol used mainly for sending control, error, and diagnostic messages between network devices.

TCP/UDP Protocol carry application data. ICMP carries information about the network itself.

The most common example of ICMP is ping

```
ping 10.0.0.6
```

The computer sends an ICMP Echo Request to 10.0.0.6

If the destination is reachable and permits ICMP, it responds with an ICMP Echo Reply

This helps determine:

1. Is the destination reachable?
2. How long does the network take to respond?
3. Are packets being lost?

**ICMP does NOT use ports**

Suppose we have an OCI Instance and want to allow ping.
```
Protocol  : ICMP
Source    : 0.0.0.0/0
ICMP Type : 8
Action.   : Allow
```
The Above Ping request means: Allow ICMP Echo Requests from anywhere

In OCI, we can create a Security List rule to allow ICMP traffic.

In OCI, ICMP rules are mainly useful for network diagnostics such as ping and for certain network error/control messages.