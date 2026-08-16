# Allowing ICMP in Security list within same subnet(Self -Rule) and validate via PING utility

**Created new Instance: bastian_amazon_server and connected it to putty**

```
- ssh -i ~/Desktop/amazonkeys/ssh-key-2026-08-15.key opc@129.80.183.93
```

Opening the First Insatnce as well.

Run the below command to know host's IP in both the instances
```
hostname -i
```
<img width="1537" height="556" alt="image" src="https://github.com/user-attachments/assets/985bf58e-c6e7-4bc3-bc8c-59351f45471d" />

### Ping one instance to another instance in same subnet

```
ping (host IP) both servers
```
Ping one server is not starting communication , we need to ping from one server to another on both the servers

<img width="1198" height="595" alt="image" src="https://github.com/user-attachments/assets/e24bfad0-db64-44e4-869d-10e129c91b74" />


**Networking --> Virtual Cloud Networks --> Open VCN --> public subnet --> Security --> Default Security List**

<img width="1252" height="677" alt="image" src="https://github.com/user-attachments/assets/a8d2d357-e585-4619-adce-4ffed697a28c" />

In the Egress Rule **All protocols** is mentioned as default, meaning that you need not specify whether its ICMP/TCP.

**If we delete the Egress Rule traffic is closed between the two servers.**

**We need to first work on the Ingress Rule: It decides the incoming traffic cause for security threats.**

**Always create Security List on Subnet Level and not on Server level**

Copying the CIDR from the public subnet

Networking --> VCN -->Subnet 

<img width="627" height="458" alt="image" src="https://github.com/user-attachments/assets/13549fc8-de8c-4253-a10f-f7c21d3df714" />

### Deleting Egress Rule and ICMP Ingress rule and checking the Ping command

The connection is stopped

<img width="1225" height="418" alt="image" src="https://github.com/user-attachments/assets/733efc07-6b61-4054-8b28-8ad899cc913c" />


Adding Egrees rule now with the OPEN to all CIDR 0.0.0.0/0 and ICMP rule, the connection is established again. The coonection is established because both servers are on the same subnet.


<img width="1237" height="400" alt="image" src="https://github.com/user-attachments/assets/5b3537ec-8355-4c14-89ab-783bd5c1608b" />

Now  adding the rule in Ingress and removing the Egress rule and check PING again

<img width="1249" height="711" alt="image" src="https://github.com/user-attachments/assets/c3608b1d-4a74-44e1-8325-988e46d1737d" />

<img width="1234" height="381" alt="image" src="https://github.com/user-attachments/assets/7870ed93-234b-49e1-9351-4fec053c170b" />

If we need to send traffic on **same subnet level** we mention the CIDR of subnet in the CIDR while creating the Ingress and Egress rule

**Now adding Egress rule with the public subnet CIDR with ICMP rule.**

<img width="1241" height="690" alt="image" src="https://github.com/user-attachments/assets/1256e966-eb93-4a7d-b4ce-3fc331c6a9b3" />

**The connection is reestablished.**

<img width="1235" height="386" alt="image" src="https://github.com/user-attachments/assets/9f79b053-d722-42d0-b296-ac22a09e70b4" />

**Adding Ingress rule with the public subnet CIDR**

<img width="1228" height="622" alt="image" src="https://github.com/user-attachments/assets/0cf341ec-ca13-4b1c-ba79-993c6d002124" />

**We ping on one server the connection is established without pinging on the other server**

<img width="1229" height="386" alt="image" src="https://github.com/user-attachments/assets/637b3b96-cddd-4ee8-838a-ca02261d0846" />
