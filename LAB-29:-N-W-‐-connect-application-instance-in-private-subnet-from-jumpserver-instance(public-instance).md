# N/W - connect application instance in private subnet from jumpserver instance(public instance)

Creating the keys directory and storing the keys in the directory of the bastian server. Using this keys we will login to the private instance.

**Login to bastian server --> root**

```
mkdir keys
ls -lrth
cd keys
```
<img width="742" height="521" alt="image" src="https://github.com/user-attachments/assets/942e83a1-e37b-4e16-ae5b-38e4a2655a1f" />


**Storing the key in the file privkey.pem**

```
vi privkey.pem
```

Open the private key file (downloaded while creating the instance) in text/edit format or notepad.

Copy the complete key and paste it in the terminal

```
:wq!
```

<img width="1402" height="519" alt="image" src="https://github.com/user-attachments/assets/e741b5be-9fdd-4f7f-9086-8048d28d3615" />


**Checking the file with the command**
```
ls -lrth
```

**The file Permission needs to be changed by using the below command**

```
chmod 600 privkey.pem
ls -lrth
```

<img width="525" height="519" alt="image" src="https://github.com/user-attachments/assets/3f29903d-a7f3-4e86-b620-2f7bc49d9b18" />


### Login into the private instance with the following command below


**Privkey created and opc(user)@ CIDR of private IP of Amazon server**

```
ssh -i /root/keys/privkey.pem opc@10.0.1.43
```

<img width="685" height="514" alt="image" src="https://github.com/user-attachments/assets/200d131c-ad9d-4556-b9a2-44242858e279" />

Successfully logged into Amazon Server from Bastian Server