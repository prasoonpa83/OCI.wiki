# Vault use in OCI Compute

In OCI, Vault is a managed service used to securely store and control sensitive information such as passwords, API keys, encryption keys, certificates, and other secrets. It acts as a **secure digital locker**.
Keys are cryptographic objects used mainly to encrypt and decrypt data managed through OCI Vault.

OCI Vault helps organizations protect sensitive data, meet security compliance requirements, Control access to encryption keys, and reduce the risk of data theft.
Two important types of OCI keys
1. AES symmetric key: Same key is used for encryption and decryption. Homogenous Key
2. RSA/EC asymmetric key: Uses a public/private key pair. Heterogenous Key

**Identity & Security --> Key Management --> Vault**

Vault is always created in the hub_compute_and_storage_compartment where instances and Block Volumes are created. 

<img width="952" height="560" alt="image" src="https://github.com/user-attachments/assets/9a8b224a-8b12-4bb4-a5d1-5c4eafade445" />

Enter Vault name and click on Create

<img width="1439" height="684" alt="image" src="https://github.com/user-attachments/assets/9c5f0c47-b53a-4afe-8ac1-7d89ef23e282" />

**Creating Key for the vault**

Open the Vault --> Master Encryption Keys --> Create Key

<img width="1021" height="513" alt="image" src="https://github.com/user-attachments/assets/0bad1d4b-73df-4df4-b16a-3260031bfed3" />

**Enter name of Key and Key Shape Algorithm** and Create Key

Key Shape Algorithm
1. HSM Protection Mode: HSM stands for Hardware Security Module. In this mode, encryption keys are stored inside dedicated hardware security devices instead of normal software memory.

2. Software Protection Mode: In Software Protection Mode, encryption keys are protected using software-based security. The keys are stored securely within OCI systems.

<img width="1423" height="682" alt="image" src="https://github.com/user-attachments/assets/1010ece9-504b-4d85-bf6b-7cdc02f6e42e" />

<img width="593" height="57" alt="image" src="https://github.com/user-attachments/assets/4fde5f3e-2b7f-426f-a637-c8031519b061" />

Key has been Created. Now we have to **rotate the key**

<img width="1170" height="601" alt="image" src="https://github.com/user-attachments/assets/82f7f22a-6751-4de6-94d6-ad30baedbbf6" />

**Confirm --> Rotate Key**

<img width="1138" height="680" alt="image" src="https://github.com/user-attachments/assets/887b931c-341a-46bf-9b2b-4411560955fd" />

Click on the Key --> Versions 

<img width="1167" height="595" alt="image" src="https://github.com/user-attachments/assets/e795a6e1-8584-4f86-94e1-fa9bf84c2127" />

**If we click Rotate Key again, a new key will be created. Which will replace the older key created. The older key not in use can also be deleted. The current key in use cannot be deleted. ****

Two Options in OCI: Oracle managed Key and Customer Managed Key
