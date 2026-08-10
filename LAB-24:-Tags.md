# Tags

In OCI, tags are labels/metadata that you attach to OCI resources to identify, organize, track, and manage them. Think of a tag as a sticker you put on an OCI resource.

OCI mainly has two types:

**1. Free-form tags**: You simply enter a key and value.

Environment = Production

There is no predefined structure enforced by OCI.

Example:

Free-form tag

Key: Environment

Value: Production


**2. Defined tags**

Defined tags are more controlled. You first create a Tag Namespace, and inside it define tag keys.

For example:

Tag Namespace: Company

        ├── Department
        ├── Environment
        ├── CostCenter
        └── Owner

Then a resource might have:

Company.Department  = IT
Company.Environment = Production
Company.CostCenter  = CC1001

Defined tags can also have IAM policies and validation rules, making them more suitable for enterprise governance.

## **Uses of tags**

* Resource organization
* main advantage is cost allocation and reporting
* automation process could identify resources with this tag and perform a backup operation
* Defined tags can help enforce organizational standards

### **Governanace & Administration --> Tag Namespaces**

<img width="597" height="334" alt="image" src="https://github.com/user-attachments/assets/0458f475-0617-48cf-98ff-e7a0ec3d1b0b" />

**Select the root compartment. Define Tag namespace and description --> Create**

<img width="1427" height="685" alt="image" src="https://github.com/user-attachments/assets/880220d8-c27d-4427-a33b-5a087ac34386" />

**Tag Created**

<img width="748" height="432" alt="image" src="https://github.com/user-attachments/assets/efe7b6c8-de9a-4a4c-8945-813a72bb274e" />

## Creating Tag Key Definition

Tags --> Tag namespace information

<img width="676" height="719" alt="image" src="https://github.com/user-attachments/assets/423e7434-9d9b-4538-8528-2a0c5788b6fb" />

**Tag Value Type** while creating Tag definition

**1. Static Value**: A Static Value means the tag has a fixed value, which is automatically assigned and cannot be changed by users.

Here, the value is predefined and locked. The Client might suggest using a specific tag for their project. Don’t have to enter any value initially but later define it. This ensures strict standardization. Mainly used in governance and automation

**2. A List of Values**: A List of Values allows users to select one value from a predefined list we define while creating the tag.

This is controlled type but flexible. We can define multiple values while defining. Prevents typos & inconsistencies - its not character specific (small or capital letters both are identified). Most commonly used option.

Static vs A List of Values

1. Static Value → Acts Like a stamp

2. List of Values → Like a dropdown menu (predefined)

### 4 types of OCI environments:

PROD = Production, DEV = Development, UAT = User Acceptance Testing, TEST = Testing

```
                 Environment
                      │
        ┌─────────────┼─────────────┐
        ↓             ↓             ↓
       PROD          DEV           UAT          TEST
```
**For Production server:**

Environment = PROD

**For Development server:**

Environment = DEV

**For UAT server:**

Environment = UAT

**For Testing server:**

Environment = TEST

**Tag Key: Environment**

**Tag Values: PROD, DEV, UAT, TEST**

### ** Creating Tag Key Definition**

Define Tag Key Name, Description, Tag Value type (Static value, A list of values)

**Cost Tracking: Enable it**

```
Tag Value Type: A list of values
Tag name: Env
Tag values: PROD, DEV, UAT, TEST
```

<img width="1415" height="679" alt="image" src="https://github.com/user-attachments/assets/097ac577-589c-45b6-aa2f-fbb66d790d2a" />

**Created tag key definition**

<img width="1033" height="669" alt="image" src="https://github.com/user-attachments/assets/c9817162-fc91-4d2d-8b33-0ba5fa309fa4" />

**Creating a Tag key definition with Tag Value Type Static Value** 

<img width="1427" height="695" alt="image" src="https://github.com/user-attachments/assets/4d4fc188-3bcc-461f-86ee-6f5b4219c578" />

<img width="853" height="686" alt="image" src="https://github.com/user-attachments/assets/530648be-1c28-489d-b29a-c6a8ce66b54e" />


## Adding Defined Tags to Resources

**Adding tag to the Instance**

<img width="1099" height="487" alt="image" src="https://github.com/user-attachments/assets/3582345a-c38c-4dc5-a20f-f92ac083583d" />

<img width="1158" height="704" alt="image" src="https://github.com/user-attachments/assets/9c41f7be-baa2-4dda-a2d5-e581541503e0" />

<img width="1203" height="537" alt="image" src="https://github.com/user-attachments/assets/14cfcd8b-809d-4425-83ca-22dac5d09c8a" />



