# IAM Policy Levels

In cloud computing and identity management (eg: OCI), IAM (Identity and Access Management) policies are applied at different hierarchical levels to control who can access which resources. These policies are applied at the group level in OCI.

### Root Level --> Parent Compartment --> Child Compartment

Eg: Allow group hub_group to manage compartment hub_compute_and_storage_compartment in tenancy

## Policy Verb Level(Levels of Access)

### 4 Levels of Access

1. **1st Level - Inspect**: Permission to only view confidential metadata or actual content

2. **2nd Level - Read** : Usually given to the Monitoring Team. Includes inspect, plus the ability to view detailed configuration metadata and get the resource itself.

3. **3rd Level - Use** : They can edit and update the services. They cannot Create/Stop/Terminate/Start any service. Day-today admins are given these accesses. Includes read, plus the ability to work with existing resources.

4. **4th Level - Manage** : L2/L3 Admins in the group have these access. Full administrative rights. Includes all permissions to create, view, update, use, and delete the resource.

## Creating Policies

**Identity and Security --> Policies**

