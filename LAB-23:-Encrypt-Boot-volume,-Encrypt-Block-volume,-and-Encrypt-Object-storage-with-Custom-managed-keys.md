# Encrypt Boot volume with Custom managed keys

**Compute --> Instance --> Storage --> Boot Volume**

**Details --> Encryption Key --> Click on Assign**

We assign the key created to it.

Select the **Vault** we created and Master Encryption **Vault Key created** ---> **Assign**

<img width="1153" height="716" alt="image" src="https://github.com/user-attachments/assets/96a4a5fd-f15a-423c-af3a-abed14f5c123" />

API Error: Could not find kms key or lack of permission.

We need to create a **Policy** enabling to use **custom key**.

**Identity & Security --> Policiies**

**Policy Name --> select compartment (storage)**

Policy Builder statement as below
```
Allow service blockstorage to use keys in compartment hub_compute_and_storage_compartment
```

<img width="1233" height="424" alt="image" src="https://github.com/user-attachments/assets/08d25a71-7b35-4198-902c-43f8ca2ec479" />

Getting back to assigning a key for Boot Volume

<img width="1168" height="724" alt="image" src="https://github.com/user-attachments/assets/d4d177af-a0af-4eb5-8c7f-a720f2034f39" />

**Vault key assigned to Boot volume**

<img width="630" height="724" alt="image" src="https://github.com/user-attachments/assets/61a453c7-9e6d-4389-a1b6-d5be7c04a568" />

# Encrypt Block volume with Custom managed keys

**Storage --> Block Volume**

<img width="628" height="654" alt="image" src="https://github.com/user-attachments/assets/07464afe-21e1-4756-aac8-aae23f285a5f" />

Select the **Vault** we created and Master Encryption **Vault Key created** ---> **Assign**
 
<img width="1168" height="726" alt="image" src="https://github.com/user-attachments/assets/8dc63d51-b805-4d2a-a431-bd6584f82305" />

<img width="609" height="657" alt="image" src="https://github.com/user-attachments/assets/77fc4660-3d2d-4609-b353-afc24d4a42da" />

# Encrypt Object storage with Custom managed keys

**Storage --> Buckets**

<img width="1221" height="522" alt="image" src="https://github.com/user-attachments/assets/c0f09688-92de-4e82-923b-a32ad26242d3" />

<img width="1160" height="723" alt="image" src="https://github.com/user-attachments/assets/93d61c6e-0906-4502-8d7e-89056abcd574" />

API Error: Not authorized or KMS key does not exist. (NotAuthorizedOrFoundKmsKey).

Create a Policy enabling use of vault key

**Identity & Security --> Policies**

<img width="1430" height="708" alt="image" src="https://github.com/user-attachments/assets/edf37922-81c2-4279-881c-d1c35aa4219e" />

Assigning the Vault key again

<img width="1149" height="704" alt="image" src="https://github.com/user-attachments/assets/718989c4-8ba6-45a7-aecf-29308643e9ea" />

<img width="1233" height="415" alt="image" src="https://github.com/user-attachments/assets/8125c033-aef3-4597-8daf-6df8d6faa5a7" />


