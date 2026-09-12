# Access the instance in private subnet of spoke VCN through bastion server in Public subnet of Hub VCN

We already have an instance **bastian_server** in the hub_vcn. We create an instance in the private subnet of spoke_vcn.

<img width="401" height="571" alt="image" src="https://github.com/user-attachments/assets/0b6b73cf-9fdc-4691-8f51-a707bf883c99" />


### Instance created

<img width="709" height="438" alt="image" src="https://github.com/user-attachments/assets/3ad0ff8d-d732-4a36-9c7a-e54b2bc07eee" />


### **Logging into Bastian Server and Pinging the Amazon_Server_spoke**

<img width="646" height="417" alt="image" src="https://github.com/user-attachments/assets/7b22c7d5-6d23-4335-b422-8a194d10df5a" />


**Trying the telnet command**

<img width="595" height="91" alt="image" src="https://github.com/user-attachments/assets/2364e466-ea0f-417c-8ade-527afe715982" />


### Logging into Private Instance of Spoke VCN using the Public Instance of Hub VCN(Jump server) 

```
mkdir keys
ls -lrth
cd keys
```

```
vi privkey.pem
```

Copy and Paste the key in the command and save and exit

```
:wq!
```

Modify the permission of the key file

```
ls -lrth
chmod 600 privkey.pem
```

Login to private instance using the command below

```
ssh -i /root/keys/privkey.pem opc@192.168.1.99
````


<img width="639" height="207" alt="image" src="https://github.com/user-attachments/assets/83306634-7d08-4b17-97f5-fc0e9bc70a17" />


Successfully logged into Private instance through Public Instance