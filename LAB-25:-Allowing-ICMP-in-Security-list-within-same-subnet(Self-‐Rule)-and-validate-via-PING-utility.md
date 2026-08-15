# Allowing ICMP in Security list within same subnet(Self -Rule) and validate via PING utility

**Created new Instance: bastian_amazon_server and connected it to putty**

```
~ % - ssh -i ~/Desktop/amazonkeys/ssh-key-2026-08-15.key opc@129.80.183.93
```

Opening the First Insatnce as well.

Run the below command to know host's IP in both the instances
```
hostname -i
```
<img width="1537" height="556" alt="image" src="https://github.com/user-attachments/assets/985bf58e-c6e7-4bc3-bc8c-59351f45471d" />

### Ping one instance to another instance in same subnet

```
ping (host IP)
```

<img width="1548" height="548" alt="image" src="https://github.com/user-attachments/assets/15af6c5f-cb2c-41f0-b358-9846920bc43e" />

No response. Open VCN 

**Networking --> Virtual Cloud Networks --> Open VCN --> public subnet --> Security --> Default Security List**

<img width="1190" height="576" alt="image" src="https://github.com/user-attachments/assets/c3e65424-e43b-46a0-90db-d0655ef424d6" />



